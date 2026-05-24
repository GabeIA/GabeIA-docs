# Webhook Policy

Governed by [ADR 0022](../../adr/0022-external-integrations-and-adapter-architecture.md).

Webhooks devem ser seguros, idempotentes e rastreaveis.

## Obrigatorio

- Validar assinatura quando disponivel.
- Responder rapidamente ao fornecedor.
- Separar recebimento de processamento.
- Registrar correlation id.
- Ter replay controlado.
- Evitar armazenar payload sensivel sem necessidade.
