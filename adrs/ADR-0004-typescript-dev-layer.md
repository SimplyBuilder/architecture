# ADR-0004 — TypeScript como Camada de Desenvolvimento

- **Status:** Accepted
- **Data:** 2024-03-21
- **Decisores:** @jamilservices
- **Relacionados:** ADR-0001, ADR-0002

---

## Contexto

A ADR-0001 estabeleceu que o ecossistema SimplyBuilder seria escrito em **JavaScript puro**, sem transpiladores, mantendo o código o mais próximo possível do runtime. Essa decisão permanece válida para o código entregue ao usuário — os artefatos publicados no npm e servidos via CDN são JavaScript puro.

Com o sb-core v2, no entanto, o TypeScript foi adotado como **ferramenta de desenvolvimento**, não como linguagem de runtime. O objetivo é capturar os benefícios do type-checking estático e da geração de declaration files sem violar o princípio fundamental de que o produto final é JavaScript puro.

Essa evolução gerou dois artefatos novos no pipeline:

- **`tsconfig-audit.json`**: compila TypeScript para JavaScript em `audit/`, aplicando type-checking completo.
- **`tsconfig-types.json`**: gera declaration files (`.d.ts`) para `lib/`, permitindo que consumidores TypeScript tenham tipagem sem depender do compilador TS em runtime.

Além disso, o diretório `audit/` passou a fazer parte do fluxo de desenvolvimento, exigindo documentação sobre seu propósito e significado.

## Decisão

Adotar TypeScript como **camada de desenvolvimento exclusivamente**, com as seguintes características:

### Pipeline de Build

```
src/*.ts
    ↓
tsc -p tsconfig-audit.json    (type-checking + transpilação → ES2020)
    ↓
audit/*.js                     (JavaScript verificado e aprovado)
    ↓
rollup -c rollup.config.js     (bundling + minificação)
    ↓
lib/*.{mjs,cjs,js}             (artefatos finais publicados)
```

Paralelamente:

```
src/*.ts
    ↓
tsc -p tsconfig-types.json     (declaration-only)
    ↓
lib/*.d.ts                     (tipos para consumidores TS)
```

O Rollup nunca consome `.ts` diretamente. Ele sempre opera sobre o JavaScript verificado em `audit/`. O TypeScript nunca aparece no runtime.

Para builds CDN, o Rollup utiliza `@rollup/plugin-node-resolve` para resolver e inlineizar dependências internas (`@simplybuilder/core-dom`, `@simplybuilder/core-event`) em um único bundle autocontido — sem imports externos no artefato final.

### Geração de Declaration Files

O `tsconfig-types.json` gera arquivos `.d.ts` com as seguintes características:

| Aspecto | Detalhe |
|---------|---------|
| **Config** | `declaration: true`, `emitDeclarationOnly: true`, `outDir` + `declarationDir` |
| **Formato** | ESM padrão — cada `.ts` gera um `.d.ts` correspondente (sem `declare module` ou `outFile`) |
| **Imports** | Usam **package names** entre pacotes do monorepo (`@simplybuilder/core-dom`), não caminhos relativos |
| **Barrel files** | Arquivos como `core-dom.ts`, `core-event.ts`, `sb-core.ts` re-exportam com `export` (valores + tipos), não `export type` |
| **Resolução** | O `package.json` de cada pacote lista os pacotes importados como `dependencies` (não `devDependencies`), garantindo resolução de tipos para consumidores npm |

### Entrega em Dois Modos

O ecossistema entrega o mesmo código-fonte de duas formas, dependendo do canal:

| Canal | Conteúdo | Requisitos |
|-------|----------|------------|
| **npm** | JS bundle + `lib/*.d.ts` | Consumidor usa package manager que resolve `dependencies` |
| **CDN** | `<script>` tag com bundle único autocontido | **Apenas JavaScript puro** — sem `.d.ts`, sem imports externos |

A ADR-0001 (JavaScript puro) permanece inalterada: o código entregue ao runtime é sempre JS.
O `.d.ts` é exclusivo para consumidores via npm, nunca servido via CDN.

### JS-Proximal TypeScript

Para manter a proximidade semântica com JavaScript, o uso de TypeScript no ecossistema SimplyBuilder segue regras rigorosas:

**Permitido:**
- `interface` — definição de contratos de dados
- `type` — unions, intersections, utilitários
- Union types literais (`'open' | 'closed'`)
- Generics básicos (`<T>`, `<T extends U>`)
- Optional properties (`prop?: type`)
- Readonly properties (`readonly prop: type`)
- Type assertions apenas quando absolutamente necessário (`as`)

