# Sentomaru Shield para GitHub Actions

[English](README.en.md)

Proteja, registre e ateste o build Android do seu app com o Sentomaru em um passo. Nenhum segredo do Sentomaru fica
no seu repositório: o job prova quem é com o token OIDC do próprio GitHub, e o Sentomaru devolve uma credencial curta,
válida só para o escopo cadastrado.

## Antes do primeiro build

1. No Console do Sentomaru, aba Shield do escopo, o SuperAdmin usa "Conectar CI", escolhe GitHub Actions e gera um
   código de pareamento, de uso único. Você não digita organização, repositório nem ID: no primeiro run a Action troca
   o código e o token OIDC do job pela conexão do repositório com o escopo. Nenhum token é mostrado nem copiado.
   Cole o código na entrada `pair:` (veja abaixo). O código vale uma vez e tem prazo, mostrado no Console. A conexão
   fica presa ao repositório e ao Environment do job que fizer o primeiro run: o job precisa de um `environment:`.
   Depois do primeiro run o código não é mais usado, e deixá-lo no workflow é inofensivo.
2. O escopo precisa de um perfil de proteção. Por padrão a Action usa o perfil `default` do escopo, guardado no
   servidor. Quem prefere revisar o perfil por pull request aponta `profile:` para um arquivo do repositório.

## Um passo

```yaml
permissions:
  contents: read
  id-token: write       # OIDC: a credencial do Sentomaru sem segredo guardado
  attestations: write   # atestação do GitHub com o SBOM

steps:
  # ... o seu build, que gera o APK ou o AAB ...
  - uses: e-bees-dev/sentomaru-shield@<sha-do-commit>   # v1
    with:
      scope: minha-org/meu-app/prod
      app-file: build/app/outputs/flutter-apk/app-release.apk
      signing: private
      pair: XXXXX-XXXXX-XXXXX-XXXXX   # o código do Console; só o primeiro run precisa
```

Fixe a Action pelo SHA do commit, nunca pela tag. A tag `v1` é só para você saber qual SHA usar.

A entrada `pair:` existe a partir do release desta Action que traz a CLI 0.6.5. No release anterior (CLI 0.6.4) a
conexão é feita no Console pelo formulário "Conectar repositório GitHub", com a organização, o repositório e o
Environment do job.

Dois avisos para o primeiro run:

- **O passo do SBOM usa a rede.** Ele roda o Gradle do seu projeto com o plugin CycloneDX, que o Gradle baixa do portal
  de plugins quando o cache está frio. Num runner sem saída de rede, gere o SBOM no seu build e passe o arquivo em
  `sbom:`.
- **App sem nenhuma dependência reprova o portão** (`sbom-no-components`). Um SBOM vazio nunca é aprovado, porque nada
  foi conferido. Um app criado pelo modelo do Android Studio já traz dependências e não cai nisso.

## O SDK, sem token do GitHub

O SDK Android e o plugin Flutter do Sentomaru ficam no AWS CodeArtifact. O passo `sdk`, antes do seu build, lê os dois
com o token OIDC do próprio job e um papel de leitura que o Sentomaru cria para o seu repositório (o ARN vem no
cadastro). Nenhum token pessoal nem segredo fica no seu repositório.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: e-bees-dev/sentomaru-shield/sdk@<sha-do-commit>   # v1
    with:
      aws-role: <ARN do papel de leitura do seu repositório>
      mode: flutter        # ou android
  # ... o seu build ...
  - uses: e-bees-dev/sentomaru-shield@<sha-do-commit>
    with: { scope: minha-org/meu-app/prod, app-file: build/app/outputs/flutter-apk/app-release.apk }
