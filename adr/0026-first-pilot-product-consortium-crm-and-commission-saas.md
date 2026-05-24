# ADR 0026 - Primeiro produto piloto: CRM para consorcios com calculo de comissoes

## Status

Aceito

## Contexto

O Gabe IA ja possui a fundacao operacional essencial para orquestrar squads de IA no desenvolvimento de produtos SaaS: ADRs, stack oficial, squads, agentes, templates, fluxo por GitHub Issues, quality gates, seguranca, dados, billing, identidade, arquitetura, deploy, CI/CD, testes, integracoes, performance, documentacao e versionamento de agentes.

O proximo passo e validar esse sistema em um produto real. O piloto precisa ser pequeno o suficiente para ser executavel, mas completo o suficiente para testar as decisoes centrais do Gabe IA.

Foi identificado um case real em uma empresa que atua com consorcios de automoveis, imoveis, pesados, servicos e outros produtos. A empresa ja utiliza CRM, planilhas, Power BI e sistemas das administradoras, mas ainda possui processos manuais importantes para controle de leads, clientes em negociacao, contratos fechados, fases da prospeccao, tempo de contato dos leads e planilhas de pagamento.

O levantamento inicial indica que o calculo de comissoes envolve percentuais variaveis, parcelas, tipos de produto, funcoes, supervisao, bonificacoes, canais, estorno e validacao operacional antes de envio ao financeiro. Isso cria um excelente piloto para validar o Gabe IA em um SaaS vertical com regras de negocio reais, dados financeiros, auditoria, workflow, dashboards e permissoes.

## Decisao

O primeiro produto piloto do Gabe IA sera um SaaS vertical de CRM para empresas de consorcio com modulo de calculo, controle e auditoria de pagamento de comissoes para corretores, supervisores e canais.

Nome provisorio do produto: `Consorcio CRM`.

O objetivo do piloto nao e apenas criar um produto SaaS. O objetivo e validar o Gabe IA como sistema de orquestracao de squads para desenvolvimento de software usando um case real com potencial comprador.

## Cliente-alvo inicial

O produto deve mirar empresas que vendem consorcios e precisam controlar:

- leads;
- prospeccao;
- negociacoes;
- propostas ou cotas;
- contratos fechados;
- corretores;
- supervisores;
- canais;
- metas;
- bonificacoes;
- comissoes;
- pagamentos;
- estornos;
- relatorios gerenciais.

O cliente inicial de validacao sera a empresa do case fornecido pelo humano responsavel pelo Gabe IA.

## Proposta de valor

O produto deve ajudar a empresa de consorcio a:

- centralizar acompanhamento comercial;
- reduzir dependencia de planilhas;
- acompanhar fases de prospeccao e negociacao;
- controlar vendas fechadas por corretor, supervisor, canal e produto;
- calcular comissoes com regras auditaveis;
- acompanhar liberacao de comissao por pagamento de parcela;
- controlar estornos;
- validar comissoes antes do envio ao financeiro;
- gerar relatorios e dashboards operacionais;
- reduzir erros no calculo e pagamento de comissoes.

A promessa inicial deve ser:

> Um CRM vertical para consorcios que organiza vendas e calcula comissoes de corretores com rastreabilidade.

## Informacoes levantadas no case

O levantamento inicial registrou:

