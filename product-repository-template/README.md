# Product Name

Repositorio de produto SaaS desenvolvido com o Gabe IA.

Este repositorio usa o `GabeIA-docs` como fonte de governanca global para ADRs, stack, squads, agentes, templates, fluxo de GitHub Issues e ciclo de execucao do Orquestrador.

## Governanca

Este produto deve seguir obrigatoriamente:

- ADRs globais do `GabeIA-docs`;
- stack oficial da ADR 0006;
- fluxo de GitHub Issues da ADR 0007;
- ciclo de execucao do Orquestrador da ADR 0008;
- template oficial de repositorio de produto da ADR 0009.
- politica de carregamento de contexto da ADR 0010.
- Pull Requests e quality gates da ADR 0011.
- memoria, conhecimento e rastreabilidade da ADR 0012.
- seguranca, permissoes e limites operacionais da ADR 0013.
- observabilidade, SLOs e resposta a incidentes da ADR 0014.
- governanca de dados e multi-tenancy da ADR 0015.
- billing, subscriptions e entitlements da ADR 0016.
- autenticacao, autorizacao e identidade da ADR 0017.
- arquitetura de aplicacao e padroes de servico da ADR 0018.
- ambientes, deploy e estrategia de release da ADR 0019.
- CI/CD e automacao de pipelines da ADR 0020.
- testes e estrategia de qualidade da ADR 0021.
- integracoes externas e arquitetura de adapters da ADR 0022.
- performance, escalabilidade e capacity planning da ADR 0023.
- documentacao de produto e tecnica da ADR 0024.
- gestao de prompts, instrucoes e versoes de agentes da ADR 0025.

## Regra central

Nenhum trabalho de produto deve ser executado sem GitHub Issue associada.

Nenhuma tecnologia fora da stack oficial do Gabe IA deve ser proposta, escolhida ou executada.

Nenhuma mudanca deve entrar na branch principal sem Pull Request, checks obrigatorios e revisoes exigidas.

Nenhum secret deve ser exposto, commitado ou registrado em issues, PRs, logs ou documentos.

Nenhum deploy para producao deve ocorrer sem aprovacao humana, release plan e rollback plan.

Nenhuma entrega deve ser concluida sem evidencia de qualidade proporcional ao risco.

## Estrutura

```text
.github/
  ISSUE_TEMPLATE/
  pull_request_template.md
  labels.yml

.gabeia/
  context.md
  product-config.md
  squad-routing.md

docs/
  adr/
  product/
  architecture/
  releases/
```

## Contexto local

- [Contexto Gabe IA](.gabeia/context.md)
- [Configuracao do produto](.gabeia/product-config.md)
- [Roteamento local de squads](.gabeia/squad-routing.md)

## Documentacao

- [ADRs do produto](docs/adr/README.md)
- [Visao do produto](docs/product/vision.md)
- [Requisitos](docs/product/requirements.md)
- [Backlog](docs/product/backlog.md)
- [Arquitetura](docs/architecture/overview.md)
- [Modelo de dados](docs/architecture/data-model.md)
- [Workflows](docs/architecture/workflows.md)
- [Releases](docs/releases/README.md)
