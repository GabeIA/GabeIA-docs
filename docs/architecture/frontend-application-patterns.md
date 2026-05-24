# Frontend Application Patterns

## Stack

- Next.js;
- React;
- TypeScript strict;
- Tailwind CSS;
- shadcn/ui;
- Playwright para E2E quando aplicavel.

## Estrutura sugerida

```text
apps/web/src/
  app/
  features/
  components/
  lib/
  styles/
  tests/
```

## Features

Features devem agrupar logica de produto por dominio ou fluxo.

Exemplos:

- auth;
- onboarding;
- billing;
- projects;
- settings;
- users.

## Regras

- UI nao substitui autorizacao backend.
- Estados de loading, erro, vazio e sucesso devem existir quando aplicavel.
- Componentes interativos devem considerar acessibilidade.
- Chamadas de API devem ficar em clients/hooks isolados.
- Tipos devem vir de contratos compartilhados quando possivel.
- Feature paga deve refletir entitlement, mas o bloqueio real e backend.

## Erros frontend

Frontend deve tratar:

- validation errors;
- authentication errors;
- authorization errors;
- entitlement required;
- rate limited;
- network errors;
- unexpected errors.

## Testes frontend

Obrigatorios conforme risco:

- component tests quando aplicavel;
- integration tests de fluxo;
- E2E para caminhos criticos;
- accessibility checks quando aplicavel;
- testes de estados de erro/loading/vazio.

