# ADR 0004: Humano aprova decisoes ambiguas, irreversiveis ou de alto impacto

## Status

Aceito

## Contexto

O Gabe IA deve ajudar pessoas a desenvolver sistemas com apoio de agentes de IA. Entretanto, agentes nao devem tomar decisoes importantes quando houver ambiguidade, risco alto, impacto irreversivel ou falta de contexto.

## Decisao

O humano deve aprovar decisoes que sejam:

- ambiguas;
- irreversiveis;
- caras para desfazer;
- relacionadas a seguranca;
- relacionadas a privacidade;
- relacionadas a custos relevantes;
- relacionadas a stack principal do produto;
- relacionadas a arquitetura central;
- relacionadas a regras de negocio ainda nao confirmadas;
- fora do escopo definido pelos ADRs, squads ou agentes.

## Consequencias

Agentes devem fazer perguntas antes de continuar quando houver incerteza relevante.

O orquestrador deve tratar perguntas e bloqueios como parte normal do processo, nao como falha.

Decisoes aprovadas devem ser registradas no local adequado: ADR, backlog, documentacao tecnica ou contexto do produto.

## Guardrails

- O agente nao deve preencher lacunas criticas com suposicoes silenciosas.
- O agente deve declarar claramente o que esta incerto.
- O agente deve oferecer recomendacao quando tiver base suficiente, mas a decisao final pertence ao humano nos casos definidos por este ADR.

