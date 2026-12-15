# Arquitetura

## Arquivos

| Arquivo | Papel |
|---|---|
| [action.yml](../action.yml) | Contrato da action: nome, entrada `tool-version`, runtime `node16`, ponto de entrada `index.js` |
| [index.js](../index.js) | Todo o código: `run`, `updateServerlessYaml`, `updateServerlessTs` |
| [package.json](../package.json) | Dependências. Sem `scripts`: não há build, teste nem lint |
| `node_modules/` | Dependências versionadas no git. Ver [ADR 0002](adr/0002-node-modules-versionado-sem-build.md) |

## Entradas

| Entrada | De onde vem | Uso no código |
|---|---|---|
| `tool-version` | `with:` do workflow (padrão `2.0.0` em `action.yml`) | Só é impressa no log por `run`. Não escolhe versão nenhuma |
| `.env` | Pasta de trabalho do job | `dotenv.config().parsed` em `run` |
| `serverless.yml` ou `serverless.ts` | Pasta de trabalho do job | Lido e reescrito no mesmo lugar |

## Dependências externas

| Pacote | Versão em `node_modules` (2026-12-14) | Para quê |
|---|---|---|
| `@actions/core` | 1.10.1 | `getInput` e `setFailed` |
| `@actions/exec` | 1.1.1 | `exec.exec` para o `echo` da versão |
| `dotenv` | 16.4.5 | Ler o `.env` |
| `js-yaml` | 4.1.0 | `load` e `dump` do `serverless.yml` |
| `typescript` | 5.5.4 | AST do `serverless.ts`: `createSourceFile`, `transform`, `createPrinter` |

Em 2026-12-14 há branches do Dependabot no remoto, fora da `main`, que sobem o `js-yaml`
para 4.3.1 e a faixa do `@actions/core` para `^1.11.1`. A tabela acima vale para a `main`.

A action não chama serviço de rede. O único efeito é reescrever o arquivo do Serverless
na pasta do job.

## Versões publicadas

| Tag | Commit | O que muda |
|---|---|---|
| `v1.0.0` | `e1c5eee` | Só `serverless.yml` |
| `v2.0.0` | `b27ddf5` | Entra o `serverless.ts`, por `ts.transpileModule` e `eval`, gravando `export default <JSON>` |
| `v2.0.1` | `1046b99` (igual à `main` em 2026-12-14) | `serverless.ts` por transformação da AST; o valor vem do `.env`, não de `process.env` |

O README ainda mostra `@v2.0.0`. Ver
[memory/tag-do-readme-anterior-a-correcao-do-ts.md](memory/tag-do-readme-anterior-a-correcao-do-ts.md).

## Configuração e implantação

Não há implantação. O GitHub baixa o repositório na tag pedida e roda `index.js` com o
Node de `runs.using` (`node16`). Se o GitHub ainda roda actions em `node16` está a
confirmar (deduzido: é um runtime antigo).

Publicar versão nova é criar uma tag. O processo de release não está escrito no
repositório (a confirmar com quem mantém a action).
