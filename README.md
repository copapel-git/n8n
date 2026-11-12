# n8n

> Fork do [n8n](https://github.com/n8n-io/n8n) (versão 2.25.1) que roda a automação de workflows da Copapel em `n8n.copapel.com.br`.

| | |
|---|---|
| **Status** | Em produção |
| **Produção** | https://n8n.copapel.com.br (`docker-compose.prod.yml`; stack/endpoint no Portainer: `<preencher>`) |
| **Versão** | n8n `2.25.1` (`packages/cli/package.json`), imagem `copapel/n8n:2.25.1` |
| **Relacionados** | `n8n-skills` (skills lidas pelos agentes de IA desta instância) |

## O que é

Cópia do monorepo oficial do n8n com poucas mudanças da Copapel em cima. É a
instância de workflows usada pela empresa: os fluxos e credenciais ficam no
Postgres configurado no compose de produção, não neste repositório. O código
upstream continua igual; as mudanças da casa são:

- `packages/cli/src/license.ts`: as checagens de licença foram trocadas para
  liberar as features licenciadas (plano reportado como `Enterprise`, quotas
  ilimitadas), menos `API_DISABLED` e `SHOW_NON_PROD_BANNER`.
- `docker/images/*/Dockerfile`: Node fixo em `24.22.1` / Alpine 3.23 (correção
  de segurança do Node de 21/10/2026; tag flutuante reaproveitava imagem antiga
  em cache).
- `docker-compose.local.yml` e `docker-compose.prod.yml`: como a imagem sobe
  na máquina local e em produção.

## Stack

- Linguagem / runtime: TypeScript, Node `>=22.22` (imagem com Node 24.22.1), pnpm 10.32.1
- Framework: monorepo n8n (turbo; `packages/cli` backend, `packages/frontend` editor)
- Banco / filas / cache: Postgres (`DB_TYPE=postgresdb`)
- Integrações externas: task runners externos (`n8nio/runners:2.25.1`) em produção

## Estrutura

```
packages/            monorepo do n8n (cli, core, nodes-base, frontend...)
docker/images/       Dockerfiles: n8n, n8n-base, runners, engine
scripts/             build-n8n.mjs e dockerize-n8n.mjs (montam a imagem)
docker-compose.local.yml   n8n local apontando para Postgres
docker-compose.prod.yml    produção: n8n + task-runners
.github/workflows/   workflows herdados do upstream (não são o deploy da Copapel)
```

## Rodar local

```bash
pnpm install
pnpm build
pnpm dev                 # editor em http://localhost:5678
```

Ou só a imagem: ajuste `docker-compose.local.yml` (volume e banco são da
máquina de quem criou) e rode `docker compose -f docker-compose.local.yml up`.

Testes: `pnpm test` (suíte do upstream; não há testes próprios da Copapel).

## Variáveis de ambiente

Não usa o Copa Vault. O `docker-compose.prod.yml` lê do ambiente da stack:
`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` e `N8N_RUNNERS_AUTH_TOKEN`.
O resto (host, timezone `America/Sao_Paulo`, modo dos runners) está fixo no
compose. `.env.local.example` só tem as variáveis do LangSmith do upstream.
Onde os valores de produção ficam: `<preencher>`. **Valor nunca vai para o git.**

## Deploy e versão

Não tem pipeline Woodpecker. A imagem é montada à mão:

```bash
IMAGE_BASE_NAME=copapel/n8n IMAGE_TAG=2.25.1 pnpm build:docker
docker push copapel/n8n:2.25.1
```

e a stack sobe com `docker-compose.prod.yml`. Quem faz isso e onde: `<preencher>`.
Os workflows em `.github/workflows/` vêm do upstream e não publicam a imagem
da Copapel.

Atualizar o n8n: trazer a tag nova do upstream, reaplicar as mudanças listadas
em "O que é" e trocar a versão da imagem nos dois compose.

## Problemas conhecidos

- `docker-compose.local.yml` tem host, usuário e senha de Postgres em texto
  puro e um caminho de volume do Windows de uma máquina específica. A senha
  precisa ser trocada e sair do arquivo.
- O fork só tem os commits do upstream até 03/06/2026 mais os da Copapel;
  atualizar exige merge manual.

## Para agentes de IA

- Leia este README inteiro antes de mudar código.
- Nunca grave valor de variável, token ou senha em arquivo, commit ou PR.
- Use Conventional Commits.
- Se existir `CLAUDE.md`, leia também: lá ficam as regras para agentes (aqui ele aponta para `AGENTS.md`, do upstream).
