# Test Data Policy

Governed by [ADR 0021](../../adr/0021-testing-and-quality-strategy.md).

Testes devem usar dados sinteticos, deterministas e isolados.

## Proibido

- Usar dados reais de clientes.
- Compartilhar dados sensiveis em fixtures.
- Criar teste dependente de estado externo instavel.

## Multi-tenancy

Testes que envolvem dados devem validar isolamento por tenant quando aplicavel.
