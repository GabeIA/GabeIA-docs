# ADR 0023 - Performance, escalabilidade e capacity planning

## Status

Aceito

## Contexto

A maior preocupacao do Gabe IA e construir sistemas escalaveis. Escalabilidade nao pode ser uma promessa abstrata; ela precisa aparecer nas decisoes de arquitetura, nos limites de servico, nos testes, na observabilidade e no planejamento de capacidade.

Agentes devem ser capazes de identificar gargalos antes que eles se tornem incidentes.

## Decisao

Todo produto Gabe IA deve tratar performance e escalabilidade como requisito arquitetural desde a concepcao.

Cada produto deve definir:

- fluxos criticos;
- SLOs aplicaveis;
- estimativa inicial de carga;
- limites de throughput;
- estrategia de cache;
- estrategia de filas e processamento assincrono;
- capacidade minima por ambiente;
- plano de teste de carga para funcionalidades criticas;
- metricas de saturacao.

## Principios de escalabilidade

Produtos devem preferir:

- servicos stateless quando possivel;
- escalabilidade horizontal;
- processamento assincrono para tarefas lentas;
- cache explicito e invalidacao definida;
- particionamento por tenant quando necessario;
- queries indexadas e observadas;
- limites de uso por tenant e plano;
- degradacao controlada.

## Banco de dados

Alteracoes que afetem queries criticas devem considerar:

- indices;
- cardinalidade;
- plano de execucao quando aplicavel;
- impacto multi-tenant;
- lock e concorrencia;
- crescimento esperado;
- estrategia de arquivamento ou retencao.

## APIs

Endpoints devem ter:

- paginacao para listas;
- filtros controlados;
- limites de payload;
- timeouts;
- rate limiting quando expostos a uso intenso;
- metricas de latencia e erro.

## Background jobs

Jobs devem possuir:

- idempotencia;
- retries seguros;
- dead-letter quando aplicavel;
- controle de concorrencia;
- metricas de fila;
- alerta de atraso ou saturacao.

## Guardrails para agentes

Agentes devem:

- bloquear endpoint de lista sem paginacao;
- bloquear operacao critica sem metrica;
- pedir capacity assumptions quando carga esperada nao estiver clara;
- propor processamento assincrono para tarefas longas;
- validar impacto de queries e migrations em tenants;
- registrar riscos de escalabilidade.

Agentes nao devem:

- implementar processamento pesado em request sincrono sem justificativa;
- ignorar N+1 queries;
- criar polling agressivo sem limite;
- remover cache sem avaliar impacto;
- aceitar ausencia de limites para payloads e listas.

## Consequencias

O sistema passa a exigir estimativas e evidencias tecnicas desde cedo. Isso aumenta disciplina, mas protege os produtos contra crescimento desordenado.

## Documentos relacionados

- [Performance Policy](../docs/performance/performance-policy.md)
- [Scalability Patterns](../docs/performance/scalability-patterns.md)
- [Capacity Planning](../docs/performance/capacity-planning.md)
