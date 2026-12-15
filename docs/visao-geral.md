# Visão geral

## O que faz

A action lê o arquivo `.env` da pasta de trabalho do job e copia cada par `CHAVE=valor`
para o bloco `environment` do arquivo de configuração do Serverless Framework. Assim o
`serverless deploy` seguinte sobe as Lambdas com essas variáveis, sem precisar escrever
`${env:CHAVE}` à mão no `serverless.yml` ou no `serverless.ts`. Esse é o objetivo dito no
[README](../README.md).

Todo o código está num arquivo só, [index.js](../index.js): `run` escolhe o formato e chama
`updateServerlessYaml` ou `updateServerlessTs`.

## Para quem

Times que fazem deploy de funções com o Serverless Framework pelo GitHub Actions. A
action não tem tela nem API: é um passo (`uses:`) dentro do workflow de outro repositório.

## Como entra no deploy

```mermaid
flowchart LR
  A[Passo anterior do workflow<br/>gera o .env] --> B[serverless-env-action<br/>index.js]
  B -->|serverless.yml existe| C[updateServerlessYaml<br/>reescreve o YAML]
  B -->|senão, serverless.ts existe| D[updateServerlessTs<br/>reescreve o TS]
  C --> E[serverless deploy<br/>no workflow consumidor]
  D --> E
```

O primeiro e o último passo ficam fora deste repositório. Num consumidor visto em
2026-12-14, o `.env` nasce do SSM Parameter Store da AWS, num passo `run` anterior.

## Contextos

- [Injeção de variáveis de ambiente no Serverless](contextos/injecao-de-variaveis.md): o
  único assunto do repositório.

## O que fica fora

- Criar o `.env`, buscar segredo em cofre ou validar quais variáveis são obrigatórias.
- Rodar o `serverless deploy`.
- Fazer commit do arquivo alterado: a mudança vale só na pasta de trabalho do job.
- `serverless.json`, `serverless.js`, arquivo com outro nome ou em subpasta: `run` só
  procura `serverless.yml` e `serverless.ts` na pasta atual.

## Pontos de atenção

Erro não derruba o passo, valor com `#` é cortado e o `serverless.ts` inteiro vai para o
log. Ver [memory/](memory/README.md).
