# Glossário

| Termo | O que é | No código |
|---|---|---|
| `.env` | Arquivo `CHAVE=valor` na pasta de trabalho do job, gerado pelo workflow consumidor | `dotenv.config().parsed` em `run` (variável `envConfig`; parâmetro `dados` nas funções) |
| Arquivo do Serverless | Configuração do Serverless Framework na raiz do projeto consumidor | `serverless.yml` ou `serverless.ts`, nomes fixos em `index.js` |
| `environment` | Bloco de variáveis de ambiente das Lambdas | YAML: `provider.environment`. TS: qualquer propriedade `environment` de objeto literal |
| Versão da ferramenta | Texto impresso no começo do log | Entrada `tool-version` (`action.yml`), lida em `run`. Não muda o código que roda |
| Tag | Versão publicada da action, escolhida em `uses: ...@tag` | Tags git `v1.0.0`, `v2.0.0` e `v2.0.1` |
| Workflow consumidor | Workflow de outro repositório que chama a action | Fora deste repositório |
