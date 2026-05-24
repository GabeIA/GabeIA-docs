# Squads e Agentes

## Nota de autoridade

Este documento e explicativo. A definicao operacional dos squads e agentes vive em [`/squads`](../../squads/README.md), e a governanca do sistema vive em [`/adr`](../../adr/README.md).

Em caso de conflito, os ADRs aceitos tem prioridade.

## Modelo inicial

O Gabe IA deve organizar agentes em squads. Cada squad cobre uma area do desenvolvimento de sistemas.

## Squad de Produto

Responsavel por transformar ideias em clareza de negocio.

Agentes sugeridos:

- Estrategista de Produto;
- Analista de Requisitos;
- Especialista em SaaS;
- Priorizador de Backlog.

Entregas:

- visao do produto;
- publico-alvo;
- proposta de valor;
- requisitos funcionais;
- requisitos nao funcionais;
- backlog inicial;
- criterios de aceite.

## Squad de Arquitetura

Responsavel por definir a estrutura tecnica do sistema.

Agentes sugeridos:

- Arquiteto de Software;
- Arquiteto de Dados;
- Especialista em Integracoes;
- Revisor de Decisoes Tecnicas.

Entregas:

- arquitetura conceitual;
- desenho de modulos;
- modelo de dados;
- decisoes arquiteturais;
- riscos tecnicos;
- recomendacoes de tecnologia.

## Squad de Engenharia

Responsavel pela implementacao do sistema.

Agentes sugeridos:

- Engenheiro Backend;
- Engenheiro Frontend;
- Engenheiro Full Stack;
- Revisor de Codigo;
- Integrador.

Entregas:

- codigo-fonte;
- componentes;
- endpoints;
- integracoes;
- migracoes;
- revisoes tecnicas.

Stack principal:

- TypeScript strict;
- Node.js;
- NestJS;
- Next.js;
- React;
- Tailwind CSS;
- shadcn/ui.

## Squad de Dados

Responsavel pela modelagem, integridade, performance e evolucao da camada de dados.

Agentes definidos:

- Arquiteto de Dados.

Stack principal:

- PostgreSQL;
- Amazon Aurora PostgreSQL;
- migrations;
- indices;
- estrategias de multi-tenancy SaaS.

## Squad de Workflow

Responsavel por processos duraveis, assincronos e resilientes.

Agentes definidos:

- Engenheiro de Workflows Temporal.

Stack principal:

- Temporal;
- workers;
- retries;
- idempotencia;
- compensacao;
- eventos.

## Squad de Qualidade

Responsavel por validar comportamento, estabilidade e regressao.

Agentes sugeridos:

- QA Funcional;
- Engenheiro de Testes;
- Analista de Criterios de Aceite;
- Revisor de Regressao.

Entregas:

- plano de testes;
- testes automatizados;
- checklist de validacao;
- relatorio de bugs;
- criterios de aceite verificados.

## Squad de Seguranca

Responsavel por reduzir riscos de seguranca, privacidade e abuso.

Agentes sugeridos:

- Especialista em Seguranca de Aplicacoes;
- Especialista em Autenticacao;
- Especialista em Privacidade;
- Revisor de Permissoes.

Entregas:

- analise de riscos;
- checklist de seguranca;
- revisao de autenticacao;
- revisao de autorizacao;
- recomendacoes de privacidade.

## Squad de DevOps

Responsavel por ambiente, entrega e operacao.

Agentes definidos:

- Engenheiro DevOps;
- Engenheiro de CI/CD;
- Engenheiro de Plataforma.

Entregas:

- estrategia de deploy;
- configuracao de ambientes;
- monitoramento;
- logs;
- alertas;
- recomendacoes de infraestrutura.

Stack principal:

- GitHub Actions;
- Terraform;
- AWS;
- Docker;
- Amazon EKS;
- Argo CD.

## Squad de Observabilidade

Responsavel por logs, metricas, traces, SLOs, alertas e investigacao operacional.

Agentes definidos:

- Engenheiro de Observabilidade.

Stack principal:

- OpenTelemetry;
- Sentry;
- Grafana stack.

## Squad de Documentacao

Responsavel por registrar o conhecimento do projeto.

Agentes sugeridos:

- Redator Tecnico;
- Curador de Decisoes;
- Documentador de API;
- Editor de Guias.

Entregas:

- documentacao do produto;
- documentacao tecnica;
- guias de uso;
- historico de decisoes;
- changelog.
