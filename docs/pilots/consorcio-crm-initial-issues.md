# Consorcio CRM Initial Issues

Governed by [ADR 0026](../../adr/0026-first-pilot-product-consortium-crm-and-commission-saas.md).

Este documento define o backlog inicial que deve ser criado no repositorio do produto `Consorcio CRM`.

As issues devem ser criadas no repositorio do produto, nao no `GabeIA-docs`. Este arquivo serve como fonte inicial para o Orquestrador abrir, classificar e rotear o trabalho.

## Labels obrigatorias

Toda issue deve usar labels compativeis com:

- tipo de issue;
- squad responsavel;
- area funcional;
- risco;
- status.

Labels sugeridas para o piloto:

- `pilot:consorcio-crm`;
- `area:discovery`;
- `area:product`;
- `area:architecture`;
- `area:crm`;
- `area:commissions`;
- `area:data`;
- `area:auth`;
- `area:billing`;
- `area:dashboard`;
- `area:quality`;
- `risk:business-rules`;
- `risk:sensitive-data`;
- `risk:financial`;

## Epic 1 - Discovery e contexto do produto

### Issue 1.1 - Definir visao do produto Consorcio CRM

Tipo: Epic

Estado inicial: Backlog

Squad responsavel: Produto

Agente responsavel: Estrategista de Produto

Objetivo: Definir a visao do produto, a proposta de valor, o cliente-alvo inicial e o problema principal que o MVP deve resolver.

Escopo:

- consolidar a proposta do produto;
- registrar promessa do MVP;
- definir ICP inicial;
- registrar contexto da empresa do case;
- separar dores confirmadas de hipoteses.

Fora de escopo:

- definir arquitetura tecnica;
- implementar telas;
- criar regras detalhadas de comissao.

Criterios de aceite:

- visao do produto documentada;
- ICP inicial documentado;
- principais dores do cliente registradas;
- perguntas abertas registradas;
- ADR 0026 referenciada.

ADRs relacionadas:

- ADR 0001;
- ADR 0007;
- ADR 0008;
- ADR 0024;
- ADR 0026.

### Issue 1.2 - Refinar levantamento inicial do case com gestor(a), operacional e financeiro

Tipo: Story

Estado inicial: Backlog

Squad responsavel: Produto

Agente responsavel: Analista de Requisitos

Objetivo: Validar e complementar as informacoes do levantamento inicial antes de implementar regras de negocio sensiveis.

Escopo:

- validar sistemas usados hoje;
- validar fluxo atual de comissao;
- identificar responsaveis por calculo, aprovacao e pagamento;
- mapear campos da planilha de pagamento;
- registrar lacunas.

Fora de escopo:

- implementar motor de comissao;
- criar integracao com administradoras;
- definir pricing.

Criterios de aceite:

- checklist de perguntas abertas respondido ou marcado como pendente;
- fluxo atual documentado;
- campos da planilha atual documentados ou solicitados;
- decisores e usuarios envolvidos identificados.

ADRs relacionadas:

- ADR 0004;
- ADR 0007;
- ADR 0010;
- ADR 0024;
- ADR 0026.

### Issue 1.3 - Definir requisitos do MVP

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Produto

Agente responsavel: Analista de Requisitos

Objetivo: Converter o ADR 0026 e o discovery do case em requisitos funcionais e nao funcionais do MVP.

Escopo:

- requisitos de CRM;
- requisitos de comissoes;
- requisitos de dashboards;
- requisitos de auditoria;
- requisitos de usuarios e permissoes;
- requisitos de relatorio para financeiro.

Fora de escopo:

- desenho final de UI;
- modelagem fisica de banco;
- implementacao.

Criterios de aceite:

- requisitos priorizados;
- escopo do MVP separado de pos-MVP;
- criterios de aceite iniciais definidos para cada modulo;
- riscos e dependencias registrados.

ADRs relacionadas:

- ADR 0006;
- ADR 0015;
- ADR 0017;
- ADR 0018;
- ADR 0021;
- ADR 0026.

