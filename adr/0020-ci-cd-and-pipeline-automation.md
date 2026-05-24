# ADR 0020 - CI/CD e automacao de pipelines

## Status

Aceito

## Contexto

O Gabe IA depende de agentes capazes de entregar mudancas com qualidade previsivel. Para isso, pipelines precisam validar codigo, contratos, seguranca, build, infraestrutura e deploy antes que uma mudanca seja aceita.

Como a stack oficial usa GitHub e GitHub Actions, o processo de CI/CD deve ser padronizado e obrigatorio para todos os produtos.

## Decisao

GitHub Actions e a plataforma oficial de CI/CD para todos os produtos Gabe IA. Nenhum produto deve usar outra ferramenta de CI/CD sem ADR explicito aprovado no proprio produto e sem alterar a regra global desta ADR.

Todo repositorio de produto deve possuir pipelines para:

- validacao de Pull Request;
- build;
- testes automatizados;
- verificacao de tipos;
- lint e formatacao;
- security scanning;
- validacao de infraestrutura Terraform;
- build e scan de imagens Docker;
- publicacao de artefatos;
- deploy para ambientes autorizados.

## Pipelines obrigatorios

### Pull Request

Deve executar:

- install com `pnpm`;
- lint;
- typecheck;
- unit tests;
- integration tests quando aplicavel;
- contract tests quando houver API ou eventos;
- build;
- secret scanning;
- dependency scanning;
- SAST;
- verificacao de migrations;
- validacao de templates e documentacao obrigatoria.

### Main branch

Deve executar:

- todos os checks de PR;
- build versionado;
- publicacao de artefatos;
- atualizacao de manifests de deploy quando autorizado.

### Release

Deve executar:

- validacao de changelog;
- criacao de tag;
- publicacao de imagens;
- geracao de release notes;
- deploy para `staging`;
- etapa de aprovacao para `prod`;
- smoke tests pos-deploy.

### Infraestrutura

Terraform deve ter pipeline proprio para:

- `terraform fmt`;
- `terraform validate`;
- analise de seguranca;
- plano por ambiente;
- aprovacao humana antes de `apply` em producao.

## Branch protection

Branches protegidas devem exigir:

- PR obrigatorio;
- status checks obrigatorios;
- no minimo uma revisao humana para areas sensiveis;
- CODEOWNERS quando aplicavel;
- bloqueio de force push;
- historico rastreavel.

## Secrets e credenciais

Pipelines devem usar GitHub Actions secrets, environments e OIDC para AWS sempre que possivel.

Chaves long-lived devem ser evitadas. Quando inevitaveis, devem ter escopo minimo, rotacao definida e registro de risco.

## Guardrails para agentes

Agentes devem:

- criar ou alterar pipelines usando GitHub Actions;
- manter checks deterministas;
- bloquear merge se checks obrigatorios falharem;
- tratar falha de pipeline como bloqueio real, nao como detalhe cosmetico;
- registrar excecoes em issue ou ADR.

Agentes nao devem:

- remover checks para fazer merge;
- expor secrets em logs;
- usar runners desconhecidos para workloads sensiveis;
- criar bypass permanente de CI/CD;
- publicar artefatos nao versionados.

## Consequencias

O custo inicial de configuracao aumenta, mas cada produto ganha uma esteira consistente de qualidade, seguranca e entrega.

## Documentos relacionados

- [CI/CD Policy](../docs/cicd/cicd-policy.md)
- [Pipeline Standards](../docs/cicd/pipeline-standards.md)
- [GitHub Actions Security](../docs/cicd/github-actions-security.md)
