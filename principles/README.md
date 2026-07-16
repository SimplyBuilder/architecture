# Princípios Arquiteturais

Os princípios são a base de todo o ecossistema **SimplyBuilder**. Eles definem valores fundamentais que orientam decisões técnicas, desde a escolha de dependências até o design de APIs públicas.

Diferente de RFCs (propostas em discussão) e ADRs (decisões já tomadas), os princípios são **imutáveis por definição**. Mudar um princípio significa reavaliar o propósito do projeto como um todo.

## Como os princípios se relacionam com os demais artefatos

```
Princípios (imutáveis)
    ↓ guiam
RFCs (propostas em discussão)
    ↓ aprovam
ADRs (decisões registradas)
    ↓ implementam
Código, Especificações (OpenSpec) e Documentação
```

## Princípios Fundamentais

| Princípio | Essência |
|-----------|----------|
| [Simplicidade](simplicity.md) | APIs mínimas, sem abstrações desnecessárias. Cada módulo expõe o necessário e nada mais. |
| [Modularidade](modularity.md) | Módulos independentes que se completam opcionalmente. Zero acoplamento forçado. |
| [Performance](performance.md) | Zero dependências externas. Build eficiente. Tree-shaking nativo. CDN-ready. |

## Diretrizes para Uso

1. **Toda decisão arquitetural deve ser justificada à luz de pelo menos um princípio.**
2. **Se uma decisão viola um princípio, ela precisa de uma RFC que proponha a exceção — e uma ADR que a registre.**
3. **Casos excepcionais são raros e devem ser documentados explicitamente.**
