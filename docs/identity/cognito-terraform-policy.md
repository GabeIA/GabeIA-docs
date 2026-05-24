# Cognito Terraform Policy

## Regra central

Cognito deve ser configurado por Terraform.

Console AWS nao deve ser fonte de verdade.

## Recursos esperados

Produtos podem usar recursos Terraform da AWS como:

- `aws_cognito_user_pool`;
- `aws_cognito_user_pool_client`;
- `aws_cognito_identity_provider`;
- `aws_cognito_resource_server`;
- `aws_cognito_user_pool_domain`;
- recursos relacionados a IAM quando necessario.

## Revisoes obrigatorias

Mudancas em Cognito exigem:

- DevOps;
- Seguranca;
- Engenharia quando impactar aplicacao;
- Produto quando impactar UX de login/signup;
- Qualidade quando exigir testes de fluxo.

## Bloqueios

Bloqueie quando:

- mudanca nao estiver em Terraform;
- callback URL estiver incorreta;
- OAuth flow estiver ambiguo;
- client secret estiver exposto;
- MFA/politica de senha estiver indefinida quando requerida;
- ambiente de producao for afetado sem plano de rollback.

