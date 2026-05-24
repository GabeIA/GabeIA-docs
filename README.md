# Gabe IA Docs

Fonte de verdade do Gabe IA: um sistema orquestrador de squads de IA para desenvolvimento de produtos SaaS.

Este repositorio define as decisoes, regras, templates, squads, agentes, guardrails e contexto operacional usados pelo Gabe IA. Produtos criados com o Gabe IA devem viver em repositorios separados dentro da organizacao, mas devem usar este repositorio como referencia de governanca e contexto.

## Papel deste repositorio

O `GabeIA-docs` nao e apenas documentacao explicativa. Ele e o contrato operacional do sistema.

Ele deve responder:

- como o orquestrador funciona;
- quais decisoes ja foram tomadas;
- quais guardrails os agentes devem seguir;
- quais squads existem;
- quais agentes existem em cada squad;
- quais skills cada agente possui;
- quais templates devem ser usados;
- quais entregas sao consideradas validas;
- quando o agente deve parar e pedir decisao humana.

## Regra central

Nenhum agente deve executar trabalho que nao esteja autorizado, descrito ou governado pelos ADRs e arquivos markdown versionados neste repositorio.

Se uma tarefa, decisao, regra, guardrail, squad, agente, skill, template ou fluxo nao estiver claro neste repositorio, o agente deve interromper a execucao e pedir esclarecimento humano antes de continuar.

## Estrutura

```text
adr/
  Decisoes arquiteturais e operacionais. Fonte de verdade do sistema.

templates/
  Modelos reutilizaveis para ADRs, squads, agentes, tarefas, handoffs e revisoes.

squads/
  Definicao dos squads. Cada pasta representa um squad e cada arquivo define um agente individual.

docs/
  Documentacao explicativa, visao, conceitos, fluxos e roadmap.
```

## ADRs fundamentais

