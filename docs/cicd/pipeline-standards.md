# Pipeline Standards

Governed by [ADR 0020](../../adr/0020-ci-cd-and-pipeline-automation.md).

## PR pipeline

Deve executar lint, typecheck, testes, build, scans de seguranca e validacoes de contratos.

## Release pipeline

Deve publicar artefatos versionados, gerar release notes, acionar deploy para staging e exigir aprovacao para producao.

## Infra pipeline

Deve executar `terraform fmt`, `terraform validate`, scan de seguranca e plano por ambiente.
