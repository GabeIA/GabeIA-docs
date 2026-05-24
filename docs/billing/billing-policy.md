# Billing Policy

## Nota de autoridade

Este documento explica a politica de billing. A decisao governante esta registrada na [ADR 0016](../../adr/0016-billing-subscriptions-and-entitlements.md).

Em caso de conflito, a ADR 0016 tem prioridade.

## Regra central

Produtos SaaS do Gabe IA devem usar Stripe Billing e tratar billing como dominio critico de produto.

## Componentes obrigatorios

Todo produto com monetizacao deve definir:

- planos;
- precos;
- intervalos de cobranca;
- trials;
- upgrades;
- downgrades;
- cancelamentos;
- falhas de pagamento;
- invoices;
- entitlements;
- auditoria;
- suporte operacional.

## Aprovacao humana

Exige aprovacao humana:

- criar plano novo;
- alterar preco;
- alterar trial;
- alterar regra de cancelamento;
- alterar acesso pago;
- conceder acesso manual;
- reembolsar;
- alterar regra financeira.

## Fluxos criticos

Devem ter testes e observabilidade:

- checkout;
- assinatura criada;
- pagamento confirmado;
- pagamento falhou;
- plano alterado;
- assinatura cancelada;
- trial encerrando;
- webhook falhou;
- entitlement aplicado/removido.

