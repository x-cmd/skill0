---
name: install
description: |
  Instala software de qualquer forma que o sistema permita. Recomenda `x install` — uma única porta de
  entrada que lista todos os métodos e escolhe o melhor; além dos canais `x eget`/`x env use`/`x pixi` e
  dos gestores de pacotes do sistema com mudança de mirror. Todos os canais do x-cmd instalam em $HOME —
  sem sudo, sem poluição.
  Usar para "install", "apt", "brew", "eget", "pixi", "gestor de pacotes", "mirror".
metadata:
  version: "0.1.0"
  category: "package-management"
  tags: "install,package-manager,eget,env,pixi,apt,brew,mirror"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "x-cmd,agent-browser,env"
---


# install — skill0

Instala software de qualquer forma que o sistema permita. **Todos os canais do x-cmd (`x eget`, `x env use`, `x pixi`) instalam em `$HOME` — sem sudo, sem poluir o sistema.** Apenas os gestores de pacotes do sistema (`x apt`, `x brew`, …) mexem no SO e podem precisar de sudo.

## Escolhe um canal

- `x install` — **Recomendado.** Uma única porta de entrada — lista todos os métodos para uma ferramenta e escolhe o melhor
- `x eget` — Os binários mais recentes diretamente dos repos upstream (releases do GitHub / Codeberg)
- `x env use` — Runtimes e ferramentas alojados pelo x-cmd (envolve `x pkg use`)
- `x pixi` — pacotes do conda / do ecossistema pixi
- `x apt/brew/dnf/pacman` — Gestores de pacotes do sistema (podem precisar de sudo)

## Pré-requisitos

O x-cmd disponibiliza todos os canais acima:
```bash
eval "$(curl https://get.x-cmd.com)"
```

## x install — a porta de entrada recomendada

Cada ferramenta oferece várias vias de instalação; o `x install` escolhe automaticamente a melhor. Todas as formas abaixo são não interativas (seguras para agentes / CI):
```bash
x install bun                            # instala — escolhe automaticamente o melhor método
x install --printinfo ripgrep            # lista primeiro todos os métodos de instalação (só leitura)
x install --withtool brew jq             # força um gestor; ou a forma com prefixo: brew/jq
x install --sys bun                      # apenas o gestor de pacotes do sistema
x install --printcmd bun vim             # pré-visualiza o comando, não o executa
x install --env                          # deteção de plataforma / arch / distro
x install --available-tool --installed   # que gestores de pacotes existem aqui
```

### Descobre o que se pode instalar

`x install --ls` produz um TSV com todas as ferramentas indexadas — pesquisa-o offline com grep / awk:
```bash
x install --ls --tsv | head -1                  # cabeçalho
x install --ls --tsv | grep -i json             # pesquisa por palavra-chave
x install --ls --tsv | awk -F'\t' '$3=="Rust"'  # filtra por linguagem
x install --search http                         # pesquisa agregada nos vários registos
```
Colunas do TSV: `name category lang source desc_cn desc_en binlist rule other`.

## Muda de mirror (downloads mais rápidos)

Redireciona um gestor de pacotes do sistema lento para um mirror mais rápido / local. Cada um tem `mirror ls` (lista as opções) e `mirror set <code>` (aplica, não interativo):
```bash
x brew mirror ls          # lista: official, ali, tuna, bfsu, ustc, sjtu, ...
x brew mirror set tuna    # aplica o mirror da Tsinghua
x apt mirror set tuna     # mesma forma em Debian / Ubuntu (também dnf, pacman)
```
Requer que o gestor de pacotes em causa esteja instalado.

## Para saber mais

- `x install`: https://x-cmd.com/mod/install · `x eget`: https://x-cmd.com/mod/eget
- `x env`: https://x-cmd.com/mod/env · `x pixi`: https://x-cmd.com/mod/pixi

## Relacionados

- [x-cmd](../x-cmd/SKILL.md) — entrada abrangente que está à frente do install
- [agent-browser](../../it/agent-browser/SKILL.md) — o install encaminha para o agent-browser quando não existe binário
- [env](../../it/env/SKILL.md) — install e env partilham a arquitetura de canais x
