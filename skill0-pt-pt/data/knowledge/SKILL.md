---
name: knowledge
description: |
  Pesquisa no Hacker News, Wikipedia, DuckDuckGo, documentos RFC e Stack Exchange a partir da linha de comandos.
  Zero barreiras — instala o x-cmd e começa a pesquisar.
  Usa para "search", "hn", "hacker news", "wikipedia", "ddgo", "duckduckgo", "rfc", "stack overflow".

metadata:
  version: "0.1.0"
  category: "knowledge"
  tags: "search,hn,wikipedia,ddgo,duckduckgo,rfc,stack-overflow,knowledge"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
---


# knowledge — skill0

Pesquisa nas fontes de conhecimento da internet a partir da linha de comandos.

## Início rápido

```bash
# Instalar o x-cmd
eval "$(curl https://get.x-cmd.com)"

# Publicações em destaque no Hacker News
x hn top

# Pesquisa na Wikipedia
x wkp "artificial intelligence"

# Pesquisa no DuckDuckGo
x ddgo "rust programming language"

# Documentos RFC
x rfc 2616

# Pesquisa no Stack Exchange
x se "how to exit vim"
```

## O que está disponível

| Comando | Fonte | Exemplo |
|---------|-------|---------|
| `x hn top` | Hacker News | As 10 publicações em alta |
| `x hn new` | Hacker News | Submissões mais recentes |
| `x wkp <query>` | Wikipedia | Pesquisar artigos |
| `x ddgo <query>` | DuckDuckGo | Pesquisa na web |
| `x rfc <number>` | Documentos RFC | Ler especificações RFC |
| `x se <query>` | Stack Exchange | Pesquisar perguntas e respostas |

## Este skill0 está a crescer

Começa pelo essencial. Vamos acrescentar:
- Mais fontes (Project Gutenberg, arxiv)
- Padrões de pesquisa avançada
- Dicas de filtragem e formatação dos resultados

## Experiência completa

`x knowledge --help` para ver todas as opções, depois de instalares o x-cmd.

## Relacionados

