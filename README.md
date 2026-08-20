# Baldur's DED Wiki

Wiki de estudo de **Baldur's Gate 3** e **D&D 5e (SRD)**, em português, feita com
**MkDocs Material**. Conteúdo em `docs/`, navegação definida em `mkdocs.yml`.

## Subir a wiki

```bash
cd docker
docker compose up
```

Abra <http://localhost:8000> (recarrega sozinho ao editar os `.md`).
Detalhes em [`docker/README.md`](docker/README.md).

## Deploy

Deploy no **Firebase Hosting** documentado em [`DEPLOY.md`](DEPLOY.md):

```bash
firebase deploy --only hosting
```

## Estrutura

```
docs/
  classes/      subclasses/   talentos/
  itens/        mecanicas/    builds/     atos/
mkdocs.yml      # config + navegação
docker/         # docker compose que sobe a wiki
CLAUDE.md       # regras do projeto (idioma, fontes, convenções)
```

Regras de contribuição (idioma PT-BR, nomes traduzidos, fontes) em [`CLAUDE.md`](CLAUDE.md).
