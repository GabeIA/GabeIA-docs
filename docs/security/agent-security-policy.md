# Politica de Seguranca dos Agentes

## Nota de autoridade

Este documento explica a politica de seguranca dos agentes. A decisao governante esta registrada na [ADR 0013](../../adr/0013-agent-security-permissions-and-operational-limits.md).

Em caso de conflito, a ADR 0013 tem prioridade.

## Regra central

Agentes devem operar com menor privilegio, sem expor secrets, sem acessar producao sem aprovacao e sem executar acoes destrutivas sem autorizacao humana.

## Areas sensiveis

As seguintes areas sempre exigem cuidado especial:

- autenticacao;
- autorizacao;
- IAM;
- secrets;
- dados sensiveis;
- dados de producao;
- billing;
- webhooks;
- deploy;
- infraestrutura;
- migrations destrutivas;
- logs contendo dados sensiveis.

## Acoes que exigem bloqueio

O agente deve bloquear quando:

- encontrar secret exposto;
- precisar de credencial que nao possui;
- precisar acessar producao;
- precisar alterar IAM;
- precisar deletar recursos;
- security scan falhar;
- houver risco de vazamento;
- houver risco de perda de dados;
- a acao nao tiver issue;
- a aprovacao humana estiver pendente.

## Revisao de Seguranca

Revisao de Seguranca deve ser acionada para:

- auth;
- roles e permissoes;
- dados sensiveis;
- multi-tenancy;
- webhooks;
- integracoes externas;
- armazenamento de arquivos;
- criptografia;
- auditoria;
- logging de dados sensiveis.

## Registro

Todo risco de seguranca deve ser registrado na issue.

Quando houver incidente, deve ser criada issue do tipo `Bug` ou `Question`, conforme o caso, e usado o [template de incidente de secret](../../templates/secret-incident-template.md) quando envolver segredo.

