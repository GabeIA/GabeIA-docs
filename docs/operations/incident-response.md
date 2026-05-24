# Resposta a Incidentes

## Nota de autoridade

Este documento explica o fluxo de resposta a incidentes. A decisao governante esta registrada na [ADR 0014](../../adr/0014-observability-slos-and-incident-response.md).

## Fluxo

1. Detectar incidente.
2. Criar ou localizar issue.
3. Classificar severidade.
4. Acionar squads necessarios.
5. Registrar timeline.
6. Mitigar impacto.
7. Corrigir causa raiz.
8. Validar recuperacao.
9. Comunicar status.
10. Criar postmortem quando necessario.
11. Criar licoes aprendidas.
12. Criar ADR quando o processo ou arquitetura precisar mudar.

## Squads envolvidos

| Caso | Squads |
|---|---|
| Erro de aplicacao | Engenharia, Qualidade, Observabilidade |
| Infra/deploy | DevOps, Observabilidade |
| Dados | Dados, Seguranca, Engenharia |
| Workflow Temporal | Workflow, Engenharia, Observabilidade |
| Auth, secrets ou abuso | Seguranca, DevOps, Observabilidade |
| Billing | Produto, Engenharia, Seguranca |

## Timeline

Todo incidente deve registrar:

- deteccao;
- inicio do impacto;
- acionamento;
- mitigacao;
- recuperacao;
- encerramento;
- comunicacoes relevantes.

## Postmortem

SEV1 e SEV2 exigem postmortem.

Use o [template de postmortem](../../templates/postmortem-template.md).

