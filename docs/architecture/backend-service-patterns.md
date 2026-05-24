# Backend Service Patterns

## Stack

- NestJS;
- TypeScript strict;
- PostgreSQL/Aurora;
- Redis/ElastiCache;
- SQS/SNS/EventBridge;
- Temporal;
- Stripe Billing;
- AWS Cognito;
- OpenTelemetry.

## Estrutura de modulo

```text
module-name/
  module.ts
  controllers/
  application/
  domain/
  infrastructure/
  dto/
  tests/
```

## Controllers

Controllers devem:

- validar entrada;
- extrair auth context;
- chamar use cases/application services;
- retornar response padronizada.

Controllers nao devem conter regra de negocio complexa.

## Application services

Application services devem:

- coordenar caso de uso;
- validar autorizacao;
- aplicar tenant context;
- coordenar transacoes;
- chamar dominio e repositories;
- emitir eventos;
- registrar auditoria.

## Domain

Domain deve conter:

- entidades;
- value objects;
- policies;
- regras de negocio puras;
- invariantes.

## Infrastructure

Infrastructure deve conter:

- repositories;
- adapters externos;
- clients Stripe/Cognito/Redis/EventBridge/Temporal;
- implementacoes concretas.

## Padrao de transacao

Transacoes devem ser explicitas quando uma operacao:

- altera multiplas entidades relacionadas;
- precisa preservar invariante;
- emite evento depois de persistir;
- atualiza billing/entitlement;
- altera tenant, role ou permissao.

## Idempotencia

Idempotencia e obrigatoria para:

- webhooks;
- jobs;
- workflows;
- consumers;
- operacoes financeiras;
- retries.

## Testes backend

Obrigatorios conforme risco:

- unit tests de dominio;
- integration tests de API;
- repository tests;
- authorization tests;
- tenant isolation tests;
- webhook tests;
- workflow tests;
- contract tests.

