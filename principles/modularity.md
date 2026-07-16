# Modularidade

## Declaração

> **Cada módulo é independente, auto-suficiente e pode ser usado isoladamente. A integração entre módulos é opcional e explícita, nunca implícita ou forçada.**

## Motivação

Aplicações web modernas têm necessidades variadas. Um desenvolvedor pode precisar apenas de manipulação DOM sem event binding, ou apenas de eventos sem DOM. Impor dependências desnecessárias aumenta o bundle, o tempo de carregamento e a complexidade mental.

O SimplyBuilder resolve isso com módulos que funcionam sozinhos e se completam *quando o desenvolvedor decide*.

## Aplicações Práticas

### 1. Zero Dependência entre Módulos

Cada pacote npm tem `"dependencies": {}` vazio:

```json
{
  "name": "@simplybuilder/core-dom",
  "version": "2.0.0",
  "dependencies": {}
}
```

**Por quê?** Se o módulo A depende do módulo B, instalar A força a instalação de B. Com zero dependências, o desenvolvedor escolhe exatamente o que quer.

### 2. Bridge Pattern para Integração Opcional

Quando dois módulos precisam se comunicar, usam um bridge explícito:

```js
// DomModule define o hook de extensão
import { domModuleExtends } from '@simplybuilder/core-dom';
domModuleExtends(EventModule);
// A partir daqui, createFromStruct processa eventos

// Sem o bridge, createFromStruct funciona — mas sem event binding
import { createFromStruct } from '@simplybuilder/core-dom';
createFromStruct({ struct: { element: 'button', event: {...} } });
// → cria o botão, mas ignora event (sem erro, sem warning)
```

**Por quê?** O bridge torna a integração visível no código. Nada acontece por mágica. Se o EventModule não for passado, o DOM module simplesmente não processa eventos — sem quebrar, sem lançar exceção.

### 3. Versionamento na Extensão

O bridge valida versão em runtime:

```js
// extensions.ts
const allow = { SBCoreEvent: { major: 2 } };

function validVersionSupport(data) {
  // Rejeita se major for inferior ao esperado
  if (constraint.major > arrVersion[0]) return false;
  return true;
}
```

**Por quê?** Se um módulo antigo tentar se integrar com um módulo novo, a incompatibilidade é detectada no carregamento — não em execução.

### 4. Monorepo como Conveniência, não Acoplamento

Múltiplos módulos no mesmo repositório (ex: `sb-core` com `packages/core`, `dom`, `event`) não implica dependência entre eles:

```
sb-core/
├── packages/
│   ├── core/     # → @simplybuilder/core
│   ├── dom/      # → @simplybuilder/core-dom  (independente)
│   └── event/    # → @simplybuilder/core-event (independente)
```

Cada pacote publica seu próprio artefato npm. O monorepo é apenas *organizacional*.

**Por quê?** Facilita desenvolvimento coordenado (commits atômicos, CI unificada) sem sacrificar a independência dos artefatos finais.

## O Que a Modularidade Não Significa

- **Não significa** que módulos não podem se relacionar. Eles podem — mas a relação deve ser *opt-in*.
- **Não significa** evitar monorepos. Monorepos são bem-vindos como ferramenta de desenvolvimento.
- **Não significa** duplicação de código. Padrões compartilhados podem existir como pacotes internos ou devDependencies.

## Trade-offs

| Ponto | Decisão |
|-------|---------|
| Bridge explícito vs integração automática | Preferir bridge explícito. Integração automática esconde dependências e quebra sem aviso. |
| Zero dependências vs código compartilhado | Preferir zero dependências. Código compartilhado entre módulos deve ser duplicado ou extraído para um pacote interno de desenvolvimento. |
| Monorepo vs repositórios separados | Ambos são válidos. A escolha é organizacional, não arquitetural. O importante é que cada pacote seja independente no artefato final. |
| Version validation vs confiar no semver | Preferir validação em runtime como camada extra de segurança. Semver é um contrato; runtime é a aplicação do contrato. |
