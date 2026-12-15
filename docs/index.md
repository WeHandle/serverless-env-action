# Documentação do serverless-env-action

> GitHub Action em JavaScript que lê o `.env` da pasta de trabalho e grava cada variável no `environment` do `serverless.yml` ou do `serverless.ts`, antes do deploy com o Serverless Framework.

## Leia isto quando

- for usar a action num workflow de deploy, ou trocar a versão (tag) usada;
- um deploy subir uma Lambda com variável faltando, cortada ou com valor velho;
- for mexer em `index.js` ou na lista de dependências.

## Conteúdo

| Página | Do que trata |
|---|---|
| [visao-geral.md](visao-geral.md) | O que a action faz, para quem, onde entra no deploy e o que fica fora |
| [arquitetura.md](arquitetura.md) | Arquivos, entradas, dependências, versões publicadas |
| [contextos/](contextos/index.md) | Assunto de negócio: injeção de variáveis de ambiente no Serverless |
| [fluxos/](fluxos/index.md) | O passo a passo de uma execução, com diagrama |
| [glossario.md](glossario.md) | Termos e o nome de cada um no código |
| [memory/](memory/README.md) | Armadilhas conferidas no código, uma por arquivo |
| [adr/](adr/README.md) | Decisões achadas no código, sem registro anterior (status "proposto") |

## Relacionamentos

- Quem chama: workflows de deploy de outros repositórios da organização, num passo antes do `serverless deploy`. A lista completa de consumidores está a confirmar.
- Quem gera o `.env`: um passo anterior do workflow consumidor. Num consumidor visto em 2026-12-14, o `.env` vem do SSM Parameter Store da AWS. A action não cria o `.env`.

## Opcional

- [README.md](../README.md): apresentação curta e exemplo de uso.
- O repositório não tem testes, lint nem CI próprio (conferido em 2026-12-14 na `main`: não há pasta `.github/` nem `scripts` no `package.json`). Uma branch fora da `main` acrescenta só a configuração do Dependabot.
