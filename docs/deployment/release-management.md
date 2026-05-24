# Release Management

Governed by [ADR 0019](../../adr/0019-environments-deployment-and-release-strategy.md).

Toda release deve ser rastreavel, versionada e conectada a issues, PRs e evidencias de qualidade.

## Conteudo minimo

- Versao SemVer.
- Escopo da release.
- Issues e PRs incluidos.
- Mudancas de produto.
- Mudancas tecnicas.
- Migrations.
- Riscos conhecidos.
- Evidencias de testes.
- Plano de rollback.
- Aprovacao para producao.

## Criterio de liberacao

Release para producao so pode ocorrer quando os quality gates, checks de seguranca, observabilidade e rollback estiverem completos.