- funcao entrevistada: gestor(a);
- tipos de consorcio: automoveis, imoveis, pesados, servicos e outros;
- sistemas utilizados hoje: CRM, planilha Excel, Power BI e sistemas das administradoras;
- informacoes conferidas manualmente: leads, clientes em negociacao, contratos fechados, fases de prospeccao, tempo de contato dos leads recebidos e planilha de pagamento;
- percentual de comissao: depende do administrador, com variacao aproximada de 3.5% ate 9%;
- pagamento parcelado de comissao: depende de cada administradora, com 9 administradoras e 3 principais;
- percentuais por tipo de produto: existem diferencas por auto, imovel e pesado, mas precisam ser detalhadas com a operacao;
- supervisao: gestor(a) recebe sobre toda a equipe e existem supervisoras que recebem sobre suas equipes;
- tipos de comissao por funcao ou canal: PJ, CLT, concessionaria, canal loja e outros;
- gatilhos de liberacao: apos pagamento da primeira parcela, apos pagamento da segunda ou terceira parcela e apos contemplacao do consorciado;
- atraso de parcelas: comissao depende do pagamento de parcela;
- cancelamento de contrato: gera estorno;
- estorno por contratos de consorcio: contratos acima de 5 milhoes possuem regra citada de estorno ate 8 meses;
- criterio de parcelamento da comissao: parcelas pagas pelo cliente;
- divisao de comissao: normalmente operacional, hoje apenas duas pessoas;
- comissao de supervisores: pode existir por bonificacao;
- canal loja ou concessionaria: algumas concessionarias recebem comissao e fazem o processo de venda, outras apenas indicam e recebem bonus por indicacao;
- hierarquia conhecida: corretor, gerente geral, gestor do canal consorcio, supervisores e consultores;
- metas e campanhas internas: existem metas mensais e bonus variavel por mes;
- campanhas que alteram percentual: nao identificadas inicialmente;
- fluxo atual de comissao: operacional calcula, gestor(a) valida e financeiro recebe para pagamento;
- aviso de liberacao ou pagamento: vem de relatorio da administradora, com acompanhamento manual pelo pagamento de parcela;
- pagamento por fora: existe para concessionarias;
- funcionalidade desejada para dashboard: projecoes futuras na tela de prospeccao e negociacoes;
- frequencia desejada de acompanhamento: semanal;
- diretriz do usuario: nao reinventar a roda; o basico bem feito e o melhor caminho.

## Escopo do MVP

O MVP deve incluir:

- autenticacao com AWS Cognito;
- multi-tenancy;
- cadastro de organizacao;
- usuarios e papeis;
- cadastro de corretores;
- cadastro de supervisores;
- cadastro de canais;
- cadastro de administradoras de consorcio;
- cadastro de produtos de consorcio;
- cadastro de leads;
- cadastro de clientes;
- funil de prospeccao e negociacao;
- cadastro de proposta, cota ou venda;
- registro de contrato fechado;
- status comercial;
- regras de comissao configuraveis;
- calculo de comissao por venda;
- liberacao de comissao por gatilho;
- controle de parcelas pagas pelo cliente;
- controle de estorno;
- painel de comissoes por corretor;
- painel gerencial de comissoes;
- relatorio para validacao operacional;
- exportacao simples para envio ao financeiro;
- historico e auditoria de alteracoes;
- documentacao de produto, arquitetura e operacao.

## Fora de escopo do MVP

O MVP nao deve incluir:

- integracao automatica com administradoras;
- integracao bancaria;
- pagamento automatico de comissoes;
- assinatura eletronica;
- emissao oficial de contrato;
- modulo contabil completo;
- calculo tributario;
- aplicativo mobile nativo;
- automacao complexa de marketing;
- importacao universal de qualquer CRM;
- IA autonoma tomando decisao de pagamento;
- substituicao completa dos sistemas das administradoras.

Esses itens podem virar fases futuras apos validacao do produto e do orquestrador.

## Stack obrigatoria

O piloto deve seguir integralmente a stack oficial da ADR 0006 e os padroes da ADR 0018:

- monorepo TypeScript com `pnpm workspaces`;
- `apps/web` com Next.js e React;
- `apps/api` com NestJS;
- PostgreSQL ou Aurora PostgreSQL;
- Redis ou ElastiCache quando necessario;
- AWS Cognito via Terraform;
- Stripe Billing para monetizacao do SaaS;
- GitHub Actions;
- Terraform;
- Docker;
- Amazon EKS como alvo oficial de producao;
- Argo CD para GitOps;
- OpenTelemetry, Sentry e Grafana stack;
- Vitest/Jest e Playwright.

Nenhum agente deve propor stack alternativa para o piloto.

## Arquitetura funcional inicial

O produto deve conter os seguintes dominios iniciais:

- `identity`: usuarios, papeis, organizacao e tenant context;
- `crm`: leads, clientes, funil, fases e interacoes;
- `consortium-products`: tipos de consorcio, administradoras, grupos, cotas e produtos;
- `sales`: propostas, vendas, contratos fechados e status comercial;
- `people`: corretores, supervisores, gestores e canais;
- `commission-rules`: regras, percentuais, gatilhos, parcelamento e excecoes;
- `commission-calculation`: calculo, simulacao, revisao e fechamento de comissao;
- `commission-payments`: liberacao, pagamento, status e envio ao financeiro;
- `chargebacks`: estornos, motivos, prazos e impacto na comissao;
- `goals-and-bonuses`: metas, campanhas e bonificacoes;
- `analytics`: dashboards, projecoes e relatorios;
- `audit`: historico de alteracoes e eventos sensiveis;
- `billing`: assinatura do SaaS, planos e entitlements.

