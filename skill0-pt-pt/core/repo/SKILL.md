---
name: repo
description: Convenção + ferramentas sobre onde ficam os repositórios clonados por agentes e como são organizados os seus worktrees. Repositório bare predefinido em `~/.x-repo/.bare/<provider>/<owner>/<name>.git`, com árvores de trabalho ligadas em `~/.x-repo/<provider>/<owner>/<name>[/@<wtname>]`. Descoberta através de `x repo ls`. Gestão de worktrees através de `x repo wt`. Usa para "onde clonar", "caminho do git clone", "estrutura do workspace", "repositórios partilhados entre agentes", "caminho do worktree".
metadata:
  related: "git"
---

# repo

## Porquê

Todos os clones convergem em `~/.x-repo/<provider>/<owner>/<name>`. O mesmo caminho para todos os agentes, pessoas e CI — pode ser montado em contentores ou sandboxes de agentes, para que os partilhem sem voltar a clonar. Uma única raiz para fazer cópias de segurança; detetável através de `x repo ls`. A estrutura espelha os caminhos do github, pelo que `../<sibling>` a partir de qualquer worktree resolve para o worktree predefinido desse repositório irmão — as configurações e os scripts que referenciam repositórios irmãos funcionam de forma uniforme entre wts e agentes.

## Estrutura de caminhos

- bare: `~/.x-repo/.bare/<provider>/<owner>/<name>.git`
- wt predefinido: `~/.x-repo/<provider>/<owner>/<name>`
- wt nomeado: `~/.x-repo/<provider>/<owner>/<name>@<wtname>`

`@<wtname>` — wtname é qualquer identificador deste workspace: nome do agente/worker, nome do branch, tag, SHA curto, id da issue, texto livre. `/` em wtname é codificado como `~`.

Por predefinição, os repositórios são bare com worktrees ligados — o bare fica em `.bare/`, um diretório separado dos worktrees, pelo que um `rm -rf` de um wt não o alcança. Um `git clone` simples também é aceite (`x repo ls/which/update` veem-no), mas sem a proteção geométrica. Nesse caso, tem cuidado: não faças `rm -rf`, prefere `git worktree remove` e evita heurísticas de limpeza que visem `.git/`. O trabalho a meio que se perca desta forma não pode ser realinhado com o repositório original.

## Comandos

```bash
x repo <id>                      # cd para o wt predefinido (clona automaticamente se não existir)
x repo wt <id> <wtname>          # ligar a um branch existente, ou criar um novo a partir de HEAD
x repo wt ls <id>                # listar os wts
x repo wt rm <id> <wtname>       # remoção segura (usa esta, não rm -rf)
x repo update <id>               # atualizar o wt predefinido após alterações no upstream
x repo ls [--raw|--tsv]          # descobrir o que está clonado
x repo which <id>[@<wtname>]     # resolver um id para um caminho absoluto
```

## Não fazer

- `rm -rf` de um worktree nomeado. Deixa entradas obsoletas no registo `worktrees/` do bare. Usa `x repo wt rm`. Se for mesmo necessário, executa depois `git -C <bare> worktree prune`.

## Relacionados

- [doc/path-layout.md](doc/path-layout.md) — gramática completa dos caminhos e nomenclatura dos worktrees
- [doc/workflow.md](doc/workflow.md) — procedimento operacional e princípios de limpeza sem eliminação
- [doc/design.md](doc/design.md) — porque é que a estrutura tem esta forma
