# Deployment Strategy

Governed by [ADR 0019](../../adr/0019-environments-deployment-and-release-strategy.md).

O padrao oficial de deploy e GitOps com Argo CD em Amazon EKS.

## Fluxo

1. PR aprovado.
2. Checks obrigatorios aprovados.
3. Merge em branch protegida.
4. Build de imagem Docker versionada.
5. Scan de imagem.
6. Atualizacao declarativa de manifests.
7. Sincronizacao pelo Argo CD.
8. Smoke tests.
9. Observacao pos-deploy.

## Proibido

- Deploy manual como rotina.
- Alteracao direta em cluster.
- Alteracao direta via console AWS sem rastreabilidade.
- Deploy sem artefato versionado.
