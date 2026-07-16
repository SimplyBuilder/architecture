# SimplyBuilder — Arquitetura

Repositório central de documentação arquitetural do ecossistema **SimplyBuilder**. Aqui são registrados os princípios, decisões e propostas que guiam o desenvolvimento de todos os módulos e bibliotecas.

## Estrutura

```
architecture/
├── principles/     # Princípios fundamentais (imutáveis)
│   ├── simplicity.md
│   ├── modularity.md
│   └── performance.md
├── rfcs/           # Propostas em discussão (RFCs)
├── adrs/           # Decisões arquiteturais registradas (ADRs)
└── ...             # READMEs de navegação em cada diretório
```

## Pipeline de Decisão

```
Princípios (imutáveis)
    ↓ guiam
RFCs (propostas em discussão)
    ↓ aprovam
ADRs (decisões registradas)
    ↓ implementam
Código, OpenSpec Specs e Documentação
```

## Como Contribuir

1. **Propor uma mudança**: Abra uma RFC na seção `rfcs/` seguindo o template.
2. **Registrar uma decisão**: Após discussão e aceitação, crie uma ADR em `adrs/`.
3. **Consultar princípios**: Antes de qualquer proposta, revise os princípios para garantir alinhamento.

## Commit Convention

Todo repositório do ecossistema deve seguir o padrão definido em [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md).

### Como implementar em cada repositório

Adicione ao `AGENTS.md` do repositório:

```markdown
## Commit Convention

All commits MUST follow `architecture/COMMIT_CONVENTION.md`:

- **Format:** `(<gitmoji> )?<type>(<scope>)?(!)?: <description>`
- **Language:** Portuguese BR
- **Max length:** 74 chars (first line)
- **Tense:** Present simple, imperative

Gitmoji → type mapping:
- `:sparkles:` → `feat` | `:hammer:` → `fix` | `:adhesive_bandage:` → `fix`
- `:recycle:` → `refactor` | `:wrench:` → `chore` | `:books:` → `docs`
- `:art:` → `style` | `:rocket:` → `perf` | `:construction_worker:` → `ci`
- `:building_construction:` → `build` | `:white_check_mark:` → `test`
- `:pushpin:` → `revert`

Validated by: `^((:pushpin:|:hammer:|:sparkles:|:adhesive_bandage:|:wrench:|:books:|:art:|:rocket:|:construction_worker:|:building_construction:|:white_check_mark:)\s)?(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\([\w\-\.]+\))?(!)?: ([\w \-]+)([\s\S]*)`
```

Se o repositório não tiver `AGENTS.md`, crie um com o conteúdo acima.

| Repositório | Descrição |
|-------------|-----------|
| sb-core | Core, DOM e Event modules (monorepo) |
| sb-reactive | Programação reativa independente |
| sb-module-router | Gerenciamento de rotas |
| sb-module-notify | Sistema de notificações |
| sb-module-crypto | Utilitários criptográficos |
| create-simplybuilder | Scaffolding de projetos |
| architecture | Repositório atual de documentação arquitetural |

---

*Made with love from dev to dev — Jamil Services*
