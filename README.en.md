# Sentomaru Shield for GitHub Actions

[Português](README.md)

Protect, register and attest your app's Android build with Sentomaru in one step. No Sentomaru secret is stored in
your repository: the job proves who it is with GitHub's own OIDC token, and Sentomaru returns a short-lived credential
that is valid only for the connected scope.

## Before the first build

1. In the Sentomaru Console, Shield tab of the scope, the SuperAdmin uses "Connect CI", picks GitHub Actions and
   generates a single-use pairing code. You type no organization, repository or ID: on the first run the Action
   exchanges the code and the job's OIDC token for the connection between the repository and the scope. No token is
   shown or copied. Put the code in the `pair:` input (see below). The code works once and expires at the time the
   Console shows. The connection is bound to the repository and to the Environment of the job that makes the first
   run: the job needs an `environment:`. After the first run the code is no longer used, and leaving it in the
   workflow is harmless.
2. The scope needs a protection profile. By default the Action uses the scope's `default` profile, kept on the server.
   If you prefer to review the profile through pull requests, point `profile:` to a file in your repository.

## One step

```yaml
permissions:
  contents: read
  id-token: write       # OIDC: the Sentomaru credential without a stored secret
  attestations: write   # GitHub attestation with the SBOM

steps:
  # ... your build, which produces the APK or AAB ...
  - uses: e-bees-dev/sentomaru-shield@<commit-sha>   # v1
    with:
      scope: my-org/my-app/prod
      app-file: build/app/outputs/flutter-apk/app-release.apk
      signing: private
      pair: XXXXX-XXXXX-XXXXX-XXXXX   # the code from the Console; only the first run needs it
```

Pin the Action by commit SHA, never by tag. The `v1` tag only tells you which SHA to use.

The `pair:` input exists from the release of this Action that ships CLI 0.6.5. In the previous release (CLI 0.6.4)
the connection is made in the Console with the "Connect GitHub repository" form: organization, repository and the
job's Environment.

Two warnings for the first run:

- **The SBOM step uses the network.** It runs your project's Gradle with the CycloneDX plugin, which Gradle downloads
  from the Plugin Portal on a cold cache. On a runner without network access, generate the SBOM in your build and pass
  the file in `sbom:`.
- **An app with no dependencies at all fails the gate** (`sbom-no-components`). An empty SBOM never passes, because
  nothing was checked. An app created from the Android Studio template already has dependencies and does not hit this.

## The SDK, without a GitHub token

Sentomaru's Android SDK and Flutter plugin are in AWS CodeArtifact. The `sdk` step, before your build, reads them with
the job's own OIDC token and a read role that Sentomaru creates for your repository (you get its ARN when you connect).
No personal token and no secret is stored in your repository.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: e-bees-dev/sentomaru-shield/sdk@<commit-sha>   # v1
    with:
      aws-role: <ARN of your repository's read role>
      mode: flutter        # or android
  # ... your build ...
  - uses: e-bees-dev/sentomaru-shield@<commit-sha>
    with: { scope: my-org/my-app/prod, app-file: build/app/outputs/flutter-apk/app-release.apk }
