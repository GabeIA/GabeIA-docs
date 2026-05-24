# ADR 0016: Billing, subscriptions e entitlements SaaS

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA precisam monetizar com planos, assinaturas, trials, upgrades, downgrades, cancelamentos, invoices e controle de acesso por plano. A stack oficial define Stripe Billing como solucao obrigatoria de billing.

Billing nao e apenas pagamento. Billing afeta permissoes, acesso a funcionalidades, auditoria financeira, seguranca de webhooks, suporte, produto, dados e experiencia do usuario.

Sem politica de billing, agentes podem criar regras inconsistentes, liberar funcionalidades indevidamente, tratar webhooks sem idempotencia, perder eventos financeiros ou comprometer auditoria.

## Decisao

Todo produto SaaS desenvolvido pelo Gabe IA deve usar Stripe Billing como sistema oficial de billing.

Produtos devem modelar explicitamente:

- planos;
- precos;
- assinaturas;
- trials;
- upgrades;
- downgrades;
- cancelamentos;
- status de pagamento;
- invoices;
- entitlements;
- permissoes por plano;
- eventos de billing;
- auditoria;
- reconciliacao.

## Entitlements

Entitlement e a permissao efetiva que um tenant, conta ou usuario tem com base no plano, assinatura, add-on ou decisao administrativa.

Funcionalidades pagas nao devem ser liberadas apenas por UI. O backend deve validar entitlement.

## Stripe webhooks

Webhooks Stripe devem ser tratados como superficie critica.

Regras obrigatorias:

- validar assinatura do webhook;
- garantir idempotencia;
- registrar evento recebido;
- processar eventos de forma resiliente;
- nao confiar em dados enviados pelo frontend;
- reconciliar estado local com Stripe;
- tratar repeticao de evento;
- tratar evento fora de ordem;
- observar falhas;
- proteger secrets.

## Eventos obrigatorios

Produtos devem considerar eventos como:

- customer created/updated;
- subscription created/updated/deleted;
- invoice created/finalized/paid/payment_failed;
- checkout session completed;
- payment intent succeeded/failed;
- trial ending;
- payment method updated;
- dispute created;
- refund created.

Eventos exatos devem ser definidos por produto, mas o desenho deve cobrir ciclo completo de assinatura.

## Auditoria financeira

Produtos devem registrar auditoria para:

- criacao de assinatura;
- troca de plano;
- cancelamento;
- falha de pagamento;
- pagamento confirmado;
- liberacao ou remocao de entitlement;
- alteracao manual de acesso;
- reembolso;
- disputa;
- erro de webhook.

## Regras de acesso

- UI pode esconder funcionalidades, mas backend deve bloquear acesso sem entitlement.
- APIs devem validar plano/entitlement.
- Jobs e workflows devem respeitar entitlement quando aplicavel.
- Mudancas de plano devem produzir eventos auditaveis.
- Falha de pagamento deve ter comportamento definido.
- Cancelamento deve ter comportamento definido.

## Revisoes obrigatorias

Billing exige envolvimento de:

- Produto, para planos, precos, trial, upgrade/downgrade e experiencia;
- Engenharia, para implementacao;
- Seguranca, para webhooks, secrets, acesso e abuso;
- Dados, para modelagem e auditoria;
- Workflow, para processos assincronos e idempotencia;
- Observabilidade, para eventos, erros e alertas;
- Qualidade, para testes de fluxo financeiro.

## Condicoes de bloqueio

O agente deve bloquear quando:

- plano nao estiver definido;
- entitlement nao estiver definido;
- backend nao validar acesso;
- webhook nao validar assinatura;
- webhook nao for idempotente;
- status de assinatura estiver ambiguo;
- falha de pagamento nao tiver regra;
- cancelamento nao tiver regra;
- evento financeiro nao tiver auditoria;
- secret Stripe estiver exposto;
- teste de billing critico nao existir.

## Consequencias

Billing passa a ser tratado como dominio central de SaaS.

Agentes nao devem implementar funcionalidades pagas sem matriz de entitlement.

Webhooks Stripe devem ser revisados como area sensivel.

Fluxos de billing devem ter testes, auditoria e observabilidade.

## Guardrails

- O agente nao deve liberar funcionalidade paga sem entitlement backend.
- O agente nao deve confiar no frontend para autorizacao de plano.
- O agente nao deve processar webhook Stripe sem validar assinatura.
- O agente nao deve processar webhook sem idempotencia.
- O agente nao deve expor secrets Stripe.
- O agente nao deve alterar precos, planos ou acesso financeiro sem aprovacao humana.
- O agente deve registrar eventos financeiros relevantes.
- O agente deve criar ADR local para modelo de billing do produto.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
  - [ADR 0013](0013-agent-security-permissions-and-operational-limits.md)
  - [ADR 0014](0014-observability-slos-and-incident-response.md)
  - [ADR 0015](0015-data-governance-and-multi-tenancy.md)
- Documentos relacionados:
  - [Billing Policy](../docs/billing/billing-policy.md)
  - [Stripe Webhooks Policy](../docs/billing/stripe-webhooks-policy.md)
  - [Entitlements Policy](../docs/billing/entitlements-policy.md)
  - [Billing Events and Audit](../docs/billing/billing-events-and-audit.md)
- Templates impactados:
  - [Billing Plan](../templates/billing-plan-template.md)
  - [Stripe Webhook Review](../templates/stripe-webhook-review-template.md)
  - [Entitlement Matrix](../templates/entitlement-matrix-template.md)

