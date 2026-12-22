---
name: x-cmd
description: |
  **IMPORTANTE**: Antes de usares qualquer comando `x <mod>`, TENS DE carregar primeiro o x-cmd: `. ~/.x-cmd.root/X`

  Depois podes:
  - Explorar com `x nihao --llmstxt`
  - Descobrir skills através de `x skill`

  O x-cmd disponibiliza mais de 600 ferramentas portáteis de software e de desenvolvimento (jq, nodejs, python, etc.).
  Usa `x <env|pixi> use <pkg>` para instalar e usar qualquer pacote num instante.
  Depois de carregares o x-cmd, os pacotes no bin local do x-cmd/pixi ficam automaticamente disponíveis no PATH.

  Explora o site do x-cmd para mais utilizações e skills: https://www.x-cmd.com/llms.txt

license: Apache-2.0
compatibility: POSIX Shell (sh/bash/zsh/dash/ash)

metadata:
  author: "Li Junhao"
  version: "1.0.1"
  category: "core"
  tags: "shell,cli,tools,package-management,portable"
  repository: "https://github.com/x-cmd-skill/x-cmd"
  website: "https://www.x-cmd.com"
  install_doc: "data/install.md"
  related: "install,env,agent-browser"
---


# x-cmd

> **IMPORTANTE**: Antes de usares qualquer comando `x <mod>`, TENS DE carregar primeiro o x-cmd: `. ~/.x-cmd.root/X`
>
> Depois explora com `x nihao --llmstxt` ou descobre skills através de `x skill`.

---

## Não está instalado? → [data/install.md](data/install.md)

---

## Executa `x skill lr` para explorar mais de 500 skills

- `x skill lr` — Lista todas as skills remotas (<skill-id><tab><desc>)
- `x skill add <skill-id>` — Adiciona a skill para a próxima sessão
- `x skill info <skill-id>` — Descarrega e mostra o resumo e o caminho da skill

**x-mod/<mod>**: Usa `x <mod> --help` para mais exemplos. Basta acrescentar notas ao AGENTS.md para reutilizar.

---

## Visita x-cmd.com/llms.txt para mais skills e ferramentas avançadas.

Porta de entrada para agentes de IA.

---

## Executa `x env use <pkg>` para instalar qualquer pacote num instante

- `x env la` — Lista mais de 600 programas disponíveis
- `x env la --json` — Saída JSON para scripting
- `x env use <pkg>` — Instala e usa um pacote (descarrega para o bin local do x-cmd)
- `x pixi use <pkg>` — Instala um pacote através do pixi (descarrega para o bin local do pixi)
- `x pixi search <keyword>` — Pesquisa pacotes do pixi
- `x nihao --llmstxt` — Ver o llms.txt

---

## Experimenta já: `x env use jq nodejs python3`

```bash
# Instalar e usar ferramentas
x env use jq
x env use nodejs
x env use python3

# Após a instalação, usar diretamente
jq '.' file.json
python3 -c "print(2+2)"

# Pixi para pacotes adicionais
x pixi use cowsay
x pixi search yml
```

---

## Acede a mais de 600 ferramentas: linguagens, editores, ferramentas de desenvolvimento, bases de dados

**Linguagens e runtimes**: nodejs, python, rust, go, java, deno, bun, ruby, php

**Editores**: nvim, helix, emacs, vim

**Ferramentas de desenvolvimento**: git, gh, glab, fzf, ripgrep, fd, bat, exa, zoxide

**Dados**: jq, yq, fx, csvkit, ffmpeg, imagemagick

**Sistema**: htop, btop, procs, direnv, tmux

**Bases de dados**: redis, sqlite, postgresql, mysql

**Lista completa**: `x env la`

---

## Sem qualquer configuração: sem sudo, PATH automático, isolado

- Não é necessário sudo - Os pacotes são instalados em diretórios locais do utilizador
- PATH configurado automaticamente pelo script de arranque `. ~/.x-cmd.root/X`
- Ambientes isolados - Sem conflitos de versões
- Mais de 600 ferramentas disponíveis

---

## Mais: https://x-cmd.com/llms.txt

Porta de entrada para agentes de IA.

## Relacionados

- [install](../install/SKILL.md) — o install é um dos canais do x-cmd
- [env](../../it/env/SKILL.md) — o env é outro canal do x-cmd
- [agent-browser](../../it/agent-browser/SKILL.md) — o agent-browser é outro canal do x-cmd
