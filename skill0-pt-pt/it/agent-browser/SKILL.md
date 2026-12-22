---
name: agent-browser
description: Automatização do navegador através de Chrome/Chromium CDP — abrir, capturar snapshot, clicar, fazer captura de ecrã. Para testar aplicações web, layouts móveis e interações automatizadas sem Playwright/Puppeteer.
metadata:
  related: "install,devloop,lovable"
---


# agent-browser

## Instalação

```
x env use agent-browser
npm install -g agent-browser
brew install agent-browser
agent-browser install  # opcional, saltar se usares um Chrome já instalado
```

## Ligar a um Chrome existente

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222
agent-browser --cdp 9222 open <url>
```

## Profile e várias sessões

Usa `--profile /tmp/ab-default` para autorizar uma vez e partilhar entre sessões.
Cada novo `--user-data-dir` desencadeia um pedido de autenticação do Chrome — reutiliza o predefinido para o evitar.

```bash
agent-browser --profile /tmp/ab-default open <url> --session myapp-desktop --headed
agent-browser open <url> --session myapp-iphone14
agent-browser --session myapp-iphone14 set device "iPhone 14"
```

Os nomes de sessão são globais — usa `<project>-<device>` para evitar colisões entre agentes.
As sessões partilham o daemon, mas estão totalmente isoladas (cookies, cache, separadores).

## Skills e comandos comuns

```
agent-browser skills get core --full
agent-browser open <url> --session <name> --device "iPhone 14"
agent-browser snapshot -i
agent-browser click @e<id>
agent-browser screenshot
agent-browser close --all
```

Os dados vão-se acumulando — vê [CLEANUP.md](CLEANUP.md) para a limpeza periódica.

## Relacionados

- [install](../../core/install/SKILL.md) — instalar/iniciar através dos canais do x install
- [devloop](../../core/devloop/SKILL.md) — usado para a verificação visual antes/depois no devloop
- [lovable](../../life/lovable/SKILL.md) — o lovable encaminha a verificação web através do agent-browser
