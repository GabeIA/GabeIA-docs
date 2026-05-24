# Fluxo de Desenvolvimento

## Objetivo

Definir um fluxo inicial para o Gabe IA coordenar squads de agentes durante a criacao de um sistema SaaS.

## Nota de autoridade

Este documento e explicativo. O fluxo operacional baseado em GitHub Issues esta definido em [Fluxo de Desenvolvimento com GitHub Issues](../workflows/github-issue-development-process.md) e governado pela [ADR 0007](../../adr/0007-github-issues-govern-development-workflow.md).

Nenhum agente deve executar trabalho de produto sem issue associada.

## Etapas

### 1. Descoberta

O usuario descreve a ideia, o problema, o publico e o objetivo do produto.

Squads envolvidos:

- Produto;
- Engenharia.

Entregas:

- resumo do produto;
- publico-alvo;
- problema principal;
- proposta de valor;
- hipoteses;
- riscos iniciais.

### 2. Requisitos

A ideia e transformada em requisitos claros.

Squads envolvidos:

- Produto;
- Arquitetura;
- Qualidade.

Entregas:

- requisitos funcionais;
- requisitos nao funcionais;
- criterios de aceite;
- backlog inicial;
- escopo do MVP.

### 3. Arquitetura

O sistema e desenhado tecnicamente antes da implementacao.

Squads envolvidos:

- Arquitetura;
- Dados;
- Workflow;
- Seguranca;
- DevOps.

Entregas:

- arquitetura conceitual;
- modulos principais;
- modelo de dados;
- integracoes;
- fluxos assincronos;
- riscos tecnicos;
- decisoes arquiteturais.

### 4. Design de experiencia

Os fluxos e telas principais sao definidos.

Squads envolvidos:

- Produto;
- Engenharia;
- Qualidade.

Entregas:

- jornadas;
- mapa de telas;
- fluxos de navegacao;
- estados principais;
- criterios de usabilidade.

### 5. Planejamento de implementacao

O trabalho e quebrado em tarefas executaveis.

Squads envolvidos:

- Orquestrador;
- Engenharia;
- Dados;
- Workflow;
- Qualidade;
- DevOps.

Entregas:

- plano de execucao;
- tarefas tecnicas;
- ordem de implementacao;
- dependencias;
- criterios de pronto.

### 6. Implementacao

Os agentes de engenharia constroem o sistema.

Squads envolvidos:

- Engenharia;
- Dados;
- Workflow;
- Qualidade;
- Seguranca;
- Observabilidade;
- Documentacao.

Entregas:

- codigo;
- testes;
- revisoes;
- documentacao tecnica;
- ajustes de seguranca.

### 7. Validacao

O sistema e testado contra os requisitos e criterios de aceite.

Squads envolvidos:

- Qualidade;
- Produto;
- Seguranca;
- Engenharia.

Entregas:

- relatorio de validacao;
- bugs encontrados;
- riscos pendentes;
- recomendacao de liberacao ou ajuste.

### 8. Entrega e evolucao

O produto e publicado, monitorado e melhorado.

Squads envolvidos:

- DevOps;
- Observabilidade;
- Produto;
- Documentacao;
- Qualidade.

Entregas:

- deploy;
- monitoramento;
- changelog;
- feedbacks;
- backlog evolutivo.
