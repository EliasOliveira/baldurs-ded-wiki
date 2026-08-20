# Subir a wiki com Docker

A partir desta pasta (`docker/`):

```bash
docker compose up
```

Abra <http://localhost:8000>. O servidor recarrega sozinho quando você edita
qualquer `.md` em `../docs` ou o `../mkdocs.yml`.

## Gerar o site estático (HTML)

```bash
docker compose run --rm build
```

O resultado sai em `../site/` (pasta ignorada pelo git), pronto para publicar em
qualquer hospedagem estática.

## Sem Docker (opcional)

```bash
pip install mkdocs-material
mkdocs serve       # a partir da raiz do repositório
```
