# Rastreabilidade de Decisoes

## Objetivo

Garantir que decisoes relevantes possam ser rastreadas ate a origem, justificativa, aprovador, impacto e consequencias.

## Decisao rastreavel

Uma decisao e rastreavel quando possui:

- contexto;
- opcoes consideradas;
- decisao tomada;
- motivo;
- issue relacionada;
- ADR relacionada quando aplicavel;
- PR relacionado quando houver mudanca;
- humano aprovador quando necessario;
- data;
- impactos;
- riscos.

## Decisoes que exigem rastreabilidade

- stack;
- arquitetura;
- seguranca;
- dados;
- deploy;
- CI/CD;
- observabilidade;
- billing;
- regra de negocio relevante;
- mudanca em squad/agente;
- mudanca em template;
- excecao rejeitada;
- bloqueio por falta de contexto.

## Links obrigatorios

Sempre que aplicavel, registre links entre:

- issue;
- PR;
- ADR;
- documento;
- release;
- incidente;
- handoff;
- question.

## Registro minimo

Use o [template de registro de decisao](../../templates/decision-record-template.md) quando a decisao ainda nao exigir ADR completa, mas precisar ser rastreavel.