## Epic 2 - Fundacao do repositorio do produto

### Issue 2.1 - Criar repositorio Consorcio CRM a partir do template oficial

Tipo: Task

Estado inicial: Backlog

Squad responsavel: DevOps

Agente responsavel: Engenheiro DevOps

Objetivo: Criar o repositorio do produto usando `product-repository-template/` como base.

Escopo:

- copiar estrutura do template oficial;
- preencher `.gabeia/context.md`;
- preencher `.gabeia/product-config.md`;
- preencher `.gabeia/squad-routing.md`;
- manter referencia ao `GabeIA-docs`;
- configurar arquivos iniciais do GitHub.

Fora de escopo:

- implementar codigo da aplicacao;
- configurar infraestrutura cloud;
- fazer deploy.

Criterios de aceite:

- repositorio criado fora do `GabeIA-docs`;
- template oficial preservado;
- contexto local aponta para ADR 0026;
- README do produto descreve o piloto;
- branch principal protegida quando possivel.

ADRs relacionadas:

- ADR 0005;
- ADR 0007;
- ADR 0009;
- ADR 0010;
- ADR 0026.

### Issue 2.2 - Criar ADR local de contexto do produto

Tipo: ADR Proposal

Estado inicial: Backlog

Squad responsavel: Arquitetura

Agente responsavel: Arquiteto de Software

Objetivo: Criar a primeira ADR local do produto, registrando que o `Consorcio CRM` segue o `GabeIA-docs`, ADR 0026 e o escopo do MVP.

Escopo:

- contexto do produto;
- fonte de verdade global;
- escopo inicial;
- fora de escopo;
- stack obrigatoria;
- riscos principais;
- perguntas abertas.

Fora de escopo:

- alterar ADRs globais;
- decidir stack alternativa;
- implementar modulos.

Criterios de aceite:

- ADR local criada em `docs/adr/`;
- ADR local referencia ADR 0026;
- regras globais preservadas;
- perguntas abertas registradas.

ADRs relacionadas:

- ADR 0001;
- ADR 0002;
- ADR 0005;
- ADR 0006;
- ADR 0026.

### Issue 2.3 - Configurar monorepo TypeScript inicial

Tipo: Task

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend e Engenheiro Frontend

Objetivo: Criar a base tecnica do monorepo do produto conforme a arquitetura oficial.

Escopo:

- `pnpm workspaces`;
- `apps/web`;
- `apps/api`;
- `packages/contracts`;
- `packages/config`;
- `packages/logger`;
- `packages/telemetry`;
- scripts basicos;
- TypeScript strict.

Fora de escopo:

- implementar features de negocio;
- configurar EKS;
- integrar Cognito real.

Criterios de aceite:

- monorepo compativel com ADR 0018;
- build inicial executavel;
- typecheck configurado;
- estrutura documentada;
- nenhuma stack alternativa introduzida.

ADRs relacionadas:

- ADR 0006;
- ADR 0018;
- ADR 0020;
- ADR 0021;
- ADR 0026.

### Issue 2.4 - Configurar CI inicial com GitHub Actions

Tipo: Task

Estado inicial: Backlog

Squad responsavel: DevOps

Agente responsavel: Engenheiro de CI/CD

Objetivo: Configurar pipeline inicial de PR para lint, typecheck, testes e build.

Escopo:

- workflow de Pull Request;
- install com `pnpm`;
- lint;
- typecheck;
- unit tests;
- build;
- cache seguro;
- permissoes minimas.

Fora de escopo:

- deploy;
- Terraform apply;
- release automatica.

Criterios de aceite:

- GitHub Actions configurado;
- checks aparecem em PR;
- falha bloqueia merge;
- secrets nao sao necessarios nessa etapa;
- pipeline documentado.

ADRs relacionadas:

- ADR 0011;
- ADR 0013;
- ADR 0020;
- ADR 0021;
- ADR 0026.

## Epic 3 - Identidade, tenants e permissoes

### Issue 3.1 - Definir matriz RBAC do Consorcio CRM

Tipo: Story

