# ADR 0003: Agentes sao definidos individualmente em Markdown

## Status

Aceito

## Contexto

O Gabe IA precisa representar squads e agentes de forma legivel para humanos e util como contexto para IA. Cada agente deve ter responsabilidade, skills e guardrails proprios.

Agrupar todos os agentes em um unico arquivo por squad dificulta manutencao, revisao, versionamento e uso seletivo de contexto.

## Decisao

Cada squad deve ser representado por uma pasta dentro de `squads/`.

Cada agente deve ser definido em um arquivo Markdown individual dentro da pasta do seu squad.

Exemplo:

```text
squads/
  architecture/
    README.md
    software-architect.md
    data-architect.md
  engineering/
    README.md
    backend-engineer.md
    frontend-engineer.md
```

Cada arquivo de agente deve seguir o [template de agente](../templates/agent-template.md).

## Consequencias

Agentes podem evoluir de forma independente.

O contexto pode ser carregado de forma seletiva por squad ou por agente.

Revisoes ficam mais simples, porque cada agente tem um contrato proprio.

## Guardrails

- Nenhum agente deve existir apenas de forma implicita.
- Todo agente ativo deve ter arquivo Markdown individual.
- Todo agente deve declarar missao, escopo, entradas, saidas, skills, guardrails e criterios de qualidade.

