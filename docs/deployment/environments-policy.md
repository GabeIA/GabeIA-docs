# Environments Policy

Governed by [ADR 0019](../../adr/0019-environments-deployment-and-release-strategy.md).

Produtos Gabe IA devem usar somente os ambientes oficiais: `local`, `preview`, `dev`, `staging` e `prod`.

## Regras

- `local` nao usa secrets reais de producao.
- `preview` e temporario e isolado por Pull Request.
- `dev` e compartilhado para integracao.
- `staging` valida release candidate com configuracao proxima de producao.
- `prod` exige aprovacao humana, plano de release, rollback e evidencias.

Ambientes extras exigem ADR do produto.

## Bloqueios

O agente deve bloquear qualquer deploy quando:

- ambiente alvo nao estiver definido;
- credenciais de producao forem usadas fora de `prod`;
- dados reais forem usados em ambiente nao produtivo;
- a mudanca exigir ambiente novo sem ADR.
