# RFCs (Request for Comments)

RFCs são documentos de proposta que descrevem mudanças significativas no ecossistema SimplyBuilder. Elas existem para promover discussão aberta antes que decisões sejam tomadas e registradas como ADRs.

## Ciclo de Vida

```
Draft → Review → Accepted → (implementado via ADR)
                           → Rejected
                           → Superseded (substituída por outra RFC)
```

| Status | Significado |
|--------|-------------|
| **Draft** | Em elaboração pelo autor |
| **Review** | Aberta para discussão da comunidade |
| **Accepted** | Aprovada — deve ser implementada via ADR(s) |
| **Rejected** | Não aceita — motivos documentados |
| **Superseded** | Substituída por uma RFC mais recente |

## Quando Criar uma RFC

- Mudanças na API pública de qualquer módulo
- Novos módulos ou pacotes
- Alterações em formatos de dados ou contratos
- Mudanças que afetam mais de um repositório
- Qualquer decisão com impacto arquitetural significativo

## Como Propor

1. Escolha o próximo número sequencial (RFC-XXXX).
2. Copie o template de referência.
3. Preencha todas as seções.
4. Submeta como Draft para revisão inicial.

## Numeração

As RFCs seguem numeração sequencial sem gaps. Exemplos:

- `RFC-0001-project-vision.md`
- `RFC-0002-typescript-version.md`

## Documentos Relacionados

- [Princípios](../principles/README.md) — base para avaliar propostas
- [ADRs](../adrs/README.md) — decisões já tomadas que implementaram RFCs
