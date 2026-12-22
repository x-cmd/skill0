---
name: git
description: |
  Gestão de Git e de plataformas de alojamento de código — GitHub, GitLab, Codeberg, Forgejo.
  Zero barreiras — instala o x-cmd e gere repositórios a partir do terminal.
  Usa para "git", "github", "gitlab", "repo", "pull request", "code hosting".

metadata:
  version: "0.1.0"
  category: "version-control"
  tags: "git,github,gitlab,codeberg,repo,pr,code-review"
  repository: "https://github.com/x-cmd/skill0"
  type: "skill0"
  related: "repo"
---


# git — skill0

Gere repositórios Git e plataformas de alojamento de código a partir da linha de comandos.

## Início rápido

```bash
# Instalar o x-cmd
eval "$(curl https://get.x-cmd.com)"

# Gestão de repositórios no GitHub
x gh repo list
x gh repo clone owner/repo

# Criar um pull request
x gh pr create --title "Corrigir o bug" --body "Descrição"

# Gestão de git hooks
x git hook
```

## O que está disponível

| Comando | Plataforma | Descrição |
|---------|------------|-----------|
| `x gh` | GitHub | Integração completa com o GitHub CLI |
| `x gl` | GitLab | Gestão de projetos no GitLab |
| `x cb` | Codeberg | Integração com o Codeberg |
| `x git hook` | Local | Gestão de git hooks |

## Este skill0 está a crescer

Começa pelo essencial do GitHub. Vamos acrescentar:
- Fluxos de trabalho do GitLab
- Boas práticas de alojamento de código
- Guias de migração de repositórios
- Dicas de integração com CI/CD

## Experiência completa

`x git --help` para ver todas as opções, depois de instalares o x-cmd.

## Relacionados

- [repo](../../core/repo/SKILL.md) — descobrir/gerir repositórios através de x repo
