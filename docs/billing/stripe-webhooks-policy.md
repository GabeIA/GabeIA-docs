# Stripe Webhooks Policy

## Regra central

Webhooks Stripe devem ser seguros, idempotentes, auditaveis e observaveis.

## Requisitos obrigatorios

- validar assinatura Stripe;
- usar secret seguro;
- registrar evento recebido;
- guardar `event_id`;
- garantir idempotencia;
- tratar retry;
- tratar evento fora de ordem;
- reconciliar com Stripe quando necessario;
- responder rapidamente;
- processar trabalho pesado de forma assincrona;
- monitorar falhas.

## Proibicoes

Agentes nao devem:

- confiar em dados enviados pelo frontend;
- processar webhook sem validar assinatura;
- ignorar idempotencia;
- logar payload com dados sensiveis sem redacao;
- expor webhook secret;
- tratar falha de webhook como irrelevante.

## Revisoes obrigatorias

- Seguranca;
- Engenharia;
- Dados;
- Workflow;
- Observabilidade;
- Qualidade.

## Bloqueios

Bloqueie quando:

- assinatura nao for validada;
- idempotencia nao existir;
- evento financeiro nao for auditado;
- secret estiver exposto;
- erro de webhook nao tiver alerta;
- teste de webhook nao existir.