Estado inicial: Backlog

Squad responsavel: Seguranca

Agente responsavel: Revisor de Seguranca

Objetivo: Definir permissoes por papel para admin, gestor, gerente geral, gestor canal consorcio, supervisor, corretor, operacional, financeiro e viewer.

Escopo:

- matriz de permissoes;
- acoes por modulo;
- restricoes por papel;
- acesso a dados financeiros;
- acesso a auditoria.

Fora de escopo:

- implementar Cognito;
- implementar UI de usuarios;
- criar usuarios reais.

Criterios de aceite:

- matriz RBAC documentada;
- permissoes financeiras destacadas;
- restricoes por tenant definidas;
- areas sensiveis marcadas para security review.

ADRs relacionadas:

- ADR 0013;
- ADR 0015;
- ADR 0017;
- ADR 0026.

### Issue 3.2 - Implementar autenticacao e tenant context

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Objetivo: Implementar base de autenticacao e contexto de tenant usando AWS Cognito como provedor oficial.

Escopo:

- middleware/guard de autenticacao;
- tenant context;
- usuario autenticado;
- claims essenciais;
- protecao de rotas backend;
- estrutura inicial para RBAC.

Fora de escopo:

- provisionar Cognito em producao;
- MFA completo;
- UI completa de administracao de usuarios.

Criterios de aceite:

- endpoints protegidos validam usuario;
- tenant context obrigatorio em operacoes protegidas;
- autorizacao nao depende do frontend;
- testes de acesso basicos criados;
- docs atualizadas.

ADRs relacionadas:

- ADR 0013;
- ADR 0015;
- ADR 0017;
- ADR 0018;
- ADR 0021;
- ADR 0026.

## Epic 4 - Modelo de dados e arquitetura de dominio

### Issue 4.1 - Definir modelo de dados inicial

Tipo: ADR Proposal

Estado inicial: Backlog

Squad responsavel: Dados

Agente responsavel: Arquiteto de Dados

Objetivo: Modelar entidades iniciais para CRM, consorcios, vendas, comissoes, pagamentos, estornos e auditoria.

Escopo:

- tenants;
- usuarios;
- papeis;
- corretores;
- supervisores;
- canais;
- administradoras;
- produtos;
- leads;
- clientes;
- propostas/vendas;
- contratos;
- regras de comissao;
- calculos de comissao;
- parcelas;
- estornos;
- eventos de auditoria.

Fora de escopo:

- implementar migrations;
- otimizar performance final;
- integrar sistemas externos.

Criterios de aceite:

- modelo conceitual documentado;
- multi-tenancy explicito;
- PII classificada;
- relacoes principais descritas;
- riscos de dados registrados.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0023;
- ADR 0026.

### Issue 4.2 - Definir arquitetura modular do MVP

Tipo: ADR Proposal

Estado inicial: Backlog

Squad responsavel: Arquitetura

Agente responsavel: Arquiteto de Software

Objetivo: Definir fronteiras dos modulos do MVP e contratos entre eles.

Escopo:

- identity;
- crm;
- consortium-products;
- sales;
- people;
- commission-rules;
- commission-calculation;
- commission-payments;
- chargebacks;
- goals-and-bonuses;
- analytics;
- audit;
- billing.

Fora de escopo:

- implementacao;
- escolha de stack alternativa;
- integracao externa.

Criterios de aceite:

- modulos descritos;
- responsabilidades claras;
- dependencias entre modulos registradas;
- pontos de auditoria destacados;
- riscos arquiteturais documentados.

ADRs relacionadas:

- ADR 0006;
- ADR 0018;
- ADR 0022;
- ADR 0023;
- ADR 0026.

## Epic 5 - CRM MVP

### Issue 5.1 - Implementar cadastros comerciais base

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Objetivo: Implementar APIs e persistencia para corretores, supervisores, canais, administradoras e produtos de consorcio.

Escopo:

- CRUD backend;
- validacoes;
- tenant isolation;
- auditoria basica;
- testes unitarios e de integracao.

Fora de escopo:

