---
name: skill0-writer
description: Convenções de escrita dos documentos skill0 — estrutura em pirâmide, limites de linhas e regras de disposição.
metadata:
  related: "yfm,naming"
---

# skill0-writer

Os documentos skill0 seguem o **princípio da pirâmide**: os agentes podem ler apenas as primeiras 10–30 linhas, pelo que a informação mais importante tem de vir primeiro. O detalhe para lá da linha 30 é o bónus, não a carga.

## Coisas que nenhuma regra apanha

- **Clareza acima de brevidade.** Um documento curto que dá a resposta errada é pior do que um longo que dá a resposta certa.
- **Os avisos de segurança TÊM DE ser explícitos** — usa MUST, NEVER, DO NOT. Enuncia as ressalvas como afirmações completas, não como apartes entre parênteses.
- **Não desenvolvas o que é do conhecimento comum.** Se uma palavra de convenção mais uma ou duas frases transmitem a ideia, para aí. O leitor já sabe o que são YAML, git e uma cache; gasta o contexto no que é específico deste repo. A justificação é o infrator habitual — só dá o motivo de uma regra quando, sem ele, ela parece errada. (`sw-1200`)
- **Tabelas apenas para verdadeiras matrizes.** 3+ colunas cujas linhas têm de ser lidas em comparação umas com as outras. Uma tabela de duas colunas é uma lista mascarada com sintaxe de tabela — escreve a lista. Um conjunto de dados pertence a um `.tsv` externo ao lado do documento, com ligação, para que o `x tsv` o possa consultar. (`sw-1250`)

## YFM — apenas no `SKILL.md`

```yaml
---
name: <slug>                  # tem de ser igual ao nome do diretório
description: <resumo de 1-2 frases que o agente usa para decidir se carrega>
---
```

`name` e `description` são essenciais. Tudo o resto fica aninhado no bloco `metadata:` de [yfm](../yfm/SKILL.md), como escalares separados por vírgulas — é opcional e acrescenta estrutura para indexação, descoberta e hooks de ontologia.

**Os subficheiros não têm YFM.** Só o `SKILL.md` é filtrado por um loader, por isso só ele precisa de front matter. Todos os outros ficheiros (`references/*`, `usecase/*`, `EXAMPLE.md`, `*.report.md` …) são lidos diretamente por um agente que já decidiu abri-los — neles, o YFM é puro custo em tokens, a repetir um propósito que o título e a primeira linha já transmitem. Começa esses ficheiros no título `#`. Qualquer desvio exige um motivo declarado no próprio ficheiro.

Para as versões localizadas em chinês, usa um `SKILL.cn.md` paralelo (um por skill). Não mistures línguas no mesmo ficheiro.

## Verificações mecânicas

Estão em [skill0-writer.rule.yml](skill0-writer.rule.yml). Executa `x rule lint skill0-writer.rule.yml` e `x rule check -r skill0-writer.rule.yml lib/skill0/`. Cobertura: presença de YFM + campos name/description, formato do name, número de linhas ≤ 100 (ideal 50), ordem das secções install → usage → advanced → links, apenas em inglês, no-intro / no-conclusion / no-repetition, no-orphan files.

## Verificação de segurança contra truncagem

Depois de escreveres, faz a revisão na linha 30: um agente que parasse aqui ficaria com uma ideia errada?

Se sim, passa a ressalva crítica para mais cedo. As primeiras 30 linhas têm de dar um modelo mental correto (ainda que incompleto). Para lá da linha 30, desenvolve com detalhe — a pirâmide corrige-se a si própria.

## Carregamento em duas camadas: description para correspondência, body para referência

Os loaders de skills (Claude Code, Cursor, Continue, etc.) carregam o SKILL.md em duas fases:

  1. **YFM `description:`** — carregada automaticamente no catálogo do
     agente para correspondência. O agente lê a description para decidir se
     carrega a skill.
  2. **Body** — carregado a pedido após uma correspondência. Material de
     referência.

Implicações:

- **Description** = *o que é + quando a carregar* — densa em palavras-chave,
  rica em gatilhos, concisa.
- **Body** = *como a usar + referência* — exemplos, schemas, casos-limite,
  ligações para documentação mais aprofundada.

**Não dupliques conteúdo entre as duas camadas.** O que a description transmitir, o body deve *desenvolver*, e não repetir a mesma superfície. Em particular, o parágrafo inicial do body não pode enumerar as mesmas funcionalidades que a description — o body abre com referência, não com um segundo resumo.

Um teste prático: se eliminares toda a description e leres apenas as primeiras 30 linhas do body, o agente deve continuar a perceber o que a skill faz e quando a carregar. Se só a description contiver essa informação, o body não tem nada a acrescentar no topo — passa a explicação para o body e deixa que a description leve o título.

## Uma skill é um pacote de conhecimento, não um tutorial

O body de uma skill é um **briefing para o LLM**, não um curso para principiantes.

- A **capacidade** está no LLM. O body não ensina.
- O **conhecimento** está nas ferramentas de dados do x-cmd (`x wkp` / `x rfc` / `x cve`, NVD / MITRE / GHSA) e em fontes externas. O body aponta; o agente volta a obtê-lo.
- O **enquadramento** é o trabalho da skill: identifica a forma do problema, a convenção, a saída estruturada e a ferramenta x-cmd a usar.

Uma skill contém o ângulo de resolução, a convenção, a forma da saída e indicações das fontes. **Não** contém capacidade (o LLM já a tem), dados estáticos (ficam desatualizados) nem tutoriais (usa sidecars).

Quando os pormenores forem demasiado detalhados ou demasiado atuais, passa-os para um sidecar (`references/`, `ANALYTICS.md`) ou para um documento externo sempre atualizado.

## Ligações externas

Reúne dois tipos: **ligações raiz** (pontos de entrada como `llms.txt`, índice da documentação) e **ligações úteis** (ligações direcionadas para os 20% da documentação que cobrem 80% dos casos de utilização). Coloca primeiro as raiz e depois as úteis — a IA compreende a ordem. **Sem duplicação**, a menos que a ênfase seja crítica.

## Ressalvas flexíveis (questões de discernimento)

- **Os subficheiros (CLEANUP.md, references/*)** podem ser mais longos do que o SKILL.md, mas as primeiras 20 linhas continuam a suportar a carga (a mesma pirâmide).
- **TENS DE** criar, no SKILL.md principal, uma ligação para cada subficheiro (a ligação descendente é obrigatória). A ligação de um subficheiro de volta ao SKILL.md principal é **opcional** — os ficheiros de usecase referem implicitamente o principal através do seu caminho. Imposto por `sw-1000-no-orphan-docs` em [skill0-writer.rule.yml](skill0-writer.rule.yml).
- **Especulação** — enuncia factos testados ou assinala como “não testado”.
- Evita **emojis**, a menos que o tema da skill os exija.

## Relacionados

- [yfm](../yfm/SKILL.md) — convenção YFM da qual o skill0-writer impõe a camada 1
- [naming](../naming/SKILL.md) — a nomenclatura também segue as regras de escrita
- [skill0-writer.rule.yml](skill0-writer.rule.yml) — imposição mecânica
