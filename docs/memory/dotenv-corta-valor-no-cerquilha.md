---
name: dotenv-corta-valor-no-cerquilha
description: O dotenv trata `#` sem aspas como começo de comentário; o valor chega cortado no arquivo do Serverless e na Lambda, sem erro.
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: Segredo ou senha com `#`, `\` ou aspas; 401 ou falha de assinatura logo depois de um deploy.
sources:
  - 'teste-local:2026-12-14 (B=ab#cd virou B: ab no serverless.yml)'
  - 'externo:comentário no workflow de deploy de produção de um repositório consumidor, que trocou a action por script próprio (visto em 2026-12-14)'
entities:
  - dotenv
  - run
  - envConfig
  - index.js
  - node_modules/dotenv/lib/main.js
citations:
  - path: index.js
    anchor: 'const envConfig = dotenv.config().parsed;'
  - path: node_modules/dotenv/lib/main.js
    anchor: 'const LINE = /(?:^|^)\s*(?:export\s+)?([\w.-]+)'
---

`run` lê o `.env` com `dotenv.config()`. Na expressão `LINE` do `dotenv` 16.4.5, o valor
sem aspas para no primeiro `#`. No teste de 2026-12-14, a linha `B=ab#cd` virou `B: ab`
no `serverless.yml`, sem aviso.

Um repositório consumidor registrou, num comentário do seu workflow de deploy, que um
segredo com `#` chegou às Lambdas cortado e causou erro 401. O mesmo comentário diz que o
`dotenv` também não decodifica algumas sequências com barra invertida e escape unicode.
Essa parte vem do comentário e não foi testada aqui.

**Por quê:** o workflow que gera o `.env` costuma escrever `CHAVE=valor` sem aspas (é o
caso do consumidor visto). Basta um `#` no valor para a variável chegar errada, e só as
variáveis com `#` quebram, o que esconde o defeito.

**Como aplicar:**
- Ao gerar o `.env`, ponha o valor entre aspas simples e trate aspas dentro do valor; ou
  injete as variáveis direto no arquivo do Serverless sem passar pelo `dotenv`.
- Depois de um 401 ou erro de assinatura pós-deploy, confira se o segredo tem `#`.
