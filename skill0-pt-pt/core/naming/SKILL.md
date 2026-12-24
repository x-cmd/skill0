---
name: naming
description: |
  Framework de nomenclatura para módulos / comandos / subcomandos do x-cmd. Subjetiva e orientada ao
  cenário; a skill é uma casca fina, NÃO um livro de regras. Três camadas: investigar (objetivo),
  naming.<user-task>.yml (OKR + registo da sessão, um ficheiro .rule), naming.okr-creator.yml (meta-regra
  que audita a sessão).
metadata:
  related: "rule,score,ontology-database"
---


# Naming

A nomenclatura é **subjetiva e orientada ao cenário**. Esta skill é uma **framework**, não um livro de regras — não embebe regras subjetivas de nomenclatura.

## Mapa rápido

```
┌─────────────────────────────────────────────────────────┐
│  1. INVESTIGAR o objetivo                               │
│     O que se está a nomear? Que papel? Que conceito?    │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  2. naming.<user-task>.yml  (ficheiro .rule)            │
│     - goal-*        (a tarefa de nomenclatura)          │
│     - keyresult-*   (resultados verificáveis)           │
│     - task-*        (restrições específicas da tarefa)  │
│     - session:      (rasto de auditoria na regra goal)  │
│         prefer     (5 respostas de init-004)            │
│         init_verdicts  (decisões de gate por candidato) │
│         scores     (ancorado em D1-D7 por candidato)    │
│         final      (escolha + reserva)                  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  3. AUDITAR com template/naming.okr-creator.yml         │
│     x rule check -r <naming-dir> naming.<user-task>.yml │
└─────────────────────────────────────────────────────────┘
```

## Workflow — passo a passo

### Passo 1 · Investiga o objetivo

Antes de escreveres seja o que for, responde a estas perguntas. NÃO saltes este passo — sem as respostas, o scorer não consegue ancorar D4 (TRIAL/REAL) nem D5 (RUN/TEST).

- **O que se está a nomear?** — módulo / subcomando / campo / variável — aplicam-se regras de forma diferentes
- **Que papel desempenha?** — ancora o conceito (p. ex., “módulo de trial-run” → runner autónomo, Fase 1 de um teste em duas fases)
- **Que prior TEM o nome de transportar?** — o sentido dominante da palavra isolada tem de corresponder (p. ex., trial-run precisa de TRIAL+RUN, não de REAL+TEST)
- **Que priors TEM de EVITAR?** — contaminação de unittest (`*test`/`*case`), falso (`*mock`/`*fake`/`*stub`/`*dry`), implantação real (`field*`/`*live*`)
- **Que arquétipo se adequa?** — ship / plane / rocket / factory / abstract — determina D6/D7

Saída: uma declaração do objetivo numa linha, p. ex.
> “Escolher um nome de módulo x-cmd autónomo para trial-run (Fase 1 do teste em duas fases) que obtenha 8.0+ em D1-D7, seja autoexplicativo à primeira vista e sobreviva a todos os fast-fail de linha vermelha / dicionário / comprimento.”

### Passo 2 · Cria o registo da sessão

Copia o template e recorta / preenche.

```bash
cp naming.template.yml naming.<user-task>.yml
```

Em seguida, preenche 4 secções (de cima para baixo):

#### 2a. Regra de objetivo (a tarefa de nomenclatura)

Substitui `goal-TBD_task_id` por um ID real. O sufixo do ID deve refletir a tarefa (p. ex., `goal-trial-run-naming`, `goal-mvp-prerelease-subcmd`).

```yaml
goal-trial-run-naming:
  name: <declaração do objetivo numa linha, do Passo 1>
  apply: "naming.<user-task>.yml (self)"
  level: error
  desc:
  - <conceito + papel + anti-priors, do Passo 1>
```

#### 2b. Key results (resultados verificáveis)

Substitui cada `keyresult-kr*_TBD_short_label`. Cada KR é uma regra que tem de poder passar (PASS). Acrescenta tantos quantos a tarefa tiver.

