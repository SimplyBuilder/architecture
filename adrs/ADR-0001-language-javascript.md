# ADR-0001 — JavaScript Puro como Linguagem de Implementação

- **Status:** Accepted
- **Data:** 2024-03-21
- **Decisores:** @jamilservices
- **Relacionados:** ADR-0002, ADR-0003, ADR-0004

---

## Contexto

O ecossistema SimplyBuilder tem como objetivo construir interfaces web utilizando a API nativa do browser. Durante a fase inicial de desenvolvimento, avaliou-se se as bibliotecas deveriam ser escritas em JavaScript puro ou TypeScript.

Fatores considerados:

- O produto final é JavaScript executando no navegador — qualquer camada de abstração entre o código e o runtime é overhead.
- O público-alvo inclui desde desenvolvedores que usam bundlers modernos até aqueles que importam via CDN com `<script>` tag.
- A adoção de TypeScript em tempo de desenvolvimento poderia trazer conforto ao desenvolvedor, mas o custo da transpilação e geração de declaration files impactaria a experiência de consumo.

## Decisão

**Escrever todos os módulos em JavaScript puro (ECMAScript), sem transpiladores, sem TypeScript em runtime.**

Pontos específicos da decisão:

1. **Código fonte em JavaScript**, utilizando módulos ES (ESM) como formato nativo.
2. **JSDoc como camada de tipos** — documentação inline que IDEs e editors consomem sem necessidade de compilação.
3. **TypeScript usado exclusivamente para type-checking em desenvolvimento** (`tsc --noEmit`), nunca para geração de código.
4. **Build realizado com Rollup + Terser** para gerar artefatos ESM e CommonJS, sem depender do compilador TypeScript para transformação de código.

## Justificativa

- **Performance**: JavaScript puro executa sem etapa de transpilação. O que você escreve é o que executa.
- **Simplicidade**: Sem tsconfig.json complexo, sem declaration files em runtime, sem `tsc` no pipeline de produção.
- **CDN-first**: Módulos podem ser carregados diretamente via `<script type="module">` sem necessidade de bundler.
- **Foco no produto final**: Evitar "conforto para desenvolvimento" em favor de "processamento performático". Cada camada de abstração adicionada durante o desenvolvimento é paga pelo usuário em tempo de execução.
- **Evolução posterior**: TypeScript foi adotado posteriormente em sb-core v2 para type-checking e geração de declaration files, mas o princípio se mantém — o código runtime continua sendo JavaScript puro.

## Consequências

### Positivas

- Zero dependência de runtime — módulos funcionam em qualquer ambiente que suporte ES2020.
- Bundle menor — sem polyfills ou helper functions gerados pelo compilador TS.
- Curva de aprendizado reduzida — qualquer desenvolvedor JavaScript pode contribuir.

### Negativas

- Perda da segurança de tipos em tempo de desenvolvimento (mitigada por JSDoc e posteriormente por TypeScript com `--noEmit`).
- Declaration files precisam ser gerados externamente quando necessário.

## Impacto

- Todos os módulos do ecossistema SimplyBuilder (core, dom, event, reactive, router, notify, crypto, etc.)
- Pipeline de build
- Experiência do desenvolvedor contribuindo para o projeto

## Implementação

O código fonte permanece em JavaScript (.js) ou TypeScript (.ts) com `tsc --noEmit` apenas para verificação. O build usa rollup diretamente sobre o JS, ignorando o compilador TypeScript para produção.

## Revisão

Esta decisão deve ser reavaliada se:

- O ecossistema JavaScript evoluir para exigir tipos em runtime (ex: decorators TC39).
- A adoção de TypeScript nativo se tornar um requisito explícito da comunidade.

## Histórico

| Data       | Alteração        |
|------------|------------------|
| 2024-03-21 | ADR criada       |
| 2026-07-12 | Registro retrospectivo |

---

