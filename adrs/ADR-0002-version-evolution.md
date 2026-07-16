# ADR-0002 — Evolução Arquitetural: Eras v0 e v1

- **Status:** Accepted
- **Data:** 2024-03-21
- **Decisores:** @jamilservices
- **Relacionados:** ADR-0001, ADR-0003

---

## Contexto

O sb-core foi desenvolvido em ciclos iterativos que resultaram em duas grandes eras arquiteturais. É importante distinguir dois versionamentos independentes:

- **Monorepo (GitHub tags):** v0.0.3 até v0.0.12 — versão do repositório como um todo.
- **Módulos individuais (npm):** Cada módulo tem seu próprio versionamento semântico independente.

### Versões npm por módulo

| Módulo | npm | Versões |
|--------|-----|---------|
| CoreModule | `@jamilservices/sb-core-module` | 1.0.2 → 1.0.8 → **1.1.0** |
| DomModule | `@jamilservices/sb-core-dom-module` | 1.0.2 → 1.0.8 → **1.1.0** |
| EventModule | `@jamilservices/sb-core-event-module` | 1.0.1 → 1.0.2 → **1.0.3** |

## Decisão

Registrar como **eras arquiteturais** (não atreladas a um número de versão específico):

### Era 0 — Estruturação e Criação do Object Base

**Período:** Releases iniciais até março de 2024.

**Foco:** Estabelecer o core pattern de transformação JSObject → HTML estruturado.

**Realizações:**

1. **Criação do SimplyBuilder Object** — Estrutura de dados que descreve elementos HTML como objetos JavaScript (ElementStruct).
2. **DomModule** — Implementação do `createFromStruct`, `createHTMLElement`, `createSVGElement`, sistema de store para elementos, remoção recursiva com cleanup.
3. **EventModule** — Sistema de registro de ações nomeadas, armazenamento de listeners com `listener="true"`, remoção seletiva por eventId.
4. **CoreModule** — Integração inicial dos dois módulos via `domModuleExtends`.
5. **Store pattern** — `ElementRefStore` para lookup de elementos por chave (data-state).
6. **Shadow DOM** — Suporte a shadow roots com configuração open/closed e estilos via CSSStyleSheet.

**Marcos por tag do monorepo:**
- v0.0.3: Estrutura inicial de diretórios, testes, rollup config (npm modules em 1.0.2 / 1.0.1)
- v0.0.4: eventRegister/eventUnregister no CoreModule
- v0.0.5–7: Refinamentos no DOM module, shadow DOM
- v0.0.8: Duplicate prevention no store, freeze de métodos
- v0.0.9–12: Correções, CHANGELOG, estabilização (npm modules evoluíram até 1.0.8 / 1.0.2)

### Era 1 — Aperfeiçoamento de Performance, API e Correções

**Foco:** Performance, API hardening, correção de problemas de integração.

**Realizações:**

1. **Object.freeze em singletons** — Todos os módulos exportam objetos congelados imutáveis (CoreModule, DomModule, EventModule).
2. **Zero dependências** — Remoção de qualquer dependência externa de runtime.
3. **Bridge pattern maduro** — `domModuleExtends` com validação de versão (`validVersionSupport`).
4. **Rollup + Terser** — Build profissional com minificação, múltiplos formatos (ESM, CJS, UMD).
5. **Placeholders em build time** — `ModuleLibName` / `ModuleLibVersion` substituídos via `@rollup/plugin-replace`.
6. **Shadow DOM refinado** — Suporte a ShadowConfigObject com `styles`.
7. **EventId por listener** — Identificação única de listeners para remoção seletiva.

**Marcos npm:** CoreModule e DomModule atingiram **1.1.0**; EventModule estabilizou em **1.0.3**.

## Justificativa

- **Era 0 foi necessária** para validar o conceito de "JSObject que vira HTML". Sem ela, o pattern não teria base para evoluir.
- **Era 1 consolidou** o pattern em produção, adicionando as camadas de segurança (imutabilidade, validação de versão, cleanup) que um sistema real exige.
- O versionamento do monorepo (tags 0.x) e dos módulos npm (1.x) são independentes porque refletem ciclos diferentes: o monorepo versiona a estrutura do repositório; o npm versiona a API do módulo.

## Consequências

### Positivas

- A separação em duas eras permite rastrear decisões de design ao longo do tempo.
- Cada era tem um foco claro: experimentação (0) → consolidação (1).

### Negativas

- A independência dos versionamentos (monorepo vs npm) pode causar confusão inicial em novos contribuidores.

## Impacto

- Todos os pacotes do sb-core
- Documentação e CHANGELOG
- Consumidores dos módulos npm

## Implementação

O sb-core v2 (monorepo reestruturado com namespace `@simplybuilder`) representa uma nova era arquitetural, construída sobre os aprendizados das eras 0 e 1, com TypeScript para type-checking, `audit/` como diretório de saída do compilador, e `lib/` como diretório de distribuição final.

## Revisão

Esta ADR deve ser atualizada quando uma nova era arquitetural do sb-core for identificada.

## Histórico

| Data       | Alteração                    |
|------------|------------------------------|
| 2024-03-21 | ADR criada                   |
| 2026-07-12 | Registro retrospectivo       |

---

