---
name: lovable
description: Utilização da ferramenta MCP do Lovable — fazer deploy de projetos, enviar mensagens ao agente, testar com agent-browser. Gasta o mínimo de créditos delegando no repositório local.
metadata:
  related: "agent-browser,prompt,devloop"
---


# Lovable

## Configuração e referência completa do MCP

```
claude mcp add --transport http lovable "https://mcp.lovable.dev"
```

Referência completa do MCP: [lovable-mcp-server.md](https://docs.lovable.dev/integrations/lovable-mcp-server.md).

- Plan — é necessário Pro/Business
- Auth — pedido OAuth no navegador na primeira chamada
- Clients — Claude Code, Claude Desktop, ChatGPT, Cursor, VS Code

## Fluxo principal: primeiro local, poupar créditos

```
local edit → npm run dev (verify) → git push → mcp__lovable__deploy_project → agent-browser test
```

## Regras

- **É OBRIGATÓRIO verificar o project ID** — chama `list_projects query=<name>` para confirmar o `project_id` correto antes de qualquer ação. **NUNCA reutilizes um ID vindo da memória ou de um contexto anterior.** Após o deploy, espera 30s e verifica o site em produção antes de comunicar o sucesso.
- **É OBRIGATÓRIO fazer uma captura de ecrã antes e depois** — ao modificar um projeto, faz uma captura “antes”, aplica as alterações e faz uma captura “depois”. Compara para confirmar a intenção. Publica na issue do GitHub quando aplicável. **Remove todos os dados privados** (tokens, informações pessoais, e-mails) antes de carregar.

## Chamadas MCP comuns

```
mcp__lovable__list_workspaces
mcp__lovable__list_projects  workspace_id=<id>  query=<name>
mcp__lovable__get_project  project_id=<id>
mcp__lovable__deploy_project  project_id=<id>
mcp__lovable__send_message  project_id=<id>  message="<instruction>"  wait=true
mcp__lovable__get_diff  project_id=<id>  message_id=<msg_id>
```

## Caso de utilização — Analytics

Visão rápida: `list_projects publish_status=published` devolve o número de visitantes por projeto.
Exporta como TSV/CSV com o schema: `id, project, 24h, 7d, 30d, URL`.

Para analytics detalhados (pageviews, taxa de rejeição, fontes de tráfego, dispositivos), vê [ANALYTICS.md](ANALYTICS.md).

## Caso de utilização — Knowledge (instruções persistentes para o agente do Lovable)

```
mcp__lovable__get_project_knowledge  project_id=<id>
mcp__lovable__set_project_knowledge  project_id=<id>  content="<markdown>"
```
Faz sempre `get` antes de `set` — substitui tudo. Máximo de 10 mil caracteres. Também existe: `get/set_workspace_knowledge`.

## Testar com o agent-browser

```
agent-browser --profile /tmp/ab-default open <url> --session <proj>-mobile --headed
agent-browser --session <proj>-mobile set device "iPhone 14"
agent-browser --session <proj>-mobile snapshot -i
```
Utilização completa: vê a skill `agent-browser` do skill0.

## Resolução de problemas

- Site não atualizado — `deploy_project`
- Alteração de código, existe cópia local — Local → push → deploy
- Alteração de código, sem cópia local — `send_message` (custo elevado em créditos)
- Teste móvel — `agent-browser set device "iPhone 14"`

Para problemas de PWA, falhas de sincronização e outros, vê [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Para mais informações

- [docs llms.txt](https://docs.lovable.dev/llms.txt) — índice completo da documentação
- [lovable.dev llms.txt](https://lovable.dev/llms.txt) — hub do produto, preços, guias, templates
- [Integrações](https://docs.lovable.dev/integrations/introduction.md) — Stripe, Supabase, Slack, etc.
- [Conectores de chat](https://docs.lovable.dev/integrations/mcp-servers.md) — traz o Notion, o Linear e o Jira para os builds
- [Lovable API](https://docs.lovable.dev/integrations/lovable-api.md) — cria aplicações de forma programática via REST

## Relacionados

- [agent-browser](../../it/agent-browser/SKILL.md) — fluxo de verificação
- [prompt](../../core/prompt/SKILL.md) — como comunicar com o agente
- [devloop](../../core/devloop/SKILL.md) — os projetos Lovable seguem o formato do devloop
