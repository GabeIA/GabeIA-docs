# Secrets e Credenciais

## Regra central

Secrets nunca devem ser escritos em codigo, docs, issues, PRs, logs ou mensagens.

## O que conta como secret

- tokens;
- API keys;
- senhas;
- certificados privados;
- chaves SSH;
- credenciais AWS;
- database URLs com senha;
- webhook secrets;
- JWT secrets;
- encryption keys;
- session secrets.

## Proibicoes

Agentes nao devem:

- commitar `.env`;
- imprimir secrets;
- pedir secret em texto puro;
- criar secret ficticio com formato realista;
- copiar secret entre ambientes;
- armazenar secret em Markdown;
- colar secret em issue ou PR;
- ignorar secret detectado.

## Ao encontrar secret

O agente deve:

1. parar a execucao;
2. registrar bloqueio sem repetir o valor do secret;
3. criar issue de incidente;
4. recomendar rotacao;
5. envolver Seguranca e DevOps;
6. aguardar decisao humana.

## Arquivos sensiveis

Arquivos como `.env`, `.env.local`, credenciais cloud, dumps e chaves privadas devem estar no `.gitignore` do produto.

## Uso correto

Secrets devem ser gerenciados por mecanismos aprovados do produto, como secrets do GitHub Actions, AWS Secrets Manager, External Secrets Operator ou mecanismo equivalente dentro da stack oficial.

