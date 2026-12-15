---
name: serverless-ts-com-valores-no-log
description: updateServerlessTs imprime no log do job o serverless.ts reescrito, já com os valores do .env; segredo que não está registrado no GitHub aparece em claro.
type: gotcha
status: active
verified: 2026-12-15
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: Projeto com serverless.ts e segredos vindos de cofre (SSM, por exemplo) para o .env.
sources:
  - 'commit:f58f354 (fix serverless.ts with transform: createStringLiteral)'
  - 'commit:1046b99 (Update index.js: acrescenta console.log(updatedTs))'
entities:
  - updateServerlessTs
  - updatedTs
  - index.js
citations:
  - path: index.js
    anchor: 'console.log(updatedTs);'
  - path: index.js
    anchor: 'ts.factory.createStringLiteral(dados[key])'
---

`updateServerlessTs` monta o texto novo do `serverless.ts` com cada valor do `.env` como
texto literal (`createStringLiteral`) e faz `console.log(updatedTs)` antes de gravar. O
arquivo inteiro, com os valores, vai para o log do job. O caminho do YAML não imprime os
valores do `.env`: só no erro de leitura o `js-yaml` mostra o arquivo original, de antes da
injeção (testado em 2026-12-15). Esse `console.log` entrou no commit `1046b99`, o da tag `v2.0.1`.

O GitHub só esconde no log valores registrados como segredo do repositório ou marcados
com `add-mask` (deduzido do funcionamento do GitHub Actions; a action não chama
`core.setSecret`). Valor que entra no `.env` vindo de um cofre, num passo `run`, não está
registrado.

**Por quê:** quem lê o log do workflow vê os segredos de produção do projeto consumidor.

**Como aplicar:**
- Em projeto com `serverless.ts`, trate o log desse passo como sensível e revise quem tem
  acesso aos logs do repositório consumidor.
- Ao mexer em `index.js`: tirar o `console.log(updatedTs)` ou mascarar cada valor com
  `core.setSecret` resolve; é mudança de código, fora desta documentação.
