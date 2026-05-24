# Identity Policy

## Nota de autoridade

Este documento explica a politica de identidade. A decisao governante esta registrada na [ADR 0017](../../adr/0017-authentication-authorization-and-identity.md).

Em caso de conflito, a ADR 0017 tem prioridade.

## Provedor oficial

AWS Cognito e o provedor oficial de autenticacao.

Agentes nao devem propor Auth0, Clerk, Supabase Auth ou outro provedor para produtos Gabe IA.

## Requisitos de identidade

Todo produto deve definir:

- signup;
- login;
- logout;
- session/refresh;
- verificacao de email;
- recuperacao de conta;
- MFA quando aplicavel;
- convite de usuario;
- desativacao de usuario;
- relacao usuario-tenant;
- auditoria.

## Bloqueios

Bloqueie quando:

- Cognito nao estiver em Terraform;
- callback/logout URLs nao estiverem definidas;
- fluxo depender de configuracao manual;
- auth afetar producao sem revisao;
- token/secret estiver exposto;
- usuario nao tiver relacao clara com tenant.

