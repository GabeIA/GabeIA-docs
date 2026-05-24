# ADR 0009: Template oficial de repositorio de produto

## Status

Aceito

## Contexto

Produtos SaaS desenvolvidos pelo Gabe IA vivem em repositorios separados dentro da organizacao GitHub. Para que esses produtos sigam a governanca do Gabe IA desde o primeiro commit, cada repositorio precisa nascer com uma estrutura minima padronizada.

Sem um template oficial, cada produto poderia organizar ADRs, issues, contexto, documentacao e releases de forma diferente. Isso reduziria a capacidade do Orquestrador de carregar contexto, selecionar agentes, validar guardrails e executar o fluxo definido por ADRs.

## Decisao

Todo novo repositorio de produto criado pelo Gabe IA deve partir do template oficial localizado em [`product-repository-template/`](../product-repository-template/README.md).

O template deve conter:

- README do produto;
- templates de GitHub Issues;
- template de Pull Request;
- labels padrao;
- pasta local de ADRs do produto;
- documentacao de produto;
- documentacao de arquitetura;
- documentacao de releases;
- pasta `.gabeia/` com contexto operacional local;
- referencias explicitas ao `GabeIA-docs`.

## Estrutura obrigatoria

```text
product-repository-template/
  README.md
  .github/
    ISSUE_TEMPLATE/
    pull_request_template.md
    labels.yml
  docs/
    adr/
    product/
    architecture/
    releases/
  .gabeia/
    context.md
    product-config.md
    squad-routing.md
```

## Regras operacionais

- Todo produto deve declarar que usa o `GabeIA-docs` como fonte de governanca global.
- Todo produto deve manter ADRs locais em `docs/adr/`.
- ADRs locais nao podem contradizer ADRs aceitos do `GabeIA-docs`.
- Todo produto deve usar os tipos de issue, estados e labels definidos pelo Gabe IA.
- Todo produto deve manter contexto local em `.gabeia/context.md`.
- Todo produto deve declarar configuracoes operacionais em `.gabeia/product-config.md`.
- Todo produto deve declarar ajustes de roteamento local em `.gabeia/squad-routing.md`, sem violar a matriz global.
- Todo PR de produto deve referenciar issue.

## Consequencias

Novos produtos ja nascem prontos para o Orquestrador.

Agentes conseguem localizar contexto local de produto de forma previsivel.

O fluxo de GitHub Issues e o ciclo do Orquestrador passam a ter uma estrutura concreta nos repositorios de produto.

## Guardrails

- O Orquestrador nao deve iniciar desenvolvimento de produto em repositorio sem estrutura equivalente ao template oficial.
- Agentes nao devem criar estrutura propria quando o template oficial existir.
- O template de produto nao pode permitir stack fora da ADR 0006.
- O template de produto nao pode permitir trabalho sem issue conforme ADR 0007.
- O template de produto deve ser atualizado quando ADRs globais mudarem regras operacionais aplicaveis.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0005](0005-product-repositories-reference-gabeia-docs.md)
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
