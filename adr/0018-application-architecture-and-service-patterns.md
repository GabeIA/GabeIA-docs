# ADR 0018: Arquitetura de aplicacao e padroes de servico

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA precisam ser escalaveis, manuteniveis, testaveis, observaveis e consistentes entre repositorios. A stack oficial ja define TypeScript, Next.js, NestJS, PostgreSQL/Aurora, Redis, SQS/SNS/EventBridge, Temporal, Stripe, Cognito, OpenTelemetry, Sentry, Grafana, Docker, EKS e Terraform.

Ainda falta definir como o codigo dos produtos deve ser estruturado. Sem uma arquitetura de aplicacao padrao, agentes podem criar pastas, camadas, contratos, APIs, erros, testes e integracoes de formas diferentes, dificultando revisao, manutencao, escalabilidade e reutilizacao de conhecimento.

## Decisao

Todo produto SaaS desenvolvido pelo Gabe IA deve seguir uma arquitetura de aplicacao padronizada, modular, orientada a dominios, com fronteiras explicitas, contratos claros e integracao nativa com a stack oficial.

O padrao oficial de aplicacao sera:

- monorepo TypeScript com `pnpm workspaces`;
- frontend em Next.js;
- backend em NestJS;
- pacotes compartilhados para contratos, tipos e utilitarios;
- backend modular por dominio;
- contratos de API versionados;
- validacao explicita de entrada e saida;
- autorizacao no backend;
- tenant context obrigatorio em fluxos tenant-scoped;
- observabilidade desde a implementacao;
- testes por camada;
- integracoes externas isoladas por adapters;
- workflows duraveis em Temporal quando o processo exigir resiliencia, retries ou longa duracao.

## Estrutura padrao de repositorio

Produtos com codigo devem seguir a estrutura base:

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

docs/
  adr/
  product/
  architecture/
  releases/

.gabeia/
  context.md
  product-config.md
  squad-routing.md
```

## Apps

### `apps/web`

Aplicacao frontend em Next.js.

Responsabilidades:

- UI;
- rotas web;
- composicao de telas;
- consumo de APIs;
- validacao de UX;
- estados de loading, erro, vazio e sucesso;
- acessibilidade;
- componentes especificos do produto;
- integracao com Cognito no fluxo web, sem substituir autorizacao backend.

### `apps/api`

Backend principal em NestJS.

Responsabilidades:

- APIs;
- autorizacao;
- regras de negocio;
- tenant context;
- integracoes;
- comandos e queries;
- eventos;
- orquestracao com Temporal;
- persistencia;
- auditoria;
- observabilidade;
- validacao backend de entitlements.

## Packages

### `packages/contracts`

Contratos compartilhados entre frontend e backend.

Deve conter:

- tipos de request/response;
- schemas;
- DTOs compartilhaveis quando adequado;
- eventos de dominio;
- erros padronizados;
- versoes de contrato.

### `packages/config`

Configuracao tipada e validada.

Regras:

- variaveis obrigatorias devem ser validadas no boot;
- secrets nao devem ter valores default;
- configuracao deve ser separada por ambiente;
- falha de configuracao deve impedir inicializacao insegura.

### `packages/logger`

Logging estruturado.

Regras:

- logs devem ter correlation id;
- logs tenant-scoped devem incluir tenant id quando seguro;
- PII/secrets nao devem ser logados;
- niveis de log devem ser consistentes.

### `packages/telemetry`

Instrumentacao OpenTelemetry.

Deve padronizar:

- traces;
- metricas;
- correlation;
- spans para operacoes criticas;
- propagacao de contexto.

### `packages/ui`

Componentes compartilhados de UI quando o produto tiver design system reutilizavel.

Stack:

- React;
- Tailwind CSS;
- shadcn/ui;
- acessibilidade.

## Backend modular por dominio

O backend deve ser organizado por dominios, nao por tipos tecnicos globais.

Exemplo:

```text
apps/api/src/modules/
  identity/
  tenants/
  billing/
  entitlements/
  users/
  projects/
  notifications/
  audit/
