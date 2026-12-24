---
name: time
description: |
  Cronometragem da execução de comandos — precisão de microssegundos, análise estatística, comparação.
  Zero barreiras — usa com x-cmd ou com o comando time embebido na shell.
  Usa para "timing", "benchmark", "performance", "profiling".

metadata:
  version: "0.1.0"
  category: "performance"
  tags: "timing,benchmark,performance,measurement,statistics"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
---


# time — skill0

Mede o tempo de execução de comandos. Desde uma única medição ao microssegundo até à análise estatística de várias execuções.

## Início rápido

```bash
# Com x-cmd
x time <command>                      # Medição única em microssegundos
x time stress -c 100 <command>        # Estatísticas de 100 execuções
x time cmp 'cmd1' 'cmd2' 'cmd3'      # Comparar comandos

# Sem x-cmd — usar os comandos embebidos da shell
time <command>                        # Cronometragem básica
# Para benchmarking, usar um ciclo:
for i in $(seq 1 100); do
  start=$(date +%s%N)
  <command>
  end=$(date +%s%N)
  echo $(( end - start ))
done
```

## O que está disponível

- `x time <cmd>` — Uma única execução, precisão de microssegundos
- `x time getms <cmd>` — Precisão de milissegundos
- `x time stress -c N <cmd>` — N execuções com estatísticas completas
- `x time stress -b N <cmd>` — Decide automaticamente o número de execuções dentro do orçamento
- `x time cmp 'c1' 'c2'` — Compara vários comandos

## Formatos de saída

- `--csv` CSV para análise programática
- `--tsv` Separado por tabulações
- `--yml` YAML

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões de benchmarking
- Guia de interpretação estatística
- Antipadrões de desempenho comuns

## Relacionados

