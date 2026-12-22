---
name: cve
description: |
  Consulta registos CVE através de x cve — em cache, sem API key, TSV xz diário.
  Carrega para cve, id de vulnerabilidade, kev, epss, nvd, cvelist ou aviso de segurança.

metadata:
  version: "0.1.0"
  category: "security"
  tags: "cve,vulnerability,nvd,kev,epss,cvelist"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  x-cmd-mod: "cve"
  datasource: "https://github.com/x-cmd/cve/releases/download/data/"
  upstream: "https://github.com/CVEProject/cvelistV5"
---

# cve — skill0

TSV comprimidos em xz, um por ano; o ano atual e o anterior são atualizados automaticamente (TTL de 1 h), os anos mais antigos ficam congelados durante 180 dias. Após o primeiro dia online, o `x cve` funciona offline indefinidamente.

## Início rápido com `x cve`

```bash
x cve info CVE-2024-0001      # pesquisa por id (forma curta: x cve 2024-0001)
x cve year 2024               # fluxo por ano, TSV adequado a pipes
x cve detail CVE-2024-0001    # registo upstream completo (products, CWE, refs, ADP)
```

`x cve -h` para todas as flags, subcomandos e formas curtas.

## Dados e ferramentas relacionadas

TSV xz diários publicados em `github.com/x-cmd/cve/releases/download/data/` (schema documentado na release). O registo em cache é uma projeção reduzida — para as perguntas que vão um passo além dele:

- `x shodan cve CVE-X` — pontuação EPSS, presença no KEV, artigos sobre exploits, avisos dos fabricantes
- `x kev ls` — catálogo KEV da CISA (lista de vulnerabilidades com exploração conhecida, tabela completa)
- `x osv` — consulta por pacote e versão (“a MINHA versão é vulnerável?”); aceita ids `osv-*` e `cve-*`
- `x cve detail` — JSON em bruto de `CVEProject/cvelistV5` (upstream canónico, obtido a pedido)
