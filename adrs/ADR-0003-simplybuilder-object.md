# ADR-0003 — SimplyBuilder Object: Transformação JSObject → HTML Estruturado

- **Status:** Accepted
- **Data:** 2024-03-21
- **Decisores:** @jamilservices
- **Relacionados:** ADR-0001, ADR-0002

---

## Contexto

A construção de interfaces web dinâmicas geralmente envolve uma escolha entre:
- **Imperativo puro**: `document.createElement`, `element.setAttribute`, `element.appendChild` — verboso, propenso a erros.
- **Templates JSX/HTML**: React, Vue, Svelte — dependem de transpilação, compiladores, ou runtime de template.
- **String interpolation**: `${}<div>${content}</div>` — inseguro (XSS), sem tipagem.

O SimplyBuilder propõe uma alternativa: descrever a árvore DOM como um **objeto JavaScript puro** (SimplyBuilder Object) e transformá-lo em HTML por meio de uma função de renderização determinística, sem transpilação, sem template engine, sem virtual DOM.

## Decisão

Adotar o **SimplyBuilder Object** como o padrão único para construção de interfaces no ecossistema. Um SimplyBuilder Object é uma estrutura de dados (ElementStruct) que descreve um elemento HTML de forma declarativa:

```typescript
interface ElementStruct {
  element: string;                          // Tag name (ex: 'div', 'button', 'section')
  type?: string;                            // 'svg' para elementos SVG
  attr?: Record<string, string>;            // Atributos HTML
  attrNS?: Record<string, string>;          // Atributos com namespace (SVG)
  dataset?: Record<string, string>;         // dataset (data-*). Se contém 'state', registra no store
  text?: string;                            // textContent
  html?: string;                            // innerHTML
  shadow?: ShadowConfig;                    // Shadow DOM (string 'open'/'closed' ou objeto com styles)
  event?: EventStruct;                      // Event binding declarativo
  children?: ElementStruct[];               // Filhos recursivos
}
```

A transformação segue o pipeline:

```
SimplyBuilder Object (ElementStruct)
        ↓
createFromStruct(struct)
        ↓
createHTMLElement / createSVGElement
        ↓
applyAttributes (attr, attrNS, dataset)
        ↓
createEventElement (se EventModule estiver registrado)
        ↓
Recursão para children[]
        ↓
Elemento HTML real no DOM
```

### Princípios do SimplyBuilder Object

1. **Determinístico**: Mesmo struct sempre produz o mesmo DOM.
2. **Composicional**: Qualquer struct pode conter outros structs via `children`.
3. **Auto-suficiente**: `element` é o único campo obrigatório. Todos os outros são opcionais.
4. **Extensível**: O struct pode receber novos campos sem quebrar consumidores existentes (ex: `event` só é processado se EventModule estiver presente).
5. **Sem estado global**: O struct é um JSON. Não carrega estado, não tem métodos, não tem side effects.

### Exemplo

```js
// SimplyBuilder Object
const struct = {
  element: 'section',
  dataset: { state: 'main' },
  children: [
    { element: 'h1', text: 'Título' },
    {
      element: 'button',
      text: 'Clique aqui',
      attr: { class: 'primary' },
      event: { type: 'click', action: 'handleClick' },
    },
  ],
};

// → Transformado em:
// <section data-state="main">
//   <h1>Título</h1>
//   <button class="primary" listener="true">Clique aqui</button>
// </section>
```

### Store Pattern

Quando um dataset contém `state`, o elemento é automaticamente registrado no `ElementRefStore`:

```js
{ element: 'div', dataset: { state: 'myId' } }
// → ElementRefStore['myId'] = <div>
// → getElementFromStore('myId') recupera o elemento
```

Isso elimina a necessidade de `document.querySelector` ou refs manuais.

### Event Bridge Pattern

Eventos são ligados opcionalmente via bridge:

```js
{
  element: 'button',
  event: { type: 'click', action: 'handleClick' },
}
```

Se `EventModule` foi registrado via `domModuleExtends()`, o `createEventElement` lê a action de `EventActions` e chama `addEventToStore`. Caso contrário, o evento é ignorado silenciosamente — sem erro, sem warning.

## Justificativa

- **Simplicidade**: Um objeto JavaScript descreve a interface. Não há JSX para aprender, não há template engine, não há string concatenation.
- **Performance**: Sem virtual DOM, sem diffing, sem reconciliação. O struct vira DOM diretamente. O custo é O(n) onde n é o número de elementos.
- **Segurança**: Sem interpolação de strings. O textContent é setado via propriedade DOM, não via innerHTML (a menos que `html` seja explicitamente usado).
- **Portabilidade**: O struct é JSON serializável. Pode vir de uma API, de um arquivo, ou ser montado em runtime.
- **Testabilidade**: Testar o struct é testar a interface. `createFromStruct(struct)` produz um elemento que pode ser verificado com `expect(el.textContent).toBe('...')`.

## Consequências

### Positivas

- Interface declarativa zero-dependency.
- Separação clara entre dados (struct) e apresentação (DOM).
- Store pattern elimina buscas manuais no DOM.
- Composição natural via `children` aninhados.
- Fácil de estender com novos tipos de elemento ou comportamento.

### Negativas

- Estruturas muito grandes podem ser verbosas (mitigado por composição e factories).
- Sem virtual DOM, cada `createFromStruct` cria novos elementos — não há reuso automático (mitigado pelo store pattern e remoção seletiva).

## Impacto

- DomModule (core pattern implementation)
- EventModule (event bridge)
- CoreModule (integração)
- Todos os consumidores dos módulos SimplyBuilder

## Implementação

A implementação de referência está em `packages/dom/src/struct.ts` (função `createFromStruct`) e `packages/dom/src/types.ts` (interface `ElementStruct`). O store está em `packages/dom/src/store.ts`. O event bridge está em `packages/dom/src/extension.ts` e `packages/dom/src/struct.ts` (função `createEventElement`).

## Revisão

Esta decisão deve ser reavaliada se:
- O ecossistema SimplyBuilder adotar um modelo de componentes com estado interno que exija reconciliação.
- Novos padrões web (ex: declarative shadow DOM) tornarem partes do struct obsoletas.

## Histórico

| Data       | Alteração                  |
|------------|----------------------------|
| 2024-03-21 | ADR criada                 |
| 2026-07-12 | Registro retrospectivo     |

---

