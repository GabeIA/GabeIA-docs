# Politica de Database Migrations

## Regra central

Migrations devem ser seguras, versionadas, revisadas e testadas.

## Requisitos

Toda migration deve declarar:

- objetivo;
- tabelas impactadas;
- volume esperado;
- risco de lock;
- tempo estimado;
- rollback;
- backup necessario;
- impacto em aplicacao;
- ambiente de teste.

## Migrations destrutivas

Migrations destrutivas incluem:

- drop table;
- drop column;
- truncate;
- delecao em massa;
- alteracao irreversivel de tipo;
- alteracao que perde dados;
- migration que bloqueia tabela critica.

Exigem:

- aprovacao humana;
- revisao de Dados;
- revisao de Seguranca quando houver dados sensiveis;
- revisao de DevOps quando afetar producao;
- plano de backup;
- plano de rollback;
- janela de execucao quando necessario.

## Expand and contract

Quando possivel, prefira estrategia expand and contract:

1. adicionar nova estrutura;
2. escrever nos dois formatos quando necessario;
3. migrar dados;
4. validar;
5. remover estrutura antiga em etapa separada.

## Bloqueios

Bloqueie quando:

- rollback nao estiver claro;
- impacto em producao nao foi avaliado;
- tabela grande nao teve lock avaliado;
- migration destrutiva nao tem aprovacao;
- dados sensiveis serao afetados sem revisao.

