---
name: ontology-database
description: Grafo de conhecimento tipado através de um log TSV apenas de acréscimo — CRUD de entidades, relações dirigidas, validação de schema, raciocínio multi-hop. CLI através de `x ondb`, protocolo legível por AWK/Python/JS/SQLite.
metadata:
  related: "yfm,rule"
---


# Ontology Database (ondb)

Grafo de conhecimento tipado: tudo é uma **entidade** (id + type + properties) ligada por **relações dirigidas** (from → rel → to). Todas as mutações acrescentam linhas TSV — nunca sobrescrevem. O log TSV É a base de dados.

## Formato do log TSV (o protocolo)

```
add     <type>  <id>  <epoch_ms>  key1  val1  key2  val2       # cria entidade
set     <id>  <epoch_ms>  key  val                             # atualiza propriedade
rm      <id>  <epoch_ms>                                       # elimina entidade
link    <from>  <rel>  <to>  <epoch_ms>  [key1  val1 ...]     # cria relação
unlink  <from>  <rel>  <to>  <epoch_ms>                        # remove relação
# separado por tabulações; escape: \t → tab, \n → newline, \\ → backslash
# as propriedades são pares key/val alternados (cada um é um campo separado por tab)
```

Qualquer linguagem lê isto. O AWK processa em fluxo, o Python usa dicts, o SQLite materializa. **O log é a fonte de verdade.**

## Utilização da CLI

```
x ondb add --type Person --name Alice                            # UUID automático
x ondb add --type Task --name "Fix bug" --id t1 priority=high status=open
x ondb get --id t1 --json                                       # detalhes da entidade
x ondb set --id t1 status=done                                  # atualiza prop
x ondb rm --id t1                                               # elimina

x ondb link --from proj_001 --rel has_task --to t1              # cria relação
x ondb link --from t1 --rel blocks --to t2                      # com props na ligação: -- status=hard
x ondb linked --id proj_001 --rel has_task                      # relações de saída
x ondb linked --id t1 --direction incoming                      # de entrada (quem aponta PARA)
x ondb related --id proj_001 --rel has_task --json              # entidade completa do outro lado

x ondb ls --type Task                                           # lista por tipo
x ondb query --type Task --where status=open --json             # filtra por props
```

`linked` = metadados da relação. `related` = a entidade completa do outro lado. Usa `--dir <path>` / `-d <path>` para o diretório de dados (→ `path/ondb.tsv`).

## Schema e validação

```
x ondb schema add "type:Task:required:title,status"
x ondb schema add "type:Task:enum:status:open,in_progress,done,blocked"
x ondb schema add "relation:blocks:from_types:Task"
x ondb schema add "relation:blocks:acyclic:1"
x ondb validate                          # verifica required, enum, refs pendentes, cardinalidade, ciclos
```

Diretivas: `type:Name:{required|forbidden|enum|datetime|ref}:...`, `relation:Rel:{from_types|to_types|cardinality|acyclic}:...`. A validação é separada da escrita.

## Princípios de arquitetura

- **O log é a fonte** — o log TSV é a referência; o SQLite é uma vista materializada
- **Apenas acréscimo** — `set`, `rm`, `unlink` acrescentam linhas; nunca modificam linhas existentes
- **Várias instâncias** — um ondb por subdomínio (predefinição); junta-os apenas para cadeias entre domínios
- **Type = Concept** — o mesmo nome de tipo significa sempre o mesmo conceito
- **Valida a pedido** — sem verificação de schema na escrita; executa `validate` após alterações em lote

## Backends

| Backend | Quando | |
|---|---|---|
| **AWK** (predefinição) | < 2k entidades | Zero dependências, processamento em fluxo |
| Python | Dimensão média | Estruturas de dados ricas |
| JS/Bun | Aplicações web | JSON nativo |
| SQLite | > 5k entidades | Gerado automaticamente a partir do log TSV |

## Estrutura de diretórios

```
<datadir>/ONDB.DESC.txt    # Obrigatório. Identifica a instância ondb
<datadir>/ondb.tsv         # Log apenas de acréscimo
<datadir>/schema.tsv       # Opcional. Restrições
<datadir>/ondb.db          # Opcional. Vista materializada em SQLite
```

## Para mais informações

- `x ondb --help` — referência da CLI
- `x ondb libpath {awk,py,js}` — caminhos das bibliotecas para consultas personalizadas
- [ondb SKILL.md](https://github.com/x-cmd/x-cmd/blob/X/mod/ondb/SKILL.md) — documentação completa (cenários, integração, consultas personalizadas, configuração de WAL do SQLite)

## Relacionados

- [yfm](../yfm/SKILL.md) — o `metadata:` do yfm é a superfície de ingestão recomendada
- [rule](../rule/SKILL.md) — as regras de validação de schema estão na framework rule
