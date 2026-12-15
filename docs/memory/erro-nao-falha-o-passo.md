---
name: erro-nao-falha-o-passo
description: Erro ao ler ou gravar o serverless.yml ou o serverless.ts só vai para o log; o passo da action termina com sucesso e o deploy segue sem as variáveis.
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: Deploy verde, mas a Lambda sobe sem a variável do .env.
sources:
  - 'teste-local:2026-12-14 (index.js da main rodado em pasta de teste)'
  - 'commit:1046b99 (Update index.js)'
entities:
  - run
  - updateServerlessYaml
  - updateServerlessTs
  - core.setFailed
  - index.js
citations:
  - path: index.js
    anchor: 'core.setFailed(error.message);'
  - path: index.js
    anchor: "console.log('Error:', e);"
  - path: index.js
    anchor: "console.log('serverless file not located!');"
---

`run` só chama `core.setFailed` para erro que chega até ele. Mas `updateServerlessYaml` e
`updateServerlessTs` têm `try/catch` próprio, que só faz `console.log` do erro. E a falta
dos dois arquivos só imprime `serverless file not located!`.

Casos rodados em 2026-12-14 que terminaram com código de saída 0 e arquivo intacto:
YAML com `!Ref`, YAML sem `provider`, TS com `environment` apontando para variável. Sem
`.env`, o `dotenv` devolve `{}` e nenhuma chave entra, também sem erro.

**Por quê:** o passo fica verde e o `serverless deploy` seguinte sobe a função com o
arquivo do jeito que estava. A falha só aparece em produção, quando a variável falta.

**Como aplicar:**
- No workflow consumidor, confira depois da action se as chaves esperadas estão no
  arquivo (por exemplo, comparando com um `.env.example`), ou confira o log da action
  procurando `Error:`, `YAMLException` ou `TypeError`.
- Ao mexer em `index.js`: trocar o `console.log` dos `catch` por `core.setFailed` muda o
  comportamento para todos os consumidores; combine antes com quem mantém a action.
