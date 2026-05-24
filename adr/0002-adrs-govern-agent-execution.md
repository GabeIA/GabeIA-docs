# ADR 0002: ADRs governam a execucao dos agentes

## Status

Aceito

## Contexto

O Gabe IA depende de agentes especializados para executar etapas diferentes do desenvolvimento de software. Esses agentes precisam ter autonomia limitada por decisoes claras.

Se os agentes puderem executar tarefas com base apenas em interpretacao livre, o sistema perde previsibilidade, rastreabilidade e seguranca.

## Decisao

Os ADRs serao a camada mais alta de governanca do Gabe IA.

Nenhum agente deve executar uma acao, assumir uma responsabilidade, criar um fluxo, alterar um processo ou tomar uma decisao relevante se isso contradizer ou nao estiver coberto por ADRs aceitos.

Quando houver conflito entre documentos, a ordem de autoridade e:

1. ADRs aceitos;
2. definicao do squad;
3. definicao individual do agente;
4. templates;
5. documentacao explicativa em `docs/`;
6. contexto especifico do repositorio do produto.

## Consequencias

ADRs precisam ser completos, claros e revisados com cuidado.

Os agentes devem consultar os ADRs antes de executar trabalho sensivel.

Decisoes novas devem gerar novos ADRs ou revisoes de ADRs existentes.

## Guardrails

- O agente deve parar e pedir esclarecimento se uma tarefa nao estiver coberta por ADR.
- O agente deve parar e pedir esclarecimento se encontrar conflito entre ADRs.
- O agente deve citar o ADR relevante ao justificar uma decisao operacional.
- O agente nao deve criar excecoes informais para regras definidas em ADRs.