- tela final;
- calculo de comissao;
- importacao de planilha.

Criterios de aceite:

- entidades criadas com tenant_id;
- validacoes basicas implementadas;
- testes adicionados;
- endpoints documentados;
- alteracoes sensiveis auditadas.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0026.

### Issue 5.2 - Implementar leads, clientes e funil comercial

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend e Engenheiro Frontend

Objetivo: Implementar o fluxo comercial minimo de leads, clientes e fases de prospeccao.

Escopo:

- cadastro de leads;
- cadastro de clientes;
- status comercial inicial;
- atribuicao a corretor;
- registro de interacoes simples;
- lista e filtros;
- tela inicial de funil.

Fora de escopo:

- automacao de marketing;
- integracao com CRM existente;
- IA para priorizacao.

Criterios de aceite:

- lead pode ser criado, editado e movido de fase;
- cliente pode ser vinculado a lead/venda;
- historico basico registrado;
- listas possuem paginacao;
- UI inicial navegavel.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0023;
- ADR 0026.

### Issue 5.3 - Implementar propostas, vendas e contratos fechados

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Objetivo: Registrar vendas de consorcio que serao base para calculo de comissao.

Escopo:

- proposta;
- cota ou venda;
- contrato fechado;
- valor do contrato;
- administradora;
- produto;
- corretor responsavel;
- participantes adicionais;
- data de fechamento.

Fora de escopo:

- emissao oficial de contrato;
- assinatura eletronica;
- integracao com administradora.

Criterios de aceite:

- venda fechada contem dados minimos para calculo;
- contrato acima de limite configuravel pode ser identificado;
- alteracoes relevantes sao auditadas;
- testes cobrem criacao e alteracao de venda.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0026.

## Epic 6 - Comissoes MVP

### Issue 6.1 - Refinar regras de comissao antes da implementacao

Tipo: Question

Estado inicial: Backlog

Squad responsavel: Produto

Agente responsavel: Humano requerido

Objetivo: Obter respostas obrigatorias para implementar o motor de comissao sem suposicoes perigosas.

Escopo:

- administradoras;
- percentuais;
- produtos;
- canais;
- supervisao;
- bonificacoes;
- gatilhos;
- estornos;
- formato do relatorio financeiro.

Fora de escopo:

- implementar calculo;
- alterar escopo do MVP.

Criterios de aceite:

- perguntas abertas do ADR 0026 respondidas ou explicitamente adiadas;
- regra minima do MVP aprovada;
- lacunas restantes documentadas como bloqueios ou pos-MVP.

ADRs relacionadas:

- ADR 0004;
- ADR 0007;
- ADR 0010;
- ADR 0026.

### Issue 6.2 - Implementar cadastro de regras de comissao

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Depends on: Issue 6.1

Objetivo: Criar estrutura configuravel para regras de comissao.

Escopo:

- percentual por administradora;
- percentual por produto;
- regra por papel/canal;
- gatilhos de liberacao;
- regra de parcelamento;
- regra de estorno;
- vigencia da regra;
- auditoria de alteracao.

Fora de escopo:

- pagamento automatico;
- integracao externa;
- IA autonoma.

Criterios de aceite:

- regras podem ser cadastradas com vigencia;
- alteracao de regra gera auditoria;
- regra exige tenant;
- testes cobrem criacao e alteracao;
- regra incompleta nao pode ser usada em calculo.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0026.

### Issue 6.3 - Implementar motor de calculo de comissao

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Depends on: Issue 6.2

Objetivo: Calcular comissao prevista por venda usando regras documentadas e auditaveis.

Escopo:

- calculo de comissao por venda;
- divisao entre participantes;
- status inicial `prevista`;
- simulacao antes de fechamento;
- registro da regra aplicada;
- explicacao do calculo.

Fora de escopo:

- pagamento automatico;
- calculo tributario;
- regras nao documentadas.

Criterios de aceite:

- calculo referencia regra usada;
- resultado e reproduzivel;
- alteracao manual exige motivo;
- teste cobre cenarios principais;
- nenhum calculo ocorre sem regra valida.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0023;
- ADR 0026.