```

- **`mode: flutter`.** O passo baixa o conjunto assinado do SDK, confere a assinatura com a chave de release fixada
  nesta versão da Action e só então põe o plugin em `.sentomaru/sentomaru_flutter` (entrada `plugin-dir`) e o SDK
  Android onde o plugin o procura. No `pubspec.yaml`, `sentomaru_flutter: { path: .sentomaru/sentomaru_flutter }`, e a
  pasta no `.gitignore`. Nenhum token fica no ambiente do job.
- **`mode: android`.** O passo exporta `SENTOMARU_SDK_MAVEN_URL` e `SENTOMARU_SDK_MAVEN_TOKEN` (mascarado, só leitura,
  válido por uma hora) para o repositório Maven do seu `settings.gradle.kts`:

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

O runner precisa da AWS CLI, que os runners hospedados do GitHub já têm.

## Os três modos de assinatura

- **`private`, o padrão.** A Action devolve o artefato protegido sem assinatura, em `outputs.protected-file`. Você
  assina com o passo que já usa hoje e registra o digest final com o segundo passo, `declare`. A sua chave nunca passa
  pelo Sentomaru.

  ```yaml
  - uses: e-bees-dev/sentomaru-shield@<sha>
    id: shield
    with:
      scope: minha-org/meu-app/prod
      app-file: app-release.apk
  - name: Assinar (o seu passo de sempre)
    run: apksigner sign --ks "$KEYSTORE" --out app-signed.apk "${{ steps.shield.outputs.protected-file }}"
  - uses: e-bees-dev/sentomaru-shield/declare@<sha>
    with:
      app-file: app-signed.apk
  ```

- **`keystore`.** A Action reassina no mesmo job que constrói e protege, e já declara o build. A keystore entra pelo
  `env` do passo, em base64, e as senhas também:

  ```yaml
  - uses: e-bees-dev/sentomaru-shield@<sha>
    with:
      scope: minha-org/meu-app/prod
      app-file: app-release.apk
      signing: keystore
      key-alias: release
    env:
      SENTOMARU_KEYSTORE_B64: ${{ secrets.ANDROID_KEYSTORE_B64 }}
      SENTOMARU_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      SENTOMARU_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}   # só se a chave tiver senha própria
  ```

  A Action primeiro roda o protect em dry run, sem credencial e sem chave. Só depois dele e do portão de política ela
  grava a keystore, uma vez, num diretório só seu (permissão 600) dentro do diretório temporário do runner. Em seguida
  protege e assina, e um passo com `if: always()` sobrescreve e apaga o arquivo, mesmo se algo falhar ou o job for
  cancelado. Nenhum passo imprime a chave. Não use um job separado para o dry run: a chave não deve ir de um job para
  outro. A entrada `keystore:` (um arquivo preparado por um passo seu) continua aceita, mas esse arquivo é seu para
  apagar.
- **`play`.** Para a Play App Signing: entrada AAB, saída AAB protegido, e o build declarado com o certificado da Play
  (`play-cert-sha256:`, em Play Console, Integridade do app). A chave de assinatura do app fica com o Google e nunca
  passa pelo CI. Sem chave nenhuma, o AAB sai sem assinatura, e você o assina com a chave de upload no seu passo de
  sempre. Com `key-alias:` e `SENTOMARU_KEYSTORE_B64` da chave de **upload**, a Action assina o AAB no mesmo job, com
  o mesmo cuidado do modo `keystore`.

### Limites do modo `play`

- A Play recusa AAB sem assinatura: alguma chave de upload assina o arquivo, no seu passo ou na Action. A chave de
  upload pode ser trocada pela Play Console se vazar; a de assinatura do app, não.
- O digest declarado é o do AAB que a Action produziu. Os APKs que a Play gera e entrega ao aparelho têm outros
  digests; o que liga o build ao aparelho é o certificado da Play declarado.
- A Action não envia nada à Play.
- A proteção pós-build de AAB está provada em testes e em dry run num app de laboratório, ainda não num aparelho com a
  CLI atual. A do APK está.

## Verificação em pull request (`mode: check`)

Em pull request o job não tem Environment nem credencial do Sentomaru. Com `mode: check`, a Action não pede o token
OIDC, não precisa de `environment:` e não chama a API do Sentomaru: roda só o `sentomaru protect --dry-run` e o portão
de política. Nada é protegido, assinado, declarado nem atestado.

```yaml
permissions:
  contents: read      # sem id-token e sem attestations

steps:
  # ... o seu build de debug, que gera o APK ou o AAB ...
  - uses: e-bees-dev/sentomaru-shield@<sha-do-commit>
    id: shield
    with:
      scope: minha-org/meu-app/dev
      app-file: app/build/outputs/bundle/debug/app-debug.aab
      mode: check
      gate-mode: warn
      dry-run-profile: .sentomaru/protect-profile.json
  - uses: actions/upload-artifact@<sha>
    if: always()
    with:
      name: sentomaru-check
      path: |
        ${{ steps.shield.outputs.dry-run-report }}
        ${{ steps.shield.outputs.policy-report }}
