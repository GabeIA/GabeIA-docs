# Adapter Architecture

Governed by [ADR 0022](../../adr/0022-external-integrations-and-adapter-architecture.md).

Adapters protegem o dominio contra detalhes de fornecedores.

## Estrutura minima

- Interface interna.
- Implementacao do fornecedor.
- Mapper de entrada e saida.
- Tratamento de erro.
- Testes de contrato.
- Observabilidade.

O dominio depende da interface interna, nunca do SDK externo.
