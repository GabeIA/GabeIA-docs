# ADR 0007: GitHub Issues governam o fluxo de desenvolvimento

## Status

Aceito

## Contexto

O Gabe IA deve desenvolver produtos SaaS em repositorios separados dentro da organizacao GitHub. Para que o trabalho dos agentes seja rastreavel, revisavel e auditavel, o processo de desenvolvimento precisa ter uma unidade operacional clara.

Sem um fluxo baseado em issues, agentes podem executar tarefas soltas, perder contexto, pular criterios de aceite, duplicar trabalho ou tomar decisoes sem historico.

## Decisao

Todo trabalho de desenvolvimento de produto sera governado por GitHub Issues no repositorio do produto.

Nenhum agente deve iniciar trabalho de produto sem uma issue aberta, classificada, com escopo minimo, criterio de aceite e squad/agente responsavel.

Issues serao usadas para:

- discovery;
- requisitos;
- ADRs de produto;
- arquitetura;
- modelagem de dados;
- workflows;
- implementacao;
- testes;
- seguranca;
- DevOps;
- observabilidade;
- documentacao;
- bugs;
- releases;
- decisoes pendentes;
- handoffs entre squads.

Labels padrao devem seguir o [template de labels](../templates/github-labels.md).

## Tipos de issue obrigatorios

| Tipo | Uso |
|---|---|
| Epic | Agrupa uma capacidade maior do produto |
| Feature | Funcionalidade entregavel para usuario ou negocio |
| Story | Comportamento especifico do usuario |
| Task | Trabalho tecnico ou operacional |
| Bug | Comportamento incorreto |
| ADR Proposal | Decisao tecnica ou operacional do produto |
| Review | Revisao de entrega, arquitetura, seguranca ou qualidade |
| Handoff | Transferencia formal entre squads |
| Release | Preparacao e validacao de entrega |
| Question | Duvida bloqueante que exige decisao humana |

## Estados obrigatorios

| Estado | Significado |
|---|---|
| Backlog | Item conhecido, ainda nao pronto para execucao |
| Refinement | Item sendo detalhado |
| Ready | Item pronto para execucao |
| In Progress | Agente trabalhando ativamente |
| Blocked | Execucao bloqueada por falta de contexto, decisao ou dependencia |
| In Review | Entrega aguardando revisao |
| QA | Entrega aguardando validacao funcional |
| Security Review | Entrega aguardando revisao de seguranca |
| Done | Entrega concluida e validada |
| Closed - Won't Do | Item encerrado sem execucao por decisao registrada |

## Regras operacionais

- Toda issue deve ter tipo, objetivo, contexto, squad responsavel e criterios de aceite.
- Toda issue deve usar labels padrao de tipo, squad e status.
- Toda implementacao deve estar ligada a uma issue.
- Todo pull request deve referenciar a issue que resolve ou impacta.
- Toda issue de implementacao deve ter criterio de aceite verificavel.
- Toda issue bloqueada deve explicar o motivo do bloqueio e a decisao necessaria.
- Toda decisao arquitetural relevante encontrada durante uma issue deve gerar ou atualizar ADR de produto.
- Todo handoff entre squads deve ser registrado em issue ou comentario estruturado.
- Todo agente deve atualizar a issue com progresso relevante, bloqueios e resultado.
- Issues de produto vivem no repositorio do produto, nao no `GabeIA-docs`.
- Issues para evoluir o proprio Gabe IA podem viver no repositorio `GabeIA-docs`.

## Definition of Ready

Uma issue so pode ir para `Ready` quando tiver:

- objetivo claro;
- contexto suficiente;
- tipo definido;
- squad responsavel;
- agente responsavel ou criterio para selecao do agente;
- criterios de aceite;
- dependencias conhecidas;
- ADRs relevantes linkadas;
- stack oficial respeitada;
- decisao humana registrada quando necessaria.

## Definition of Done

Uma issue so pode ir para `Done` quando:

- criterios de aceite forem atendidos;
- testes ou validacoes relevantes forem executados;
- revisoes obrigatorias forem concluidas;
- documentacao necessaria for atualizada;
- riscos residuais forem registrados;
- pull request relacionado for mergeado quando houver codigo;
- handoff ou release note for criada quando aplicavel.

## Consequencias

GitHub Issues passa a ser o trilho operacional dos agentes em repositorios de produto.

O orquestrador deve criar, classificar, atualizar e consultar issues durante o desenvolvimento.

Agentes nao devem tratar conversas soltas como autorizacao suficiente para executar trabalho de produto.

## Guardrails

- O agente nao deve executar trabalho sem issue associada.
- O agente nao deve mover issue para `Ready` sem Definition of Ready completa.
- O agente nao deve mover issue para `Done` sem Definition of Done completa.
- O agente deve bloquear a issue quando faltar contexto essencial.
- O agente deve criar issue `Question` quando a decisao humana for necessaria.
- O agente deve respeitar a stack obrigatoria definida na [ADR 0006](0006-official-scalable-product-stack.md).

## Relacionamentos

- ADRs relacionados:
  - [ADR 0001](0001-repository-as-operational-source-of-truth.md)
  - [ADR 0002](0002-adrs-govern-agent-execution.md)
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0009](0009-official-product-repository-template.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
- Templates impactados:
  - [Template de tarefa](../templates/task-template.md)
  - [Template de GitHub Issue](../templates/github-issue-template.md)
