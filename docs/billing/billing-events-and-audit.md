# Billing Events and Audit

## Objetivo

Definir como eventos financeiros devem ser registrados e auditados.

## Eventos auditaveis

- customer criado/alterado;
- assinatura criada;
- assinatura alterada;
- assinatura cancelada;
- invoice paga;
- invoice falhou;
- trial iniciado;
- trial encerrando;
- plano alterado;
- entitlement concedido;
- entitlement removido;
- acesso manual concedido;
- reembolso;
- disputa;
- falha de webhook.

## Registro minimo

Eventos de billing devem registrar:

- tenant;
- customer id Stripe;
- subscription id;
- event id;
- tipo de evento;
- timestamp;
- origem;
- status;
- resultado;
- erro quando houver.

## Observabilidade

Devem existir alertas para:

- falha recorrente de webhook;
- divergencia entre estado local e Stripe;
- falha em aplicar entitlement;
- volume anormal de falhas de pagamento;
- erro em checkout.

## Reconciliacao

Produtos devem ter estrategia para reconciliar estado local com Stripe quando houver falha, evento perdido ou inconsistencia.

