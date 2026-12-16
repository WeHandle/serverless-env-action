# ADR 0001: gravar o valor do `.env` literal no arquivo do Serverless

- **Status:** proposto
- **Data:** 2026-12-14 (registro); a decisão está no código desde `f5c77b7` ("first version of tool"), de 2024-07-26, o primeiro commit com código
- **Decisores:** a confirmar com o autor dos commits iniciais (`pedrosantoswh` no `git log`)

## Contexto

O Serverless Framework lê variáveis do ambiente pela sintaxe `${env:CHAVE}` escrita no
`serverless.yml`. Pelo README, a action existe para que não seja mais preciso criar
variáveis `${env:variavel}` nos arquivos yml ou ts. O `.env` é gerado no próprio job pelo workflow
consumidor.

## Decisão

A action lê o `.env` e grava cada valor, como texto, dentro do `environment` do arquivo
do Serverless na pasta do job:

- YAML: `updateServerlessYaml` põe o valor em `provider.environment` e regrava o arquivo
  com `yaml.dump`.
- TS: `updateServerlessTs` cria uma propriedade com `ts.factory.createStringLiteral` em
  cada `environment` e regrava o arquivo.

O arquivo do repositório consumidor não muda; só a cópia do job.

## Alternativas

Deduzidas, sem registro de que foram avaliadas:

- Escrever `${env:CHAVE}` por chave e deixar o `serverless deploy` ler do ambiente.
- Escrever `${ssm:...}` e deixar o Serverless ler do cofre no deploy, sem `.env`.

## Consequências

- Não é preciso listar as variáveis no arquivo do Serverless.
- O valor passa pelo `dotenv`, que corta em `#` sem aspas
  ([memory](../memory/dotenv-corta-valor-no-cerquilha.md)).
- No caminho TS, o arquivo com os valores é impresso no log
  ([memory](../memory/serverless-ts-com-valores-no-log.md)).
- O arquivo é reescrito por uma biblioteca, que pode recusar o conteúdo (tags do
  CloudFormation) ou mudar a forma (comentários no YAML)
  ([memory](../memory/yaml-com-tag-ou-comentario.md)).
- Os valores ficam no template que o Serverless gera para a AWS (deduzido: é o efeito de
  qualquer valor em `environment`, literal ou por `${env:}`).
