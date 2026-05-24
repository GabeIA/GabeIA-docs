# Arquitetura Conceitual

## Visao geral

O Gabe IA pode ser pensado como uma plataforma com quatro grandes camadas:

1. Interface com o usuario
2. Orquestrador
3. Squads de agentes
4. Memoria e ferramentas

## 1. Interface com o usuario

Camada onde o usuario descreve objetivos, acompanha progresso, aprova decisoes e revisa entregas.

Possiveis formatos:

- chat;
- painel web;
- kanban;
- editor de documentos;
- visualizador de arquitetura;
- historico de decisoes.

## 2. Orquestrador

O orquestrador e o nucleo do sistema. Ele entende o objetivo do usuario, quebra o trabalho em etapas, seleciona agentes, acompanha o estado das tarefas e consolida respostas.

Responsabilidades principais:

- interpretar pedidos do usuario;
- manter o plano de trabalho;
- escolher qual agente deve atuar;
- controlar dependencias entre tarefas;
- pedir validacao humana quando necessario;
- consolidar entregas;
- registrar decisoes importantes.

## 3. Squads de agentes

Squads sao grupos de agentes especialistas organizados por fase ou area de responsabilidade.

Exemplos:

- Squad de Produto;
- Squad de Arquitetura;
- Squad de Engenharia;
- Squad de Dados;
- Squad de Workflow;
- Squad de Qualidade;
- Squad de DevOps;
- Squad de Seguranca;
- Squad de Observabilidade;
- Squad de Documentacao.

## 4. Memoria e ferramentas

Essa camada guarda contexto e conecta o sistema ao mundo externo.

Tipos de memoria:

- memoria do produto;
- memoria tecnica;
- decisoes arquiteturais;
- backlog;
- tarefas;
- historico de conversas;
- padroes do projeto;
- erros conhecidos;
- aprendizados.

Ferramentas possiveis:

- repositorio Git;
- editor de codigo;
- runner de testes;
- banco de dados;
- sistema de issues;
- deploy;
- documentacao;
- navegador;
- ferramentas de design.

## Fluxo conceitual

```mermaid
flowchart TD
    U[Usuario] --> I[Interface]
    I --> O[Orquestrador]
    O --> M[Memoria compartilhada]
    O --> P[Squad de Produto]
    O --> A[Squad de Arquitetura]
    O --> E[Squad de Engenharia]
    O --> DATA[Squad de Dados]
    O --> W[Squad de Workflow]
    O --> Q[Squad de Qualidade]
    O --> S[Squad de Seguranca]
    O --> DEVOPS[Squad de DevOps]
    O --> OBS[Squad de Observabilidade]
    O --> DOC[Squad de Documentacao]
    P --> M
    A --> M
    E --> M
    DATA --> M
    W --> M
    Q --> M
    S --> M
    DEVOPS --> M
    OBS --> M
    DOC --> M
```

## Stack oficial

A stack oficial para produtos Gabe IA e definida pela [ADR 0006](../../adr/0006-official-scalable-product-stack.md). O sistema e AWS-first, cloud-native e orientado a produtos SaaS escalaveis.

## Decisoes importantes

Antes de executar trabalho, o projeto precisa definir com clareza:

- quais agentes existem;
- como eles conversam;
- quem decide o proximo passo;
- onde o contexto fica salvo;
- como uma entrega e validada;
- como o humano aprova ou corrige o rumo.

Escolhas fora da stack oficial nao sao permitidas para produtos Gabe IA.
