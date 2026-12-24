---
name: issue
description: Gestão de issues para o devloop — modelos para o objetivo, rule.yml, key-results e o ciclo de vida das issues.
metadata:
  related: "devloop,repo"
---


# issue

Parte do [devloop](../devloop/SKILL.md).

## Modelo de nova issue de desenvolvimento

```
gh issue create --title "<scope>: <short description>" --body "$(cat <<'EOF'
## Objetivo
<objetivo numa linha>

## Key Results
- [ ] KR-1: <resultado verificável>
- [ ] KR-2: <resultado verificável>

## rule.yml
```yaml
goal: "<igual ao anterior>"
keyresults:
  - kr-1: "<igual ao anterior>"
  - kr-2: "<igual ao anterior>"
rules:
  - id: <rule-id>
    name: <name>
    apply: "<padrão de ficheiros>"
    level: error
    desc:
    - <critério>
```

## Capturas de ecrã
- Antes: <imagem ou "N/A">
- Depois: <imagem ou "pendente">
EOF
)"
```

## Ciclo de vida da issue

| Fase | Ação | Conteúdo do comentário |
|------|------|------------------------|
| Criada | `gh issue create` com o modelo | objetivo, key-results, rule.yml |
| Em curso | Atualizar à medida que o trabalho avança | notas de progresso, capturas intermédias |
| Verificada | `x rule check` passa | resultado do rule check, captura “depois” |
| Fechada | `gh issue close` | SHA do commit, resumo da verificação final |

## Modelo de comentário de conclusão

```
gh issue comment <n> --body "$(cat <<'EOF'
## Verificado
- rule.yml: <bloco de código ou ligação>
- x rule check: PASS
- Antes: <imagem>
- Depois: <imagem>
- Commit: <sha>
EOF
)"
```

## Regras

- **TEM DE** incluir `goal` e `keyresults` em todas as issues de desenvolvimento — sem exceções
- **TEM DE** publicar o rule.yml como bloco de código no corpo da issue ou no primeiro comentário
- **TEM DE** fazer capturas de ecrã antes e depois em alterações de frontend
- **NUNCA** fechar uma issue sem provas de verificação
- Associar as issues ao quadro do projeto para dar visibilidade ao roadmap

## Relacionados

- [devloop](../devloop/SKILL.md) — tracker dos ciclos orientados a objetivos (objetivo/rule.yml/KR)
- [repo](../repo/SKILL.md) — as issues associam-se a repositórios na estrutura do x-repo
