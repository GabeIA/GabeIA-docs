# ADR 0024 - Documentacao de produto e documentacao tecnica

## Status

Aceito

## Contexto

O Gabe IA depende de contexto versionado para operar corretamente. Sem documentacao organizada, agentes podem inferir regras inexistentes, repetir decisoes, perder contexto de produto ou implementar funcionalidades desalinhadas.

Documentacao nao e material auxiliar; ela e parte do sistema operacional dos agentes.

## Decisao

Todo produto Gabe IA deve manter documentacao de produto e documentacao tecnica dentro do proprio repositorio do produto, seguindo o template oficial e referenciando o `GabeIA-docs` como fonte global.

Documentacao obrigatoria por produto:

- visao do produto;
- requisitos;
- backlog;
- ADRs do produto;
- arquitetura;
- modelo de dados;
- fluxos;
- APIs e eventos;
- operacao e runbooks quando aplicavel;
- releases;
- decisoes pendentes;
- riscos conhecidos.

## Documentacao como gate

Mudancas de comportamento, arquitetura, dados, auth, billing, integracoes, deploy ou operacao devem atualizar documentacao junto com o codigo.

PRs podem ser bloqueados quando:

- mudanca relevante nao atualiza docs;
- docs contradizem ADRs;
- nova decisao e implementada sem ADR;
- contexto do produto fica insuficiente para agentes futuros.

## Relacao entre docs globais e docs do produto

O `GabeIA-docs` define regras globais.

O repositorio do produto define contexto especifico:

- problema do produto;
- usuarios;
- regras de negocio;
- entidades;
- jornadas;
- configuracoes;
- integracoes especificas;
- decisoes locais compativeis com os ADRs globais.

Docs do produto nao podem contradizer ADRs globais.

## Estilo

Documentacao deve ser:

- objetiva;
- acionavel;
- versionada;
- rastreavel;
- escrita para humanos e agentes;
- atualizada junto com mudancas;
- ligada a issues, PRs ou ADRs quando possivel.

## Guardrails para agentes

Agentes devem:

- consultar docs antes de implementar;
- atualizar docs quando mudarem comportamento;
- bloquear execucao se contexto essencial estiver ausente;
- criar ADR proposal quando decisao nova for necessaria;
- registrar perguntas abertas em local apropriado.

Agentes nao devem:

- tratar conversa como fonte permanente sem registro;
- implementar regra de negocio nao documentada;
- criar documentacao contraditoria;
- esconder decisao tecnica em comentario de codigo sem ADR ou doc.

## Consequencias

A documentacao passa a ser parte obrigatoria do fluxo de desenvolvimento, aumentando custo inicial, mas melhorando continuidade, rastreabilidade e autonomia dos agentes.

## Documentos relacionados

- [Product Documentation Policy](../docs/documentation/product-documentation-policy.md)
- [Technical Documentation Policy](../docs/documentation/technical-documentation-policy.md)
- [Documentation Quality Checklist](../docs/documentation/documentation-quality-checklist.md)
