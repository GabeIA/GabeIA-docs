# ADR 0012: Memoria, conhecimento e rastreabilidade

## Status

Aceito

## Contexto

O Gabe IA deve coordenar squads de IA no desenvolvimento de produtos SaaS. Para que o sistema melhore com o tempo, ele precisa registrar conhecimento reutilizavel, decisoes, aprendizados, erros recorrentes, riscos e historico de execucao.

Entretanto, nem todo conhecimento tem a mesma autoridade. Conversas, comentarios, hipoteses e sugestoes nao podem ser tratados como fonte de verdade sem registro adequado. Se o sistema misturar memoria temporaria com regra operacional, agentes podem tomar decisoes incorretas, repetir erros ou contradizer ADRs.

## Decisao

O Gabe IA adotara uma politica formal de memoria, conhecimento e rastreabilidade.

O conhecimento sera classificado em:

- memoria global do Gabe IA;
- memoria local de produto;
- decisoes;
- aprendizados;
- incidentes;
- padroes reutilizaveis;
- riscos conhecidos;
- contexto temporario.

Cada tipo de conhecimento deve ter local, autoridade e processo de atualizacao definidos.

## Tipos de memoria

| Tipo | Local | Autoridade |
|---|---|---|
| Governanca global | `GabeIA-docs/adr/` | Alta |
| Squads e agentes | `GabeIA-docs/squads/` | Alta |
| Templates globais | `GabeIA-docs/templates/` | Alta |
| Docs explicativas globais | `GabeIA-docs/docs/` | Media |
| ADRs locais do produto | `repo-produto/docs/adr/` | Alta dentro do produto |
| Contexto local do produto | `repo-produto/.gabeia/` | Alta dentro do produto |
| Requisitos e arquitetura do produto | `repo-produto/docs/` | Media/alta conforme referencia |
| Issues e PRs | GitHub do produto | Operacional |
| Conversas humanas | Conversa atual | Temporaria |
| Aprendizados | `docs/knowledge/` ou repo do produto | Media ate virar ADR |

## Regra central

Conhecimento so vira fonte confiavel quando estiver registrado no local correto.

Conversas, comentarios e memoria temporaria podem orientar investigacao, mas nao devem ser tratados como regra operacional permanente.

## Quando registrar conhecimento

O Orquestrador ou agente deve registrar conhecimento quando houver:

- decisao humana relevante;
- erro recorrente;
- bug com causa raiz identificada;
- incidente;
- mudanca de processo;
- padrao reutilizavel;
- risco descoberto;
- trade-off tecnico;
- excecao rejeitada;
- aprendizado de release;
- melhoria de template, squad ou agente.

## Onde registrar

| Conteudo | Local correto |
|---|---|
| Regra global do Gabe IA | ADR global |
| Mudanca em squad/agente | Arquivo do squad/agente + ADR se alterar comportamento |
| Template reutilizavel | `templates/` + ADR se alterar processo |
| Decisao especifica de produto | ADR local do produto |
| Requisito de produto | issue e docs do produto |
| Aprendizado de produto | docs do produto ou issue relacionada |
| Aprendizado global reutilizavel | `docs/knowledge/` e possivel ADR |
| Incidente de produto | issue, release/incidents docs e possivel ADR local |
| Dado temporario | comentario na issue ou conversa, sem autoridade permanente |

## Rastreabilidade

Toda decisao relevante deve ser rastreavel para:

- issue;
- ADR;
- PR;
- agente ou squad responsavel;
- humano aprovador quando aplicavel;
- data;
- contexto;
- consequencias.

## Promocao de conhecimento

Conhecimento pode evoluir de:

1. conversa;
2. comentario em issue;
3. documento explicativo;
4. aprendizado;
5. ADR proposta;
6. ADR aceita;
7. regra operacional.

Agentes nao devem pular etapas quando a decisao tiver impacto operacional.

## Consequencias

O Gabe IA passa a ter memoria governada, nao apenas historico disperso.

Agentes passam a diferenciar contexto temporario, aprendizado e regra.

Decisoes ficam auditaveis e reutilizaveis.

## Guardrails

- O agente nao deve tratar conversa como regra permanente.
- O agente nao deve usar aprendizado como ADR aceita.
- O agente deve registrar decisoes relevantes no local correto.
- O agente deve pedir esclarecimento quando nao souber onde registrar conhecimento.
- O Orquestrador deve promover conhecimento reutilizavel para docs ou ADR quando necessario.
- O Orquestrador deve manter rastreabilidade entre issue, PR, ADR e decisao humana.
- Conhecimento local de produto nao deve sobrescrever governanca global.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0001](0001-repository-as-operational-source-of-truth.md)
  - [ADR 0002](0002-adrs-govern-agent-execution.md)
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
- Documentos relacionados:
  - [Politica de memoria e conhecimento](../docs/knowledge/memory-and-knowledge-policy.md)
  - [Rastreabilidade de decisoes](../docs/knowledge/decision-traceability.md)
  - [Licoes aprendidas](../docs/knowledge/lessons-learned.md)
- Templates impactados:
  - [Entrada de conhecimento](../templates/knowledge-entry-template.md)
  - [Licao aprendida](../templates/lesson-learned-template.md)
  - [Registro de decisao](../templates/decision-record-template.md)

