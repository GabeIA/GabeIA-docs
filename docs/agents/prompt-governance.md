# Prompt Governance

Governed by [ADR 0025](../../adr/0025-agent-prompts-instructions-and-versioning.md).

Prompts e instrucoes devem ser especificos, auditaveis e compativeis com ADRs.

## Proibido

- Embutir secrets.
- Autorizar excecao silenciosa.
- Contradizer ADRs.
- Depender de contexto nao versionado.
- Substituir quality gates.
