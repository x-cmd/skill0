---
name: yfm
description: |
  Front matter YAML (YFM) para qualquer artigo markdown. A predefinição do x-cmd são três campos de primeiro nível: `tags`, `description`, `memo`. A predefinição adota a forma do frontmatter do Agent Skills — vê <https://agentskills.io/specification>. O módulo yfm é um auxiliar: `x yfm ls / init / lint`.

metadata:
  related: "skill0-writer,ontology-database"
---


# yfm — skill0

## Adotar YFM

Usa YFM em qualquer markdown que um agente, um índice ou um pipeline de ontologia possa analisar. **Segue o dialeto existente, se já houver um em uso** (Agent Skills, Obsidian, Jekyll, Hugo, etc.) — a predefinição do x-cmd só se aplica quando nenhum outro dialeto prevalece.

## A predefinição do x-cmd: três campos

```yaml
---
tags: [design, front-matter]
description: Resumo numa frase que o leitor usa para decidir se abre este ficheiro.
memo:
  2026-07-31T14:30:00+08:00: Removidos os aliases; terceiro campo renomeado para memo.
---

# Título

Corpo...
```

- **`tags`** — lista de primeiro nível com slugs `[a-z0-9-]`. Consumidor: o coletor, para a indexação da ontologia.
- **`description`** — string de primeiro nível. Uma frase. Não é o `description:` do Agent Skills (esse é um requisito exclusivo do SKILL.md, regido pelo `skill0-writer`).
- **`memo:`** — mapa de primeiro nível, o registo de revisões do ficheiro. As chaves são timestamps ISO 8601 (`YYYY-MM-DDTHH:mm:ss±HH:mm`, com o offset local do autor); os valores são descrições curtas das alterações. As mais recentes primeiro. Omite-o quando não houver histórico que valha a pena registar.

### Âmbito de aplicação

- `<project>/.x-cmd/story/` — acrescenta `issue:` — vê [usecase/story.md](usecase/story.md).
- Corpos de issues / PR do GitHub — acrescentam `repo:`, `number:` — vê [usecase/git-issue-pr-wiki-markdown-etc.md](usecase/git-issue-pr-wiki-markdown-etc.md).
- `README.md` do GitHub — apenas os campos predefinidos.

## Módulo

O módulo yfm é um auxiliar. Três comandos:

- `x yfm ls [path]` — lista os blocos YFM; por predefinição, no diretório atual
- `x yfm init [path]` — escreve um bloco com a predefinição do x-cmd em cada ficheiro markdown sob o caminho
- `x yfm lint [path]` — verifica se cada bloco YFM é YAML válido e segue o dialeto que declara

## Ler front matter de outras origens

O coletor ingere muitos dialetos. Para a especificação em que a predefinição se baseia, vê <https://agentskills.io/specification>. Por dialeto:

- [Agent Skills](usecase/agentskills.md) — `metadata:` é string→string; o primeiro nível é fechado
- [Obsidian](usecase/obsidian.md) — `tags` / `aliases` / `cssclasses` reservados
- [Jekyll](usecase/jekyll.md) — lista ou separação por **espaços**
- [Hugo](usecase/hugo.md) — TOML possível; taxonomia configurada no site

