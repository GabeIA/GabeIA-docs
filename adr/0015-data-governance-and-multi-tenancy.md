# ADR 0015: Governanca de dados e multi-tenancy

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA precisam lidar com usuarios, contas, permissoes, billing, dados sensiveis e isolamento entre clientes. Como a stack oficial usa PostgreSQL/Aurora PostgreSQL como banco relacional principal, e necessario definir criterios claros para governanca de dados e multi-tenancy.

Sem uma politica de dados, agentes podem modelar tenants de forma inconsistente, criar migrations perigosas, misturar dados entre clientes, expor PII, prejudicar performance ou dificultar backup, restore e auditoria.

## Decisao

Todo produto SaaS desenvolvido pelo Gabe IA deve seguir uma politica obrigatoria de governanca de dados e multi-tenancy.

O banco relacional principal deve ser PostgreSQL/Aurora PostgreSQL, conforme ADR 0006.

Toda modelagem de dados deve considerar:

- tenant;
- isolamento;
- integridade;
- performance;
- auditoria;
- privacidade;
- retencao;
- backup;
- restore;
- migrations seguras;
- observabilidade.

## Modelo multi-tenant padrao

O modelo padrao inicial sera multi-tenant por coluna `tenant_id`.

Tabelas que armazenam dados pertencentes a cliente, conta, workspace, organizacao ou usuario devem declarar explicitamente o campo de isolamento apropriado.

Quando aplicavel, a entidade tenant deve ser representada por uma tabela como:

```text
tenants
accounts
organizations
workspaces
```

O nome exato depende do dominio do produto, mas a fronteira de tenant deve ser explicita.

## Regras de isolamento

- Dados de um tenant nao devem ser acessiveis por outro tenant.
- Queries em dados tenant-scoped devem filtrar por `tenant_id` ou equivalente.
- APIs devem validar autorizacao antes de acessar dados tenant-scoped.
- Jobs e workflows devem carregar tenant context explicitamente.
- Logs, traces e eventos nao devem vazar dados de outro tenant.
- Testes devem cobrir isolamento entre tenants.

## PII e dados sensiveis

Dados sensiveis devem ser identificados na modelagem.

Exemplos:

- nome;
- email;
- telefone;
- documento;
- endereco;
- dados financeiros;
- tokens;
- identificadores externos;
- dados de billing;
- logs com informacao pessoal.

Agentes devem minimizar coleta, acesso e exposicao desses dados.

## Migrations

Migrations devem ser:

- versionadas;
- revisadas pelo Squad de Dados;
- testadas antes de producao;
- reversiveis quando possivel;
- acompanhadas de plano de rollback quando houver risco;
- avaliadas quanto a lock, tempo de execucao e impacto em tabelas grandes.

Migrations destrutivas exigem aprovacao humana, revisao de Dados, Seguranca e DevOps, alem de plano de backup/restore.

## Backup, restore e retencao

Todo produto deve definir:

- politica de backup;
- frequencia de backup;
- retencao;
- RPO;
- RTO;
- processo de restore;
- teste periodico de restore;
- tratamento de dados deletados;
- requisitos legais ou contratuais.

## Soft delete e hard delete

Soft delete deve ser considerado quando:

- houver necessidade de auditoria;
- houver recuperacao pelo usuario;
- houver risco de delecao acidental;
- houver dependencia de historico.

Hard delete deve ser tratado com cuidado e pode exigir:

- decisao humana;
- revisao de Seguranca;
- registro de auditoria;
- verificacao de retencao/legal.

## Auditoria

Produtos devem registrar eventos de auditoria para:

- login;
- mudanca de permissoes;
- alteracao de dados sensiveis;
- acoes administrativas;
- billing;
- exportacao de dados;
- delecoes;
- mudancas de configuracao;
- acessos privilegiados.

## Performance

Modelagem deve considerar:

- indices;
- cardinalidade;
- volume esperado;
- crescimento por tenant;
- consultas frequentes;
- paginacao;
- particionamento quando necessario;
- lock de migrations;
- N+1 queries;
- limites de API.

## Condicoes de bloqueio

O agente deve bloquear quando:

- nao houver modelo de tenant claro;
- houver risco de vazamento entre tenants;
- migration destrutiva nao tiver aprovacao;
- dados sensiveis nao estiverem identificados;
- falta politica de backup para dado critico;
- query tenant-scoped nao filtrar tenant;
- alteracao de dados afetar producao sem plano;
- regra de retencao estiver ambigua;
- risco de performance em tabela grande nao foi avaliado.

## Consequencias

O Squad de Dados passa a ser obrigatorio em decisoes envolvendo schema, migrations, tenant, performance, backup, restore e retencao.

O Squad de Seguranca deve ser envolvido quando houver PII, dados sensiveis, autorizacao, auditoria ou risco de vazamento.

O Squad de DevOps deve ser envolvido quando houver backup, restore, producao, Aurora, infraestrutura ou migrations de alto impacto.

## Guardrails

- O agente nao deve criar tabela tenant-scoped sem estrategia de isolamento.
- O agente nao deve executar migration destrutiva sem aprovacao humana.
- O agente nao deve acessar dados reais de producao sem politica explicita.
- O agente nao deve registrar PII em logs sem justificativa e protecao.
- O agente nao deve ignorar performance em tabelas de alto volume.
- O agente deve registrar riscos de dados na issue.
- O agente deve criar ADR local quando a decisao de dados for relevante para o produto.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
  - [ADR 0013](0013-agent-security-permissions-and-operational-limits.md)
  - [ADR 0014](0014-observability-slos-and-incident-response.md)
- Documentos relacionados:
  - [Politica de governanca de dados](../docs/data/data-governance-policy.md)
  - [Politica de multi-tenancy](../docs/data/multi-tenancy-policy.md)
  - [Politica de migrations](../docs/data/database-migrations-policy.md)
  - [Backup e retencao](../docs/data/backup-and-retention-policy.md)
- Templates impactados:
  - [Data Model Review](../templates/data-model-review-template.md)
  - [Migration Plan](../templates/migration-plan-template.md)
  - [Data Risk Assessment](../templates/data-risk-assessment-template.md)