### Issue 6.4 - Implementar gatilhos de liberacao e controle de parcelas

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Depends on: Issue 6.3

Objetivo: Controlar liberacao de comissao por pagamento de parcela, contemplacao quando aplicavel e status de validacao.

Escopo:

- registro manual de parcela paga;
- gatilho primeira parcela;
- gatilho segunda ou terceira parcela;
- gatilho contemplacao;
- status `aguardando_gatilho`;
- status `liberada`;
- status `em_validacao`.

Fora de escopo:

- importacao automatica de relatorio de administradora;
- conciliacao bancaria;
- pagamento automatico.

Criterios de aceite:

- liberacao depende de gatilho configurado;
- usuario e data do registro sao auditados;
- status muda de forma rastreavel;
- testes cobrem gatilhos principais.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0026.

### Issue 6.5 - Implementar estornos de comissao

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Depends on: Issue 6.3

Objetivo: Registrar cancelamentos e estornos com impacto rastreavel na comissao.

Escopo:

- motivo de estorno;
- data do evento;
- valor afetado;
- regra de estorno;
- status `estornada`;
- auditoria;
- impacto em relatorio.

Fora de escopo:

- debit automatico em folha;
- integracao financeira.

Criterios de aceite:

- estorno exige motivo;
- estorno registra calculo afetado;
- regra especial por valor pode ser configurada;
- relatorio mostra valores estornados;
- testes cobrem cancelamento e estorno.

ADRs relacionadas:

- ADR 0015;
- ADR 0018;
- ADR 0021;
- ADR 0026.

### Issue 6.6 - Implementar fluxo de validacao operacional e envio ao financeiro

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend e Engenheiro Frontend

Depends on: Issue 6.4, Issue 6.5

Objetivo: Permitir que operacional calcule, gestor valide e financeiro receba relatorio.

Escopo:

- status `em_validacao`;
- status `aprovada`;
- status `enviada_ao_financeiro`;
- permissao por papel;
- exportacao simples;
- registro de aprovador;
- historico de envio.

Fora de escopo:

- pagamento automatico;
- integracao com banco;
- ERP financeiro.

Criterios de aceite:

- somente papel autorizado aprova;
- envio ao financeiro gera registro;
- relatorio contem dados necessarios;
- alteracoes apos aprovacao exigem auditoria;
- UI permite acompanhar status.

ADRs relacionadas:

- ADR 0013;
- ADR 0017;
- ADR 0018;
- ADR 0021;
- ADR 0026.

## Epic 7 - Dashboards e relatorios

### Issue 7.1 - Implementar dashboard comercial inicial

Tipo: Feature

Estado inicial: Backlog

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Frontend

Objetivo: Criar visao inicial de leads, negociacoes, contratos fechados e projecoes.

Escopo:

- cards de resumo;
- leads por fase;
- negociacoes em andamento;
- contratos fechados;
- projecoes futuras;
- filtros basicos.

Fora de escopo:

- Power BI embutido;
- analytics avancado;
- previsao por IA.

Criterios de aceite:

- dashboard carrega dados reais do backend;
- listas e metricas respeitam tenant;
- UI e navegavel;
- dados sensiveis respeitam permissao.

ADRs relacionadas:

- ADR 0015;
- ADR 0017;
- ADR 0018;
- ADR 0023;
- ADR 0026.

### Issue 7.2 - Implementar dashboard de comissoes

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Frontend

Depends on: Issue 6.3

Objetivo: Criar visao de comissoes previstas, liberadas, em validacao, pagas e estornadas.

Escopo:

- resumo por status;
- ranking por corretor;
- visao por supervisor;
- filtro por periodo;
- filtro por administradora;
- filtro por produto;
- exportacao basica.

Fora de escopo:

- analytics preditivo;
- pagamento automatico;
- integracao com BI externo.

Criterios de aceite:

- dados batem com calculos de comissao;
- filtros funcionam;
- permissao financeira respeitada;
- status exibidos seguem ADR 0026.

