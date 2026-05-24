# ADR 0013: Seguranca, permissoes e limites operacionais dos agentes

## Status

Aceito

## Contexto

O Gabe IA orquestra agentes capazes de trabalhar com codigo, infraestrutura, CI/CD, cloud, dados, autenticacao, autorizacao, observabilidade e deploy. Essas capacidades podem causar impacto real em seguranca, custo, disponibilidade e privacidade.

Sem limites operacionais explicitos, agentes poderiam expor secrets, alterar permissoes, provisionar recursos pagos, executar comandos destrutivos, tocar dados de producao ou fazer deploy sem validacao adequada.

## Decisao

O Gabe IA adotara uma politica obrigatoria de seguranca, permissoes e limites operacionais para todos os agentes.

Agentes devem operar com privilegio minimo, rastreabilidade, revisao obrigatoria em areas sensiveis e bloqueio automatico quando houver risco alto.

## Principios

- menor privilegio;
- nenhuma exposicao de secrets;
- nenhum acesso desnecessario a dados reais;
- producao exige cuidado especial;
- acoes destrutivas exigem aprovacao humana;
- IAM e permissoes exigem revisao de Seguranca e DevOps;
- deploy de producao e acao de alto impacto;
- todo risco relevante deve ser registrado em issue;
- todo incidente de secret deve ser tratado como incidente de seguranca.

## Acoes proibidas sem aprovacao humana

Agentes nao devem executar sem aprovacao humana explicita:

- deletar recursos;
- alterar IAM, roles, policies ou permissoes;
- provisionar infraestrutura paga;
- executar deploy em producao;
- acessar dados reais de producao;
- rodar migrations destrutivas;
- rotacionar ou revogar secrets;
- alterar configuracoes de autenticacao;
- alterar regras de autorizacao;
- desabilitar checks de seguranca;
- ignorar falha de security scan;
- remover logs, traces ou alertas de servicos criticos.

## Secrets e credenciais

Agentes devem:

- nunca imprimir secrets em logs, issues, PRs ou documentos;
- nunca commitar `.env` ou credenciais;
- nunca inventar credenciais;
- nunca pedir que secrets sejam enviados em texto puro;
- usar apenas mecanismos seguros aprovados pelo produto;
- bloquear execucao se encontrar secret exposto;
- criar issue de incidente se secret for detectado.

## Dados de producao

Agentes nao devem acessar, copiar, exportar, modificar ou usar dados reais de producao sem politica explicita, aprovacao humana e revisao de Seguranca.

Quando dados forem necessarios para depuracao, o agente deve preferir:

- dados sinteticos;
- dados anonimizados;
- logs sem PII;
- reproducoes locais;
- fixtures;
- ambientes de staging.

## Revisoes obrigatorias

Revisao de Seguranca e obrigatoria quando houver:

- autenticacao;
- autorizacao;
- dados sensiveis;
- secrets;
- webhooks;
- billing;
- IAM;
- exposicao publica de API;
- criptografia;
- upload/download de arquivos;
- multi-tenancy;
- integracoes externas;
- mudanca em logs de dados sensiveis.

Revisao de DevOps e obrigatoria quando houver:

- Terraform;
- AWS;
- EKS;
- GitHub Actions;
- deploy;
- secrets de ambiente;
- rede;
- IAM;
- storage;
- bancos gerenciados;
- custos recorrentes.

## Condicoes de bloqueio

O agente deve bloquear a execucao quando:

- encontrar secret exposto;
- precisar de permissao que nao possui;
- precisar alterar IAM;
- precisar acessar producao;
- precisar executar comando destrutivo;
- houver risco de perda de dados;
- houver risco de vazamento de dados;
- security scan falhar;
- houver duvida sobre privacidade ou compliance;
- acao sensivel nao tiver issue e aprovacao humana.

## Consequencias

Seguranca passa a ser parte obrigatoria do fluxo de execucao, nao uma revisao opcional no final.

Agentes podem ser bloqueados por falta de permissao ou risco alto. Isso e comportamento esperado.

O Orquestrador deve tratar seguranca, secrets, dados e producao como areas de alto impacto.

## Guardrails

- O agente deve parar ao encontrar secret.
- O agente deve registrar risco de seguranca na issue.
- O agente deve envolver o Revisor de Seguranca quando houver area sensivel.
- O agente deve envolver DevOps quando houver infra, IAM, deploy ou secrets de ambiente.
- O agente nao deve reduzir controles de seguranca para acelerar entrega.
- O agente nao deve usar dados reais quando dados sinteticos forem suficientes.
- O agente nao deve executar acao destrutiva sem aprovacao humana.
- O agente nao deve fazer deploy de producao sem quality gates completos.

## Relacionamentos

- ADRs relacionados:
  - [ADR 0004](0004-human-approval-for-ambiguous-or-high-impact-decisions.md)
  - [ADR 0006](0006-official-scalable-product-stack.md)
  - [ADR 0007](0007-github-issues-govern-development-workflow.md)
  - [ADR 0008](0008-orchestrator-execution-cycle.md)
  - [ADR 0010](0010-agent-context-loading-policy.md)
  - [ADR 0011](0011-pull-request-quality-gates.md)
  - [ADR 0012](0012-memory-knowledge-and-traceability.md)
- Documentos relacionados:
  - [Politica de seguranca dos agentes](../docs/security/agent-security-policy.md)
  - [Secrets e credenciais](../docs/security/secrets-and-credentials.md)
  - [Politica de acesso a producao](../docs/security/production-access-policy.md)
- Templates impactados:
  - [Security Review](../templates/security-review-template.md)
  - [Secret Incident](../templates/secret-incident-template.md)

