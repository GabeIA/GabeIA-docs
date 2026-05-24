# Contexto Gabe IA do Produto

## Produto

- Nome:
- Repositorio:
- Responsavel humano:
- Status:

## Fonte de governanca global

Este produto usa o `GabeIA-docs` como fonte de governanca global.

Contexto global obrigatorio:

- ADRs aceitos do `GabeIA-docs`;
- stack oficial;
- squads e agentes;
- fluxo de GitHub Issues;
- ciclo de execucao do Orquestrador;
- politica de carregamento de contexto;
- Pull Requests e quality gates;
- memoria, conhecimento e rastreabilidade;
- seguranca, permissoes e limites operacionais;
- observabilidade, SLOs e resposta a incidentes;
- governanca de dados e multi-tenancy;
- billing, subscriptions e entitlements;
- autenticacao, autorizacao e identidade;
- arquitetura de aplicacao e padroes de servico;
- ambientes, deploy e estrategia de release;
- CI/CD e automacao de pipelines;
- testes e estrategia de qualidade;
- integracoes externas e arquitetura de adapters;
- performance, escalabilidade e capacity planning;
- documentacao de produto e tecnica;
- gestao de prompts, instrucoes e versoes de agentes;
- templates oficiais.

## Contexto local obrigatorio

Antes de executar trabalho neste produto, o Orquestrador deve carregar:

1. `README.md`;
2. `.gabeia/product-config.md`;
3. `.gabeia/squad-routing.md`;
4. `docs/adr/README.md`;
5. ADRs locais aceitos;
6. issue atual;
7. PR relacionado, se houver;
8. documentos de produto ou arquitetura relacionados.

O pacote de contexto deve seguir a ADR 0010 do `GabeIA-docs`.

## Regras locais

- Nenhum trabalho sem issue.
- Nenhuma tecnologia fora da stack oficial.
- ADR local nao pode contradizer ADR global.
- Decisoes ambiguas, irreversiveis ou de alto impacto exigem decisao humana.
- Deploy para producao exige aprovacao humana, release plan e rollback plan.
- Toda entrega exige evidencia de qualidade proporcional ao risco.
- Mudanca de comportamento exige documentacao atualizada.
