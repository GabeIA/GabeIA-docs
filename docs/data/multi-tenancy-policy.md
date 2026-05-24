# Politica de Multi-Tenancy

## Modelo padrao

O modelo padrao e multi-tenancy por coluna `tenant_id` ou equivalente de dominio.

## Requisitos

Toda entidade tenant-scoped deve:

- declarar tenant;
- validar autorizacao;
- filtrar queries por tenant;
- evitar vazamento em logs e eventos;
- ter testes de isolamento;
- considerar indices compostos com tenant quando necessario.

## Contexto de tenant

O contexto de tenant deve estar presente em:

- requests;
- jobs;
- workflows Temporal;
- eventos;
- auditoria;
- logs estruturados sem vazar dados sensiveis;
- traces.

## Testes obrigatorios

Produtos devem testar:

- usuario de tenant A nao acessa tenant B;
- admin de tenant A nao administra tenant B;
- jobs respeitam tenant;
- exports respeitam tenant;
- APIs filtram tenant;
- queries sensiveis usam tenant.

## Bloqueios

Bloqueie quando:

- tenant nao estiver definido;
- query tenant-scoped nao filtrar tenant;
- permissao cross-tenant nao estiver explicitamente autorizada;
- teste de isolamento nao existir para fluxo critico.