- [ADR 0001 - Este repositorio e a fonte de verdade operacional](adr/0001-repository-as-operational-source-of-truth.md)
- [ADR 0002 - ADRs governam a execucao dos agentes](adr/0002-adrs-govern-agent-execution.md)
- [ADR 0003 - Agentes sao definidos individualmente em Markdown](adr/0003-agents-defined-individually-in-markdown.md)
- [ADR 0004 - Humano aprova decisoes ambiguas, irreversiveis ou de alto impacto](adr/0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
- [ADR 0005 - Produtos vivem em repositorios separados e referenciam este contexto](adr/0005-product-repositories-reference-gabeia-docs.md)
- [ADR 0006 - Stack oficial escalavel para produtos Gabe IA](adr/0006-official-scalable-product-stack.md)
- [ADR 0007 - GitHub Issues governam o fluxo de desenvolvimento](adr/0007-github-issues-govern-development-workflow.md)
- [ADR 0008 - Ciclo de execucao do Orquestrador](adr/0008-orchestrator-execution-cycle.md)
- [ADR 0009 - Template oficial de repositorio de produto](adr/0009-official-product-repository-template.md)
- [ADR 0010 - Politica de carregamento de contexto dos agentes](adr/0010-agent-context-loading-policy.md)
- [ADR 0011 - Pull Requests e quality gates obrigatorios](adr/0011-pull-request-quality-gates.md)
- [ADR 0012 - Memoria, conhecimento e rastreabilidade](adr/0012-memory-knowledge-and-traceability.md)
- [ADR 0013 - Seguranca, permissoes e limites operacionais dos agentes](adr/0013-agent-security-permissions-and-operational-limits.md)
- [ADR 0014 - Observabilidade, SLOs e resposta a incidentes](adr/0014-observability-slos-and-incident-response.md)
- [ADR 0015 - Governanca de dados e multi-tenancy](adr/0015-data-governance-and-multi-tenancy.md)
- [ADR 0016 - Billing, subscriptions e entitlements SaaS](adr/0016-billing-subscriptions-and-entitlements.md)
- [ADR 0017 - Autenticacao, autorizacao e identidade](adr/0017-authentication-authorization-and-identity.md)
- [ADR 0018 - Arquitetura de aplicacao e padroes de servico](adr/0018-application-architecture-and-service-patterns.md)
- [ADR 0019 - Ambientes, deploy e estrategia de release](adr/0019-environments-deployment-and-release-strategy.md)
- [ADR 0020 - CI/CD e automacao de pipelines](adr/0020-ci-cd-and-pipeline-automation.md)
- [ADR 0021 - Testes e estrategia de qualidade](adr/0021-testing-and-quality-strategy.md)
- [ADR 0022 - Integracoes externas e arquitetura de adapters](adr/0022-external-integrations-and-adapter-architecture.md)
- [ADR 0023 - Performance, escalabilidade e capacity planning](adr/0023-performance-scalability-and-capacity-planning.md)
- [ADR 0024 - Documentacao de produto e documentacao tecnica](adr/0024-product-and-technical-documentation.md)
- [ADR 0025 - Gestao de prompts, instrucoes e versoes de agentes](adr/0025-agent-prompts-instructions-and-versioning.md)
- [ADR 0026 - Primeiro produto piloto: CRM para consorcios com calculo de comissoes](adr/0026-first-pilot-product-consortium-crm-and-commission-saas.md)

## Stack oficial

O Gabe IA e AWS-first e cloud-native por padrao. Produtos desenvolvidos pelo sistema devem usar obrigatoriamente a [stack oficial escalavel](docs/stack/official-stack.md), governada pela [ADR 0006](adr/0006-official-scalable-product-stack.md).

A base tecnica inclui GitHub, GitHub Actions, Terraform, AWS, Docker, Amazon EKS, TypeScript, Next.js, NestJS, PostgreSQL/Aurora, Redis/ElastiCache, SQS/SNS/EventBridge, Temporal, OpenTelemetry, Playwright e OWASP ASVS.

Agentes nao devem propor, escolher ou executar tecnologias fora desta stack.

## Templates iniciais

- [Template de ADR](templates/adr-template.md)
- [Template de squad](templates/squad-template.md)
- [Template de agente](templates/agent-template.md)
- [Template de tarefa](templates/task-template.md)
- [Template de GitHub Issue](templates/github-issue-template.md)
- [Labels padrao para GitHub Issues](templates/github-labels.md)
- [Template de handoff](templates/handoff-template.md)
- [Template de revisao](templates/review-template.md)
- [Template de execucao do Orquestrador](templates/orchestrator-execution-template.md)
- [Template de pacote de contexto](templates/context-package-template.md)
- [Quality Gate Checklist](templates/quality-gate-checklist.md)
- [Template de entrada de conhecimento](templates/knowledge-entry-template.md)
- [Template de licao aprendida](templates/lesson-learned-template.md)
- [Template de registro de decisao](templates/decision-record-template.md)
- [Template de security review](templates/security-review-template.md)
- [Template de incidente de secret](templates/secret-incident-template.md)
- [Template de incident report](templates/incident-report-template.md)
- [Template de postmortem](templates/postmortem-template.md)
- [Template de SLO](templates/slo-definition-template.md)
- [Template de data model review](templates/data-model-review-template.md)
- [Template de migration plan](templates/migration-plan-template.md)
- [Template de data risk assessment](templates/data-risk-assessment-template.md)
- [Template de billing plan](templates/billing-plan-template.md)
- [Template de Stripe webhook review](templates/stripe-webhook-review-template.md)
- [Template de entitlement matrix](templates/entitlement-matrix-template.md)
- [Template de auth review](templates/auth-review-template.md)
- [Template de RBAC matrix](templates/rbac-matrix-template.md)
- [Template de Cognito Terraform review](templates/cognito-terraform-review-template.md)
- [Template de module design](templates/module-design-template.md)
- [Template de service design](templates/service-design-template.md)
- [Template de API endpoint](templates/api-endpoint-template.md)
- [Template de event contract](templates/event-contract-template.md)
- [Template de release plan](templates/release-plan-template.md)
- [Template de deployment checklist](templates/deployment-checklist-template.md)
- [Template de rollback plan](templates/rollback-plan-template.md)
- [Template de pipeline design](templates/pipeline-design-template.md)
- [Template de test plan](templates/test-plan-template.md)
- [Template de integration adapter](templates/integration-adapter-template.md)
- [Template de webhook design](templates/webhook-design-template.md)
- [Template de performance review](templates/performance-review-template.md)
- [Template de capacity plan](templates/capacity-plan-template.md)
- [Template de documentation review](templates/documentation-review-template.md)
- [Template de agent change](templates/agent-change-template.md)
- [Template de pilot discovery](templates/pilot-discovery-template.md)

## Fluxo de desenvolvimento

Todo trabalho de produto deve ser governado por GitHub Issues no repositorio do produto. O processo oficial esta descrito em [Fluxo de Desenvolvimento com GitHub Issues](docs/workflows/github-issue-development-process.md), governado pela [ADR 0007](adr/0007-github-issues-govern-development-workflow.md).

O Orquestrador deve seguir o [Ciclo de Execucao do Orquestrador](docs/workflows/orchestrator-execution-cycle.md), governado pela [ADR 0008](adr/0008-orchestrator-execution-cycle.md), e usar a [Issue Routing Matrix](docs/workflows/issue-routing-matrix.md) para selecionar squads e agentes.

Antes de acionar qualquer agente, o Orquestrador deve montar o contexto conforme a [Politica de Contexto dos Agentes](docs/context/agent-context-policy.md), governada pela [ADR 0010](adr/0010-agent-context-loading-policy.md).

Mudancas em repositorios de produto devem passar por [Pull Request Quality Gates](docs/quality/pull-request-quality-gates.md), governados pela [ADR 0011](adr/0011-pull-request-quality-gates.md).

Conhecimento reutilizavel, decisoes e aprendizados devem seguir a [Politica de Memoria e Conhecimento](docs/knowledge/memory-and-knowledge-policy.md), governada pela [ADR 0012](adr/0012-memory-knowledge-and-traceability.md).

Agentes devem seguir a [Politica de Seguranca dos Agentes](docs/security/agent-security-policy.md), governada pela [ADR 0013](adr/0013-agent-security-permissions-and-operational-limits.md).

Produtos devem seguir a [Politica de Observabilidade](docs/operations/observability-policy.md), com SLOs e resposta a incidentes governados pela [ADR 0014](adr/0014-observability-slos-and-incident-response.md).

Dados, tenants, migrations, backup e retencao devem seguir a [Politica de Governanca de Dados](docs/data/data-governance-policy.md), governada pela [ADR 0015](adr/0015-data-governance-and-multi-tenancy.md).

Billing, assinaturas, webhooks Stripe e entitlements devem seguir a [Billing Policy](docs/billing/billing-policy.md), governada pela [ADR 0016](adr/0016-billing-subscriptions-and-entitlements.md).

Autenticacao, autorizacao, RBAC e identidade devem seguir a [Identity Policy](docs/identity/identity-policy.md), governada pela [ADR 0017](adr/0017-authentication-authorization-and-identity.md).

Arquitetura de aplicacao, padroes de servico, contratos de API e estrutura de codigo devem seguir a [Application Architecture Policy](docs/architecture/application-architecture-policy.md), governada pela [ADR 0018](adr/0018-application-architecture-and-service-patterns.md).

Ambientes, deploys, releases e rollback devem seguir a [Deployment Strategy](docs/deployment/deployment-strategy.md), governada pela [ADR 0019](adr/0019-environments-deployment-and-release-strategy.md).

CI/CD e pipelines devem seguir a [CI/CD Policy](docs/cicd/cicd-policy.md), governada pela [ADR 0020](adr/0020-ci-cd-and-pipeline-automation.md).

Testes e evidencias de qualidade devem seguir a [Testing Strategy](docs/testing/testing-strategy.md), governada pela [ADR 0021](adr/0021-testing-and-quality-strategy.md).

Integracoes externas, adapters e webhooks devem seguir a [External Integrations Policy](docs/integrations/external-integrations-policy.md), governada pela [ADR 0022](adr/0022-external-integrations-and-adapter-architecture.md).

Performance, escalabilidade e capacity planning devem seguir a [Performance Policy](docs/performance/performance-policy.md), governada pela [ADR 0023](adr/0023-performance-scalability-and-capacity-planning.md).

Documentacao de produto e documentacao tecnica devem seguir a [Product Documentation Policy](docs/documentation/product-documentation-policy.md), governada pela [ADR 0024](adr/0024-product-and-technical-documentation.md).

Prompts, instrucoes e versoes de agentes devem seguir a [Agent Versioning Policy](docs/agents/agent-versioning-policy.md), governada pela [ADR 0025](adr/0025-agent-prompts-instructions-and-versioning.md).

O primeiro produto piloto sera o [Consorcio CRM](docs/pilots/consorcio-crm-roadmap.md), governado pela [ADR 0026](adr/0026-first-pilot-product-consortium-crm-and-commission-saas.md). O backlog inicial do piloto esta em [Consorcio CRM Initial Issues](docs/pilots/consorcio-crm-initial-issues.md).

## Template de repositorio de produto

Novos produtos SaaS devem partir do [template oficial de repositorio de produto](product-repository-template/README.md), governado pela [ADR 0009](adr/0009-official-product-repository-template.md).

## Squads iniciais

- [Produto](squads/product/README.md)
- [Arquitetura](squads/architecture/README.md)
- [Engenharia](squads/engineering/README.md)
- [Qualidade](squads/quality/README.md)
- [Seguranca](squads/security/README.md)
- [DevOps](squads/devops/README.md)
- [Dados](squads/data/README.md)
- [Workflow](squads/workflow/README.md)
- [Observabilidade](squads/observability/README.md)
- [Documentacao](squads/documentation/README.md)

## Como novos produtos devem usar este repo

Cada novo produto SaaS deve ser desenvolvido em seu proprio repositorio. Esse repositorio de produto deve referenciar o `GabeIA-docs` como contexto base para:

- regras de orquestracao;
- definicao de squads;
- definicao de agentes;
- templates de trabalho;
- criterios de qualidade;
- guardrails de decisao;
- processo de desenvolvimento.

O contexto especifico do produto deve ficar no repositorio do produto. O contexto geral do sistema Gabe IA fica aqui.