```

Cada modulo deve ter fronteira clara:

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

## Camadas backend

### Controllers

Responsaveis por:

- receber request;
- validar DTO;
- extrair auth context;
- chamar application services/use cases;
- retornar response padronizada.

Controllers nao devem conter regra de negocio complexa.

### Application

Responsavel por casos de uso.

Deve:

- coordenar dominio;
- validar autorizacao;
- aplicar tenant context;
- chamar repositories/adapters;
- emitir eventos quando aplicavel;
- registrar auditoria.

### Domain

Responsavel por regras de negocio puras.

Deve conter:

- entidades;
- value objects;
- domain services;
- policies;
- regras independentes de framework quando possivel.

### Infrastructure

Responsavel por detalhes externos:

- repositories;
- clients externos;
- Stripe;
- Cognito;
- Redis;
- SQS/SNS/EventBridge;
- Temporal clients/workers;
- PostgreSQL;
- storage;
- providers.

## Repositories e persistencia

Repositories devem isolar acesso ao banco.

Regras:

- queries tenant-scoped devem exigir tenant context;
- operacoes sensiveis devem registrar auditoria;
- migrations devem seguir ADR 0015;
- N+1 queries devem ser evitadas;
- paginacao deve ser obrigatoria em listas potencialmente grandes;
- transacoes devem ser explicitas para invariantes importantes.

## Autenticacao e autorizacao

Autenticacao usa AWS Cognito conforme ADR 0017.

Autorizacao deve ocorrer no backend.

Cada request protegida deve ter:

- authenticated user;
- tenant context quando aplicavel;
- role/permissao;
- entitlement quando aplicavel;
- auditoria para acoes sensiveis.

## Multi-tenancy no codigo

Fluxos tenant-scoped devem carregar tenant context explicitamente.

Regras:

- tenant context nao deve ser inferido silenciosamente;
- repositories tenant-scoped devem exigir tenant id;
- jobs e workflows devem receber tenant context;
- eventos devem carregar tenant context quando aplicavel;
- testes devem cobrir isolamento cross-tenant.

## Billing e entitlements

Stripe Billing deve ser isolado em modulo ou adapter dedicado.

Regras:

- webhook handlers devem ser idempotentes;
- eventos financeiros devem ser auditados;
- entitlement deve ser validado no backend;
- UI nao deve ser fonte de autorizacao;
- falhas de pagamento devem ter comportamento explicito.

## Workflows Temporal

Temporal deve ser usado quando o processo exigir:

- longa duracao;
- retries;
- idempotencia;
- compensacao;
- orquestracao de steps;
- efeitos colaterais externos;
- resiliencia a falhas.

Workflows simples e imediatos nao devem ser migrados para Temporal sem necessidade clara.

## Eventos e mensageria

SQS, SNS e EventBridge sao a base para mensageria inicial.

Eventos devem ter:

- nome;
- versao;
- schema;
- correlation id;
- tenant context quando aplicavel;
- idempotency key quando necessario;
- estrategia de retry/dead-letter quando aplicavel.

Kafka/MSK so deve ser usado quando houver requisito real de streaming de alto volume, conforme ADR 0006.

## Contratos de API

APIs devem ter contratos versionados.

Regras:

- request/response deve ser tipado;
- breaking changes exigem versao nova ou plano de migracao;
- erros devem seguir formato padrao;
- listas devem ter paginacao;
- filtros devem ser explicitos;
- endpoints tenant-scoped devem validar tenant;
- endpoints pagos devem validar entitlement.

## Erros

Erros devem ser padronizados.

Categorias minimas:

- validation_error;
- authentication_error;
- authorization_error;
- not_found;
- conflict;
- rate_limited;
- external_dependency_error;
- tenant_isolation_error;
- entitlement_required;
- internal_error.

Erros nao devem vazar secrets, queries sensiveis, stack traces em producao ou PII.

## Configuracao

Configuracao deve ser tipada e validada.

Regras:

- app nao deve iniciar com config obrigatoria ausente;
- config sensivel vem de secrets manager/ambiente seguro;
- valores por ambiente devem ser explicitos;
- flags perigosas devem ter default seguro.

## Observabilidade no codigo

Todo fluxo critico deve ter:

- logs estruturados;
- correlation id;
- traces;
- metricas;
- erros capturados;
- auditoria quando aplicavel.

Instrumentacao deve seguir ADR 0014.

## Testes

Cada produto deve ter estrategia de testes por camada:

- unit tests para dominio e policies;
- integration tests para repositories, APIs e adapters;
- contract tests para contratos frontend/backend e eventos;
- E2E tests para fluxos criticos;
- authorization tests para RBAC/tenant/entitlements;
- migration tests quando aplicavel;
- webhook tests para Stripe;
- workflow tests para Temporal.

## Frontend

Frontend deve seguir arquitetura por features/domains.

Exemplo:

```text
apps/web/src/
  app/
  features/
  components/
  lib/
  styles/
  tests/
