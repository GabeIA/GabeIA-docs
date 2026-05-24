# ADR 0006: Stack oficial escalavel para produtos Gabe IA

## Status

Aceito

## Contexto

O Gabe IA deve desenvolver produtos SaaS escalaveis por padrao. Para que os agentes sejam precisos, consistentes e capazes de especializacao profunda, o sistema precisa definir uma stack oficial.

Sem uma stack oficial, cada produto e cada agente poderiam tomar decisoes tecnologicas diferentes, aumentando variabilidade, risco, custo de manutencao e dificuldade de revisao.

O objetivo desta decisao nao e escolher a stack mais simples para MVPs rapidos. O objetivo e escolher uma base sofisticada, robusta e escalavel, adequada para produtos SaaS que possam crescer com seguranca, observabilidade, automacao e governanca.

## Decisao

O Gabe IA adotara uma stack oficial obrigatoria, AWS-first, cloud-native, orientada a containers, infraestrutura como codigo, workflows duraveis e observabilidade.

Esta stack nao e apenas uma preferencia. Ela e uma restricao operacional do sistema. Produtos desenvolvidos pelo Gabe IA nao devem sair desta stack.

### Stack base

| Camada | Stack oficial |
|---|---|
| Organizacao e codigo | GitHub Organization + GitHub repositories |
| Controle de versao | Git |
| CI/CD | GitHub Actions |
| Infraestrutura como codigo | Terraform |
| Cloud principal | AWS |
| Containers | Docker |
| Orquestracao de containers | Amazon EKS |
| Deploy continuo / GitOps | Argo CD |
| Linguagem principal | TypeScript em modo strict |
| Package manager | pnpm |
| Frontend web | Next.js + React |
| UI | Tailwind CSS + shadcn/ui |
| Backend/API | Node.js + TypeScript, com NestJS como padrao inicial para APIs estruturadas |
| Banco relacional principal | PostgreSQL |
| Banco gerenciado escalavel | Amazon Aurora PostgreSQL |
| Cache | Redis via AWS ElastiCache |
| Mensageria inicial | Amazon SQS, SNS e EventBridge |
| Streaming de eventos | Amazon MSK/Kafka para requisitos de streaming de alto volume |
| Workflows duraveis | Temporal |
| Billing SaaS | Stripe Billing |
| Testes unitarios/integrados | Vitest como padrao para TypeScript; Jest apenas quando exigido pelo framework oficial usado |
| Testes E2E | Playwright |
| Observabilidade | OpenTelemetry como padrao de instrumentacao |
| Erros de aplicacao | Sentry |
| Metricas/logs/traces | OpenTelemetry com Grafana stack como padrao operacional |
| Seguranca | OWASP ASVS + GitHub security features |
| Documentacao | Markdown, ADRs e Storybook quando houver design system/componentes reutilizaveis |

### Stack por squad

| Squad | Especializacao tecnologica obrigatoria |
|---|---|
| Produto | SaaS, requisitos, billing, metricas de produto, criterios de aceite |
| Arquitetura | AWS, EKS, sistemas distribuidos, modularidade, ADRs, trade-offs |
| Engenharia | TypeScript, Node.js, NestJS, Next.js, APIs, testes, integracoes |
| Dados | PostgreSQL, Aurora PostgreSQL, modelagem, indices, migrations, performance |
| Workflow | Temporal, workers, retries, idempotencia, processos longos |
| Qualidade | Vitest/Jest, Playwright, testes de contrato, regressao |
| Seguranca | OWASP ASVS, auth, autorizacao, secrets, supply chain |
| DevOps | GitHub Actions, Terraform, AWS, Docker, EKS, Argo CD |
| Observabilidade | OpenTelemetry, logs, metricas, traces, SLOs, alertas |
| Documentacao | Markdown, ADRs, documentacao para humanos e agentes |

## Consequencias

Produtos criados pelo Gabe IA devem usar esta stack obrigatoriamente.

Agentes devem ser treinados, definidos e avaliados de acordo com esta stack.

Desvios da stack oficial nao sao permitidos.

O uso de tecnologias fora desta stack, incluindo BaaS completo, deploy puramente serverless, cloud alternativa, banco principal alternativo, CI/CD alternativo ou runtime backend alternativo, nao deve ser proposto nem executado por agentes.

Se um requisito parecer exigir tecnologia fora da stack, o agente deve bloquear a execucao e pedir decisao humana sobre o requisito, escopo ou desenho do produto. O agente nao deve propor substituicao de stack.

## Guardrails

- O agente nao deve escolher, propor ou executar tecnologia fora desta stack.
- O agente deve priorizar escalabilidade, observabilidade, seguranca e manutencao sobre velocidade de prototipagem quando houver conflito.
- O agente deve separar decisoes globais da stack oficial de decisoes especificas do produto.
- O agente nao deve alterar cloud provider, banco principal, arquitetura de deploy, runtime backend, modelo de CI/CD ou modelo de autenticacao para fora da stack oficial.
- O agente deve considerar custo operacional, complexidade e maturidade da equipe ao propor o uso de EKS, Temporal, Kafka/MSK ou outras pecas avancadas.
- O agente nao deve introduzir Kafka/MSK se SQS/SNS/EventBridge atenderem ao requisito com menor complexidade.
- O agente deve registrar decisoes arquiteturais relevantes em ADR.
- O agente deve bloquear a tarefa quando a unica solucao aparente exigir sair da stack oficial.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0001](0001-repository-as-operational-source-of-truth.md)
  - [ADR 0002](0002-adrs-govern-agent-execution.md)
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
- Squads impactados:
  - Todos
- Templates impactados:
  - [Template de agente](../templates/agent-template.md)
  - [Template de squad](../templates/squad-template.md)
