---
name: tag-do-readme-anterior-a-correcao-do-ts
description: O README manda usar @v2.0.0, mas essa tag é anterior à correção do serverless.ts (v2.0.1); e a entrada tool-version só é impressa, não escolhe versão.
type: gotcha
status: active
verified: 2026-12-15
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: 'Ao escrever o uses: da action num workflow, ou ao ler a versão impressa no log.'
sources:
  - 'commit:b27ddf5 (tag v2.0.0)'
  - 'commit:1046b99 (tag v2.0.1, igual à main em 2026-12-14)'
  - 'commit:f58f354 (fix serverless.ts with transform)'
entities:
  - README.md
  - action.yml
  - tool-version
  - updateServerlessTs
citations:
  - path: README.md
    anchor: 'uses: WeHandle/serverless-env-action@v2.0.0'
  - path: action.yml
    anchor: "default: '2.0.0'"
  - path: index.js
    anchor: "const version = core.getInput('tool-version');"
---

Tags em 2026-12-14: `v1.0.0` (`e1c5eee`), `v2.0.0` (`b27ddf5`) e `v2.0.1` (`1046b99`, a
`main`). Entre `v2.0.0` e `v2.0.1` (`git diff v2.0.0 v2.0.1`), só `index.js` muda:

- Na `v2.0.0`, `updateServerlessTs` transpila o arquivo, roda `eval` no resultado e grava
  `export default <JSON>`. Isso perde `import`, funções e referências do arquivo original
  (deduzido da leitura; não testado).
- Na `v2.0.0`, o valor vem de `process.env[chave]`, não do `.env` lido. Como o `dotenv`
  não sobrescreve variável que já existe no ambiente, uma variável de mesmo nome no job
  ganha do `.env` (deduzido da leitura).
- A `v2.0.1` troca isso pela transformação da AST e usa o valor do `.env`.

O README ainda mostra `uses: WeHandle/serverless-env-action@v2.0.0`. Um consumidor visto
em 2026-12-14 já usa `@v2.0.1`.

A entrada `tool-version` (padrão `'2.0.0'` em `action.yml`) só é impressa no log por
`run`. Quem escolhe o código que roda é a tag do `uses:`. Na `v2.0.1`, com o valor padrão da
entrada, o log ainda diz `version 2.0.0`.

**Por quê:** quem copia o exemplo do README com `serverless.ts` recebe o código antigo.
E a versão impressa no log não prova qual tag rodou.

**Como aplicar:**
- Para `serverless.ts`, use `@v2.0.1` ou posterior. Atualizar o exemplo do README é
  decisão de quem mantém a action (a confirmar).
- Para saber qual versão rodou, olhe o `uses:` do workflow, não o log.
