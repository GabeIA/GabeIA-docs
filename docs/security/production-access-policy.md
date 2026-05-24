# Politica de Acesso a Producao

## Regra central

Producao e area de alto impacto.

Agentes nao devem acessar, modificar, derrubar, migrar ou fazer deploy em producao sem aprovacao humana, issue associada, quality gates completos e revisoes obrigatorias.

## Acoes sensiveis em producao

- deploy;
- rollback;
- migration;
- alteracao de IAM;
- alteracao de secrets;
- alteracao de rede;
- alteracao de banco;
- alteracao de autoscaling;
- alteracao de observabilidade;
- acesso a logs com dados sensiveis;
- acesso a dados reais.

## Requisitos para acao em producao

Antes de qualquer acao em producao, deve existir:

- issue associada;
- contexto carregado;
- aprovacao humana;
- plano de execucao;
- plano de rollback;
- revisao de DevOps;
- revisao de Seguranca quando aplicavel;
- observabilidade preparada;
- janela de execucao quando necessario.

## Dados de producao

Agentes devem evitar dados reais.

Quando depuracao exigir dados similares, priorize:

- dados sinteticos;
- dados anonimizados;
- staging;
- fixtures;
- logs redigidos.

## Bloqueio

Se qualquer requisito estiver ausente, o agente deve bloquear e criar issue `Question`.

