# CI/CD Policy

Governed by [ADR 0020](../../adr/0020-ci-cd-and-pipeline-automation.md).

GitHub Actions e a ferramenta oficial de CI/CD dos produtos Gabe IA.

## Obrigatorio

- Pipeline de Pull Request.
- Pipeline de branch principal.
- Pipeline de release.
- Pipeline de infraestrutura Terraform.
- Branch protection.
- Checks obrigatorios.
- Uso de OIDC para AWS quando possivel.

## Bloqueio

Agentes devem bloquear merge, release ou deploy quando checks obrigatorios falharem.
