# ADR 0001: Este repositorio e a fonte de verdade operacional

## Status

Aceito

## Contexto

O Gabe IA sera um sistema orquestrador de squads de IA para desenvolvimento de produtos SaaS. Para que agentes de IA trabalhem com consistencia, eles precisam de uma fonte de verdade explicita, versionada e auditavel.

Sem uma fonte de verdade, agentes podem improvisar processos, criar regras conflitantes, executar tarefas fora de escopo ou tomar decisoes sem alinhamento com a intencao do sistema.

## Decisao

O repositorio `GabeIA-docs` sera a fonte de verdade operacional do Gabe IA.

Ele deve conter:

- ADRs;
- templates;
- definicoes de squads;
- definicoes individuais de agentes;
- guardrails;
- skills;
- criterios de qualidade;
- fluxos de trabalho;
- regras de handoff;
- contexto geral reutilizavel para desenvolvimento de produtos SaaS.

## Consequencias

Todo comportamento operacional relevante do Gabe IA deve estar documentado neste repositorio.

Produtos desenvolvidos pelo Gabe IA devem consultar este repositorio como referencia de governanca e metodologia.

Alteracoes importantes no funcionamento do sistema devem ser registradas por ADR antes de serem tratadas como regra valida.

## Guardrail

Se uma regra operacional nao existir neste repositorio, ela nao deve ser assumida como valida por nenhum agente.

