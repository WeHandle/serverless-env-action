# Memória do repositório

Fatos curtos que não se descobrem lendo um arquivo só: armadilhas, decisões e
referências. Servem a quem mantém a action, a quem a usa num workflow e aos agentes que
trabalham no repositório.

## Formato

- **Um fato por arquivo**: `docs/memory/<slug>.md`.
- **Frontmatter YAML**:
  - `name`: igual ao nome do arquivo, sem `.md`.
  - `description`: uma linha.
  - `type`: `gotcha` (armadilha), `project` (decisão ou contexto) ou `reference`.
  - `status`: `active` ou `superseded` (quando o fato deixar de valer).
  - `verified` e `verified_commit`: data e commit em que o fato foi conferido.
  - `cue` (opcional): quando lembrar do fato.
  - `sources`: de onde veio (`commit:<hash>`, `pr:<n>`, `teste-local:<data>`, `externo:<texto>`).
  - `entities`: funções, arquivos e entradas que o fato nomeia.
  - `citations`: lista de `{path, anchor}`. O `anchor` é um trecho literal curto que
    existe no arquivo citado.
- **Corpo**: o fato curto, depois `**Por quê:**` e `**Como aplicar:**`.

## Citações conferidas

Antes de mudar um arquivo citado, confira se o `anchor` ainda existe. Se sumiu, atualize
o fato ou marque `status: superseded`. O texto diz o que veio de teste local e o que veio
só da leitura.

Valor sensível (segredo, URL, host) nunca entra aqui: cite só o caminho e o nome.

## Fatos

| Fato | Tipo | Resumo |
|---|---|---|
| [erro-nao-falha-o-passo](erro-nao-falha-o-passo.md) | gotcha | Erro ao ler ou gravar o arquivo do Serverless só vai para o log; o passo fica verde |
| [dotenv-corta-valor-no-cerquilha](dotenv-corta-valor-no-cerquilha.md) | gotcha | Valor sem aspas com `#` chega cortado na Lambda |
| [serverless-ts-com-valores-no-log](serverless-ts-com-valores-no-log.md) | gotcha | O `serverless.ts` reescrito, com os valores do `.env`, é impresso inteiro no log |
| [yaml-com-tag-ou-comentario](yaml-com-tag-ou-comentario.md) | gotcha | `serverless.yml` com `!Ref` não é alterado; sem tag, perde os comentários |
| [serverless-ts-environment-em-todo-objeto](serverless-ts-environment-em-todo-objeto.md) | gotcha | No TS, todo `environment` recebe tudo, chave repetida duplica, `environment` em variável quebra |
| [tag-do-readme-anterior-a-correcao-do-ts](tag-do-readme-anterior-a-correcao-do-ts.md) | gotcha | O README manda usar `v2.0.0`, anterior à correção do `serverless.ts` que está na `v2.0.1` |
