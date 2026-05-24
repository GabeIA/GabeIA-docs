# API Contracts Policy

## Regra central

APIs devem ter contratos tipados, versionados e testaveis.

## Contratos

Contratos devem definir:

- endpoint;
- metodo;
- auth requerida;
- tenant context;
- entitlement requerido;
- request params;
- request body;
- response body;
- erros esperados;
- eventos emitidos;
- auditoria;
- observabilidade.

## Versionamento

Breaking changes exigem:

- nova versao;
- plano de migracao;
- comunicacao na issue;
- testes;
- ADR local quando houver impacto relevante.

## Erros padronizados

Formato minimo:

```json
{
  "error": {
    "code": "authorization_error",
    "message": "Human readable message",
    "correlationId": "..."
  }
}
```

## Requisitos para endpoints tenant-scoped

- validar usuario;
- validar tenant;
- validar permissao;
- validar entitlement quando aplicavel;
- filtrar dados por tenant;
- auditar acao sensivel.

## Bloqueios

Bloqueie quando:

- contrato estiver ausente;
- erro nao estiver padronizado;
- endpoint pago nao validar entitlement;
- endpoint tenant-scoped nao validar tenant;
- response expuser PII indevida;
- breaking change nao tiver plano.

