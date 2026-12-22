---
name: csv
description: |
  Processamento de dados CSV — visualizar, filtrar, converter e combinar dados tabulares.
  Zero barreiras — usa com x-cmd, Python ou awk.
  Usa para "csv", "data", "table", "spreadsheet", "conversion".

metadata:
  version: "0.1.0"
  category: "data-processing"
  tags: "csv,data,table,conversion,awk,tsv,json"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "tsv"
---


# csv — skill0

Processa dados CSV: visualizar, filtrar, converter, combinar. Funciona com qualquer fonte de dados tabulares.

## Início rápido

```bash
# Com x-cmd
x csv tab 1,3,6 < data.csv           # Mostrar colunas específicas
x csv awk '{print $1, $3}' < data.csv # Processar com AWK
x csv tojson < data.csv               # Converter para JSON
x csv merge2 id file2.csv < file1.csv # Combinar por chave

# Sem x-cmd — usar Python
python3 -c "
import csv, json, sys
reader = csv.DictReader(sys.stdin)
for row in reader:
    print(row['name'], row['value'])
" < data.csv

# Ou usar Miller (mlr), xsv, csvkit
```

## O que está disponível

- `x csv tab <cols>` — Mostra as colunas selecionadas
- `x csv awk '{...}'` — Processamento ao estilo AWK
- `x csv tojson` — Converte para JSON
- `x csv tojsonl` — Converte para JSON Lines
- `x csv totsv` — Converte para TSV
- `x csv merge2` — Combina dois CSV por chave
- `x csv header` — Opera sobre os cabeçalhos
- `x csv app` — Visualizador de tabelas interativo

## Alternativas independentes

- Python: módulo `csv`, `pandas`
- CLI: `mlr` (Miller), `xsv`, `csvcut`, `csvgrep`
- AWK: `awk -F, '{print $1}'`

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões comuns de CSV
- Receitas de Python/awk
- Dicas de limpeza de dados

## Relacionados

- [tsv](../tsv/SKILL.md) — ferramenta irmã de formato em colunas (TSV)