**Proibido:**
- `enum` — substituir por union types (`'a' | 'b'`)
- Decorators (`@decorator`) — não fazem parte do TC39 estável
- Parameter properties (`constructor(public x: number)`)
- `namespace` / `module` — usar ESM nativo
- `abstract class` — preferir interfaces + composição
- `as const` assertions em runtime (ok apenas para type inference)
- Experimental decorators ou qualquer feature `@experimental` do TS

O código `.ts` deve parecer JavaScript com tipos, não uma linguagem diferente. Se uma construção TS não tem equivalente direto em JS semântico, ela está provavelmente proibida.

### O Diretório `audit/`

O diretório `audit/` é o output da compilação TypeScript com type-checking:

| Aspecto | Detalhe |
|---------|---------|
| **Conteúdo** | JavaScript ES2020 puro, semanticamente equivalente ao `.ts` original |
| **Propósito** | Auditoria do compilador — prova de que o código passou pelo type-checking |
| **Publicação** | **Não publicado** no npm (`audit/` não está em `"files"` do `package.json`) |
| **Pipeline** | Input intermediário entre `tsc` e Rollup |
| **Consumo** | Apenas o Rollup lê de `audit/`; consumidores finais nunca acessam |

O nome "audit" reflete sua função: é onde o TypeScript deposita o JavaScript **auditado** — verificado, aprovado e pronto para bundling. Se está em `audit/`, está type-safe.

## Justificativa

- **Type safety sem custo de runtime**: O type-checking acontece em tempo de compilação. O usuário final nunca executa o compilador TS.
- **Declaration files para consumidores**: Módulos publicam `.d.ts` sem depender de `tsc` para consumi-los. Qualquer bundler ou editor que leia `"types"` no `package.json` terá tipagem.
- **Proximidade com JavaScript**: As regras JS-proximal garantem que o código `.ts` seja legível por qualquer desenvolvedor JavaScript. Não há "surpresa" ao abrir um arquivo.
- **Pipeline claro**: A separação entre `audit/` (JS verificado) e `lib/` (declarations + bundles) evita confusão entre o que é artefato intermediário e o que é publicado.
- **Transparência**: O diretório `audit/` torna explícito o que o compilador produziu. Qualquer diferença entre o `.ts` e o `.js` gerado é visível e auditável.

## Consequências

### Positivas

- Type-checking em CI detecta erros antes do bundle final.
- Declaration files públicos permitem integração com ecossistema TS sem forçar TS.
- O pipeline de dois passos separa responsabilidades: `tsc` verifica e transpila; Rollup otimiza e empacota.
- `audit/` serve como camada de debug — se o bundle final tem um erro, pode-se inspecionar o JS intermediário.

### Negativas

- Dois comandos `tsc` no build (`build:js` + `build:types`), aumentando o tempo de compilação.
- Manutenção de dois `tsconfig` paralelos exige cuidado para não divergirem.
- Desenvolvedores acostumados com TS "cheio" podem sentir as restrições JS-proximal como limitantes.

## Impacto

- Todos os módulos do ecossistema SimplyBuilder que adotarem TS para desenvolvimento
- Pipeline de build de cada módulo (deve seguir o padrão `audit/` + `lib/`)
- Consumidores dos pacotes (recebem `.d.ts` sem custo)
- ADR-0001 (complementada, não substituída)

## Implementação

A implementação de referência está em `sb-core-v2/packages/core/tsconfig-audit.json` e `sb-core-v2/packages/core/tsconfig-types.json`. A integração com Rollup (+ `@rollup/plugin-node-resolve` para builds CDN) está em `sb-core-v2/rollup.config.js`. O padrão deve ser replicado em novos módulos que optarem por TS.

## Revisão

Esta decisão deve ser reavaliada se:
- O TC39 estabilizar decorators ou outras features TS que hoje são proibidas.
- O custo de manutenção dos dois `tsconfig` superar os benefícios.
- O ecossistema SimplyBuilder adotar uma ferramenta de build que torne o pipeline de dois passos obsoleto.

## Histórico

| Data       | Alteração              |
|------------|------------------------|
| 2024-03-21 | ADR criada             |
| 2026-07-16 | Registro retrospectivo |
| 2026-07-17 | Adicionado: geração de declarations (outDir/package-name/barrel), entrega CDN vs npm, node-resolve no pipeline |

---
