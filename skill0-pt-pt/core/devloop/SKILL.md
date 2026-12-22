---
name: devloop
description: Ciclo de desenvolvimento orientado a objetivos — definir o objetivo, escrever regras com key-results, verificar visualmente, sincronizar com o issue tracker.
metadata:
  related: "rule,score,install,agent-browser,issue,repo,prompt"
---


# devloop

## Configuração

```
x rule init :ror                          # ou um conjunto de regras específico do projeto
x env use agent-browser                   # para a verificação visual
```

## Fluxo de trabalho

```
objetivo → rule.yml → código → verificação → issue
```

### 1. Definir o objetivo → escrever o rule.yml

Antes de programar, cria um rule.yml para a tarefa:

```yaml
goal: "Corrigir a versão inglesa que mostra etiquetas chinesas na secção Features"
keyresults:
  - kr-1: "No modo inglês, as etiquetas de Features estão todas em inglês"
  - kr-2: "No modo chinês, as etiquetas de Features continuam em chinês"
  - kr-3: "O build passa sem regressões"
rules:
  - id: kr-1-verify
    name: english-tags-no-chinese
    apply: "src/components/Features.tsx"
    level: error
    desc:
    - Quando language=en, todos os itens de details[] têm de estar em inglês
    - Nenhum carácter chinês em qualquer badge de etiqueta no modo inglês
```

Campos das regras: `id`, `name`, `apply`, `level`, `desc`, `tldr`. Vê `x rule -h`.

**TEM DE** incluir `goal` e `keyresults` — os dois campos obrigatórios em todas as tarefas de desenvolvimento.

### 2. Executar → verificação visual (frontend)

```
agent-browser open <url> --session <proj> --headed
agent-browser --session <proj> screenshot /tmp/before.png
# ... fazer as alterações ...
agent-browser --session <proj> screenshot /tmp/after.png
```

**É OBRIGATÓRIO** fazer uma captura de ecrã antes e depois. Compara com a intenção:
1. Verificação visual por IA: o after.png corresponde ao objetivo?
2. Se não corresponder → itera e faz nova captura
3. **Remove todos os dados privados** (tokens, e-mails, informações pessoais) antes de carregar

### 3. Verificar com x rule

```
x rule scan <files>     # rápido (~1 min), para o ciclo interno
x rule check <files>    # minucioso (~10 min)
x rule audit <files>    # relatório completo (~30 min)
```

### 4. Sincronizar com o issue tracker

Vê [issue/SKILL.md](../issue/SKILL.md). No mínimo: publica na issue o objetivo, os key-results, o rule.yml e as capturas de ecrã antes/depois.

## Ferramentas do agente

- `x rule scan` — Verificação rápida durante a iteração
- `x rule check` — Conformidade completa antes do commit
- `agent-browser screenshot` — Prova visual antes/depois
- `gh issue create/comment` — Sincronizar o objetivo + rule.yml com o tracker

## Relacionados

- [rule](../rule/SKILL.md) — o rule.yml é o esqueleto da verificação
- [score](../score/SKILL.md) — a pontuação dos KR usa o framework score
- [install](../install/SKILL.md) — prepara o ambiente de desenvolvimento
- [agent-browser](../../it/agent-browser/SKILL.md) — verificação visual antes/depois
- [issue](../issue/SKILL.md) — sincroniza objetivo + KR + capturas de ecrã com o issue tracker
- [repo](../repo/SKILL.md) — faz pull/push do trabalho nos repositórios
- [prompt](../prompt/SKILL.md) — as convenções de prompt guiam frequentemente as tarefas do devloop
