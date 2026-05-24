# Politica de Observabilidade

## Nota de autoridade

Este documento explica a politica de observabilidade. A decisao governante esta registrada na [ADR 0014](../../adr/0014-observability-slos-and-incident-response.md).

Em caso de conflito, a ADR 0014 tem prioridade.

## Stack obrigatoria

- OpenTelemetry para instrumentacao;
- Sentry para erros de aplicacao;
- Grafana stack para metricas, logs, traces, dashboards e alertas.

## Regra central

Servico critico sem observabilidade minima nao deve ser considerado pronto.

## Sinais minimos

Todo servico critico deve ter:

- logs estruturados;
- metricas de erro;
- metricas de latencia;
- metricas de volume;
- traces distribuidos;
- captura de erros;
- dashboard;
- alertas acionaveis.

## Proibicoes

Agentes nao devem:

- logar secrets;
- logar dados sensiveis sem redacao;
- criar alertas sem acao clara;
- remover instrumentacao de fluxo critico sem justificativa;
- tratar observabilidade como tarefa opcional;
- encerrar issue critica sem sinais operacionais.

## Quando envolver Observabilidade

O Squad de Observabilidade deve ser envolvido quando houver:

- novo servico;
- novo fluxo critico;
- workflow Temporal;
- deploy de producao;
- incidente;
- mudanca em logs, metricas ou traces;
- SLO;
- alerta;
- dashboard;
- investigacao operacional.