## Papeis iniciais

O MVP deve suportar, no minimo:

- `admin`;
- `gestor`;
- `gerente_geral`;
- `gestor_canal_consorcio`;
- `supervisor`;
- `corretor`;
- `operacional`;
- `financeiro`;
- `viewer`.

Permissoes devem respeitar RBAC e tenant context.

## Regras iniciais de comissao

O motor de comissao deve ser configuravel e auditavel.

As regras iniciais devem permitir:

- percentual por administradora;
- percentual por tipo de produto;
- percentual por papel ou canal;
- divisao de comissao entre participantes;
- comissao de supervisor por equipe;
- bonus por indicacao;
- bonus por meta mensal;
- gatilho de liberacao por pagamento da primeira parcela;
- gatilho de liberacao por pagamento da segunda ou terceira parcela;
- gatilho de liberacao por contemplacao;
- liberacao parcial por parcela paga;
- estorno por cancelamento;
- regra especial de estorno por valor de contrato quando configurada;
- status de validacao operacional antes de envio ao financeiro.

Nenhum calculo deve ser sobrescrito sem registro de auditoria.

## Status iniciais

### Status comercial

- `lead_recebido`;
- `em_contato`;
- `em_prospeccao`;
- `em_negociacao`;
- `proposta_enviada`;
- `contrato_fechado`;
- `perdido`;
- `cancelado`.

### Status de comissao

- `prevista`;
- `aguardando_gatilho`;
- `liberada`;
- `em_validacao`;
- `aprovada`;
- `enviada_ao_financeiro`;
- `paga`;
- `estornada`;
- `bloqueada`.

Mudancas de status de comissao devem ser auditaveis.

## Dashboards iniciais

O MVP deve incluir dashboards para:

- leads por fase;
- negociacoes em andamento;
- contratos fechados;
- comissoes previstas;
- comissoes liberadas;
- comissoes em validacao;
- comissoes pagas;
- comissoes estornadas;
- ranking por corretor;
- visao por supervisor;
- projecao futura na tela de prospeccao e negociacoes.

## Dados sensiveis

O produto lidara com dados pessoais, comerciais e financeiros. Portanto:

- dados devem ser classificados;
- PII deve ser minimizada;
- logs nao devem conter dados sensiveis;
- calculos de comissao devem ser auditaveis;
- alteracoes manuais devem registrar usuario, data, motivo e valor anterior;
- exclusao e retencao devem ser documentadas;
- dados entre tenants devem ser isolados;
- acesso deve respeitar RBAC.

## Criterios de sucesso do piloto

O piloto sera considerado bem-sucedido se validar:

- criacao de repositorio de produto a partir do template oficial;
- uso real do fluxo por GitHub Issues;
- execucao do ciclo do Orquestrador;
- roteamento entre squads e agentes;
- aplicacao da stack oficial sem desvios;
- implementacao de auth, tenant, dados, regras de negocio, dashboards e qualidade;
- criacao de PRs com quality gates;
- documentacao atualizada junto com produto;
- registro de aprendizados para melhorar o Gabe IA;
- entrega de um MVP navegavel e demonstravel para a empresa do case.

## Criterios de sucesso de negocio

O MVP deve buscar sinais iniciais de monetizacao:

- confirmacao com a empresa do case de que o escopo resolve uma dor real;
- validacao das regras de comissao com gestor(a), operacional e financeiro;
- validacao de disposicao a pagar;
- clareza de pricing inicial;
- demonstracao do MVP para a empresa;
- identificacao de outras empresas de consorcio com dor parecida;
- decisao sobre continuidade comercial apos a demo.

## Perguntas abertas obrigatorias

Antes de implementar o motor de comissao, o Orquestrador deve abrir issues de refinamento para responder:

