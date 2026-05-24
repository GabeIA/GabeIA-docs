# Rollback Policy

Governed by [ADR 0019](../../adr/0019-environments-deployment-and-release-strategy.md).

Todo deploy para `staging` e `prod` precisa de plano de rollback antes da execucao.

## Tipos de rollback

- Reverter imagem.
- Reverter manifest.
- Desativar feature flag.
- Executar roll-forward emergencial.
- Executar plano manual aprovado.

## Migrations

Migrations irreversiveis exigem aprovacao humana e plano especifico antes do deploy.

## Bloqueio

Sem rollback definido, o agente deve bloquear o deploy.
