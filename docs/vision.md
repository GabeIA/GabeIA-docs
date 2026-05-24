# Visao do Produto

## O que e o Gabe IA

O Gabe IA e um sistema orquestrador de squads de inteligencia artificial para desenvolvimento de sistemas, com foco inicial em produtos SaaS.

Ele deve funcionar como uma camada de coordenacao entre o usuario humano e uma equipe de agentes especialistas. Cada agente atua em uma parte do ciclo de desenvolvimento, enquanto o orquestrador mantem o contexto, distribui tarefas, valida entregas e organiza o progresso.

A fonte de verdade operacional do Gabe IA e o repositorio `GabeIA-docs`. ADRs, templates, squads e agentes definidos neste repositorio orientam como novos produtos devem ser desenvolvidos em repositorios separados.

## Problema

Construir software exige muitas competencias diferentes:

- entender o problema de negocio;
- transformar ideias em requisitos claros;
- desenhar arquitetura sustentavel;
- escolher tecnologias adequadas;
- implementar funcionalidades;
- escrever testes;
- revisar seguranca;
- documentar decisoes;
- manter o sistema evoluindo sem virar caos.

Para uma pessoa que nao domina engenharia de software, essas etapas podem parecer abstratas ou intimidantes. A IA pode ajudar, mas um unico agente generico tende a misturar papeis, perder contexto e pular fundamentos importantes.

## Proposta

O Gabe IA propoe organizar o desenvolvimento como uma rede de agentes especializados, coordenados por um orquestrador central e governados por ADRs.

Cada agente deve ter:

- uma responsabilidade bem definida;
- entradas esperadas;
- saidas esperadas;
- criterios de qualidade;
- limites de atuacao;
- relacao clara com outros agentes.

O sistema deve guiar o usuario desde a ideia inicial ate a entrega de um produto funcional, mantendo rastreabilidade das decisoes e evitando que etapas essenciais sejam ignoradas.

## Foco inicial

O foco inicial sao sistemas SaaS porque eles concentram desafios recorrentes:

- autenticacao e autorizacao;
- usuarios, contas e permissoes;
- planos, assinaturas e cobranca;
- painel administrativo;
- banco de dados;
- API;
- frontend;
- deploy;
- observabilidade;
- suporte e evolucao do produto.

## Resultado esperado

O usuario deve conseguir descrever uma ideia de produto e receber um processo estruturado para transformar essa ideia em um sistema real.

O Gabe IA nao deve apenas gerar codigo. Ele deve ajudar a pensar, planejar, construir, testar, revisar e evoluir software com mais disciplina.
