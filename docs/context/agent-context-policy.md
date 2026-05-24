# Politica de Contexto dos Agentes

## Nota de autoridade

Este documento explica a politica de contexto. A decisao governante esta registrada na [ADR 0010](../../adr/0010-agent-context-loading-policy.md).

Em caso de conflito, a ADR 0010 tem prioridade.

## Regra central

Nenhum agente deve executar trabalho com contexto incompleto.

O Orquestrador deve montar um pacote de contexto antes de acionar qualquer agente.

## Pacote de contexto

Um pacote de contexto e o conjunto minimo de fontes que permite ao agente executar uma tarefa sem violar ADRs, stack, fluxo de issues, escopo do agente ou decisoes do produto.

O pacote deve responder:

- qual issue autoriza o trabalho;
- qual objetivo deve ser entregue;
- quais criterios de aceite precisam ser atendidos;
- qual squad e agente estao responsaveis;
- quais ADRs governam a tarefa;
- qual contexto local do produto se aplica;
- quais arquivos ou documentos podem ser alterados;
- quais guardrails podem bloquear a execucao.

## Ordem de carregamento

O Orquestrador deve carregar contexto nesta ordem:

1. ADRs aceitos do `GabeIA-docs`;
2. stack oficial obrigatoria;
3. fluxo de GitHub Issues;
4. ciclo de execucao do Orquestrador;
5. ADRs locais aceitos;
6. issue atual;
7. PR relacionado;
8. `.gabeia/context.md`;
9. `.gabeia/product-config.md`;
10. `.gabeia/squad-routing.md`;
11. README do squad;
12. arquivo individual do agente;
13. templates aplicaveis;
14. documentacao explicativa;
15. conversa atual.

## Fatos, hipoteses e decisoes

Agentes devem separar:

- fatos confirmados;
- hipoteses;
- decisoes aprovadas;
- duvidas abertas;
- recomendacoes.

Hipoteses nao podem virar requisito, ADR, codigo ou regra operacional sem confirmacao.

## Quando bloquear

O agente deve bloquear quando:

- nao houver issue;
- a issue nao tiver criterio de aceite;
- faltar ADR para decisao relevante;
- houver conflito entre documentos;
- a tarefa exigir stack fora do padrao;
- decisao humana estiver pendente;
- contexto local do produto nao existir ou estiver vazio;
- o agente nao tiver escopo para executar.

## Registro na issue

Toda execucao relevante deve registrar na issue:

- fontes carregadas;
- lacunas encontradas;
- decisoes usadas;
- bloqueios;
- proximo passo.

## Atualizacao de contexto

Quando uma execucao produzir conhecimento reutilizavel, o Orquestrador deve avaliar onde registrar:

- ADR global;
- ADR local do produto;
- documentacao de produto;
- documentacao de arquitetura;
- issue;
- template;
- arquivo de agente ou squad.