```

- **`mode: flutter`.** The step downloads the signed SDK set, verifies the signature with the release key pinned in this
  Action release, and only then places the plugin in `.sentomaru/sentomaru_flutter` (input `plugin-dir`) and the Android
  SDK where the plugin looks for it. In `pubspec.yaml`, `sentomaru_flutter: { path: .sentomaru/sentomaru_flutter }`, and
  the folder in `.gitignore`. No token is left in the job environment.
- **`mode: android`.** The step exports `SENTOMARU_SDK_MAVEN_URL` and `SENTOMARU_SDK_MAVEN_TOKEN` (masked, read only,
  valid for one hour) for the Maven repository of your `settings.gradle.kts`:

  ```kotlin
  dependencyResolutionManagement {
      repositories {
          google()
          mavenCentral()
          System.getenv("SENTOMARU_SDK_MAVEN_URL")?.let { feed ->
              exclusiveContent {
                  forRepository {
                      maven {
                          url = uri(feed)
                          credentials { username = "aws"; password = System.getenv("SENTOMARU_SDK_MAVEN_TOKEN") }
                      }
                  }
                  filter { includeGroup("br.com.ebees.sentomaru") }
              }
          }
      }
  }
  ```

The runner needs the AWS CLI, which GitHub-hosted runners already have.

## The three signing modes

- **`private`, the default.** The Action returns the protected artifact unsigned, in `outputs.protected-file`. You sign
  it with the step you already use and register the final digest with the second step, `declare`. Your key never goes
  through Sentomaru.

  ```yaml
  - uses: e-bees-dev/sentomaru-shield@<sha>
    id: shield
    with:
      scope: my-org/my-app/prod
      app-file: app-release.apk
  - name: Sign (your usual step)
    run: apksigner sign --ks "$KEYSTORE" --out app-signed.apk "${{ steps.shield.outputs.protected-file }}"
  - uses: e-bees-dev/sentomaru-shield/declare@<sha>
    with:
      app-file: app-signed.apk
  ```

- **`keystore`.** The Action re-signs in the same job that builds and protects, and declares the build. The keystore
  comes in the step `env`, base64-encoded, and so do the passwords:

  ```yaml
  - uses: e-bees-dev/sentomaru-shield@<sha>
    with:
      scope: my-org/my-app/prod
      app-file: app-release.apk
      signing: keystore
      key-alias: release
    env:
      SENTOMARU_KEYSTORE_B64: ${{ secrets.ANDROID_KEYSTORE_B64 }}
      SENTOMARU_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      SENTOMARU_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}   # only if the key has its own password
  ```

  The Action first runs protect as a dry run, with no credential and no key. Only after it and the policy gate does it
  write the keystore, once, to a private directory (mode 600) under the runner temp directory. It then protects and
  signs, and a step with `if: always()` overwrites and removes the file, even when something fails or the job is
  cancelled. No step prints the key. Do not use a separate job for the dry run: the key should not travel between
  jobs. The `keystore:` input (a file prepared by a step of yours) is still accepted, but that file is yours to delete.
- **`play`.** For Play App Signing: AAB in, protected AAB out, and the build declared with the Play certificate
  (`play-cert-sha256:`, from Play Console, App integrity). The app signing key stays with Google and never goes through
  the CI. With no key at all, the AAB comes out unsigned and you sign it with your upload key in your usual step. With
  `key-alias:` and `SENTOMARU_KEYSTORE_B64` of the **upload** key, the Action signs the AAB in the same job, with the
  same care as the `keystore` mode.

### Limits of the `play` mode

- Play refuses an unsigned AAB: some upload key signs the file, in your step or in the Action. The upload key can be
  reset from the Play Console if it leaks; the app signing key cannot.
- The declared digest is the one of the AAB the Action produced. The APKs Play generates and delivers to devices have
  other digests; what ties the build to the device is the declared Play certificate.
- The Action uploads nothing to Play.
- Post-build protection of an AAB is proven in tests and in a dry run on a laboratory app, not yet on a device with the
  current CLI. The APK one is.

## What the Action does

1. Downloads the CLI and the tools of this release and checks their GitHub attestation against this repository's
   identity (the release workflow, the main branch and a GitHub-hosted runner). Without the attestation nothing runs.
2. Reads the scope's protection profile, or the given file.
3. Generates the CycloneDX SBOM (Gradle dependencies and pub packages), or uses the `sbom:` you already have.
4. Runs the policy gate: a valid profile, a valid SBOM and no known vulnerability at or above `min-severity`.
5. Runs `sentomaru protect` as a dry run, with no credential and no key, then for real, with the run registered in
   the scope and the signature in the same step (`keystore` mode, and `play` with an upload key).
6. Declares the build in the Shield registry and sends the SBOM (in `private` mode the `declare` step does it later).
7. Emits the GitHub attestation of the artifact with the SBOM, which anyone can check with `gh attestation verify`.

## Outputs

| Output | What it is |
|---|---|
| `protected-file` | The protected artifact (unsigned in `private` mode, and in `play` without an upload key) |
| `build-id` | The build id in the Shield registry (empty in `private` until `declare`) |
| `profile-digest` | SHA-256 of the protection profile applied |
| `sbom-file` | The declared SBOM |

## Without GitHub, or without attestations

The attestation is the default. To check the CLI by the release key instead, set `release-key-sha256:` to the SHA-256
of the public key published by Sentomaru, obtained through another channel. Outside GitHub Actions, use the CLI
directly with `SENTOMARU_BUILDER_TOKEN` and `SENTOMARU_API` in the environment.

## License

Proprietary. The content is public so that you can audit what runs in your CI, but using, running or referencing these
files is permitted only to customers with a current Sentomaru agreement. The full text is in [LICENSE](LICENSE).
