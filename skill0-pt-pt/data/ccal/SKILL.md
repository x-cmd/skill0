---
name: ccal
description: |
  Calendário da região da China com 调休、农历、节气、生肖、黄历吉凶、干支纪年.
  Vários modos de acesso: `x ccal`, descarga direta do arquivo, ou tsv.

metadata:
  version: "0.1.0"
  category: "calendar"
  tags: "calendar,lunar,chinese,solar-terms,holidays,almanac"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  x-cmd-mod: "ccal"
  datasource: "https://codeberg.org/x-cmd/ccal-data/releases/download/latest/ccal-data.tar.xz"
---

# ccal — skill0

调休 — a regra segundo a qual um fim de semana pode ser "emprestado" para criar uma folga num dia de semana, ou um dia de semana é devolvido quando um feriado calha no fim de semana — é a funcionalidade essencial para os utilizadores chineses que planeiam em função do calendário oficial de trabalho.

## Início rápido com `x ccal`

```bash
# Mostrar todas as informações de cada data em formato tsv. Colunas TSV:
# Date   LunarDate   建除   WeekDay(周几)   Jieqi(节气)   Xiuxi(três estados:休，工，无-非调休导致的假期或工作日)   Yi（宜）  Ji（忌）  Holiday
x ccal ls 2026
# Mostrar todas as informações de cada data em formato tsv
x ccal ls 2026-07
# Uma data específica em YAML
x ccal info 2026-05-31
# Obter o diretório de dados. Se estiver vazio, experimenta `x ccal update`
x ccal datadir
```

`x ccal -h` para mais informações.

Atenção: a fonte de dados é https://codeberg.org/x-cmd/ccal-data/releases/download/latest/ccal-data.tar.xz

Para poupar espaço, o `x ccal` navega no tar.xz com o comando tar, sem o descompactar. Recomendamos este método, mas, se precisares de um tratamento mais livre, podes descompactá-lo conforme necessário.
