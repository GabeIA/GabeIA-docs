# Testing Strategy

Governed by [ADR 0021](../../adr/0021-testing-and-quality-strategy.md).

A estrategia oficial usa testes em camadas: unitarios, integracao, contrato, E2E, acessibilidade, seguranca, performance e smoke tests.

## Regra central

Toda mudanca deve trazer evidencia de qualidade proporcional ao risco.

## Ferramentas

- Vitest ou Jest.
- Playwright.
- Supertest para APIs NestJS.
- Pact ou alternativa aprovada para contratos.
