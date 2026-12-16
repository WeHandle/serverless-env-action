# Injeção de variáveis de ambiente no Serverless

## O que resolve

Sem a action, cada variável precisa estar escrita no `serverless.yml` como `${env:CHAVE}`
e existir no ambiente do job. Com ela, basta ter o `.env` na pasta: as chaves entram no
`environment` sozinhas ([README](../../README.md)).

## Quem usa

Workflows de deploy de outros repositórios da organização. Pelo menos um consumidor
trocou a action por um script próprio por causa da perda de valor no `.env` (visto em
2026-12-14 no workflow de deploy de produção desse consumidor). Ver
[memory/dotenv-corta-valor-no-cerquilha.md](../memory/dotenv-corta-valor-no-cerquilha.md).

## Código

- `run` em [index.js](../../index.js): lê o `.env` e escolhe o formato.
- `updateServerlessYaml`: YAML.
- `updateServerlessTs`: TypeScript.

## Regras

| Regra | Onde |
|---|---|
| `serverless.yml` tem prioridade; o `.ts` só é lido se não houver `.yml` | `run` |
| Sem nenhum dos dois: imprime `serverless file not located!` e termina com sucesso | `run` |
| YAML: só `provider.environment` ganha chaves (o arquivo todo é reformatado); a chave do `.env` sobrescreve a do arquivo | `updateServerlessYaml` (espalha `data.provider.environment` e depois o `.env`) |
| TS: todo objeto com propriedade `environment` recebe todas as chaves, inclusive o `environment` de cada função. A busca não entra nos outros campos de um objeto que já tem `environment` | `updateServerlessTs` (`visit`) |
| TS: chave repetida não é trocada; vai de novo no fim e fica duplicada | `updateServerlessTs` (`updatedProperties`) |
| Todo valor vira texto (`'1'` no YAML, `"1"` no TS) | o `dotenv` devolve texto; `createStringLiteral` |
| O valor é gravado literal no arquivo, não como referência | ver [ADR 0001](../adr/0001-injetar-valor-literal-do-env.md) |

As regras de YAML e TS foram conferidas rodando o `index.js` da `main` numa pasta de
teste em 2026-12-14.

## Pontos de atenção

- Nenhum erro derruba o passo: [memory/erro-nao-falha-o-passo.md](../memory/erro-nao-falha-o-passo.md).
- `#` sem aspas corta o valor: [memory/dotenv-corta-valor-no-cerquilha.md](../memory/dotenv-corta-valor-no-cerquilha.md).
- O `serverless.ts` reescrito vai inteiro para o log: [memory/serverless-ts-com-valores-no-log.md](../memory/serverless-ts-com-valores-no-log.md).
- `serverless.yml` com `!Ref` ou outra tag não muda; quando muda, perde os comentários: [memory/yaml-com-tag-ou-comentario.md](../memory/yaml-com-tag-ou-comentario.md).
- No TS, `environment` em variável quebra, e o `environment` de cada função recebe tudo: [memory/serverless-ts-environment-em-todo-objeto.md](../memory/serverless-ts-environment-em-todo-objeto.md).
