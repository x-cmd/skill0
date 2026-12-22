---
name: meme
description: |
  Gera imagens de memes sobrepondo texto em templates.
  Zero barreiras — funciona com Python + Pillow, sem necessidade de framework.
  Os templates são descarregados a pedido do repositório de dados awesome-meme.
  Usa para "meme", "meme generator", "text overlay", "distracted boyfriend", "image macro".

metadata:
  version: "0.1.0"
  category: "image"
  tags: "meme,image,text-overlay,pillow,imagemagick"
  repository: "https://github.com/edwinjhlee/awesome-meme"
  type: "skill0"
  related: "agent-browser"
---


# meme — skill0

Gera imagens de memes. Mais de 30 templates. Zero barreiras.

Um agente de IA que leia este ficheiro fica a saber fazer memes. Não é preciso o x-cmd.

## Início rápido

```bash
# Instalar as dependências
pip install pillow pyyaml

# Gerar um meme (descarrega automaticamente o template do GitHub)
python3 scripts/meme_render.py distracted-boyfriend "ZIG" "ME" "RUST"
```

## Mais exemplos

```bash
python3 scripts/meme_render.py this-is-fine "ERROR LOG" "THIS IS FINE"
python3 scripts/meme_render.py drake-hotline-bling "Write tests" "Ship it"
python3 scripts/meme_render.py expanding-brain "Copy paste" "Google it" "Read docs" "Ask AI"
```

## Opções

| Opção | Valores | Predefinição | Descrição |
|-------|---------|--------------|-----------|
| `--backend` | pillow, magick | pillow | Backend de renderização |
| `--layout` | chest-label, above-head, bottom-label | (predefinição da spec) | Predefinição de posicionamento do texto |
| `--output` | caminho do ficheiro | meme_output.jpg | Caminho do ficheiro de saída |

## Escolha do tipo de letra

- Inglês / latim — Impact (predefinição)
- Chinês / CJK — PingFang (macOS) / Noto Sans CJK (Linux)
- Misto — cada slot é detetado automaticamente de forma independente

O Impact não tem glifos CJK — o texto em chinês ficaria invisível. O renderizador deteta automaticamente o CJK e recorre aos tipos de letra do sistema. No Linux: `apt install fonts-noto-cjk`.

## Apenas shell (sem Python)

```bash
bash scripts/meme_render.sh distracted-boyfriend "ZIG" "ME" "RUST"
```

## Evoluir com o x-cmd

Se tiveres o x-cmd instalado:

```bash
eval "$(curl https://get.x-cmd.com)"
x meme distracted-boyfriend "ZIG" "ME" "RUST"
```

O mesmo resultado, com uma integração mais limpa no ecossistema x-cmd.

## Fonte de dados

Os templates estão no [awesome-meme](https://github.com/edwinjhlee/awesome-meme). O renderizador obtém as specs e as imagens do GitHub a pedido.

## Documentação

- [references/INSTALL.md](references/INSTALL.md) — Dependências (Pillow, ImageMagick, tipos de letra)
- [references/PILLOW.md](references/PILLOW.md) — Detalhes do backend Pillow
- [references/IMAGE_MAGICK.md](references/IMAGE_MAGICK.md) — Detalhes do backend ImageMagick
- [references/GUIDELINES.md](references/GUIDELINES.md) — Orientações de utilização para agentes de IA

## Relacionados

- [agent-browser](../../it/agent-browser/SKILL.md) — o agent-browser consegue renderizar/produzir imagens de memes
