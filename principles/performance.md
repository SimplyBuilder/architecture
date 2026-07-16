# Performance

## Declaração

> **Módulos devem ser leves, sem dependências externas, e entregues em formatos que permitam ao bundler remover código não utilizado. O custo de incluir um módulo deve ser o mínimo possível para a funcionalidade que ele entrega.**

## Motivação

Performance web é um requisito funcional, não um extra. Cada quilobyte de JavaScript impacta tempo de carregamento, parse e execução. Em um ecossistema modular onde o desenvolvedor escolhe quais módulos usar, cada módulo individual deve ser o mais leve possível — e o custo de integrar múltiplos módulos deve ser a soma, não o produto, dos seus tamanhos.

## Aplicações Práticas

### 1. Zero Dependências Externas

Nenhum módulo runtime do SimplyBuilder depende de pacotes npm de terceiros:

```
@simplybuilder/core       → dependencies: {}
@simplybuilder/core-dom   → dependencies: {}
@simplybuilder/core-event → dependencies: {}
@simplybuilder/sb-reactive → dependencies: {}
```

**Por quê?** Cada dependência externa é um risco de segurança, um aumento de bundle e uma fonte potencial de breaking changes. Dependências *de desenvolvimento* (rollup, terser, vitest, typescript) são aceitáveis porque não vão para o artefato final.

### 2. Build com Múltiplos Formatos

Cada pacote é compilado em três formatos distintos:

| Formato | Extensão | Uso |
|---------|----------|-----|
| ESM (unminified) | `.esm.mjs` | Bundlers modernos (vite, webpack, rollup) — tree-shaking nativo |
| ESM (minified) | `.esm.min.mjs` | Produção com bundlers |
| CommonJS (minified) | `.commonjs.min.cjs` | Node.js / require() |
| CommonJS (unminified) | `.commonjs.cjs` | Debug em Node.js |
| Internal (ESM) | `.js` | Consumo entre pacotes do monorepo (não publicado) |

**Por quê?** Cada formato atende a um caso de uso sem forçar o desenvolvedor a pagar por funcionalidades que não precisa. Bundlers modernos fazem tree-shaking no ESM; Node.js legacy usa CJS.

### 3. ES2020 como Target

TypeScript compila para ES2020:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ES2020"
  }
}
```

**Por quê?** Transpilar para versões muito antigas (ES5) gera código verboso e polyfills desnecessários. ES2020 é suportado por todos navegadores modernos e Node.js 18+. O bundler (rollup) lida com a compatibilidade final.

### 4. Minificação com Terser

Rollup aplica terser nos artefatos de produção:

```js
terser({
  module: true,
  compress: { drop_console: ['log', 'info'] },
  ecma: 2020,
})
```

**Por quê?** Minificação reduz tamanho do arquivo em 60-70%. A configuração `drop_console` remove logs acidentais sem o desenvolvedor precisar configurar nada.

### 5. Substituição em Build Time

Variáveis como nome e versão são injetadas em build, não em runtime:

```js
// Código fonte
const name = "ModuleLibName";   // placeholders
const version = "ModuleLibVersion";

// Rollup substitui em build:
replace({
  'ModuleLibName': 'SBCore',
  'ModuleLibVersion': '2.0.0'
})
```

**Por quê?** Strings fixas em runtime são desnecessárias. A substituição em build time permite que o bundler remova código morto (se a string não for usada, ela desaparece).

### 6. Frozen Singletons sem Prototype

```js
const CoreModule = Object.freeze({ ... });
```

**Por quê?** Objetos congelados têm desempenho de acesso previsível e não permitem extensão acidental. Sem prototype chain, a resolução de propriedades é mais rápida.

## O Que a Performance Não Significa

- **Não significa** escrever código ilegível para ganhar nanossegundos. Performance é uma restrição de *entrega*, não de *desenvolvimento*.
- **Não significa** evitar abstrações que melhoram manutenibilidade. Uma abstração que elimina bugs repetitivos pode valer alguns bytes.
- **Não significa** que todos os bytes são iguais. O custo de um bloco de código que executa sempre é maior que o de um bloco raramente executado.

## Métricas de Referência

| Pacote | ESM (min) | CJS (min) | Dependências |
|--------|-----------|-----------|--------------|
| `@simplybuilder/core-dom` | ~5 KB | ~6 KB | 0 |
| `@simplybuilder/core-event` | ~2 KB | ~2 KB | 0 |
| `@simplybuilder/core` (core + dom + event) | ~6 KB | ~6 KB | 0 |

*Nota: Tamanhos aproximados. Verifique o bundle atual com ferramentas de análise.*

## Trade-offs

| Ponto | Decisão |
|-------|---------|
| Zero dependências vs reuso de código | Preferir zero dependências. Código compartilhado é duplicado ou extraído como pacote interno de dev. |
| ES2020 vs ES5 compatibility | Preferir ES2020. Compatibilidade com navegadores antigos é responsabilidade do bundler do consumidor. |
| Múltiplos formatos vs manutenção | Preferir múltiplos formatos. O custo de gerar os formatos é do CI, não do desenvolvedor. |
| Build-time replace vs runtime constants | Preferir build-time. Remove overhead de runtime e permite melhor tree-shaking. |