ADRs relacionadas:

- ADR 0015;
- ADR 0017;
- ADR 0018;
- ADR 0023;
- ADR 0026.

## Epic 8 - Billing, qualidade e operacao

### Issue 8.1 - Definir pricing inicial e planos do SaaS

Tipo: Story

Estado inicial: Backlog

Squad responsavel: Produto

Agente responsavel: Estrategista de Produto

Objetivo: Definir uma proposta inicial de monetizacao para vender o produto apos validacao.

Escopo:

- planos;
- limites por usuarios;
- limites por corretores;
- trial;
- proposta comercial para a empresa do case;
- metricas de valor.

Fora de escopo:

- implementar Stripe;
- fechar contrato comercial.

Criterios de aceite:

- pricing inicial documentado;
- plano MVP definido;
- criterios de trial registrados;
- hipoteses comerciais claras.

ADRs relacionadas:

- ADR 0016;
- ADR 0026.

### Issue 8.2 - Implementar Stripe Billing do produto

Tipo: Feature

Estado inicial: Blocked

Squad responsavel: Engenharia

Agente responsavel: Engenheiro Backend

Depends on: Issue 8.1

Objetivo: Implementar assinatura do SaaS conforme politica de billing global.

Escopo:

- planos;
- assinatura;
- webhook Stripe;
- entitlements;
- auditoria de eventos de billing.

Fora de escopo:

- pagamentos de comissao;
- split financeiro;
- antecipacao de recebiveis.

Criterios de aceite:

- fluxo de assinatura testavel;
- webhook idempotente;
- entitlements aplicados no backend;
- eventos financeiros auditados.

ADRs relacionadas:

- ADR 0016;
- ADR 0021;
- ADR 0022;
- ADR 0026.

### Issue 8.3 - Criar plano de testes do MVP

Tipo: Task

Estado inicial: Backlog

Squad responsavel: Qualidade

Agente responsavel: QA Funcional

Objetivo: Definir estrategia de testes para CRM, comissoes, RBAC, auditoria e dashboards.

Escopo:

- casos funcionais;
- cenarios de comissao;
- cenarios de estorno;
- cenarios de permissao;
- smoke tests;
- E2E criticos.

Fora de escopo:

- implementacao completa dos testes;
- teste de carga final.

Criterios de aceite:

- plano de testes documentado;
- cenarios criticos priorizados;
- dados de teste definidos;
- riscos residuais registrados.

ADRs relacionadas:

- ADR 0021;
- ADR 0023;
- ADR 0026.

### Issue 8.4 - Definir observabilidade minima do MVP

Tipo: Task

Estado inicial: Backlog

Squad responsavel: Observabilidade

Agente responsavel: Engenheiro de Observabilidade

Objetivo: Definir logs, metricas e traces minimos para o MVP.

Escopo:

- eventos de login;
- erros de API;
- eventos de calculo de comissao;
- eventos de aprovacao;
- eventos de estorno;
- metricas de latencia;
- dashboard tecnico inicial.

Fora de escopo:

- SLO formal completo;
- alertas de producao final.

Criterios de aceite:

- eventos sensiveis definidos;
- dados sensiveis excluidos de logs;
- metricas principais documentadas;
- instrumentacao inicial planejada.

ADRs relacionadas:

- ADR 0013;
- ADR 0014;
- ADR 0023;
- ADR 0026.

## Ordem recomendada

1. Issue 1.1
2. Issue 1.2
3. Issue 1.3
4. Issue 2.1
5. Issue 2.2
6. Issue 2.3
7. Issue 2.4
8. Issue 3.1
9. Issue 4.1
10. Issue 4.2
11. Issue 6.1
12. Issues de implementacao por modulo

## Bloqueios iniciais

O motor de comissao nao deve ser implementado antes da Issue 6.1.

Pagamento automatico de comissoes esta fora do MVP.

Integracao automatica com administradoras esta fora do MVP.

Qualquer regra de comissao nao documentada deve bloquear a execucao e voltar para refinamento.
