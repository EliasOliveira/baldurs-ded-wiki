# Deploy no Firebase Hosting

A wiki é um site estático (gerado pelo MkDocs em `site/`), então o **Firebase Hosting**
serve ela direto.

## Pré-requisitos (uma vez)
1. Criar um projeto no [console do Firebase](https://console.firebase.google.com/).
2. Instalar a CLI: `npm install -g firebase-tools` (ou `curl -sL https://firebase.tools | bash`).
3. Logar: `firebase login`.
4. Editar `.firebaserc` e trocar `SEU_PROJECT_ID` pelo ID real do projeto
   (ou rodar `firebase use --add`).

## Deploy
```bash
firebase deploy --only hosting
```

O `firebase.json` tem um **predeploy** que roda o build do MkDocs via Docker antes de
publicar, então o HTML em `site/` é sempre regenerado. Se preferir buildar manualmente:

```bash
cd docker && docker compose run --rm build   # gera ../site
cd ..       && firebase deploy --only hosting
```

Sem Docker: `pip install mkdocs-material && mkdocs build` e depois `firebase deploy`.

## Testar local (opcional)
```bash
firebase emulators:start --only hosting   # serve o site/ como o Hosting serviria
```

## Observações
- O MkDocs usa URLs de diretório (`/classes/paladino/`); por isso `trailingSlash: true`.
- O `site/` fica fora do git (`.gitignore`); ele é gerado no deploy.
- Alternativas de hosting estático: GitHub Pages, Netlify, Cloudflare Pages — todas
  servem o mesmo `site/`.
