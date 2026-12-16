# ADR 0002: action em JavaScript com `node_modules` versionado, sem build

- **Status:** proposto
- **Data:** 2026-12-14 (registro); `node_modules/` está no git desde `f5c77b7` ("first version of tool"), de 2024-07-26, o primeiro commit com código
- **Decisores:** a confirmar com o autor dos commits iniciais (`pedrosantoswh` no `git log`)

## Contexto

O GitHub roda uma action JavaScript direto do repositório, na tag pedida, sem
`npm install`. As dependências precisam estar no repositório, soltas ou empacotadas num
arquivo só.

## Decisão

`action.yml` aponta `runs.main` para `index.js`, com `using: 'node16'`. O `index.js` faz
`require` direto de `@actions/core`, `@actions/exec`, `dotenv`, `js-yaml` e `typescript`, e
a pasta `node_modules/` inteira é versionada (cerca de 495 arquivos em 2026-12-14). O
`package.json` não tem `scripts`: não há build, teste nem lint, e não há `.gitignore`.

## Alternativas

Deduzidas, sem registro de que foram avaliadas:

- Empacotar `index.js` e dependências num arquivo só (por exemplo, com `esbuild`) e
  versionar só o resultado.
- Action composta ou em contêiner.

## Consequências

- Publicar é só criar uma tag; não há etapa de build para errar.
- Atualizar dependência exige rodar `npm install` e commitar a pasta inteira; o diff fica
  grande.
- Há arquivos de atalho do Windows (`.cmd`, `.ps1`) em `node_modules/.bin/`, sinal de que a
  pasta foi gerada numa máquina Windows (deduzido).
- O pacote `typescript` inteiro vai junto só para ler a AST do `serverless.ts`.
- O runtime fica preso ao de `runs.using` (`node16`); trocar exige editar `action.yml` e
  publicar tag nova.
