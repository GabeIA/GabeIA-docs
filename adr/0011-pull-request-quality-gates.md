# ADR 0011: Pull Requests e quality gates obrigatorios

## Status

Aceito

## Contexto

O Gabe IA desenvolve produtos SaaS escalaveis usando GitHub, GitHub Issues, GitHub Actions e agentes especializados. Para manter rastreabilidade, qualidade e seguranca, mudancas em repositorios de produto precisam passar por um fluxo de Pull Request com gates obrigatorios.

Sem quality gates, agentes poderiam introduzir codigo, infraestrutura, documentacao ou ADRs sem revisao suficiente, sem testes, sem referencia a issue, sem validacao de seguranca ou sem alinhamento com a stack oficial.

## Decisao

Toda mudanca em repositorio de produto deve entrar por Pull Request.

Nenhum agente deve fazer merge direto na branch principal.

Todo Pull Request deve:

- referenciar uma GitHub Issue;
- respeitar a stack oficial;
- passar pelos checks obrigatorios do GitHub Actions;
- receber revisoes obrigatorias conforme area impactada;
- atualizar documentacao ou ADR quando necessario;
- registrar riscos residuais;
- cumprir os criterios de aceite da issue relacionada.

## Branches obrigatorias

| Branch | Uso |
|---|---|
| `main` | Branch principal protegida |
| `develop` | Integracao antes de producao quando o produto exigir ambiente intermediario |
| `feature/<issue-id>-<slug>` | Funcionalidades |
| `bugfix/<issue-id>-<slug>` | Correcoes |
| `task/<issue-id>-<slug>` | Tarefas tecnicas |
| `adr/<issue-id>-<slug>` | ADRs locais |
| `release/<version>` | Preparacao de release |

## Checks obrigatorios

Todo PR de produto deve executar, quando aplicavel:

- install;
- lint;
- typecheck;
- unit tests;
- integration tests;
- E2E tests;
- build;
- Docker build;
- security scan;
- dependency scan;
- secret scan;
- IaC validation;
- migration validation;
- observability validation.

## Revisoes obrigatorias por impacto

| Impacto | Revisao obrigatoria |
|---|---|
| Produto, escopo ou regra de negocio | Produto |
| Arquitetura, modulos ou integracoes | Arquitetura |
| Backend, frontend ou APIs | Engenharia |
| Banco, migrations ou performance de dados | Dados |
| Temporal, workers ou processos longos | Workflow |
| Testes, regressao ou criterios de aceite | Qualidade |
| Auth, autorizacao, secrets ou dados sensiveis | Seguranca |
| CI/CD, Terraform, EKS ou deploy | DevOps |
| Logs, metricas, traces ou alertas | Observabilidade |
| Docs, ADRs ou guias | Documentacao |

## Merge criteria

Um PR so pode ser mergeado quando:

- issue relacionada existir;
- issue nao estiver bloqueada;
- criterios de aceite forem atendidos;
- checks obrigatorios passarem;
- revisoes obrigatorias forem aprovadas;
- conflitos forem resolvidos;
- documentacao for atualizada quando necessario;
- ADR local for criada ou atualizada quando houver decisao relevante;
- nenhum secret ou dado sensivel estiver exposto;
- nenhuma tecnologia fora da stack oficial tiver sido introduzida.

## Consequencias

GitHub Actions e Pull Requests passam a ser gates formais de qualidade.

O Engenheiro de CI/CD deve garantir que os checks obrigatorios existam e falhem quando regras essenciais forem violadas.

O Orquestrador deve bloquear merge quando os criterios desta ADR nao forem atendidos.

## Guardrails

- O agente nao deve fazer push direto para `main`.
- O agente nao deve abrir PR sem issue relacionada.
- O agente nao deve aprovar o proprio PR como revisao final.
- O agente nao deve ignorar checks falhos.
- O agente nao deve fazer merge com revisao obrigatoria pendente.
- O agente nao deve introduzir tecnologia fora da stack oficial.
- O agente deve pedir decisao humana quando houver pedido de excecao a quality gate.
- O Orquestrador deve registrar na issue o resultado dos quality gates.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
- Documentos relacionados:
  - [Pull Request Quality Gates](../docs/quality/pull-request-quality-gates.md)
- Templates impactados:
  - [Quality Gate Checklist](../templates/quality-gate-checklist.md)
