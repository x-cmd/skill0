---
name: skill0
description: "Índice raiz das sub-skills do x-cmd skill0. Define o workflow do agente ao estilo OKR (objetivo → resultados verificados por regras → execução), a descoberta de skills e as preferências de ferramentas do agente. Estilo: princípios primeiro, conciso, delegando os pormenores em fontes externas de referência."
metadata:
  related: "devloop,skill0-writer,yfm,ontology-database,rule"
---

# Skill0

## O Skill0 codifica princípios, não dados

O LLM absorve continuamente o senso comum; o papel do skill0 é codificar convenções e indicações das fontes e, depois, ir emagrecendo à medida que o LLM o vai alcançando. Verifica com dados em primeira mão (`x rfc`, `x cve`, `x wkp`, `agent-browser`) e com as boas práticas atuais (`x skill`, `x clawhub`) e, em seguida, reconstrói com lógica formal em vez de memorização.

## As sub-skills formam um grafo dirigido em 4 buckets

Buckets: `core/`, `data/`, `it/`, `life/`. Caminho: `<bucket>/<slug>/SKILL.md`. O catálogo legível por máquina (name + description) está em [index.tsv](index.tsv). Havia aqui um documento que servia de guia de interação manager/lifestyle; foi movido para [.x-cmd/todo/ai-human-interaction-guide.md](../../.x-cmd/todo/ai-human-interaction-guide.md), por não fazer parte do grafo do skill0.

## Objetivo → keyresults → x-rule é o workflow OKR

Objetivo: o que alcançar
Key Results: como verificar
Verificação: `x rule check/audit`

## Depois do scaffolding, dá preferência às ferramentas x-cmd para executar

- `x skill` — o catálogo de skills do x-cmd, selecionado e verificado por pessoas.
- `x clawhub` — registo global de skills. **Atenção**: a publicação é livre; TENS DE executar `x clawhub skill moderate <name>` para obter o relatório de segurança gerado automaticamente.
- `x roadmap`, `x cron`, `x agent job`, `x ondb`, `x wiki` / `x llmwiki` — gestão de projetos, agendamento, agentes em segundo plano, ontologia, wiki. Executa `x [mod] --help`.

## Todos os SKILL.md têm de passar no skill0-writer

Vê as convenções em [skill0-writer](core/skill0-writer/SKILL.md).
