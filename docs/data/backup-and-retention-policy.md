# Backup e Retencao

## Regra central

Dados criticos precisam de backup, retencao e restore testavel.

## Campos obrigatorios

Todo produto deve definir:

- dados criticos;
- frequencia de backup;
- retencao;
- RPO;
- RTO;
- processo de restore;
- responsavel;
- periodicidade de teste de restore.

## Retencao

Retencao deve considerar:

- requisitos legais;
- requisitos contratuais;
- LGPD;
- auditoria;
- billing;
- suporte;
- exclusao solicitada pelo usuario.

## Restore

Restore deve ser testado periodicamente.

Backups nao testados nao devem ser considerados confiaveis.

## Delecao

Delecao deve considerar:

- soft delete;
- hard delete;
- anonimizacao;
- auditoria;
- dependencias relacionais;
- prazos legais.

