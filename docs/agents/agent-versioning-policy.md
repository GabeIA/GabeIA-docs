# Agent Versioning Policy

Governed by [ADR 0025](../../adr/0025-agent-prompts-instructions-and-versioning.md).

Arquivos de agentes sao contratos operacionais versionados.

## Classificacao

- `patch`: clareza textual sem mudar comportamento.
- `minor`: nova skill ou ajuste compativel.
- `major`: mudanca de escopo, permissao, guardrail ou criterio de decisao.

Mudancas `major` exigem ADR ou atualizacao de ADR.
