# Simplicidade

## Declaração

> **Cada módulo deve expor a API mínima necessária para sua função, sem abstrações desnecessárias, camadas ocultas ou configurações implícitas.**

## Motivação

A complexidade acidental é a maior fonte de bugs e barreiras de adoção em bibliotecas JavaScript. O SimplyBuilder existe para *simplificar* o desenvolvimento web — logo, suas bibliotecas devem ser o mais simples possível, mas não mais simples que isso.

## Aplicações Práticas

### 1. Singleton como Entry Point Único

Cada módulo expõe um frozen singleton que agrupa todas as capacidades daquele módulo:

```js
// ✅ Correto: entry point único e explícito
import { CoreModule } from '@simplybuilder/core';
CoreModule.createFromStruct({...});
CoreModule.eventRegister('click', handler);

// ❌ Evitar: múltiplos named exports soltos
import { createFromStruct, eventRegister } from '@simplybuilder/core';
```

**Por quê?** O singleton nomeia o contexto. O leitor sabe imediatamente de onde vem cada função. Não há dúvida sobre escopo ou procedência.

### 2. Object.freeze() como Contrato

Módulos usam `Object.freeze()` para tornar o singleton imutável:

```js
const CoreModule = Object.freeze({
  name, version,
  createFromStruct, removeElement,
  eventRegister, eventUnregister,
});
```

**Por quê?** O consumidor não pode sobrescrever métodos por acidente. O contrato da API é fixo. Isso elimina uma classe inteira de bugs em runtime.

### 3. Zero Configuração Inicial

Módulos funcionam *out of the box* sem setup:

```js
// ✅ Correto: importou, já pode usar
import { DomModule } from '@simplybuilder/core-dom';
DomModule.createFromStruct({ struct: { element: 'button' } });

// ❌ Evitar: configurar provider, registrar plugin, chamar init()
```

**Por quê?** Todo setup inicial é complexidade que o usuário paga sem benefício imediato. Adie configurações para quando forem realmente necessárias (ex: `domModuleExtends(opcional)`).

### 4. Código Explícito > Mágica

Comportamentos devem ser óbvios pela leitura do código:

```js
// ✅ Explícito: o dataset state="myId" registra no store
<div dataset-state="myId"></div>
DomModule.getElementFromStore('myId'); // → elemento

// ❌ Evitar: inferência implícita, proxies, getters/setters escondidos
```

**Por quê?** O que é explícito se depura. O que é mágico se esconde.

## O Que a Simplicidade Não Significa

- **Não significa** ausência de recursos. Um módulo pode ser completo e ainda assim simples.
- **Não significa** código mínimo. Simplicidade é sobre clareza, não sobre quantidade de linhas.
- **Não significa** evitar patterns consagrados. Bridge pattern, singleton e factory são bem-vindos quando tornam o sistema mais previsível.

## Trade-offs

| Ponto | Decisão |
|-------|---------|
| Entry point único vs named exports | Preferir singleton. Named exports são aceitáveis em módulos internos ou quando o módulo tem função única bem definida. |
| Imutabilidade vs extensibilidade | Preferir imutável (`Object.freeze`). Extensibilidade é resolvida com bridge pattern (`domModuleExtends`). |
| Zero config vs flexibilidade | Preferir zero config. Flexibilidade adicional é adicionada via parâmetros opcionais, não via setup obrigatório. |
