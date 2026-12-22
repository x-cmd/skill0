---
name: wikipedia
description: |
  Pesquisa e lê a Wikipedia através de x wkp — API do MediaWiki, sem API key,
  sem instalação; query, extract, suggest e rota DDG num único módulo.
  Carrega para wiki, wikipedia, consulta enciclopédica, resumo de artigo.

metadata:
  version: "0.1.0"
  category: "reference"
  tags: "wikipedia,wiki,encyclopedia,reference,lookup"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  x-cmd-mod: "wkp"
  upstream: "https://en.wikipedia.org/w/api.php"
---

# wikipedia — skill0

A saída é um extrato em texto simples (aproximadamente o primeiro parágrafo + infobox). O verbo do subcomando determina o formato — `hop` para pesquisar e depois resumir, `extract` para títulos conhecidos, `search` para candidatos, `suggest` para o “será que quiseste dizer”. O site predefinido é a Wikipedia em inglês; `--lang` / `--api-url` mudam para outras wikis.

## Início rápido com `x wkp`

```bash
x wkp hop Python                      # pesquisa + extrato do primeiro resultado de uma vez
x wkp extract OpenAI                  # resumo de uma página conhecida
x wkp search "Linux kernel"           # listar candidatos quando o título é incerto
x wkp suggest pythen                  # "quiseste dizer": sugestões de correção antes da pesquisa
```

`x wkp -h` para todas as flags e subcomandos.

## Dados e ferramentas relacionadas

Upstream: `https://en.wikipedia.org/w/api.php` — action API do MediaWiki. Os projetos irmãos (Wikidata, Wiktionary, Commons) são acessíveis da mesma forma; aponta o `--api-url` para o subdomínio correspondente.

Para as perguntas que vão um passo além de um resumo em wikitext:
- `x wkp : <query>` / `x wkp ddgo <query>` — o mesmo módulo `x wkp`, encaminhado através do índice da Wikipedia no DuckDuckGo (lida melhor do que a pesquisa por título com consultas ambíguas ou coloquiais)
- `x ddgo <query>` — pesquisa geral na web, útil quando a Wikipedia não tem o artigo mas o tema existe na web aberta
- Vê a skill [knowledge](../knowledge/SKILL.md) para o conjunto mais alargado de ferramentas de pesquisa `x hn` / `x rfc` / `x se`
- `x wkp open <page>` — recorre ao navegador quando precisas mesmo da página renderizada (infoboxes, tabelas, imagens)
