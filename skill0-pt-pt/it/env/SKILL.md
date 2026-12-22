---
name: env
description: |
  Instala e gere pacotes de software, runtimes de linguagens e ferramentas CLI num instante.
  Zero barreiras — instala o x-cmd e obtém qualquer ferramenta em segundos. Não é necessário sudo.
  Usa para "install", "package", "python", "node", "jq", "runtime", "tool".

metadata:
  version: "0.1.0"
  category: "package-management"
  tags: "install,package,python,node,go,jq,runtime,env"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "install,x-cmd"
---


# env — skill0

Instala qualquer software num instante. Sem sudo. Sem poluir o sistema.

## Início rápido

```bash
# Instalar o x-cmd
eval "$(curl https://get.x-cmd.com)"

# Instalar o Python
x env use python

# Instalar o Node.js
x env use node

# Instalar ferramentas CLI
x env use jq
x env use fzf

# Experimentar sem instalar permanentemente
x env try python3 script.py
```

## O que está disponível

Mais de 600 pacotes, incluindo:

- Linguagens — python, node, go, bun, java, rust
- Ferramentas CLI — jq, yq, fzf, himalaya
- Ferramentas de desenvolvimento — claude-code, code-server

## Principais funcionalidades

- **Sem sudo** — instala no diretório do utilizador
- **Gestão de versões** — instalar e alternar entre versões
- **Experimentar antes de instalar** — `x env try` para utilização temporária
- **Limpeza** — `x env clean` remove os pacotes não utilizados

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões comuns de instalação
- Dicas para fixar versões
- Guias de configuração de projetos com várias linguagens

## Experiência completa

`x env --help` para ver todas as opções, depois de instalares o x-cmd.

## Relacionados

- [install](../../core/install/SKILL.md) — `x env use` é um dos canais do install
- [x-cmd](../../core/x-cmd/SKILL.md) — ponto de entrada geral do env
