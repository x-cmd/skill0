---
name: prompt
description: Convenções de engenharia de prompts para o x-cmd — reutilização através de variáveis de template, regras de estrutura, padrões de imposição de segurança.
metadata:
  related: "devloop,rule"
---


# Prompt

## Princípio central: reutilizar, não duplicar

Os prompts no x-cmd são montados a partir de fragmentos reutilizáveis, não escritos como monólitos. Um template de prompt contém variáveis `<PLACEHOLDER>` que o módulo shell resolve em tempo de execução.

Exemplo do `claw`:
```
first_contact.md          # autónomo — carregado em <FIRST_CONTACT_PROMPT>
msg_telegram.md           # monta: <FIRST_CONTACT_PROMPT> + <CHECK_PROMPT> + <MSG>
msg_feishu.md             # mesmos fragmentos, adaptador de plataforma diferente
heartbeat.md              # fluxo diferente, partilha <CHECK_PROMPT>
```

**Porquê**: uma correção propaga-se a todo o lado. Os adaptadores de plataforma (Telegram, Feishu, WeChat) partilham as regras de comportamento, mas diferem nos comandos de envio e nos limites de formatação.

Vê [reusing.md](reusing.md) para os padrões de reutilização em detalhe.

## Regras de estrutura

- Cada ficheiro de prompt é um conjunto de instruções completo e autónomo para um cenário
- Usa marcadores `<UPPER_CASE>` para variáveis — nunca incluas dados reais diretamente
- Os marcadores são resolvidos pelo módulo que invoca, não pelo próprio prompt
- Fragmento = função (lógica e fluxo); os dados são acrescentados em tempo de execução (como definir argumentos)

## Padrão de imposição de segurança

As regras de segurança e de comportamento TÊM DE ser explícitas e firmes:

```
=== REGRAS INVIOLÁVEIS ===
>> REGRA 1: O teu stdout é INVISÍVEL. Todas as respostas TÊM DE usar o comando de envio. <<
>> REGRA 2: Responde PRIMEIRO, pensa DEPOIS. Em tarefas não triviais, envia logo o ack. <<
>> REGRA 3: Tarefas complexas/longas → usa `x agent run`. NÃO bloqueies o utilizador. <<
```

Usa TEM DE, NUNCA, NÃO. Vê [skill0-writer](../skill0-writer/SKILL.md) para a regra da linguagem de segurança.

## Padrão de guia de formatação

Quando os prompts se destinam a várias plataformas com capacidades de formatação diferentes:

```
GUIA DE FORMATAÇÃO:
- WeChat / WeChat empresarial: formatação limitada. Texto simples, listas, emoji. Sem tabelas.
- Telegram: markdown completo, incluindo tabelas. Máximo de 4096 caracteres.
- Feishu: markdown completo. As mensagens em cartão exigem JSON.
```

## Exemplos reais

Os fragmentos de prompt estão atualmente em `lib/data/prompt/` de cada módulo (por ex., `claw/lib/data/prompt/`).
Serão migrados para `skill0/lib/skill0/<subskill>/` — a mesma estrutura, localização canónica.

Exemplos atuais em `claw/lib/data/prompt/`:
- `first_contact.md` — saudação de um novo workspace, fragmento reutilizável
- `heartbeat.md` — agente em segundo plano, lê o estado do workspace
- `msg_<platform>.md` — handlers de mensagens por plataforma, partilham fragmentos comuns

## Relacionados

- [devloop](../devloop/SKILL.md) — os prompts guiam frequentemente as tarefas do devloop
- [rule](../rule/SKILL.md) — as regras de estrutura dos prompts são impostas pelo x rule
