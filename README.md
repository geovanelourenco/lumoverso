# Lumoverso

Instaladores e atualizações dos apps do Lumoverso. O código de cada app fica no seu próprio
repositório privado; aqui ficam só os arquivos que os apps baixam e a página de downloads.

Página: https://geovanelourenco.github.io/lumoverso/

## Como funciona

Cada app tem uma Release fixa, que o GitHub Actions do app sobrescreve a cada merge na `main`.
O app instalado só lê a pasta da sua Release, então nunca vê o arquivo de outro app.

| App | Release | O app instalado lê |
| --- | --- | --- |
| Lumo | `lumo` | `Lumo-Setup.json` → `Lumo-Setup.exe` |
| Sona | `sona` | `Sona-Setup.json` → `Sona-Setup.exe`, `Sona-Bridge-Setup.json` → `Sona-Bridge-Setup.exe` |
| Prism | `prism` | `Prism-update.json` → `Prism-app.tar.gz` (o portátil é `Prism-windows-x64.zip`) |

Endereço de cada pasta: `https://github.com/geovanelourenco/lumoverso/releases/download/<release>/`.
O `.json` traz versão, build (commit) e sha256; o app confere o sha256 antes de instalar.
O workflow envia o instalador antes do `.json`, para o `.json` nunca apontar para um arquivo
que ainda não chegou.

## Para colocar um app novo

1. No workflow do app, publique numa Release com o nome do app neste repositório
   (`gh release upload <app> -R geovanelourenco/lumoverso ... --clobber`), com o token do
   secret `LUMOVERSO_RELEASES_TOKEN`.
2. Aponte o updater do app para `https://github.com/geovanelourenco/lumoverso/releases/download/<app>`.
3. Acrescente o app em `index.html`.

Não ponha instaladores no próprio git (nem no GitHub Pages): ficam nas Releases.
