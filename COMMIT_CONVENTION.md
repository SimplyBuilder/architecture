# Commit Convention

Padrão único de commits para todo o ecossistema **SimplyBuilder**. 

## Formato

```
(<gitmoji> )?<type>(<scope>)?(!)?: <description>

<body opcional>
```

### Regras Gerais

- **Idioma:** Português BR
- **Primeira linha:** máximo **74 caracteres**
- **Descrição:** presente simples, imperativo ("adiciona" não "adicionado", "corrige" não "corrigido")
- **Body opcional:** linhas quebradas em 74 caracteres, explica o "porquê" e "como"

## Gitmoji → Type

| Gitmoji | Type | Uso |
|---------|------|-----|
| `:sparkles:` | `feat` | Nova funcionalidade |
| `:hammer:` | `fix` | Correção de bug |
| `:adhesive_bandage:` | `fix` | Hotfix / correção rápida |
| `:recycle:` | `refactor` | Refatoração sem mudança de comportamento |
| `:wrench:` | `chore` | Manutenção, scripts, tarefas internas |
| `:books:` | `docs` | Documentação |
| `:art:` | `style` | Formatação, estilo de código (sem mudança de lógica) |
| `:rocket:` | `perf` | Performance |
| `:construction_worker:` | `ci` | CI/CD |
| `:building_construction:` | `build` | Build system ou dependências externas |
| `:white_check_mark:` | `test` | Testes |
| `:pushpin:` | `revert` | Reversão de commit anterior |

## Escopo (Scope)

Opcional. Indica o módulo ou pacote afetado:

```
feat(core): adiciona suporte a shadow DOM
fix(event): corrige cleanup de listeners aninhados
```

Scopes comuns no ecossistema: `core`, `dom`, `event`, `reactive`, `router`, `notify`, `crypto`, `docs`, `ci`, `deps`

## Breaking Changes

Adicione `!` antes dos dois pontos:

```
feat(core)!: altera assinatura do createFromStruct
```

No body, inclua `BREAKING CHANGE:` com a descrição da migração:

```
BREAKING CHANGE: O parâmetro `struct` agora é obrigatório.
```

## Exemplos

```
:sparkles: feat(core): adiciona suporte a elementos SVG
```

```
:hammer: fix(dom): corrige remoção de listeners em elementos aninhados
```

```
:recycle: refactor(event): extrai validação de versão para função separada
```

```
:white_check_mark: test(event): adiciona testes para remoção por eventId
```

```
:wrench: chore: atualiza rollup para v4
```

```
:books: docs(architecture): adiciona COMMIT_CONVENTION.md
```

```
:construction_worker: ci: adiciona workflow de publish automático
```

```
:rocket: perf(core): substitui Object.assign por spread operator
```

## Validação (WebStorm)

O regex abaixo é usado pelo checker do WebStorm e deve validar **todos** os commits:

```
^((:pushpin:|:hammer:|:sparkles:|:adhesive_bandage:|:wrench:|:books:|:art:|:rocket:|:construction_worker:|:building_construction:|:white_check_mark:)\s)?(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\([\w\-\.]+\))?(!)?: ([\w \-]+)([\s\S]*)
```

## Histórico

| Data | Alteração |
|------|-----------|
| 2026-07-12 | Documento criado |
