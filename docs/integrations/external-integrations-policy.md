# External Integrations Policy

Governed by [ADR 0022](../../adr/0022-external-integrations-and-adapter-architecture.md).

Toda integracao externa deve passar por adapter explicito.

## Obrigatorio

- Contrato interno.
- Timeout.
- Retry seguro.
- Idempotencia.
- Observabilidade.
- Testes.
- Documentacao operacional.

SDKs externos nao devem aparecer na regra de negocio do dominio.
