# ADR 0021 - Testes e estrategia de qualidade

## Status

Aceito

## Contexto

Produtos SaaS escalaveis exigem qualidade verificavel. Agentes de IA podem produzir codigo rapidamente, mas velocidade sem testes aumenta risco de regressao, comportamento incorreto, incidentes e retrabalho.

O Gabe IA precisa definir quais evidencias de qualidade sao obrigatorias antes de considerar uma tarefa concluida.

## Decisao

Todos os produtos Gabe IA devem adotar uma estrategia de testes em camadas, integrada aos quality gates de Pull Request e aos pipelines de CI/CD.

A estrategia oficial inclui:

- testes unitarios;
- testes de integracao;
- testes de contrato;
- testes end-to-end;
- testes de acessibilidade para interfaces;
- testes de seguranca aplicaveis;
- testes de performance para fluxos criticos;
- smoke tests pos-deploy.

## Ferramentas oficiais

As ferramentas padrao sao:

- Vitest ou Jest para unit e integration tests em TypeScript;
- Playwright para E2E e validacao visual funcional;
- Supertest ou ferramentas equivalentes do ecossistema NestJS para APIs;
- Pact ou abordagem equivalente para contratos quando houver consumidores independentes;
- OWASP ZAP ou ferramenta aprovada para verificacoes dinamicas quando aplicavel.

Ferramentas alternativas precisam estar previstas na stack oficial ou aprovadas por ADR.

## Politica de cobertura

Cobertura numerica isolada nao e criterio suficiente de qualidade. O foco e risco.

Todo PR deve demonstrar:

- teste unitario para regras de negocio novas ou alteradas;
- teste de integracao para persistencia, filas, APIs externas ou modulos com I/O;
- teste E2E para jornadas criticas de usuario;
- teste de regressao para bug corrigido;
- evidencia manual quando automacao ainda nao existir, com issue para automatizar se o risco justificar.

## Definition of Done de qualidade

Uma entrega so pode ser considerada concluida quando:

- criterios de aceite foram validados;
- testes relevantes foram adicionados ou atualizados;
- pipelines passaram;
- riscos residuais foram documentados;
- observabilidade minima foi considerada para comportamento novo;
- documentacao foi atualizada quando houver mudanca de comportamento.

## Test data

Testes nao devem usar dados reais de clientes.

Dados de teste devem ser:

- sinteticos;
- deterministas;
- isolados por suite;
- limpos apos execucao quando aplicavel;
- compativeis com multi-tenancy.

## Guardrails para agentes

Agentes devem:

- bloquear conclusao de issue sem evidencia de teste;
- criar testes proporcionais ao risco;
- pedir esclarecimento quando criterios de aceite estiverem ausentes;
- documentar gaps de teste;
- priorizar automacao para fluxos recorrentes e criticos.

Agentes nao devem:

- remover testes para passar pipeline;
- aceitar snapshot sem revisao;
- usar dados reais de producao;
- tratar teste manual como substituto permanente para teste automatizado em fluxo critico.

## Consequencias

O desenvolvimento fica mais disciplinado e pode parecer mais lento no inicio, mas reduz regressao e cria confianca para escalar produtos e squads.

## Documentos relacionados

- [Testing Strategy](../docs/testing/testing-strategy.md)
- [Quality Evidence Policy](../docs/testing/quality-evidence-policy.md)
- [Test Data Policy](../docs/testing/test-data-policy.md)