```

- **`mode`**: `protect` (padrão, o comportamento de sempre) ou `check`.
- **`dry-run-profile`**: um arquivo de perfil de proteção do repositório. Vale só no `mode: check`, e lá é obrigatório:
  o dry run e o portão leem esse arquivo, sem buscar nada no servidor. No `mode: protect` ele é ignorado e vale
  `profile:`.
- **APK ou AAB, de debug também.** O `check` não assina: `signing`, `keystore`, `key-alias`, a keystore em
  `SENTOMARU_KEYSTORE_B64` e `pair` são ignorados.
- **SBOM.** O portão precisa de um SBOM: a Action o gera no runner com `sentomaru sbom` (ou usa o `sbom:` que você
  passar). Ele não é enviado ao Sentomaru.
- **`gate-mode`**: `enforce` (padrão) reprova o passo quando o portão acha algo. Com `warn`, os achados (dependência
  vulnerável, exceção vencida, SBOM sem componentes ou com componentes sem package URL) vão para o resumo do job e
  como anotações de aviso, e o passo sai 0. Se o portão não chega a rodar, porque a instalação das dependências dele
  falhou ou o OSV não respondeu, o `warn` também sai 0, com aviso e o motivo no resumo; no `enforce` isso reprova,
  porque portão que não rodou não é portão aprovado. Erro da CLI (perfil inválido, artefato ausente) reprova nos dois
  modos. `gate-mode` vale também no `mode: protect`.
- **Relatórios.** O relatório do dry run fica em `<out>/dry-run/report.json` e o do portão em
  `<out>/policy/policy-report.json` (`out`, padrão `build/sentomaru`). São gravados sempre que o passo chega a
  produzi-los, inclusive quando o portão acha algo ou um passo depois falha. As saídas `dry-run-report` e
  `policy-report` trazem os dois caminhos, para o `upload-artifact` com `if: always()`, como no exemplo.

Em push da branch principal, use o modo de sempre (`mode: protect`, com `id-token: write` e o Environment).

## O que a Action faz

1. Baixa a CLI e as ferramentas deste release e confere a atestação do GitHub contra a identidade deste repositório
   (o workflow de release, a branch main e um runner hospedado). Sem a atestação, nada roda.
2. Lê o perfil de proteção do escopo, ou o arquivo indicado.
3. Gera o SBOM CycloneDX (dependências Gradle e pacotes pub), ou usa o `sbom:` que você já tem.
4. Roda o portão de política: perfil válido, SBOM válido e nenhuma vulnerabilidade conhecida acima de `min-severity`.
5. Roda `sentomaru protect` em dry run, sem credencial e sem chave, e depois a execução real, com a corrida registrada
   no escopo e a assinatura no mesmo passo (modos `keystore` e `play` com chave de upload).
6. Declara o build no registro do Shield e envia o SBOM (no modo `private`, o passo `declare` faz isso depois).
7. Emite a atestação do GitHub do artefato com o SBOM, que qualquer um confere com `gh attestation verify`.

## Saídas

| Saída | O que é |
|---|---|
| `protected-file` | O artefato protegido (sem assinatura no modo `private`, e no `play` sem chave de upload) |
| `build-id` | O id do build no registro do Shield (vazio no `private` até o `declare`) |
| `profile-digest` | O SHA-256 do perfil de proteção aplicado |
| `outcome` | `protected` (o protect gravou um artefato) ou `verified` (o perfil só confere: nada foi aplicado) |
| `sbom-file` | O SBOM declarado (no `mode: check`, o SBOM que o portão leu, sem envio) |
| `dry-run-report` | O caminho de `<out>/dry-run/report.json`, quando o dry run o gravou (também em falha) |
| `policy-report` | O caminho de `<out>/policy/policy-report.json`, quando o portão o gravou (também com achados) |

## Sem GitHub, ou sem atestação

A atestação é o padrão. Para conferir a CLI pela chave de release, informe `release-key-sha256:` com o SHA-256 da
chave pública publicada pelo Sentomaru, obtido por outro canal. Fora do GitHub Actions, use a CLI direto, com
`SENTOMARU_BUILDER_TOKEN` e `SENTOMARU_API` no ambiente.

## Licença

Proprietária. O conteúdo é público para que você possa auditar o que roda no seu CI, mas usar, executar ou referenciar
estes arquivos só é permitido a clientes com contrato vigente com o Sentomaru. O texto completo está em
[LICENSE](LICENSE).
