# Regras do projeto — Baldur's DED Wiki

Wiki de estudo de **Baldur's Gate 3** e **D&D 5e** voltada para uso próprio,
jogada em **português (BR)**.

## Idioma
- **Todo o conteúdo da wiki é em português (BR).** Textos, títulos de páginas e
  navegação em PT-BR.
- **Nomes de itens, magias, classes, subclasses, talentos e mecânicas** devem vir
  traduzidos para PT-BR **com o nome original em inglês entre parênteses** na
  primeira menção da página. Ex.: `Lâmina Flamejante (Flame Blade)`,
  `Punição Divina (Divine Smite)`. Isso ajuda a localizar o item no jogo em
  qualquer idioma.
- **Exceção (regra global do usuário):** código, comentários, mensagens de log e
  de exceção e documentação inline de configuração continuam em **inglês**
  (ex.: `mkdocs.yml`, `docker-compose.yml`). O conteúdo `.md` da wiki é PT-BR.

## Conteúdo e fontes
- **Não copiar em massa** conteúdo protegido por direitos autorais (BG3 Wiki,
  Fandom etc.). Escrever **conteúdo original** (resumos, tabelas, análises) e
  **citar as fontes públicas** como referência.
- O **SRD 5.1 de D&D** é aberto (Creative Commons) e pode ser usado à vontade.
- Números e mecânicas específicas do BG3 (que divergem do 5e) devem ser marcados
  como "no BG3" quando houver diferença relevante.

## Ferramenta / estrutura
- Motor da wiki: **MkDocs Material**.
- Conteúdo em `docs/`, organizado por pastas: `classes/`, `subclasses/`,
  `talentos/`, `itens/`, `mecanicas/`, `builds/`, `atos/`. Cada pasta tem um
  `index.md`.
- A navegação é definida manualmente no `nav:` do `mkdocs.yml`. **Ao criar uma
  página nova, adicione-a ao `nav:`.**
- O `docker compose` fica em `docker/` e sobe a wiki em <http://localhost:8000>.

## Convenções de página
- Cada página começa com um `# Título` (o nome traduzido) e um parágrafo curto
  de resumo.
- Usar tabelas para builds, progressão de nível, dano e comparações.
- Usar admonitions do Material (`!!! note`, `!!! warning`) para regras e
  pegadinhas importantes (ex.: Flame Blade permanente = 6d6 fixo, sem STR no dano).
- Linkar entre páginas com caminhos relativos (ex.: `[Punição Divina](../mecanicas/punicao-divina.md)`).