```

Regras:

- componentes de pagina coordenam fluxo;
- componentes compartilhados ficam em `components` ou `packages/ui`;
- logica de dominio fica em features;
- chamadas a API devem ser isoladas em clients/hooks;
- estados de loading, erro, vazio e sucesso sao obrigatorios quando aplicavel;
- UI nao substitui autorizacao backend;
- acessibilidade deve ser considerada em componentes interativos.

## Condicoes de bloqueio

O agente deve bloquear quando:

- produto com codigo nao seguir estrutura padrao sem ADR local;
- regra de negocio estiver em controller de forma indevida;
- autorizacao existir apenas no frontend;
- tenant context estiver ausente em fluxo tenant-scoped;
- endpoint pago nao validar entitlement;
- webhook nao for idempotente;
- erro vazar dado sensivel;
- API nao tiver contrato claro;
- modulo nao tiver owner/squad claro;
- fluxo critico nao tiver teste adequado;
- servico critico nao tiver observabilidade minima.

## Consequencias

Todos os produtos passam a ter formato tecnico consistente.

Agentes podem navegar, implementar e revisar sistemas com menor ambiguidade.

Revisoes de arquitetura, engenharia, seguranca, dados e observabilidade passam a ter criterios comuns.

## Guardrails

- O agente nao deve inventar estrutura de aplicacao fora deste padrao.
- O agente nao deve criar modulo sem fronteira de dominio clara.
- O agente nao deve colocar regra de negocio complexa em controller ou componente de UI.
- O agente nao deve implementar API sem contrato tipado.
- O agente nao deve implementar fluxo tenant-scoped sem tenant context.
- O agente nao deve implementar feature paga sem entitlement backend.
- O agente nao deve ignorar testes por camada.
- O agente deve criar ADR local quando precisar especializar a arquitetura do produto sem violar esta ADR.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0013](0013-agent-security-permissions-and-operational-limits.md)
  - [ADR 0014](0014-observability-slos-and-incident-response.md)
  - [ADR 0015](0015-data-governance-and-multi-tenancy.md)
  - [ADR 0016](0016-billing-subscriptions-and-entitlements.md)
  - [ADR 0017](0017-authentication-authorization-and-identity.md)
- Documentos relacionados:
  - [Application Architecture Policy](../docs/architecture/application-architecture-policy.md)
  - [Backend Service Patterns](../docs/architecture/backend-service-patterns.md)
  - [Frontend Application Patterns](../docs/architecture/frontend-application-patterns.md)
  - [API Contracts Policy](../docs/architecture/api-contracts-policy.md)
- Templates impactados:
  - [Module Design](../templates/module-design-template.md)
  - [Service Design](../templates/service-design-template.md)
  - [API Endpoint](../templates/api-endpoint-template.md)
  - [Event Contract](../templates/event-contract-template.md)

