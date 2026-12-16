---
name: yaml-com-tag-ou-comentario
description: serverless.yml com tag do CloudFormation (!Ref, !GetAtt) não é alterado e o passo fica verde; sem tag, o arquivo é regravado sem os comentários.
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 1046b99558fb137b6615e1035f029433e6e7a5e3
cue: serverless.yml com bloco resources usando !Ref, !GetAtt, !Sub ou !Join.
sources:
  - 'teste-local:2026-12-14 (YAMLException unknown tag !<!Ref>, saída 0; comentário removido)'
entities:
  - updateServerlessYaml
  - yaml.load
  - yaml.dump
  - index.js
citations:
  - path: index.js
    anchor: 'const data = yaml.load(fileContents);'
  - path: index.js
    anchor: 'const yamlStr = yaml.dump(data);'
---

`updateServerlessYaml` usa `yaml.load` e `yaml.dump` do `js-yaml` 4.1.0 com o esquema
padrão. Esse esquema não conhece as tags curtas do CloudFormation. No teste de
2026-12-14, um `serverless.yml` com `Value: !Ref Foo` deu `YAMLException: unknown tag`,
o erro só foi impresso, o arquivo ficou como estava e a saída foi 0.

Quando o arquivo carrega, ele é regravado por `yaml.dump`: comentários somem e as aspas
podem mudar (no teste, a chave `Y` virou `'Y'`). A ordem das chaves fica; as do `.env`
entram no fim de `provider.environment`. A sintaxe `${env:...}` e `${self:...}` passa intacta, porque é só texto.

**Por quê:** num projeto com recursos em CloudFormation, a action não injeta nada e
ninguém percebe (ver [erro-nao-falha-o-passo](erro-nao-falha-o-passo.md)).

**Como aplicar:**
- Use a forma longa (`Fn::GetAtt`, `Ref:` em mapa) no `serverless.yml`, ou mova esses
  recursos para um arquivo à parte, se for usar a action.
- Não confie em comentário do `serverless.yml` dentro do job depois da action; o arquivo
  do repositório não muda, só a cópia do job.