```yaml
keyresult-kr1-top-pick-committed:
  name: <resultado verificável 1>
  level: error
  desc:
  - <o que conta como aprovado — critério concreto, não “parece bem”>
```

#### 2c. Regras específicas da tarefa (restrições aos candidatos)

Substitui cada `TBD_task_id-*` por um ID de restrição real que corresponda ao sufixo task-id do objetivo. Recorta as que não se aplicam e acrescenta novas conforme necessário.

Padrões comuns:
- `must-be-X-not-Y` — alinhamento de conceito (p. ex., `must-be-TRIAL-not-REAL`)
- `length-N-to-M-letters` — intervalo rígido de D1
- `must-imply-<archetype>` — vínculo de D7
- `<domain>-specific-acceptable` / `not-acceptable` — permissão de domínio restrito
- `must-be-self-explanatory` — D3

```yaml
trial-run-001:
  name: <restrição, p. ex. "must-be-TRIAL-not-REAL">
  apply: "candidate words for <task-id>"
  level: error | warn
  desc:
  - <o que o candidato tem de satisfazer>
  - <que dimensão D1-D7 é condicionada por isto>
  tldr:
  - wrong: <contraexemplo>
  - right: <bom exemplo>
```

#### 2d. Registo da sessão (rasto de auditoria na regra de objetivo)

Preenche as 4 subsecções:

**prefer** — TENS DE responder às 5 perguntas, mesmo que a resposta seja “não / fraco”:
```yaml
prefer:
  vivid: yes | no | weak
  domain_acceptable: [<lista de domínios restritos OK, p. ex. [naval]>]   # [] = nenhum domínio restrito OK
  length_priority: shorter | self_explanatory
  origin: english | chinese | coined
  trade_off: single_prior_ok | hit_every_dim
```

**init_verdicts** — uma entrada por cada candidato considerado, incluindo os rejeitados:
```yaml
init_verdicts:
  - { name: <candidato>, gate: init-005 | init-006 | init-007 | pass, reason: "<porquê>" }
  # init-005 = corresponde a um padrão de linha vermelha (rejeição automática)
  # init-006 = o primeiro significado no dicionário contradiz o alvo
  # init-007 = comprimento fora do intervalo (< 2 ou > 8)
  # pass     = passou todos os gates de init, elegível para pontuação
```

**scores** — uma entrada por cada candidato que passou no init. Todas as pontuações >= 6.0. Todas as pontuações TÊM DE ter âncoras:
```yaml
scores:
  - name: <candidato>
    score: <0_to_10>
    anchors:
      - "D1: <evidência da contagem de letras>"
      - "D2: <evidência do primeiro significado no dicionário>"
      - "D3: <evidência do sentido literal do composto>"
      - "D4: <evidência de trial vs real>"
      - "D5: <evidência de run vs test>"
      - "D6: <evidência de vivacidade>"
      - "D7: <evidência de grande equipamento>"
    misses:
      - "<o que falta — indica apenas as falhas reais, nem sempre as 7>"
```

**final** — declara a escolha + a reserva:
```yaml
final:
  pick: <winning_candidate>
  backup: <runner_up_or_null>
```

### Passo 3 · Audita com a meta-regra

```bash
x rule check -r <naming-dir> naming.<user-task>.yml
```

O OKR-creator (em `template/naming.okr-creator.yml`) executa 11 verificações (uma mistura de error e warn):

| Verificação | Nível | O que verifica |
|---|---|---|
| `okr-creator-001` has-goal-rule | error | o ficheiro tem ≥1 regra `goal-*` |
| `okr-creator-002` has-keyresult-rules | error | o ficheiro tem ≥1 regra `keyresult-*` |
| `okr-creator-003` has-task-specific-rules | error | o ficheiro tem ≥1 regra de tarefa (não goal/keyresult) |
| `okr-creator-010` has-session-record | error | a regra de objetivo tem o campo `session:` |
| `okr-creator-011` prefer-answers-all-five | error | as 5 perguntas de init-004 foram respondidas |
| `okr-creator-012` init-verdicts-recorded | error | init_verdicts não está vazio |
| `okr-creator-013` scores-have-anchors | error | todas as pontuações têm uma lista de âncoras não vazia |
| `okr-creator-014` scores-no-below-6 | error | todas as pontuações >= 6.0 |
| `okr-creator-015` final-section-present | error | `final.pick` declarado |
| `okr-creator-020` pick-backup-gap-le-1 | warn | score(pick) - score(backup) <= 1.0 |
| `okr-creator-021` top-pick-at-least-7 | warn | pontuação de pick >= 7.0 |

