---
name: tsv
description: |
  Processamento de dados TSV — visualizar, filtrar e converter dados separados por tabulações.
  Zero barreiras — usa com x-cmd, awk ou Python.
  Usa para "tsv", "tab-separated", "data", "conversion".

metadata:
  version: "0.1.0"
  category: "data-processing"
  tags: "tsv,data,tab,conversion,awk,csv"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "csv,ontology-database"
---


# tsv — skill0

Processa dados TSV (Tab-Separated Values): visualizar, filtrar, converter entre formatos.

## Início rápido

```bash
# Com x-cmd
x tsv < data.tsv                   # Mostrar dados TSV
x tsv --csv < data.tsv             # Converter para CSV
x tsv awk '{print $1, $3}' < data.tsv  # Processar com AWK

# Sem x-cmd — o AWK trata TSV nativamente
awk -F'\t' '{print $1, $3}' data.tsv
# Converter TSV para CSV
awk -F'\t' -v OFS=',' '{$1=$1; print}' data.tsv
# Filtrar linhas
awk -F'\t' '$3 > 100 {print}' data.tsv
```

## O que está disponível

- `x tsv` — Mostra dados TSV
- `x tsv --csv` — Converte para CSV
- `x tsv awk '{...}'` — Processamento ao estilo AWK

## Alternativas independentes

- AWK: `awk -F'\t' '{...}'` — suporte nativo de TSV
- Python: módulo `csv` com `delimiter='\t'`
- Miller: `mlr --tsv cat data.tsv`

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões comuns de TSV
- Receitas de conversão TSV↔CSV
- Dicas de manipulação de colunas

## Relacionados

- [csv](../csv/SKILL.md) — ferramenta irmã de formato em colunas (CSV)
- [ontology-database](../../core/ontology-database/SKILL.md) — o log do ondb é TSV
