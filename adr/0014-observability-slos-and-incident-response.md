# ADR 0014: Observabilidade, SLOs e resposta a incidentes

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA devem ser escalaveis, operaveis e seguros. A stack oficial ja define OpenTelemetry, Sentry e Grafana stack como base de observabilidade. Agora e necessario definir como os produtos devem produzir sinais, alertas, SLOs e respostas a incidentes.

Sem observabilidade padronizada, agentes podem entregar sistemas que funcionam em desenvolvimento, mas sao dificeis de operar em producao, investigar, corrigir ou melhorar.

## Decisao

Todo produto desenvolvido pelo Gabe IA deve ter observabilidade como requisito de entrega, nao como etapa opcional.

A stack operacional obrigatoria e:

- OpenTelemetry para instrumentacao;
- Sentry para erros de aplicacao;
- Grafana stack para metricas, logs, traces, dashboards e alertas.

Todo servico critico deve ter:

- logs estruturados;
- metricas;
- traces;
- erros capturados;
- dashboards;
- alertas acionaveis;
- SLOs quando houver impacto direto no usuario ou negocio.

## Sinais obrigatorios

| Sinal | Objetivo |
|---|---|
| Logs | Registrar eventos relevantes para investigacao |
| Metricas | Medir comportamento, volume, latencia, erros e recursos |
| Traces | Entender fluxo entre servicos |
| Erros | Capturar falhas de aplicacao com contexto |
| Alertas | Acionar humanos ou agentes quando houver risco real |
| SLOs | Definir nivel esperado de confiabilidade |

## SLOs obrigatorios

Produtos devem definir SLOs para fluxos criticos, como:

- login;
- cadastro;
- checkout/billing;
- APIs principais;
- jobs criticos;
- workflows Temporal;
- webhooks;
- operacoes de dados sensiveis;
- deploys.

SLOs devem considerar:

- disponibilidade;
- latencia;
- taxa de erro;
- sucesso de workflow;
- atraso de fila;
- tempo de recuperacao.

## Alertas

Alertas devem ser acionaveis. Um alerta sem acao clara deve ser ajustado ou removido.

Alertas devem existir para:

- aumento de erro;
- queda de disponibilidade;
- latencia acima do SLO;
- falha recorrente de workflow;
- fila acumulada;
- erro em webhook critico;
- falha de deploy;
- falha de job critico;
- consumo anormal de recursos;
- sinais de seguranca.

## Incidentes

Incidente e qualquer evento que afete ou ameace:

- disponibilidade;
- seguranca;
- integridade de dados;
- privacidade;
- billing;
- experiencia critica do usuario;
- operacao de producao.

Todo incidente deve gerar issue no repositorio do produto.

## Severidade

| Severidade | Definicao |
|---|---|
| SEV1 | Indisponibilidade critica, perda de dados, vazamento ou impacto amplo |
| SEV2 | Degradacao relevante, falha em fluxo critico ou risco operacional alto |
| SEV3 | Falha limitada, workaround disponivel ou impacto moderado |
| SEV4 | Baixo impacto, comportamento anomalo ou melhoria operacional |

## Resposta a incidentes

O Orquestrador deve:

1. criar ou identificar issue de incidente;
2. classificar severidade;
3. acionar Observabilidade;
4. acionar DevOps quando houver infraestrutura, deploy ou ambiente;
5. acionar Seguranca quando houver risco de dados, secrets, auth ou abuso;
6. acionar Engenharia quando houver bug de aplicacao;
7. registrar timeline;
8. coordenar mitigacao;
9. registrar causa raiz;
10. criar licao aprendida;
11. criar ADR quando houver mudanca de regra, arquitetura ou processo.

## Postmortem

Incidentes SEV1 e SEV2 exigem postmortem.

Postmortem deve ser sem culpabilizacao individual e focado em:

- o que aconteceu;
- impacto;
- timeline;
- causa raiz;
- deteccao;
- resposta;
- o que funcionou;
- o que falhou;
- acoes preventivas;
- decisoes que precisam virar ADR.

## Consequencias

Observabilidade passa a fazer parte dos criterios de aceite de entregas criticas.

O Squad de Observabilidade passa a ser obrigatorio em fluxos que envolvem producao, servicos criticos, workflows, deploy e incidentes.

Incidentes passam a alimentar memoria, licoes aprendidas, issues e ADRs.

## Guardrails

- O agente nao deve entregar servico critico sem sinais minimos.
- O agente nao deve criar alerta sem acao clara.
- O agente nao deve registrar dados sensiveis em logs, traces ou erros.
- O agente deve envolver Seguranca se o incidente envolver dados, auth, secrets ou abuso.
- O agente deve envolver DevOps se o incidente envolver infraestrutura, deploy, EKS, AWS ou CI/CD.
- O agente deve criar postmortem para SEV1 e SEV2.
- O agente deve transformar aprendizados recorrentes em issue, template ou ADR quando necessario.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
  - [ADR 0013](0013-agent-security-permissions-and-operational-limits.md)
- Documentos relacionados:
  - [Politica de observabilidade](../docs/operations/observability-policy.md)
  - [Resposta a incidentes](../docs/operations/incident-response.md)
  - [SLOs e alertas](../docs/operations/slos-and-alerting.md)
- Templates impactados:
  - [Incident Report](../templates/incident-report-template.md)
  - [Postmortem](../templates/postmortem-template.md)
  - [SLO Definition](../templates/slo-definition-template.md)

