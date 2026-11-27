# new-flattapp-build

Repositório público **só de compilação** do app Flatt novo (`LuminaSoft-br/new-flattapp`, privado).

- Não contém código do app: cada execução faz checkout do commit aprovado com um token de leitura (`NEW_FLATTAPP_SOURCE_READ_TOKEN`).
- Compila e testa os helpers de Computer Use (Windows .NET, Linux X11, macOS Swift) e gera instaladores **sem assinatura** para teste.
- Artefatos ficam 7 dias na execução; nada é publicado como release.

Disparo: Actions → "Build new-flattapp" → `source_sha` (SHA completo do commit).
