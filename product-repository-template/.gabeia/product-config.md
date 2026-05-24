# Configuracao do Produto

## Identificacao

- Nome do produto:
- Slug:
- Repositorio GitHub:
- Organizacao GitHub:

## Status

Discovery | Planejamento | Implementacao | Beta | Producao | Manutencao

## Stack

Este produto usa obrigatoriamente a stack oficial do Gabe IA.

- Cloud: AWS
- CI/CD: GitHub Actions
- IaC: Terraform
- Containers: Docker
- Orquestracao: Amazon EKS
- Backend: TypeScript + Node.js + NestJS
- Frontend: TypeScript + Next.js + React
- UI: Tailwind CSS + shadcn/ui
- Banco: PostgreSQL / Aurora PostgreSQL
- Cache: Redis / ElastiCache
- Mensageria: SQS, SNS, EventBridge
- Workflows: Temporal
- Observabilidade: OpenTelemetry + Sentry + Grafana stack
- Testes: Vitest + Playwright

## Ambientes

- local:
- preview:
- dev:
- staging:
- prod:

## Branches protegidas

- main
- develop, quando usado pelo produto

## Quality gates obrigatorios

- GitHub Issue associada
- Pull Request
- GitHub Actions
- Revisoes obrigatorias por area impactada
- Sem tecnologia fora da stack oficial
- Sem secrets expostos
- Testes proporcionais ao risco
- Documentacao atualizada quando houver mudanca de comportamento
- Plano de rollback para staging e prod

## Deploy e release

- GitOps com Argo CD
- Amazon EKS como plataforma de workloads
- Imagens Docker versionadas
- Release SemVer
- Staging antes de producao
- Smoke tests pos-deploy
- Producao exige aprovacao humana

## CI/CD

- GitHub Actions
- Branch protection
- Checks obrigatorios
- Terraform fmt e validate
- Build e scan de imagem Docker
- Publicacao de artefatos versionados

## Testes

- Unitarios
- Integracao
- Contrato quando aplicavel
- E2E com Playwright
- Smoke tests
- Test data sintetico

## Seguranca

- Secrets nao devem ser registrados no repositorio
- Producao exige aprovacao humana
- IAM exige revisao de Seguranca e DevOps
- Dados reais de producao nao devem ser usados sem politica explicita

## Observabilidade

- OpenTelemetry
- Sentry
- Grafana stack
- SLOs para fluxos criticos
- Alertas acionaveis
- Postmortem para SEV1 e SEV2

## Dados

- PostgreSQL / Aurora PostgreSQL
- Multi-tenancy por tenant_id ou equivalente
- Migrations versionadas e revisadas
- Backup, restore, RPO e RTO definidos
- PII e dados sensiveis classificados
- Auditoria para eventos sensiveis

## Billing

- Stripe Billing
- Planos definidos
- Entitlements definidos
- Webhooks seguros e idempotentes
- Auditoria financeira
- Testes de fluxo critico de billing

## Identidade

- AWS Cognito
- Cognito configurado via Terraform
- RBAC por tenant
- Autorizacao validada no backend
- MFA quando aplicavel
- Auditoria de eventos sensiveis de identidade

## Arquitetura de aplicacao

- Monorepo TypeScript com pnpm workspaces
- Frontend em Next.js
- Backend em NestJS
- Contratos compartilhados em packages/contracts
- Modulos backend por dominio
- Autorizacao backend obrigatoria
- Tenant context explicito
- Testes por camada

## Integracoes externas

- Adapters obrigatorios
- Timeouts
- Retries seguros
- Idempotencia
- Webhooks com assinatura quando disponivel
- Observabilidade por fornecedor

## Performance e escala

- Paginacao em listas
- Limites de payload
- Rate limiting quando aplicavel
- Processamento assincrono para tarefas longas
- Capacity assumptions documentadas
- Teste de carga para fluxos criticos

## Decisoes humanas obrigatorias pendentes

- Decisao:
- Status:
- Issue:
