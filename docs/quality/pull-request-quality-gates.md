# Pull Request Quality Gates

## Nota de autoridade

Este documento explica os gates de Pull Request. A decisao governante esta registrada na [ADR 0011](../../adr/0011-pull-request-quality-gates.md).

Em caso de conflito, a ADR 0011 tem prioridade.

## Regra central

Toda mudanca de produto deve entrar por Pull Request.

Pull Request sem issue relacionada, checks obrigatorios ou revisoes adequadas nao pode ser mergeado.

## Fluxo de PR

1. Issue vai para `Ready`.
2. Orquestrador seleciona squad e agente.
3. Agente cria branch seguindo o padrao.
4. Agente executa trabalho.
5. Agente abre PR referenciando issue.
6. GitHub Actions executa checks.
7. Orquestrador identifica revisoes obrigatorias.
8. Squads revisores aprovam ou solicitam ajustes.
9. QA e Security Review entram quando aplicavel.
10. PR so e mergeado quando todos os gates passam.
11. Issue e atualizada com resultado.

## Padrao de branch

| Tipo | Padrao |
|---|---|
| Feature | `feature/<issue-id>-<slug>` |
| Bugfix | `bugfix/<issue-id>-<slug>` |
| Task | `task/<issue-id>-<slug>` |
| ADR | `adr/<issue-id>-<slug>` |
| Release | `release/<version>` |

## Checks minimos

Produtos devem ter GitHub Actions para:

- install;
- lint;
- typecheck;
- tests;
- build;
- security scan;
- secret scan.

Checks adicionais devem existir quando aplicavel:

- Docker build;
- IaC validation;
- migration validation;
- E2E tests;
- observability validation.

## Revisoes por area

O Orquestrador deve mapear arquivos e riscos para revisoes:

- `docs/adr/**`: Arquitetura e Documentacao;
- `docs/product/**`: Produto;
- `docs/architecture/**`: Arquitetura;
- `infra/**` ou `terraform/**`: DevOps;
- `k8s/**`: DevOps;
- `src/**/*.controller.ts`, `src/**/*.service.ts`: Engenharia;
- migrations ou schemas: Dados;
- workflows Temporal: Workflow;
- auth, permissions, secrets: Seguranca;
- telemetry, logs, metrics, traces: Observabilidade;
- tests ou specs: Qualidade.

## Bloqueios de merge

O merge deve ser bloqueado quando:

- PR nao referencia issue;
- issue esta `Blocked`;
- checks falham;
- revisao obrigatoria esta pendente;
- ADR necessaria nao foi criada;
- documentacao necessaria nao foi atualizada;
- tecnologia fora da stack oficial foi introduzida;
- secret ou dado sensivel foi exposto;
- criterio de aceite nao foi demonstrado.

## Registro na issue

Ao final, o Orquestrador deve registrar:

- link do PR;
- checks executados;
- revisoes realizadas;
- riscos residuais;
- decisao de merge;
- status da Definition of Done.