- quais sao as 9 administradoras utilizadas?
- quais sao as 3 administradoras principais?
- quais percentuais se aplicam por administradora?
- quais percentuais se aplicam por produto?
- quais diferencas existem entre auto, imovel, pesado, servicos e outros?
- como funciona a comissao de PJ, CLT, concessionaria e canal loja?
- qual e a regra exata de supervisao?
- como a bonificacao mensal e calculada?
- quais eventos do relatorio da administradora liberam comissao?
- como registrar pagamento de parcela?
- qual e a regra exata de estorno por cancelamento?
- qual e a regra exata para contratos acima de 5 milhoes?
- quem pode aprovar comissao antes do financeiro?
- qual formato de relatorio o financeiro precisa receber?
- quais campos existem hoje na planilha de pagamento?

## Issues iniciais obrigatorias

O repositorio do produto deve iniciar com issues para:

- definir visao do produto;
- documentar ICP e empresa do case;
- transformar levantamento inicial em requisitos;
- criar ADR local de contexto do produto;
- configurar estrutura do monorepo;
- configurar CI inicial;
- definir modelo de dados inicial;
- implementar autenticacao e tenant context;
- implementar usuarios e papeis;
- implementar cadastro de corretores, supervisores e canais;
- implementar cadastro de administradoras e produtos;
- implementar leads, clientes e funil;
- implementar propostas, vendas e contratos fechados;
- implementar regras de comissao;
- implementar simulacao e calculo de comissao;
- implementar status e auditoria de comissao;
- implementar dashboards iniciais;
- criar relatorio de validacao para financeiro;
- criar testes iniciais;
- criar documentacao de arquitetura;
- registrar aprendizados do piloto.

## Squads envolvidos

O piloto deve envolver, no minimo:

- Produto;
- Arquitetura;
- Engenharia;
- Qualidade;
- Seguranca;
- DevOps;
- Dados;
- Observabilidade;
- Documentacao.

Squad de Workflow deve ser acionado quando regras de liberacao, estorno, pagamentos de parcelas ou rotinas recorrentes evoluirem para workflows temporais mais sofisticados.

## Guardrails para agentes

Agentes devem:

- tratar este ADR como autorizacao para iniciar o primeiro produto piloto;
- criar o produto em repositorio separado;
- usar o template oficial de produto;
- trabalhar sempre por GitHub Issues;
- manter escopo do MVP enxuto;
- bloquear qualquer tecnologia fora da stack oficial;
- bloquear calculo de comissao sem regra documentada;
- bloquear pagamento automatico no MVP;
- registrar decisoes de produto em docs e ADRs locais;
- registrar aprendizados que afetem o Gabe IA no `GabeIA-docs`.

Agentes nao devem:

- implementar integracao automatica com administradoras no MVP sem nova decisao;
- implementar pagamento automatico de comissoes;
- criar produto dentro do repositorio `GabeIA-docs`;
- substituir discovery por suposicoes nao registradas;
- ampliar escopo sem issue e aprovacao humana;
- criar integracoes externas sem adapter e politica clara;
- alterar comissao calculada sem auditoria.

## Consequencias

O Gabe IA passa da fase de fundacao para a fase de validacao real. O piloto vai expor lacunas no processo, nos templates, nos agentes e nos ADRs.

O case de consorcios aumenta a chance de validacao comercial porque existe uma empresa real que pode avaliar o produto quando o MVP estiver pronto.

O sucesso do piloto deve gerar ajustes no `GabeIA-docs` antes de escalar para novos produtos.

## Documentos relacionados

- [Consorcio CRM Roadmap](../docs/pilots/consorcio-crm-roadmap.md)
- [Consorcio CRM Discovery Notes](../docs/pilots/consorcio-crm-discovery-notes.md)
- [Consorcio CRM Initial Issues](../docs/pilots/consorcio-crm-initial-issues.md)
- [Pilot Discovery Template](../templates/pilot-discovery-template.md)
- [ADR 0006 - Stack oficial escalavel para produtos Gabe IA](0006-official-scalable-product-stack.md)
- [ADR 0008 - Ciclo de execucao do Orquestrador](0008-orchestrator-execution-cycle.md)
- [ADR 0009 - Template oficial de repositorio de produto](0009-official-product-repository-template.md)
- [ADR 0018 - Arquitetura de aplicacao e padroes de servico](0018-application-architecture-and-service-patterns.md)
