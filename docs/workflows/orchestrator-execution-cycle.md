# Ciclo de Execucao do Orquestrador

## Nota de autoridade

Este documento explica o ciclo operacional do Orquestrador. A decisao governante esta registrada na [ADR 0008](../../adr/0008-orchestrator-execution-cycle.md).

Em caso de conflito, a ADR 0008 tem prioridade.

## Objetivo

Definir como o Orquestrador transforma entradas em trabalho rastreavel, governado por ADRs, executado por agentes especializados e validado por issues no GitHub.

## Ciclo resumido

```mermaid
flowchart TD
    A[Entrada] --> B[Identificar repositorio-alvo]
    B --> C[Verificar ou criar issue]
    C --> D[Classificar issue]
    D --> E[Validar Definition of Ready]
    E -->|Incompleta| X[Block + Question]
    E -->|Completa| F[Carregar contexto obrigatorio]
    F --> G[Selecionar squad e agente]
    G --> H[Avaliar guardrails]
    H -->|Violacao| X
    H -->|OK| I[Executar trabalho]
    I --> J[Registrar progresso]
    J --> K{Precisa handoff?}
    K -->|Sim| L[Registrar handoff]
    K -->|Nao| M[Acionar revisao]
    L --> M
    M --> N[Validar Definition of Done]
    N -->|Incompleta| I
    N -->|Completa| O[Encerrar issue]
```

## Etapas

### 1. Receber entrada

Entradas validas incluem pedido humano, issue, comentario, pull request, falha de CI/CD, revisao pendente, release pendente, bloqueio de agente ou handoff.

O Orquestrador deve transformar qualquer entrada em uma GitHub Issue ou associar a uma issue existente.

### 2. Identificar repositorio-alvo

O trabalho pertence ao `GabeIA-docs` quando for governanca, docs, templates, squads ou ADRs globais.

O trabalho pertence a um repositorio de produto quando for desenvolvimento de produto SaaS.

### 3. Verificar ou criar issue

Se ja existir issue adequada, o Orquestrador deve usa-la.

Se nao existir, deve criar issue seguindo o [template de GitHub Issue](../../templates/github-issue-template.md).

Sem issue, nao ha execucao.

### 4. Classificar issue

O Orquestrador deve definir tipo, squad responsavel, labels padrao, prioridade, riscos e estado inicial.

Labels devem seguir [Labels Padrao para GitHub Issues](../../templates/github-labels.md).

### 5. Validar Definition of Ready

Antes de execucao, a issue precisa atender a Definition of Ready da ADR 0007.

Se faltar contexto, criterio de aceite, squad, agente, ADR ou decisao humana, o Orquestrador deve bloquear a issue.

### 6. Carregar contexto obrigatorio

O Orquestrador deve carregar contexto nesta ordem:

1. ADRs aceitos do `GabeIA-docs`;
2. stack obrigatoria;
3. fluxo de issues;
4. ADRs do produto;
5. issue atual;
6. PR relacionado, se houver;
7. README do squad;
8. arquivo individual do agente;
9. templates aplicaveis;
10. documentacao explicativa.

A politica detalhada de contexto esta definida em [Politica de Contexto dos Agentes](../context/agent-context-policy.md).

### 7. Selecionar squad e agente

O Orquestrador deve usar a [Issue Routing Matrix](issue-routing-matrix.md).

Quando a issue envolver mais de um squad, o Orquestrador deve definir squad lider, squads consultados, ordem de handoff e revisoes obrigatorias.

### 8. Avaliar guardrails

Antes de executar, o Orquestrador deve verificar issue, Definition of Ready, stack oficial, escopo do agente, decisoes humanas pendentes, conflitos entre ADRs e riscos.

Se qualquer item falhar, a execucao deve ser bloqueada.

### 9. Executar ou bloquear

Se tudo estiver valido, o Orquestrador aciona o agente.

Se houver bloqueio, o Orquestrador deve marcar issue como `Blocked`, explicar o motivo, criar ou atualizar issue `Question` e registrar o proximo passo esperado.

### 10. Registrar progresso

Durante a execucao, o Orquestrador ou agente deve atualizar a issue com trabalho realizado, arquivos impactados, decisoes, bloqueios, riscos, PRs e handoffs.

### 11. Fazer handoff

Quando outro squad precisar continuar, o Orquestrador deve registrar handoff usando issue `Handoff` ou comentario estruturado pelo [template de handoff](../../templates/handoff-template.md).

### 12. Acionar revisao

Antes de Done, o Orquestrador deve acionar revisoes relevantes: Produto, Arquitetura, Dados, Workflow, Qualidade, Seguranca, DevOps, Observabilidade e Documentacao.

### 13. Validar Definition of Done

Issue nao deve ser encerrada se houver criterio de aceite, revisao, teste, documentacao, risco, PR ou handoff pendente.

### 14. Encerrar ou devolver para trabalho

Se Definition of Done estiver completa, a issue pode ir para `Done`.

Se nao estiver completa, a issue deve voltar para o estado adequado: `In Progress`, `In Review`, `QA`, `Security Review` ou `Blocked`.
