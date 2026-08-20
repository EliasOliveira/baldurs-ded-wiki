# Pendências (o que falta)

Mapa do que ainda falta escrever/detalhar. `[x]` = pronto, `[ ]` = pendente,
`[~]` = parcial (estrutura pronta, conteúdo incompleto).

!!! note "Como usar"
    Ao concluir um item, marque `[x]` e, se criar página nova, **adicione ao `nav:`** do
    `mkdocs.yml` (regra do `CLAUDE.md`). Domínios grandes (itens/magias) são preenchidos em
    lotes, com dados de fonte pública reescritos no nosso padrão (ver [Fontes](fontes.md)).

## Estrutura e infra
- [x] MkDocs Material + docker compose (sobe em localhost:8000)
- [x] CLAUDE.md com regras (idioma, fontes, convenções)
- [x] LICENSE + página de Fontes/créditos
- [x] Deploy no Firebase Hosting — no ar em https://bd3-wiki.web.app
- [ ] CI/CD: build + deploy automático (GitHub Actions) a cada push
- [ ] Favicon/logo e cores finais do tema
- [ ] Busca em PT ajustada (stemming) e testes de links quebrados no CI

## Builds
- [x] Dupla Lâmina Flamejante (Paladino/Guerreiro/Ladino) — completa
- [~] Outras builds — feito: Clérigo do Life (Orbe Radiante). Faltam: Arqueiro, Tanque Bárbaro, Padlock (Wyll). Feito também: Feiticeiro das Tempestades (spammer de scroll)
- [ ] Página-modelo (template) de build para padronizar

## Classes
- [x] Paladino, Guerreiro, Ladino — detalhadas
- [~] Bárbaro, Bardo, Bruxo, Clérigo, Druida, Feiticeiro, Mago, Monge, Patrulheiro — só resumo
- [ ] Para cada classe: tabela completa de progressão de nível (1–12), recursos e magias

## Subclasses
- [x] Lista completa das 46 (índice)
- [x] Juramento de Vingança, Ladrão, Mestre de Batalha — detalhadas
- [ ] Páginas próprias para as outras 43 subclasses

## Raças
- [x] Índice com todas as raças e sub-raças
- [ ] Página própria por raça (traços detalhados, magias raciais, sinergias)

## Antecedentes
- [x] Tabela dos 12 antecedentes + perícias
- [ ] Gatilhos de Inspiração por antecedente

## Talentos (Feats)
- [~] Só os usados na build (Atacante Selvagem, Alerta) + tabela parcial
- [ ] **Lista completa de talentos** do BG3, cada um com efeito e sinergias

## Itens
- [~] Índice + Lâmina Flamejante + Elixires de Força
- [ ] **Catálogo completo**, por categoria:
    - [ ] Armas (corpo a corpo, à distância, arremesso) — por raridade
    - [ ] Armaduras (leve/média/pesada) e escudos
    - [ ] Roupas e vestes de conjurador
    - [ ] Acessórios (anéis, amuletos, luvas, botas, capacetes, capas, cintos)
    - [~] Consumíveis — feito: poções/elixires OP e scrolls recomendados. Faltam: comida, venenos, granadas
    - [~] Pergaminhos (scrolls) — lista de recomendados pronta; falta catálogo completo
    - [ ] Itens lendários e conjuntos (sets)

## Magias (Spells)
- [ ] Pasta `magias/` com **truques (cantrips)** e magias por **nível (1–6)**
- [ ] Listas por classe (quem aprende o quê)
- [ ] Página por magia: escola, concentração, dano/efeito, uso em builds
- [ ] Ações de arma (Weapon Actions) e habilidades de classe ativas

## Mecânicas
- [x] Punição Divina, Crítico, Concentração, Ações Bônus, Ataques por Turno
- [x] Condições e status (com combos elementais)
- [ ] Multiclasse (regras, requisitos, slots de conjuração combinados)
- [ ] Vantagem/Desvantagem, testes de resistência, CA e cobertura
- [ ] Descanso curto/longo, Inspiração, superfícies e alturas
- [ ] Modo Honra (Honour Mode) e Lendário (mudanças de chefes/regras)
- [ ] Reações (Reactions) e como configurá-las

## Companheiros
- [x] Índice com os 10 recrutáveis
- [ ] Página por companheiro: história, aprovação, romance, build recomendada
- [ ] Impulso Sombrio (Dark Urge) — guia próprio
- [ ] Capangas (Hirelings) via Withers

## Atos / Mundo
- [x] Ato 1 — itens detalhados
- [~] Ato 2, Ato 3 — só objetivos de build
- [ ] Itens do Ato 2 e Ato 3 (mesmo formato do Ato 1)
- [ ] Locais/regiões por ato (pontos de interesse, sem spoilers pesados)
- [ ] Missões (quests) principais e secundárias
- [ ] NPCs e mercadores (o que vendem, onde ficam)
- [ ] Mapas / waypoints

## Referência rápida
- [ ] Glossário PT-BR ↔ Inglês (termos e itens) para achar no jogo
- [ ] Tabela de atributos, perícias e testes
- [ ] FAQ / dicas de início
