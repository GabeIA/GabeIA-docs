# Fluxo de Desenvolvimento com GitHub Issues

## Nota de autoridade

Este documento explica o fluxo operacional. A decisao governante esta registrada na [ADR 0007](../../adr/0007-github-issues-govern-development-workflow.md).

Em caso de conflito, a ADR 0007 tem prioridade.

## Regra central

Todo trabalho de produto deve estar representado por uma GitHub Issue no repositorio do produto.

Agentes nao devem iniciar discovery, arquitetura, implementacao, revisao, deploy ou documentacao de produto sem issue associada.

O ciclo de selecao, contexto, bloqueio, handoff e encerramento do Orquestrador esta definido em [Ciclo de Execucao do Orquestrador](orchestrator-execution-cycle.md).

## Fluxo ponta a ponta

### 1. Intake

O usuario descreve uma necessidade, ideia, problema ou mudanca.

O Orquestrador deve:

- identificar se o pedido e de produto ou do proprio Gabe IA;
- criar issue no repositorio correto;
- classificar o tipo inicial;
- aplicar labels padrao;
- registrar contexto e duvidas;
- acionar o squad responsavel.

Issue comum:

- `Question`, quando faltar clareza;
- `Epic`, quando for uma capacidade grande;
- `Feature`, quando ja houver funcionalidade clara.

### 2. Refinamento de produto

O Squad de Produto transforma a ideia em escopo compreensivel.

Saidas esperadas na issue:

- problema;
- publico;
- objetivo;
- valor esperado;
- hipoteses;
- requisitos iniciais;
- criterios de aceite preliminares;
- duvidas humanas.

Estado esperado:

- `Refinement`

### 3. Requisitos e backlog

O Analista de Requisitos quebra a necessidade em issues menores.

Tipos comuns:

- `Epic`;
- `Feature`;
- `Story`;
- `Task`;
- `Question`.

Cada issue criada deve ter:

- objetivo;
- contexto;
- criterio de aceite;
- dependencias;
- squad sugerido;
- links para issues relacionadas.

Labels devem seguir o padrao definido em [Labels Padrao para GitHub Issues](../../templates/github-labels.md).

### 4. Arquitetura e ADRs de produto

O Squad de Arquitetura avalia impacto tecnico, stack obrigatoria e decisoes necessarias.

Quando uma decisao tecnica relevante for necessaria, deve ser criada issue do tipo `ADR Proposal` no repositorio do produto.

Saidas esperadas:

- proposta arquitetural;
- riscos;
- dependencias;
- ADRs necessarias;
- impacto em Dados, Workflow, DevOps, Seguranca e Observabilidade.

### 5. Planejamento tecnico

O Orquestrador converte o escopo aprovado em issues executaveis.

Cada issue deve ter Definition of Ready completa antes de entrar em `Ready`.

Checklist de Ready:

- objetivo claro;
- squad responsavel;
- agente responsavel;
- criterios de aceite;
- dependencias conhecidas;
- ADRs relevantes;
- stack oficial respeitada;
- bloqueios resolvidos.

### 6. Implementacao

O agente responsavel move a issue para `In Progress` e executa o trabalho.

Durante a execucao, o agente deve:

- atualizar progresso relevante na issue;
- registrar bloqueios;
- criar issues derivadas quando necessario;
- abrir pull request quando houver codigo;
- referenciar a issue no pull request.

### 7. Revisao

Entrega pronta para revisao vai para `In Review`.

Revisoes possiveis:

- revisao de codigo;
- revisao de arquitetura;
- revisao de seguranca;
- revisao de dados;
- revisao de observabilidade;
- revisao de documentacao.

Issues de revisao podem ser criadas quando a revisao for grande ou envolver outro squad.

### 8. QA e seguranca

Quando aplicavel, a issue passa por:

- `QA`;
- `Security Review`.

O Squad de Qualidade valida criterios de aceite.

O Squad de Seguranca valida riscos, autorizacao, dados sensiveis, secrets e aderencia aos guardrails.

### 9. Done

A issue so pode ir para `Done` quando cumprir Definition of Done.

Checklist de Done:

- criterios de aceite atendidos;
- testes ou validacoes executados;
- revisoes obrigatorias concluidas;
- documentacao atualizada;
- riscos residuais registrados;
- PR mergeado quando houver codigo;
- handoff ou release note criada quando aplicavel.

### 10. Release

Mudancas prontas para entrega podem ser agrupadas em issue do tipo `Release`.

Uma release deve consolidar:

- issues incluidas;
- PRs incluidos;
- riscos;
- validacoes;
- plano de deploy;
- plano de rollback;
- status de observabilidade;
- aprovacao humana quando necessaria.

## Handoffs entre squads

Quando um squad termina sua parte e outro precisa continuar, deve haver handoff registrado.

O handoff pode ser:

- uma issue do tipo `Handoff`;
- um comentario estruturado usando o [template de handoff](../../templates/handoff-template.md).

## Bloqueios

Quando faltar contexto, regra, ADR, criterio de aceite ou decisao humana, o agente deve:

1. mover ou marcar a issue como `Blocked`;
2. explicar o bloqueio;
3. criar ou atualizar issue `Question`;
4. aguardar resposta antes de continuar.

## Relacao com pull requests

Todo pull request deve referenciar uma ou mais issues.

Formato recomendado no PR:

```text
Closes #123
Refs #456
```

PR sem issue associada nao deve ser tratado como trabalho valido de produto.
