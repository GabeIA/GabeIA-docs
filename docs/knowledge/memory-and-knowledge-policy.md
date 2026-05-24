# Politica de Memoria e Conhecimento

## Nota de autoridade

Este documento explica a politica de memoria e conhecimento. A decisao governante esta registrada na [ADR 0012](../../adr/0012-memory-knowledge-and-traceability.md).

Em caso de conflito, a ADR 0012 tem prioridade.

## Objetivo

Garantir que o Gabe IA acumule conhecimento confiavel ao longo do tempo sem confundir conversa, hipotese, aprendizado e regra operacional.

## Camadas de conhecimento

### 1. Fonte de verdade global

Local:

- `GabeIA-docs/adr/`;
- `GabeIA-docs/squads/`;
- `GabeIA-docs/templates/`.

Uso:

- governar o comportamento do Orquestrador;
- governar squads e agentes;
- definir regras obrigatorias.

### 2. Conhecimento global explicativo

Local:

- `GabeIA-docs/docs/`.

Uso:

- explicar conceitos;
- orientar humanos e agentes;
- consolidar aprendizados globais.

Nao substitui ADRs.

### 3. Fonte de verdade local do produto

Local:

- `repo-produto/.gabeia/`;
- `repo-produto/docs/adr/`;
- GitHub Issues;
- Pull Requests.

Uso:

- registrar contexto especifico do produto;
- registrar decisoes locais;
- rastrear execucao.

### 4. Memoria temporaria

Local:

- conversa atual;
- comentarios exploratorios;
- anotacoes temporarias.

Uso:

- apoiar investigacao;
- levantar hipoteses;
- preparar decisoes.

Nao pode ser usada como regra permanente.

## Promocao de conhecimento

Conhecimento deve ser promovido quando se tornar reutilizavel ou governante.

Fluxo recomendado:

```text
Conversa -> Issue -> Documento -> ADR proposta -> ADR aceita -> Regra operacional
```

Nem todo conhecimento precisa virar ADR. Mas toda regra operacional precisa estar governada por ADR.

## Quando registrar como ADR

Crie ou atualize ADR quando o conhecimento:

- muda comportamento de agentes;
- muda processo;
- define stack;
- afeta seguranca;
- afeta arquitetura;
- afeta custos relevantes;
- cria regra obrigatoria;
- altera template oficial;
- altera Definition of Ready ou Done;
- altera quality gates.

## Quando registrar como aprendizado

Registre como aprendizado quando o conhecimento:

- veio de bug;
- veio de incidente;
- veio de release;
- melhora um processo;
- ajuda agente futuro;
- ainda nao precisa virar regra obrigatoria.

## Quando manter apenas na issue

Mantenha apenas na issue quando:

- o conhecimento e especifico daquela tarefa;
- nao sera reutilizado;
- nao altera regra;
- nao altera arquitetura;
- nao afeta outros squads.

