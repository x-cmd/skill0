---
name: tldr
description: |
  Referência de comandos com exemplos práticos do projeto tldr-pages.
  Zero barreiras — usa com x-cmd, curl ou qualquer cliente tldr.
  Usa para "tldr", "cheatsheet", "command help", "examples", "how to".

metadata:
  version: "0.1.0"
  category: "documentation"
  tags: "tldr,cheatsheet,help,documentation,examples"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "git,install"
---


# tldr — skill0

Referência rápida de comandos com exemplos reais. Melhor do que as man pages para “como é que uso este comando?”

## Início rápido

```bash
# Com x-cmd
x tldr git                    # Exemplos de utilização do git
x tldr --lang zh python       # Documentação em chinês
x tldr --fz                   # Pesquisa interativa

# Sem x-cmd — usar curl
curl -s "https://raw.githubusercontent.com/tldr-pages/tldr/main/pages/common/git.md"

# Ou instalar um cliente tldr
pip install tldr
npm install -g tldr
tldr tar
```

## O que está disponível

- `x tldr <cmd>` — Mostra exemplos de um comando
- `x tldr --lang zh <cmd>` — Em língua chinesa
- `x tldr --fz` — Pesquisa interativa com fzf
- `x tldr --cat <cmd>` — Mostra o markdown em bruto
- `x tldr --ls` — Lista todos os comandos disponíveis
- `x tldr --update` — Atualiza a cache de páginas

## Alternativas independentes

- Online: https://tldr.sh
- Python: `pip install tldr`
- Node: `npm install -g tldr`
- Páginas em bruto: github.com/tldr-pages/tldr

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Padrões de comandos comuns
- Notas específicas de cada plataforma
- Integração com fluxos de trabalho de agentes

## Relacionados

- [git](../git/SKILL.md) — tldr dos subcomandos git mais usados
- [install](../../core/install/SKILL.md) — tldr dos subcomandos do install
