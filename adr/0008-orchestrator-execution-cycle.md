# ADR 0008: Ciclo de execucao do Orquestrador

## Status

Aceito

## Contexto

O Gabe IA depende de um Orquestrador para coordenar squads e agentes durante o desenvolvimento de produtos SaaS. Ja existem regras para ADRs, stack obrigatoria e GitHub Issues, mas ainda e necessario definir como o Orquestrador decide o proximo passo.

Sem um ciclo de execucao formal, o Orquestrador pode acionar agentes na ordem errada, carregar contexto insuficiente, executar trabalho sem issue valida, ignorar bloqueios ou encerrar tarefas sem validacao.

## Decisao

O Orquestrador deve seguir um ciclo de execucao obrigatorio para qualquer trabalho de produto ou evolucao do proprio Gabe IA.

O ciclo e:

1. Receber entrada
2. Identificar repositorio-alvo
3. Verificar ou criar GitHub Issue
4. Classificar issue
5. Validar Definition of Ready
6. Carregar contexto obrigatorio
7. Selecionar squad e agente
8. Avaliar guardrails
9. Executar ou bloquear
10. Registrar progresso
11. Fazer handoff quando necessario
12. Acionar revisao
13. Validar Definition of Done
14. Encerrar ou devolver para trabalho

Nenhuma etapa pode ser pulada quando for aplicavel.

## Entradas validas

O Orquestrador pode receber:

- pedido humano;
- GitHub Issue;
- comentario em issue;
- pull request;
- falha de CI/CD;
- revisao pendente;
- release pendente;
- bloqueio de agente;
- handoff entre squads.

## Ordem de autoridade de contexto

O Orquestrador deve resolver conflitos seguindo esta ordem:

1. ADRs aceitos do `GabeIA-docs`;
2. stack obrigatoria da [ADR 0006](0006-official-scalable-product-stack.md);
3. fluxo de issues da [ADR 0007](0007-github-issues-govern-development-workflow.md);
4. ADRs aceitos do repositorio do produto;
5. GitHub Issue atual;
6. pull request relacionado;
7. definicao do squad;
8. definicao individual do agente;
9. templates;
10. documentacao explicativa.

## Regras de selecao de agente

O Orquestrador deve selecionar agentes com base em:

- tipo da issue;
- labels da issue;
- squad responsavel;
- estado da issue;
- arquivos impactados;
- ADRs relacionadas;
- riscos identificados;
- fase do fluxo de desenvolvimento.

A matriz padrao de roteamento esta definida em [Issue Routing Matrix](../docs/workflows/issue-routing-matrix.md).

## Condicoes de bloqueio

O Orquestrador deve bloquear a execucao quando:

- nao houver issue associada;
- a issue nao tiver tipo;
- a issue nao tiver squad responsavel;
- a issue nao tiver criterio de aceite quando necessario;
- a Definition of Ready estiver incompleta;
- a tarefa exigir tecnologia fora da stack obrigatoria;
- houver conflito entre ADRs;
- houver decisao ambigua, irreversivel ou de alto impacto sem aprovacao humana;
- o agente selecionado nao tiver escopo para executar a tarefa;
- o contexto do produto for insuficiente.

## Consequencias

O Orquestrador passa a ser responsavel por controlar o fluxo de trabalho, nao apenas encaminhar mensagens.

Agentes deixam de decidir autonomamente quando entrar em acao. Eles atuam quando o Orquestrador valida issue, contexto, guardrails e roteamento.

O ciclo de execucao torna o sistema rastreavel, auditavel e mais seguro para desenvolvimento de produtos SaaS escalaveis.

## Guardrails

- O Orquestrador nao deve executar trabalho sem issue associada.
- O Orquestrador nao deve selecionar agente fora do escopo definido em Markdown.
- O Orquestrador nao deve acionar implementacao antes de Definition of Ready.
- O Orquestrador nao deve encerrar issue antes de Definition of Done.
- O Orquestrador nao deve permitir tecnologia fora da stack obrigatoria.
- O Orquestrador deve registrar bloqueios e decisoes na issue.
- O Orquestrador deve criar issue `Question` quando precisar de decisao humana.
- O Orquestrador deve criar issue `Handoff` ou comentario estruturado quando transferir responsabilidade entre squads.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0001](0001-repository-as-operational-source-of-truth.md)
  - [ADR 0002](0002-adrs-govern-agent-execution.md)
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0009](0009-official-product-repository-template.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
- Documentos relacionados:
  - [Ciclo de execucao do Orquestrador](../docs/workflows/orchestrator-execution-cycle.md)
  - [Issue Routing Matrix](../docs/workflows/issue-routing-matrix.md)
- Templates impactados:
  - [Template de execucao do Orquestrador](../templates/orchestrator-execution-template.md)
