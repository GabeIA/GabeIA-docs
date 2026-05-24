# Entitlements Policy

## Definicao

Entitlements sao permissoes efetivas de acesso a funcionalidades, limites ou recursos com base em plano, assinatura, add-on ou decisao administrativa.

## Regra central

Backend deve validar entitlement.

UI pode esconder, mas nao pode ser a fonte de autorizacao.

## Exemplos de entitlement

- numero de usuarios;
- numero de projetos;
- acesso a integracoes;
- acesso a relatorios;
- limite de armazenamento;
- limite de automacoes;
- features premium;
- suporte prioritario.

## Matriz obrigatoria

Todo produto pago deve manter matriz de entitlement usando o [template de matriz de entitlement](../../templates/entitlement-matrix-template.md).

## Mudancas

Mudancas em entitlement exigem:

- issue;
- aprovacao de Produto;
- revisao de Engenharia;
- revisao de Seguranca quando afetar acesso;
- testes;
- auditoria.

## Bloqueios

Bloqueie quando:

- feature paga nao tiver entitlement;
- entitlement so for validado no frontend;
- plano nao estiver claro;
- cancelamento nao remover ou ajustar acesso;
- downgrade nao tiver regra.

