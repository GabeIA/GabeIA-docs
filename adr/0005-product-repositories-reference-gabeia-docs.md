# ADR 0005: Produtos vivem em repositorios separados e referenciam este contexto

## Status

Aceito

## Contexto

O Gabe IA sera usado para desenvolver diferentes produtos SaaS. Misturar o contexto geral do orquestrador com o codigo e contexto especifico de cada produto criaria confusao, acoplamento e dificuldade de evolucao.

## Decisao

Cada produto desenvolvido pelo Gabe IA deve viver em um repositorio proprio dentro da organizacao GitHub.

O repositorio `GabeIA-docs` deve conter o contexto geral e reutilizavel do sistema de orquestracao.

Repositorios de produto devem conter:

- codigo do produto;
- documentacao especifica do produto;
- ADRs especificos do produto;
- backlog especifico;
- requisitos especificos;
- decisoes tecnicas especificas;
- contexto de dominio do produto.

## Consequencias

O Gabe IA pode evoluir como sistema de orquestracao sem misturar seu contexto com produtos especificos.

Produtos podem ter decisoes proprias sem alterar a governanca geral do orquestrador.

Quando houver conflito, ADRs do produto podem especializar decisoes locais, desde que nao contradigam guardrails globais definidos neste repositorio.

## Guardrails

- Codigo de produtos SaaS nao deve ser mantido neste repositorio.
- Este repositorio deve conter regras gerais, nao implementacoes especificas de produtos.
- Um novo produto deve declarar explicitamente que usa o `GabeIA-docs` como contexto operacional.

