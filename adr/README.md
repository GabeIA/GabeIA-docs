# ADRs

ADRs sao a fonte de verdade mais alta do Gabe IA.

Agentes, squads, templates e documentacao explicativa devem seguir os ADRs aceitos. Se uma regra operacional nao estiver definida ou autorizada por ADR, o agente deve pedir esclarecimento humano antes de executar.

## Ordem atual

1. [ADR 0001 - Este repositorio e a fonte de verdade operacional](0001-repository-as-operational-source-of-truth.md)
2. [ADR 0002 - ADRs governam a execucao dos agentes](0002-adrs-govern-agent-execution.md)
3. [ADR 0003 - Agentes sao definidos individualmente em Markdown](0003-agents-defined-individually-in-markdown.md)
4. [ADR 0004 - Humano aprova decisoes ambiguas, irreversiveis ou de alto impacto](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
5. [ADR 0005 - Produtos vivem em repositorios separados e referenciam este contexto](0005-product-repositories-reference-gabeia-docs.md)
6. [ADR 0006 - Stack oficial escalavel para produtos Gabe IA](0006-official-scalable-product-stack.md)
7. [ADR 0007 - GitHub Issues governam o fluxo de desenvolvimento](0007-github-issues-govern-development-workflow.md)
8. [ADR 0008 - Ciclo de execucao do Orquestrador](0008-orchestrator-execution-cycle.md)
9. [ADR 0009 - Template oficial de repositorio de produto](0009-official-product-repository-template.md)
10. [ADR 0010 - Politica de carregamento de contexto dos agentes](0010-agent-context-loading-policy.md)
11. [ADR 0011 - Pull Requests e quality gates obrigatorios](0011-pull-request-quality-gates.md)
12. [ADR 0012 - Memoria, conhecimento e rastreabilidade](0012-memory-knowledge-and-traceability.md)
13. [ADR 0013 - Seguranca, permissoes e limites operacionais dos agentes](0013-agent-security-permissions-and-operational-limits.md)
14. [ADR 0014 - Observabilidade, SLOs e resposta a incidentes](0014-observability-slos-and-incident-response.md)
15. [ADR 0015 - Governanca de dados e multi-tenancy](0015-data-governance-and-multi-tenancy.md)
16. [ADR 0016 - Billing, subscriptions e entitlements SaaS](0016-billing-subscriptions-and-entitlements.md)
17. [ADR 0017 - Autenticacao, autorizacao e identidade](0017-authentication-authorization-and-identity.md)
18. [ADR 0018 - Arquitetura de aplicacao e padroes de servico](0018-application-architecture-and-service-patterns.md)
19. [ADR 0019 - Ambientes, deploy e estrategia de release](0019-environments-deployment-and-release-strategy.md)
20. [ADR 0020 - CI/CD e automacao de pipelines](0020-ci-cd-and-pipeline-automation.md)
21. [ADR 0021 - Testes e estrategia de qualidade](0021-testing-and-quality-strategy.md)
22. [ADR 0022 - Integracoes externas e arquitetura de adapters](0022-external-integrations-and-adapter-architecture.md)
23. [ADR 0023 - Performance, escalabilidade e capacity planning](0023-performance-scalability-and-capacity-planning.md)
24. [ADR 0024 - Documentacao de produto e documentacao tecnica](0024-product-and-technical-documentation.md)
25. [ADR 0025 - Gestao de prompts, instrucoes e versoes de agentes](0025-agent-prompts-instructions-and-versioning.md)
26. [ADR 0026 - Primeiro produto piloto: CRM para consorcios com calculo de comissoes](0026-first-pilot-product-consortium-crm-and-commission-saas.md)

## Como criar um novo ADR

1. Copie o [template de ADR](../templates/adr-template.md).
2. Use o proximo numero sequencial.
3. Defina status como `Proposto`.
4. Descreva contexto, decisao, consequencias e guardrails.
5. So trate a decisao como regra depois que o status virar `Aceito`.
