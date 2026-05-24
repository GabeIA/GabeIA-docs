# Stack Oficial do Gabe IA

## Nota de autoridade

Este documento explica a stack oficial. A decisao governante esta registrada na [ADR 0006](../../adr/0006-official-scalable-product-stack.md).

Em caso de conflito, a ADR 0006 tem prioridade.

## Principio central

Produtos criados pelo Gabe IA devem ser escalaveis por padrao e devem usar a stack oficial obrigatoriamente.

Agentes nao devem propor tecnologias fora da stack oficial. Quando um requisito parecer exigir uma tecnologia externa, o agente deve bloquear a execucao e pedir revisao humana do requisito ou do escopo.

Isso significa que a stack prioriza:

- arquitetura cloud-native;
- infraestrutura como codigo;
- containers;
- banco relacional robusto;
- observabilidade;
- seguranca;
- workflows duraveis;
- automacao de CI/CD;
- capacidade de evolucao para times e produtos maiores.

## Stack resumida

| Area | Padrao |
|---|---|
| Cloud | AWS |
| Infraestrutura | Terraform |
| Containers | Docker |
| Orquestracao | Amazon EKS |
| CI/CD | GitHub Actions |
| GitOps | Argo CD |
| Linguagem | TypeScript strict |
| Frontend | Next.js + React |
| UI | Tailwind CSS + shadcn/ui |
| Backend | Node.js + NestJS |
| Banco | PostgreSQL / Aurora PostgreSQL |
| Cache | Redis / ElastiCache |
| Mensageria | SQS, SNS, EventBridge |
| Streaming | Kafka/MSK para requisitos de streaming de alto volume |
| Workflows | Temporal |
| Billing | Stripe Billing |
| Testes | Vitest/Jest + Playwright |
| Observabilidade | OpenTelemetry + Sentry + Grafana stack |
| Seguranca | OWASP ASVS + GitHub security features |

## Regra de nao desvio

A stack oficial nao pode ser substituida por stack alternativa em repositorios de produto.

Nao e permitido:

- usar cloud diferente de AWS;
- remover EKS da arquitetura padrao;
- trocar PostgreSQL/Aurora como banco relacional principal;
- trocar NestJS como backend principal;
- trocar GitHub Actions como CI/CD;
- trocar Terraform como infraestrutura como codigo;
- usar BaaS/serverless como arquitetura principal;
- trocar OpenTelemetry como padrao de instrumentacao;
- usar ferramenta de observabilidade fora da Grafana stack sem decisao global neste repositorio.

Se um produto nao puder ser construido com esta stack, o agente deve parar e pedir decisao humana sobre o produto. O agente nao deve resolver o problema escolhendo outra stack.

## Stack por squad

### DevOps

O squad de DevOps deve operar com GitHub Actions, Terraform, AWS, Docker, EKS e Argo CD.

### Arquitetura

O squad de Arquitetura deve conhecer sistemas distribuidos, AWS, EKS, PostgreSQL, Redis, mensageria, Temporal, observabilidade e trade-offs de escala.

### Engenharia

O squad de Engenharia deve implementar com TypeScript strict, Node.js, NestJS, Next.js, testes automatizados e integracoes.

### Dados

O squad de Dados deve dominar PostgreSQL, Aurora PostgreSQL, modelagem relacional, indices, migrations, performance e estrategias de crescimento.

### Workflow

O squad de Workflow deve dominar Temporal, workers, retries, idempotencia e processos de longa duracao.

### Observabilidade

O squad de Observabilidade deve dominar OpenTelemetry, logs, metricas, traces, SLOs, alertas, dashboards e investigacao de incidentes.
