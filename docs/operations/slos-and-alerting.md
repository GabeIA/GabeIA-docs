# SLOs e Alertas

## Objetivo

Definir como produtos Gabe IA devem criar SLOs e alertas acionaveis.

## SLO

SLO e um objetivo mensuravel de confiabilidade.

Exemplos:

- disponibilidade de API;
- latencia de checkout;
- taxa de erro de login;
- sucesso de workflows Temporal;
- atraso maximo em fila;
- sucesso de processamento de webhooks.

## Campos obrigatorios de SLO

Use o [template de SLO](../../templates/slo-definition-template.md).

Todo SLO deve ter:

- nome;
- fluxo;
- usuario ou sistema impactado;
- metrica;
- objetivo;
- janela de medicao;
- fonte de dados;
- alerta associado;
- owner.

## Alertas acionaveis

Todo alerta deve ter:

- condicao;
- severidade;
- owner;
- acao esperada;
- dashboard;
- runbook ou instrucao;
- criterio de encerramento.

## Alertas ruins

Alertas devem ser revistos quando:

- disparam sem acao;
- geram ruido;
- duplicam outro alerta;
- nao apontam impacto;
- nao tem owner;
- nao tem forma clara de mitigacao.

