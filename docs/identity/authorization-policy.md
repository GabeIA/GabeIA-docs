# Authorization Policy

## Regra central

Autorizacao deve acontecer no backend.

UI pode ocultar acoes, mas nao pode ser a fonte de permissao.

## Modelo padrao

O modelo padrao inicial e RBAC por tenant.

Permissoes devem considerar:

- tenant;
- role;
- ownership;
- status do usuario;
- entitlement;
- status de assinatura;
- recurso acessado;
- acao solicitada.

## Roles iniciais sugeridas

- owner;
- admin;
- member;
- billing_admin;
- viewer.

## Testes obrigatorios

Produtos devem testar:

- usuario sem tenant nao acessa dados tenant-scoped;
- usuario de tenant A nao acessa tenant B;
- viewer nao executa acao admin;
- billing_admin acessa billing mas nao administracao geral, se aplicavel;
- cancelamento/downgrade remove acesso pago;
- API bloqueia acesso sem entitlement;
- UI escondida nao substitui autorizacao backend.

## Auditoria

Mudancas de permissao devem registrar:

- ator;
- tenant;
- usuario afetado;
- role anterior;
- role nova;
- timestamp;
- origem.

