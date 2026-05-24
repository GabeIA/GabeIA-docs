# ADR 0025 - Gestao de prompts, instrucoes e versoes de agentes

## Status

Aceito

## Contexto

O Gabe IA sera operado por agentes especialistas definidos em Markdown. Esses agentes precisam de instrucoes estaveis, versionadas e auditaveis. Mudancas em prompts, skills, guardrails ou escopo podem alterar drasticamente o comportamento do sistema.

Sem governanca de versao, seria impossivel saber por que um agente tomou determinada decisao ou reproduzir o comportamento esperado.

## Decisao

Todos os agentes, prompts, instrucoes, skills, guardrails e politicas de execucao devem ser versionados neste repositorio.

Arquivos de agentes em `squads/` sao contratos operacionais. Mudancas nesses arquivos devem ser tratadas como mudancas de comportamento do sistema.

## Versionamento de agentes

Cada agente deve possuir:

- nome;
- squad;
- missao;
- escopo;
- fora de escopo;
- skills;
- entradas esperadas;
- saidas esperadas;
- guardrails;
- criterios de qualidade;
- quando pedir ajuda humana.

Mudancas relevantes devem registrar:

- motivo;
- impacto esperado;
- ADR relacionada quando houver mudanca de regra;
- riscos;
- plano de validacao.

## Prompts e instrucoes

Prompts operacionais devem:

- referenciar ADRs aplicaveis;
- ser especificos por papel;
- evitar ambiguidade operacional;
- declarar limites;
- declarar entradas necessarias;
- declarar formato de saida esperado;
- orientar bloqueio quando faltar contexto.

Prompts nao devem:

- autorizar comportamento contrario aos ADRs;
- embutir segredo;
- depender de conhecimento nao versionado;
- permitir excecoes silenciosas;
- substituir criterios de qualidade.

## Compatibilidade

Mudancas em agentes devem ser classificadas como:

- `patch`: clareza textual sem mudar comportamento;
- `minor`: nova skill, novo template ou novo fluxo compativel;
- `major`: mudanca de escopo, guardrail, permissao ou criterio de decisao.

Mudancas `major` exigem ADR ou atualizacao de ADR existente.

## Auditoria

O repositorio Git e a fonte de auditoria. Issues e PRs devem explicar por que um agente mudou.

Quando uma execucao falhar por instrucao insuficiente, o aprendizado deve virar:

- ajuste em agente;
- ajuste em template;
- ajuste em docs;
- ADR nova ou atualizada, se for decisao operacional.

## Guardrails para agentes

Agentes devem:

- seguir sua propria definicao versionada;
- recusar tarefas fora de escopo;
- pedir roteamento para outro agente quando necessario;
- consultar ADRs antes de agir;
- registrar lacunas de instrucao.

Agentes nao devem:

- inventar permissao fora do arquivo do agente;
- mudar seu proprio escopo sem PR e aprovacao;
- executar tarefa proibida por ADR;
- tratar prompt temporario como regra permanente.

## Consequencias

O comportamento dos agentes se torna mais previsivel, auditavel e evolutivo. Mudancas no sistema de orquestracao passam a ser tratadas com o mesmo rigor de mudancas de software.

## Documentos relacionados

- [Agent Versioning Policy](../docs/agents/agent-versioning-policy.md)
- [Prompt Governance](../docs/agents/prompt-governance.md)
- [Agent Change Management](../docs/agents/agent-change-management.md)
