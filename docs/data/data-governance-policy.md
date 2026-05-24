# Politica de Governanca de Dados

## Nota de autoridade

Este documento explica a politica de governanca de dados. A decisao governante esta registrada na [ADR 0015](../../adr/0015-data-governance-and-multi-tenancy.md).

Em caso de conflito, a ADR 0015 tem prioridade.

## Regra central

Dados de produto SaaS devem ser modelados, acessados, armazenados e operados com isolamento, seguranca, auditabilidade e performance.

## Banco principal

O banco relacional principal e PostgreSQL/Aurora PostgreSQL.

Agentes nao devem propor banco principal fora da stack oficial.

## Responsabilidades

O Squad de Dados deve revisar:

- schema;
- migrations;
- indices;
- performance;
- isolamento de tenants;
- backup;
- restore;
- retencao;
- delecao;
- auditoria.

O Squad de Seguranca deve revisar:

- PII;
- dados sensiveis;
- autorizacao;
- auditoria;
- exposicao de dados;
- logs com dados sensiveis.

## Classificacao de dados

Todo dado relevante deve ser classificado:

- publico;
- interno;
- sensivel;
- PII;
- financeiro;
- operacional;
- auditoria.

## Auditoria

Eventos sensiveis devem gerar trilha de auditoria.

Auditoria deve registrar:

- ator;
- tenant;
- acao;
- recurso;
- timestamp;
- origem;
- resultado.

## Bloqueios

Bloqueie quando:

- dados sensiveis nao estiverem classificados;
- tenant nao estiver claro;
- auditoria for necessaria e nao existir;
- retencao estiver indefinida;
- backup/restore nao estiver definido para dado critico.

