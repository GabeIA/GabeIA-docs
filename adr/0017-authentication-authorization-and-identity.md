# ADR 0017: Autenticacao, autorizacao e identidade

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA precisam de autenticacao, autorizacao, sessoes, usuarios, tenants, roles, permissoes, convites e auditoria. Como a stack oficial e AWS-first e usa Terraform como infraestrutura como codigo, o provedor de identidade deve ser compativel com AWS e gerenciavel por Terraform.

AWS Cognito atende esse criterio e pode ser configurado por Terraform por recursos como `aws_cognito_user_pool`, `aws_cognito_user_pool_client`, `aws_cognito_identity_provider` e recursos relacionados.

## Decisao

AWS Cognito sera o provedor oficial de autenticacao para produtos SaaS desenvolvidos pelo Gabe IA.

Toda configuracao de Cognito deve ser provisionada e versionada via Terraform.

Produtos devem implementar autorizacao no backend. A existencia de um usuario autenticado nao implica permissao para acessar recursos, tenants ou funcionalidades.

## Componentes obrigatorios

Produtos devem definir:

- Cognito User Pool;
- Cognito User Pool Client;
- politicas de senha;
- MFA quando aplicavel;
- callback URLs;
- logout URLs;
- OAuth flows permitidos;
- scopes;
- grupos ou claims quando aplicavel;
- mapeamento entre usuario, tenant e roles;
- modelo de autorizacao backend;
- auditoria de eventos de identidade;
- fluxo de convite;
- fluxo de recuperacao de conta.

## Terraform

Configuracao de Cognito deve viver em Terraform.

Agentes nao devem criar ou alterar Cognito manualmente pelo console AWS como fonte de verdade.

Mudancas em Cognito devem passar por:

- issue;
- PR;
- revisao de DevOps;
- revisao de Seguranca;
- quality gates;
- plano de rollback quando houver impacto em login.

## Autenticacao

Autenticacao responde: "quem e o usuario?"

Produtos devem tratar:

- signup;
- login;
- logout;
- refresh/session;
- recuperacao de conta;
- verificacao de email;
- MFA quando aplicavel;
- bloqueio ou desativacao de usuario;
- callbacks seguros.

## Autorizacao

Autorizacao responde: "o que esse usuario pode fazer?"

Autorizacao deve ser validada no backend.

Produtos devem considerar:

- tenant;
- role;
- permissoes;
- ownership;
- entitlements;
- status da assinatura;
- status do usuario;
- escopo da API;
- acoes administrativas.

## Multi-tenancy

Identidade deve estar integrada ao modelo de tenant.

Regras obrigatorias:

- usuario deve ter relacao explicita com tenant;
- troca de tenant deve ser validada;
- roles devem ser tenant-scoped quando aplicavel;
- tokens nao devem ser a unica fonte de verdade para permissao;
- backend deve consultar contexto de tenant e permissao efetiva;
- testes devem cobrir isolamento entre tenants.

## RBAC e permissoes

O modelo padrao inicial sera RBAC por tenant.

Exemplos de roles:

- owner;
- admin;
- member;
- billing_admin;
- viewer.

Produtos podem definir roles especificas do dominio por ADR local, sem violar os guardrails globais.

## Integracao com billing

Autorizacao deve considerar entitlements definidos pela ADR 0016.

Um usuario autenticado nao deve acessar feature paga se o tenant nao tiver entitlement valido.

Cancelamento, downgrade ou falha de pagamento devem atualizar ou restringir acesso conforme regra do produto.

## Auditoria

Produtos devem auditar:

- login;
- logout relevante quando aplicavel;
- falhas de login suspeitas;
- troca de senha;
- MFA alterado;
- convite enviado;
- convite aceito;
- usuario removido;
- role alterada;
- tenant trocado;
- permissao administrativa usada;
- acesso negado relevante.

## Condicoes de bloqueio

O agente deve bloquear quando:

- Cognito nao estiver definido via Terraform;
- fluxo de auth depender de configuracao manual;
- autorizacao existir apenas no frontend;
- tenant nao for validado no backend;
- role/permissao estiver ambigua;
- feature paga nao validar entitlement;
- callback URL nao estiver definida;
- secret ou client secret estiver exposto;
- mudanca em auth nao tiver revisao de Seguranca;
- teste de autorizacao cross-tenant nao existir para fluxo critico.

## Consequencias

Autenticacao passa a ser padronizada em Cognito.

Autorizacao passa a ser responsabilidade do backend e nao apenas da UI.

DevOps e Seguranca se tornam revisores obrigatorios de mudancas em identidade.

Mudancas em auth ficam rastreaveis por Terraform, PR e ADR local quando necessario.

## Guardrails

- O agente nao deve propor provedor de auth fora de AWS Cognito.
- O agente nao deve configurar Cognito fora de Terraform.
- O agente nao deve confiar apenas no frontend para autorizacao.
- O agente nao deve permitir acesso cross-tenant sem regra explicita.
- O agente nao deve expor tokens, secrets ou claims sensiveis.
- O agente deve envolver Seguranca em qualquer mudanca de auth/autorizacao.
- O agente deve envolver DevOps em qualquer mudanca de Cognito/Terraform.
- O agente deve criar ADR local para modelo de identidade do produto.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0013](0013-agent-security-permissions-and-operational-limits.md)
  - [ADR 0015](0015-data-governance-and-multi-tenancy.md)
  - [ADR 0016](0016-billing-subscriptions-and-entitlements.md)
- Documentos relacionados:
  - [Identity Policy](../docs/identity/identity-policy.md)
  - [Authorization Policy](../docs/identity/authorization-policy.md)
  - [Cognito Terraform Policy](../docs/identity/cognito-terraform-policy.md)
- Templates impactados:
  - [Auth Review](../templates/auth-review-template.md)
  - [RBAC Matrix](../templates/rbac-matrix-template.md)
  - [Cognito Terraform Review](../templates/cognito-terraform-review-template.md)
