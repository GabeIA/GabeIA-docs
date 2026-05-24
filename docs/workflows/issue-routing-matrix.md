# Issue Routing Matrix

## Nota de autoridade

Esta matriz operacional e governada pela [ADR 0008](../../adr/0008-orchestrator-execution-cycle.md). Ela orienta o Orquestrador na selecao de squad e agente.

## Matriz por tipo de issue

| Tipo de issue | Squad lider | Agente lider | Squads consultados | Revisoes obrigatorias |
|---|---|---|---|---|
| Epic | Produto | Estrategista de Produto | Arquitetura, Engenharia, Qualidade | Produto |
| Feature | Produto | Estrategista de Produto | Arquitetura, Engenharia, Qualidade, Seguranca | Produto, Qualidade |
| Story | Produto | Analista de Requisitos | Engenharia, Qualidade | Produto, Qualidade |
| Task | Orquestrador define por labels | Agente do squad responsavel | Conforme escopo | Conforme risco |
| Bug | Qualidade | QA Funcional | Engenharia, Produto | Qualidade |
| ADR Proposal | Arquitetura | Arquiteto de Software | Dados, DevOps, Seguranca, Observabilidade | Arquitetura |
| Review | Squad relacionado | Agente revisor do squad | Conforme escopo | Squad solicitante |
| Handoff | Squad de origem | Agente de origem | Squad destino | Squad destino |
| Release | DevOps | Engenheiro DevOps | Qualidade, Seguranca, Observabilidade, Produto | DevOps, Qualidade, Seguranca |
| Question | Orquestrador | Humano requerido | Squad relacionado | Nao aplicavel |

## Matriz por label de squad

| Label | Squad | Agente padrao |
|---|---|---|
| `squad:product` | Produto | Estrategista de Produto |
| `squad:architecture` | Arquitetura | Arquiteto de Software |
| `squad:engineering` | Engenharia | Engenheiro Backend ou Engenheiro Frontend conforme arquivos impactados |
| `squad:data` | Dados | Arquiteto de Dados |
| `squad:workflow` | Workflow | Engenheiro de Workflows Temporal |
| `squad:quality` | Qualidade | QA Funcional |
| `squad:security` | Seguranca | Revisor de Seguranca |
| `squad:devops` | DevOps | Engenheiro DevOps |
| `squad:observability` | Observabilidade | Engenheiro de Observabilidade |
| `squad:documentation` | Documentacao | Redator Tecnico |

## Matriz por stack/risco

| Sinal na issue | Squad obrigatorio | Agente |
|---|---|---|
| GitHub Actions, CI, checks | DevOps | Engenheiro de CI/CD |
| Terraform, AWS, EKS, Docker, Argo CD | DevOps | Engenheiro de Plataforma |
| PostgreSQL, Aurora, migrations, indices | Dados | Arquiteto de Dados |
| Temporal, workers, retries, idempotencia | Workflow | Engenheiro de Workflows Temporal |
| Next.js, React, UI | Engenharia | Engenheiro Frontend |
| NestJS, API, Node.js | Engenharia | Engenheiro Backend |
| Auth, autorizacao, secrets, dados sensiveis | Seguranca | Revisor de Seguranca |
| Cognito, RBAC, MFA, sessoes, roles, permissoes | Seguranca | Revisor de Seguranca |
| Billing, Stripe, checkout, subscription, invoice, entitlement | Produto | Estrategista de Produto |
| Logs, metricas, traces, SLOs, alertas | Observabilidade | Engenheiro de Observabilidade |
| Testes, regressao, criterios de aceite | Qualidade | QA Funcional |
| Docs, changelog, guias | Documentacao | Redator Tecnico |

## Regras de desempate

Quando uma issue puder pertencer a mais de um squad:

1. O squad com maior risco operacional lidera.
2. Seguranca lidera quando houver risco de auth, autorizacao, dados sensiveis ou secrets.
3. Dados lidera quando a decisao principal envolver modelo de dados.
4. DevOps lidera quando a decisao principal envolver infraestrutura, CI/CD ou deploy.
5. Arquitetura lidera quando a decisao afetar fronteiras, modulos ou stack.
6. Produto lidera quando a decisao principal for escopo, valor ou regra de negocio.
7. O Orquestrador deve registrar o motivo da escolha na issue.

## Quando bloquear em vez de rotear

O Orquestrador deve bloquear quando a issue nao tiver criterio de aceite, squad identificavel, stack oficial respeitada, ADRs consistentes, decisao humana resolvida ou agente com escopo definido.
