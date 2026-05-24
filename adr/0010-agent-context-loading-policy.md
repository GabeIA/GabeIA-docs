# ADR 0010: Politica de carregamento de contexto dos agentes

## Status

Aceito

## Contexto

O Gabe IA depende de agentes especializados para executar trabalho com precisao. Esses agentes so conseguem ser consistentes se receberem contexto suficiente, correto, atualizado e governado por uma ordem de autoridade clara.

Contexto insuficiente ou carregado na ordem errada pode fazer agentes ignorarem ADRs, violarem a stack obrigatoria, executarem trabalho sem issue, duplicarem decisoes, aplicarem regras de outro produto ou confundirem documentacao explicativa com regra operacional.

## Decisao

O Gabe IA adotara uma politica obrigatoria de carregamento de contexto antes de qualquer execucao de agente.

O Orquestrador deve montar um pacote de contexto para cada execucao. O agente so pode executar depois que esse pacote estiver completo o suficiente para a tarefa.

## Ordem de autoridade

Quando houver conflito entre fontes, a ordem de autoridade e:

1. ADRs aceitos do `GabeIA-docs`;
2. ADR 0006: stack oficial obrigatoria;
3. ADR 0007: fluxo por GitHub Issues;
4. ADR 0008: ciclo de execucao do Orquestrador;
5. ADRs aceitos do repositorio do produto;
6. GitHub Issue atual;
7. pull request relacionado;
8. `.gabeia/context.md` do produto;
9. `.gabeia/product-config.md` do produto;
10. `.gabeia/squad-routing.md` do produto;
11. README do squad;
12. arquivo individual do agente;
13. templates aplicaveis;
14. documentacao explicativa em `docs/`;
15. conversa atual com o humano.

Conversas humanas podem esclarecer contexto, mas nao substituem ADRs, issues ou arquivos versionados quando a decisao precisar ser permanente.

## Contexto minimo por execucao

Toda execucao deve carregar:

- issue atual;
- tipo, labels e estado da issue;
- criterios de aceite;
- ADRs globais relevantes;
- ADRs locais relevantes;
- stack oficial;
- arquivo do squad;
- arquivo do agente;
- templates aplicaveis;
- contexto local do produto;
- PR relacionado, se houver.

## Contexto por tipo de trabalho

| Trabalho | Contexto adicional obrigatorio |
|---|---|
| Produto | visao, requisitos, backlog, publico, regras de negocio |
| Arquitetura | ADRs, overview de arquitetura, stack, riscos, modulos |
| Engenharia | issue, criterios de aceite, arquitetura, stack, arquivos impactados, testes |
| Dados | modelo de dados, ADRs de dados, migrations, requisitos de privacidade |
| Workflow | processos, eventos, requisitos de idempotencia, falhas e compensacao |
| Qualidade | criterios de aceite, requisitos, bugs, evidencias, testes |
| Seguranca | auth, autorizacao, dados sensiveis, secrets, riscos |
| DevOps | ambientes, CI/CD, Terraform, EKS, deploy, secrets |
| Observabilidade | servicos criticos, logs, metricas, traces, SLOs |
| Documentacao | ADRs, mudancas, publico do documento, fonte da verdade |

## Condicoes de contexto insuficiente

O contexto e insuficiente quando:

- nao ha issue associada;
- issue nao tem objetivo claro;
- issue nao tem criterio de aceite quando necessario;
- squad ou agente nao estao definidos;
- ADR relevante esta ausente;
- ha conflito entre ADRs;
- stack oficial nao foi considerada;
- documentos do produto estao ausentes ou desatualizados;
- decisao humana pendente afeta a execucao;
- agente nao consegue diferenciar fato confirmado de hipotese.

## Consequencias

Agentes passam a depender de contexto estruturado antes de agir.

O Orquestrador passa a ser responsavel por montar, validar e registrar o pacote de contexto.

Execucoes podem ser bloqueadas por falta de contexto. Isso e comportamento esperado, nao falha do sistema.

## Guardrails

- O agente nao deve executar com contexto incompleto.
- O agente deve declarar lacunas de contexto antes de pedir decisao humana.
- O agente nao deve usar suposicao como fato.
- O agente nao deve tratar documentacao explicativa como regra quando houver ADR aplicavel.
- O agente deve citar ADRs ou arquivos relevantes ao justificar decisoes operacionais.
- O Orquestrador deve registrar na issue quais fontes de contexto foram usadas.
- Quando o contexto precisar virar regra permanente, deve ser registrado em ADR, issue ou arquivo versionado.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0001](0001-repository-as-operational-source-of-truth.md)
  - [ADR 0002](0002-adrs-govern-agent-execution.md)
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0009](0009-official-product-repository-template.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
- Documentos relacionados:
  - [Politica de contexto dos agentes](../docs/context/agent-context-policy.md)
- Templates impactados:
  - [Pacote de contexto](../templates/context-package-template.md)
