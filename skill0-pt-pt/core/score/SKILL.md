---
name: score
description: |
  Framework de pontuação por dimensões ponderadas para agentes de IA — “Não adivinhes. Pontua.” Ideia central:
  compreender primeiro as necessidades, fazer um rascunho e depois iterar, o agente é o analista. Produz um
  TSV ordenado por classificação através de `x score compute`.
metadata:
  related: "rule,naming"
---


# Score
“Não adivinhes. Pontua.”
Framework de pontuação por dimensões ponderadas para agentes de IA.
## Como usar
**Compreende primeiro, pontua depois.** Faz perguntas suficientes antes de definires as dimensões. Dimensões erradas → pontuações erradas, por maior que seja a precisão.
**Faz um rascunho e depois itera.** Quando as necessidades não estiverem totalmente claras, elabora o melhor padrão que conseguires, pontua e mostra os resultados. Os utilizadores reagem a classificações concretas — “este fator devia pesar mais”, “faltou-te X”. É esse o sinal. Afina e volta a pontuar. Uma iteração vale mais do que dez rondas de palpites.
**O agente é o analista.** Depois do compute, lê o TSV. Explica por que motivo X venceu Y. Destaca as surpresas. Sugere ajustes. A classificação inicia a conversa, não a encerra.
## Fluxo principal
```
① Compreender necessidades  → ② Definir score.yml  → ③ Pontuar score.tsv  → ④ x score compute  → ⑤ Relatar e iterar
```
Saída: `target, total, rank, block, reason, <dim> (X%), evidence`. Total de 0–100, por ordem decrescente. rank=1 é o melhor.
## Exemplo — ajudar um utilizador a decidir slogans promocionais
1. Conversa com o utilizador para definir as dimensões e os critérios de avaliação. Escreve `slogan.score.yml`.
2. A IA pontua cada slogan por dimensão (0–10, com evidências) → `slogan.score.tsv`. Deixa total e rank em branco.
3. `x score compute slogan.score.yml slogan.score.tsv` → preenche total + rank.
4. Lê os resultados e discute-os com o utilizador. Ajusta pontuações ou acrescenta candidatos e repete.
5. Ou: `x score iter -f slogan.score.yml slogan.score.tsv "<feedback>"`
Mais exemplos: [EXAMPLE.md](EXAMPLE.md).
## Modelo de dois ficheiros
- `*.score.yml` — Padrão reutilizável: dimensões, fatores, descrições
- `**.score.tsv` — Alvos + pontuações + evidências; coluna 1 = nome do alvo
`x score compute <yml> <tsv>` é o mesmo que `python compute.py`.
## Cenários de aplicação
1. **Dá aos agentes um workflow de decisão.** O score.yml ancora o agente num processo estruturado — o agente segue o padrão, não o humor da última mensagem.
2. **As decisões baseiam-se em regras.** Dimensões × fatores × evidências → total ponderado → classificação. Cada pontuação está ancorada em factos. O raciocínio é transparente.
3. **Adapta-se a necessidades diferentes.** Troca dimensões, ajusta fatores, acrescenta filtros eliminatórios (coluna `block`). O mesmo template, utilizadores diferentes.
4. **Evolui à medida que as necessidades se clarificam.** Rascunho → pontuação → feedback → afinação → maior precisão.
5. **Ficheiro de padrão + resultados arquivados para qualquer skill.** score.yml = padrão de decisão. score.tsv = registo da decisão. Ambos podem ser arquivados, revistos e partilhados.
---
## Fórmula
```
total = Σ(factor × score) ÷ Σ(factor) × 10   →   0–100
```
- **factor** — inteiro de 1–10. Referência = 2. 1=menor, 4=2×, 6=3×, 8=4×, 10=5×. Normalizado automaticamente.
- **score** — 0–10 por dimensão, ancorado em evidências.
- **total** — total ponderado de 0–100.
Os cabeçalhos das dimensões mostram o peso em %: `factor ÷ Σ(factor) × 100`.
## Colunas de saída
| Coluna | Origem | Descrição |
|--------|--------|-------------|
| `target` | entrada | Nome do candidato |
| `total` | calculado | Pontuação ponderada (0–100) |
| `rank` | calculado | 1 = melhor. `X` se bloqueado |
| `block` | entrada | Filtro eliminatório — não vazio = desqualificado, vai para o fim, rank=X |
| `reason` | entrada/saída | Opcional: notas da IA sobre as nuances da pontuação |
| `<dim> (X%)` | calculado | Pontuações por dimensão; o cabeçalho mostra o peso em % |
| `evidence` | entrada | Factos que sustentam cada pontuação |
## Escala
- 9–10 — Excelente — cumpre plenamente os critérios
- 7–8 — Bom — cumpre os critérios, com uma pequena lacuna
- 5–6 — Suficiente — no caminho certo, com uma falha notória
- 3–4 — Fraco — lacuna significativa
- 1–2 — Reprovado — mal abordado
- 0 — N/A — não aplicável
## Regras
1. **Ancoragem em evidências** — todas as pontuações TÊM DE ter evidências. Factos, não impressões.
2. **Usa toda a escala** — 5 é o ponto médio, não o valor predefinido. 0 e 10 são raros, mas possíveis.
3. **Os fatores são amplificadores relativos** — fator 2 = 2× a influência do fator 1. Normalizado automaticamente.
4. **Alvos únicos e não vazios** — todas as linhas têm de ter um nome de alvo na coluna 1. Sem duplicados nem campos em branco.
5. **O agente lê, relata, decide** — depois do compute, explica os resultados. Volta a pontuar ou a ponderar conforme necessário.
## Ficheiros
- `SKILL.cn.md` — versão em chinês
- `compute.py` — Valida + calcula total + rank
- `template/*.score.yml` — 35+ templates. `x score ls` lista, `x score init -t <name>` copia
- `EXAMPLE.md` — Mais exemplos de utilização
- `rule-vs-score.md` — Quando usar rule ou score
- `score-template-writer.md` — Como escrever templates de pontuação

## Relacionados

- [rule](../rule/SKILL.md) — o par complementar, para a conformidade
- [naming](../naming/SKILL.md) — os nomes candidatos são pontuados aqui
