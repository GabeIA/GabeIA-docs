# GitHub Actions Security

Governed by [ADR 0020](../../adr/0020-ci-cd-and-pipeline-automation.md) and [ADR 0013](../../adr/0013-agent-security-permissions-and-operational-limits.md).

## Regras

- Usar permissoes minimas por job.
- Preferir OIDC em vez de chaves long-lived.
- Proteger environments sensiveis.
- Nunca imprimir secrets em logs.
- Fixar actions criticas por versao ou commit quando o risco justificar.
- Separar jobs de PR externo de jobs com secrets.
