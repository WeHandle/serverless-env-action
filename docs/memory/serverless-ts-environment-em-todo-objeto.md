---
name: serverless-ts-environment-em-todo-objeto
description: No serverless.ts, todo objeto com propriedade environment recebe todas as chaves do .env; chave repetida fica duplicada; environment em variável quebra sem falhar o passo.
type: gotcha
status: active
verified: 2026-12-15
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: serverless.ts com environment por função, ou com environment montado numa constante.
sources:
  - 'teste-local:2026-12-14 (index.js da main e tsc 5.5.4 em pasta de teste)'
  - 'commit:f58f354 (fix serverless.ts with transform)'
entities:
  - updateServerlessTs
  - visit
  - updatedProperties
  - index.js
citations:
  - path: index.js
    anchor: "prop.name.getText() === 'environment'"
  - path: index.js
    anchor: '...environmentNode.initializer.properties,'
---

`visit`, dentro de `updateServerlessTs`, entra em todo objeto literal do arquivo. Onde
acha uma propriedade `environment`, junta as propriedades que já existem com uma nova
por chave do `.env`. Conferido no teste de 2026-12-14:

- O `environment` de cada função (`functions.<nome>.environment`) também recebe todas as
  chaves, não só o de `provider`.
- Chave que já existe não é trocada: ganha uma segunda propriedade com o mesmo nome. Em
  JavaScript vale a última (a do `.env`). O `tsc` 5.5.4 acusa erro `TS1117` nessa
  repetição.
- `environment: algumaConstante` (valor que não é objeto literal) dá
  `TypeError: ... properties is not iterable`, impresso no log, e o arquivo não muda.
- Num objeto que já tem `environment`, `visit` devolve o objeto novo e não entra nos outros
  campos dele. Um `environment` lá dentro não muda: em
  `{ environment: {...}, functions: { f: { environment: {...} } } }`, só o de fora recebe
  as chaves (testado em 2026-12-15). No formato comum, com `provider` e `functions` lado a
  lado, os dois recebem.
- Comentários e `import` são mantidos; a indentação muda (o arquivo é reimpresso por
  `ts.createPrinter`).

**Por quê:** variável de um serviço vaza para todas as funções, e um projeto que checa
tipos no deploy pode falhar por causa da chave repetida (a confirmar: depende de como o
consumidor compila o `serverless.ts`).

**Como aplicar:**
- No `serverless.ts`, deixe `environment` só em `provider`, escrito como objeto literal,
  sem chaves que também estejam no `.env`.
- Se o deploy falhar com `TS1117` logo depois da action, procure chave repetida no
  `environment`.
