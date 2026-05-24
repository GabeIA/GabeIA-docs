# ADR 0022 - Integracoes externas e arquitetura de adapters

## Status

Aceito

## Contexto

Produtos SaaS frequentemente dependem de gateways de pagamento, provedores de identidade, APIs externas, webhooks, CRMs, ferramentas de analytics e servicos cloud. Integracoes mal isoladas espalham acoplamento, dificultam testes, aumentam risco operacional e tornam mudancas de fornecedor perigosas.

O Gabe IA precisa de uma regra clara para que agentes implementem integracoes de forma resiliente, observavel e substituivel.

## Decisao

Toda integracao externa deve ser implementada por meio de adapters explicitos, isolados da regra de negocio do dominio.

O dominio e a camada de aplicacao nao devem depender diretamente de SDKs externos. SDKs, clients HTTP, webhooks e formatos de fornecedor devem ficar na camada de infraestrutura ou em pacote adapter dedicado.

## Padrao de arquitetura

Cada integracao deve definir:

- contrato interno;
- adapter de fornecedor;
- mapeamento entre modelo externo e modelo interno;
- tratamento de erro;
- retry e timeout;
- idempotencia;
- logs, metricas e traces;
- estrategia de teste;
- plano de degradacao;
- documentacao operacional.

## APIs externas

Chamadas externas devem possuir:

- timeout explicito;
- retry com backoff quando seguro;
- circuit breaker para dependencias criticas;
- correlation id;
- classificacao de erro;
- limites de taxa;
- observabilidade por fornecedor e operacao.

## Webhooks

Webhooks devem:

- validar assinatura quando o fornecedor suportar;
- ser idempotentes;
- registrar evento bruto quando permitido pela politica de dados;
- processar assincronamente quando houver risco de timeout;
- responder rapidamente ao fornecedor;
- separar recebimento de processamento;
- ter replay controlado.

## Eventos internos

Eventos internos devem seguir contratos versionados. Mudancas incompativeis exigem nova versao e plano de migracao.

## Guardrails para agentes

Agentes devem:

- criar adapter antes de usar SDK externo;
- bloquear integracao sem timeout e idempotencia;
- exigir contrato documentado;
- exigir estrategia de falha;
- validar impacto em seguranca, dados, billing e observabilidade.

Agentes nao devem:

- chamar APIs externas diretamente dentro de controllers;
- espalhar modelos de fornecedor pelo dominio;
- aceitar webhook sem validacao de assinatura quando disponivel;
- armazenar payload sensivel sem justificativa e politica de retencao.

## Consequencias

A implementacao inicial fica mais estruturada, mas integracoes tornam-se testaveis, resilientes e menos acopladas.

## Documentos relacionados

- [External Integrations Policy](../docs/integrations/external-integrations-policy.md)
- [Adapter Architecture](../docs/integrations/adapter-architecture.md)
- [Webhook Policy](../docs/integrations/webhook-policy.md)
