# ADRs (Architecture Decision Records)

ADRs são registros permanentes de decisões arquiteturais já tomadas no ecossistema SimplyBuilder. Diferente de RFCs (que são propostas em discussão), uma ADR documenta o que foi decidido, por que foi decidido, e quais as consequências.

## Ciclo de Vida

```
Proposta (RFC) → Aceita → ADR criada → Active
                                        → Superseded (substituída por nova ADR)
                                        → Deprecated (decisão revertida)
```

| Status | Significado |
|--------|-------------|
| **Active** | Decisão vigente |
| **Superseded** | Substituída por uma ADR mais recente |
| **Deprecated** | Decisão revertida ou não mais aplicável |

## Relação com RFCs

- Uma RFC **Accepted** gera uma ou mais ADRs.
- Uma ADR pode existir sem RFC se a decisão for simples ou emergencial (mas isso é exceção).
- Uma ADR pode **superseded** outra ADR, substituindo a decisão anterior.

## Quando Criar uma ADR

- Tecnologias, frameworks ou linguagens escolhidas
- Estrutura de pacotes ou módulos
- Padrões de código ou design patterns adotados
- Formatos de dados ou contratos de API
- Qualquer decisão com impacto duradouro

## Numeração

As ADRs seguem numeração sequencial sem gaps. Exemplos:

- `ADR-0001-language-javascript.md`
- `ADR-0002-core-structure.md`
- `ADR-0003-object-structure.md`

## Documentos Relacionados

- [Princípios](../principles/README.md) — base que justifica as decisões
- [RFCs](../rfcs/README.md) — propostas que originaram as ADRs
