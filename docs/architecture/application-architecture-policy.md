# Application Architecture Policy

## Nota de autoridade

Este documento explica a arquitetura de aplicacao. A decisao governante esta registrada na [ADR 0018](../../adr/0018-application-architecture-and-service-patterns.md).

Em caso de conflito, a ADR 0018 tem prioridade.

## Regra central

Produtos com codigo devem seguir uma arquitetura TypeScript modular, com Next.js no frontend, NestJS no backend, contratos compartilhados e fronteiras explicitas de dominio.

## Estrutura padrao

```text
apps/
  web/
  api/

packages/
  contracts/
  config/
  logger/
  telemetry/
  ui/
  test-utils/

infra/
  terraform/
  k8s/
```

## Principios

- modularidade por dominio;
- contratos explicitos;
- autorizacao no backend;
- tenant context explicito;
- observabilidade embutida;
- testes por camada;
- integracoes externas por adapters;
- configuracao tipada;
- erros padronizados;
- documentacao e ADRs para decisoes relevantes.

## Fronteiras de dominio

Um modulo deve representar uma capacidade de negocio ou uma area tecnica com ownership claro.

Exemplos:

- identity;
- tenants;
- billing;
- entitlements;
- users;
- audit;
- notifications;
- projects.

## Bloqueios

Bloqueie quando:

- estrutura fugir do padrao sem ADR local;
- modulo nao tiver fronteira clara;
- regra de negocio estiver espalhada;
- contrato de API estiver ausente;
- autorizacao estiver apenas na UI;
- fluxo tenant-scoped nao carregar tenant context.

