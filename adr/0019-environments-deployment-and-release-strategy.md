# ADR 0019 - Ambientes, deploy e estrategia de release

## Status

Aceito

## Contexto

Produtos SaaS criados pelo Gabe IA precisam de ambientes previsiveis, deploy controlado e rollback seguro. Sem uma estrategia padrao, cada produto tenderia a criar excecoes operacionais, aumentando risco de indisponibilidade, vazamento de dados, diferencas entre ambientes e releases sem rastreabilidade.

Como os agentes executam tarefas em repositorios de produto, eles precisam saber exatamente onde cada mudanca pode ser promovida, quais evidencias sao obrigatorias e quando devem bloquear a execucao.

## Decisao

Todos os produtos Gabe IA devem usar uma estrategia oficial de ambientes e release, governada por GitHub, GitHub Actions, Terraform, AWS, EKS e Argo CD.

Os ambientes oficiais sao:

- `local`: ambiente de desenvolvimento individual;
- `preview`: ambiente efemero por Pull Request quando tecnicamente viavel;
- `dev`: ambiente compartilhado de desenvolvimento;
- `staging`: ambiente de validacao pre-producao;
- `prod`: ambiente de producao.

Ambientes adicionais so podem existir se forem aprovados por ADR do produto e nao conflitarem com esta ADR.

Deploys devem seguir GitOps com Argo CD para workloads em Kubernetes. Infraestrutura deve ser provisionada por Terraform. O GitHub deve ser a origem de rastreabilidade de mudancas, PRs, releases, checks e aprovacoes.

## Politica de ambientes

### Local

- Usado para desenvolvimento e testes rapidos.
- Deve usar Docker Compose ou equivalente definido no template do produto.
- Nao pode depender de credenciais reais de producao.
- Deve ter mocks, seeds ou fixtures para desenvolvimento.

### Preview

- Criado por PR quando o produto tiver frontend, API ou fluxo que se beneficie de validacao isolada.
- Deve ser temporario.
- Deve usar dados sinteticos ou anonimizados.
- Deve ser destruido apos merge, fechamento ou expiracao do PR.

### Dev

- Usado para integracao continua das mudancas aceitas em branch principal de desenvolvimento.
- Pode ter instabilidade moderada.
- Deve ter observabilidade basica.
- Nao deve conter dados reais de clientes.

### Staging

- Deve ser o ambiente mais parecido possivel com producao.
- Deve validar release candidates antes de producao.
- Deve executar migrations, smoke tests, testes E2E essenciais e validacoes de seguranca aplicaveis.
- Deve usar configuracao equivalente a producao, mas com escala ajustada.

### Prod

- Ambiente de clientes reais.
- Exige aprovacao humana para deploy.
- Exige plano de release, plano de rollback e evidencias de quality gates.
- Mudancas destrutivas, migrations irreversiveis, alteracoes de auth, billing, dados ou infraestrutura critica exigem revisao explicita.

## Estrategia de deploy

O padrao oficial e:

1. Pull Request aprovado.
2. Checks obrigatorios aprovados.
3. Merge para branch protegida.
4. Build de artefatos versionados.
5. Publicacao de imagens Docker em registry aprovado.
6. Atualizacao declarativa de manifests ou Helm/Kustomize.
7. Sincronizacao via Argo CD.
8. Smoke tests pos-deploy.
9. Monitoramento reforcado durante janela de observacao.

Deploy direto manual em cluster, console AWS ou servidor nao e permitido, exceto em incidente e com registro posterior obrigatorio.

## Estrategia de release

Produtos devem usar releases versionadas e rastreaveis.

O padrao e SemVer:

- `MAJOR`: mudanca incompatavel ou migracao estrutural grande;
- `MINOR`: nova funcionalidade compativel;
- `PATCH`: correcao ou ajuste compativel.

Toda release deve ter:

- issue ou epic de origem;
- PRs relacionados;
- changelog;
- evidencias de testes;
- riscos conhecidos;
- plano de rollback;
- decisao de aprovacao quando for producao.

## Feature flags

Mudancas de alto risco devem preferir feature flags quando aplicavel. Feature flags nao substituem testes, revisao ou autorizacao humana.

Feature flags devem ter:

- dono;
- criterio de ativacao;
- criterio de rollback;
- prazo de remocao;
- impacto por tenant ou plano quando aplicavel.

## Rollback

Todo deploy para `staging` e `prod` deve ter estrategia de rollback definida antes da execucao.

Rollback pode ser:

- reversao de imagem;
- reversao de manifest;
- desativacao de feature flag;
- roll-forward emergencial;
- plano manual aprovado quando migration ou dependencia externa impedir rollback simples.

Migrations irreversiveis exigem plano especifico e aprovacao humana antes do deploy.

## Guardrails para agentes

Agentes devem:

- bloquear deploy sem ambiente alvo definido;
- bloquear deploy para producao sem aprovacao humana;
- bloquear release sem plano de rollback;
- bloquear deploy se checks obrigatorios falharem;
- validar compatibilidade com ADR 0006, ADR 0011, ADR 0013, ADR 0014, ADR 0015 e ADR 0018;
- registrar evidencias no PR, issue ou release.

Agentes nao devem:

- criar ambiente novo sem ADR;
- promover mudanca entre ambientes sem rastreabilidade;
- usar console cloud como fluxo normal;
- executar alteracao de producao sem autorizacao;
- ocultar risco de migration, auth, billing, dados ou infraestrutura.

## Consequencias

O processo de release fica mais rigoroso, mas reduz risco operacional e cria uma trilha clara para auditoria, rollback e aprendizado.

## Documentos relacionados

- [Deployment Strategy](../docs/deployment/deployment-strategy.md)
- [Environments Policy](../docs/deployment/environments-policy.md)
- [Release Management](../docs/deployment/release-management.md)
- [Rollback Policy](../docs/deployment/rollback-policy.md)