**Se alguma verificação error falhar**: corrige o ficheiro e volta a executar. Correções comuns:
- Falta um campo de prefer → acrescenta-o em `session.prefer`
- Pontuação sem fundamento → acrescenta `anchors: [...]`
- Pontuação < 6 → passa para `init_verdicts` (rejeitado) ou reformula a pontuação
- Falta final → acrescenta `final: { pick, backup }`

**Se as verificações warn falharem**: decide se as resolves ou se documentas o compromisso.

### Passo 4 · O utilizador escolhe o nome final

A skill propõe; o utilizador decide. O nome final é declarado em `session.final.pick` e incluído num commit.

## Ficheiros

| Ficheiro | Papel | Formato |
|---|---|---|
| `SKILL.md` | Este ficheiro — workflow + índice de ficheiros | markdown |
| `naming.template.yml` | TEMPLATE com placeholders `TBD_*` — copia, muda o nome, preenche | `.rule` |
| `naming.trial-run-module.yml` | Exemplo prático de um registo de sessão completo | `.rule` |
| `template/naming-concept.yml` | Framework de avaliação objetiva (D1–D7, linhas vermelhas, âncoras de pontuação) — como entradas `.rule` | `.rule` |
| `template/naming-brand.yml` | Regras de marca do x-cmd (comprimento, maiúsculas/minúsculas, preferências de prior) — como entradas `.rule` | `.rule` |
| `template/naming.okr-creator.yml` | Meta-regra: audita um `naming.<user-task>.yml` (as 11 verificações acima) | `.rule` |
| `template/naming-x-cmd-mod.yml` | Predefinição opcional de nomenclatura de módulos x-cmd (registo de sessão inicial) | `.rule` |

## Separação entre subjetivo e objetivo

| Objetivo (em ficheiros / código) | Subjetivo (perguntado no init, não pontuado) |
|---|---|
| Primeiro significado no dicionário | “Quero vívido vs abstrato” |
| Contagem de letras | “Quero que o domínio X seja aceitável” |
| Classe semântica Trial / Real / Run / Test | “Quero a metáfora naval, sim ou não” |
| Sentido literal do composto | “Quero origem chinesa vs inglesa” |
| Contaminação de priors (unittest testcase, dryrun) | “Prefiro curto a autoexplicativo” |

## Regras

- **TENS DE** investigar primeiro o objetivo — o que se está a nomear, que papel desempenha, que conceito o ancora.
- **TENS DE** partir de `naming.template.yml` (placeholders TBD_*) e recortar / preencher conforme a tarefa exigir.
- **TENS DE** produzir um `naming.<user-task>.yml` (formato `.rule`) com objetivo / key results / regras de tarefa / registo de sessão.
- **TENS DE** executar `x rule check` com `template/naming.okr-creator.yml` para auditar o registo de sessão.
- **TENS DE** ancorar as pontuações em factos objetivos — nunca as inflaciones nem reduzas em função da reação do utilizador.
- **TENS DE** deixar o utilizador escolher o nome final — a skill propõe, o utilizador decide.
- **NÃO PODES** acrescentar regras subjetivas a `template/naming-concept.yml` — essas vão para o `session.prefer` de cada tarefa.

## Relacionados

- [rule](../rule/SKILL.md) — a sessão de nomenclatura é verificada através de x rule
- [score](../score/SKILL.md) — os candidatos são pontuados através da framework score
- [ontology-database](../ontology-database/SKILL.md) — o nome selecionado fica persistido no ondb
