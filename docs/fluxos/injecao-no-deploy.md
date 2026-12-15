# Fluxo: injeção do `.env` no arquivo do Serverless

> Um passo do workflow consumidor roda `index.js`, que lê o `.env` e reescreve no mesmo lugar o `serverless.yml` ou o `serverless.ts` da pasta de trabalho.

## Gatilho

Passo `uses: WeHandle/serverless-env-action@<tag>` no workflow de outro repositório. O
GitHub roda `index.js` com o runtime de `action.yml` (`node16`). Quem cria o `.env` antes
é o próprio workflow consumidor, fora deste repositório.

## Passos

1. **Imprime a versão.** `run` lê `core.getInput('tool-version')` e roda um `echo` com
   `exec.exec`. O valor impresso é o da entrada (padrão `2.0.0`), não a tag que rodou.
2. **Lê o `.env`.** `dotenv.config().parsed` lê o `.env` da pasta atual e também copia as
   chaves para `process.env`. Sem arquivo, `parsed` vem `{}` (conferido com o `dotenv`
   16.4.5 em 2026-12-14).
3. **Escolhe o formato.** Testa `fs.existsSync('serverless.yml')` primeiro, depois
   `serverless.ts`. Sem nenhum, imprime `serverless file not located!` e acaba.
4. **YAML** (`updateServerlessYaml`): `yaml.load` do arquivo inteiro, junta
   `provider.environment` com as chaves do `.env` (o `.env` ganha), `yaml.dump` e grava
   por cima.
5. **TS** (`updateServerlessTs`): `ts.createSourceFile` e percurso da AST com `visit`. Em
   todo objeto literal com propriedade `environment` cujo valor é objeto literal, acrescenta
   uma propriedade de texto por chave do `.env`, e não desce mais dentro desse objeto.
   `ts.createPrinter().printFile` gera o
   texto, que é impresso no log (`console.log(updatedTs)`) e gravado por cima.

## Saídas e efeitos

Arquivo do Serverless reescrito na pasta do job e a mensagem
`serverless.yml updated successfully!` ou `serverless.ts updated successfully!`. Nada é
commitado.

## Erros e casos de borda

| Situação | O que acontece |
|---|---|
| Sem `.env` | Nenhuma chave entra. O arquivo é regravado assim mesmo (no YAML, some o comentário e pode surgir `environment: {}`) e o passo fica verde |
| YAML com tag do CloudFormation (`!Ref`, `!GetAtt` e outras) | `yaml.load` lança `unknown tag`; o erro só é impresso; arquivo intacto; passo verde |
| YAML sem `provider` | `TypeError` impresso; arquivo intacto; passo verde |
| TS com `environment: variavel` | `TypeError: ... properties is not iterable` impresso; arquivo intacto; passo verde |
| TS com a mesma chave no arquivo e no `.env` | As duas ficam no objeto; a do `.env` vem depois. O `tsc` 5.5.4 acusa `TS1117` (propriedade repetida). Se o deploy do consumidor checa tipos e falha por isso está a confirmar |
| Valor com `#` sem aspas no `.env` | Valor cortado no `#` antes de chegar ao arquivo |

`core.setFailed` só pega erro de fora das funções de atualização. As duas têm `try/catch`
próprio que só faz `console.log`. Todos os casos da tabela foram rodados numa pasta de
teste em 2026-12-14, com o `index.js` da `main`.

## Diagrama

```mermaid
sequenceDiagram
  participant W as Workflow consumidor
  participant R as run (index.js)
  participant D as dotenv
  participant FS as Pasta do job
  participant Y as updateServerlessYaml
  participant T as updateServerlessTs
  W->>FS: gera .env (passo anterior, fora deste repo)
  W->>R: uses: serverless-env-action@tag
  R->>R: getInput tool-version e echo no log
  R->>D: config()
  D->>FS: lê .env
  D-->>R: parsed (ou objeto vazio)
  alt serverless.yml existe
    R->>Y: updateServerlessYaml(parsed)
    Y->>FS: lê, yaml.load, junta provider.environment, yaml.dump, grava
  else serverless.ts existe
    R->>T: updateServerlessTs(parsed)
    T->>FS: lê, transforma a AST, imprime no log, grava
  else nenhum dos dois
    R->>R: log "serverless file not located!"
  end
  R-->>W: passo termina com sucesso, mesmo com erro interno
  W->>W: serverless deploy (fora deste repo)
```
