# n8n

> Fork do [n8n](https://github.com/n8n-io/n8n) (versão 3.5.5) que roda a automação de workflows da Copapel em `n8n.copapel.com.br`.

| | |
|---|---|
| **Status** | Em produção |
| **Produção** | https://n8n.copapel.com.br (`docker-compose.prod.yml`; stack `n8n-copapel` no Portainer de produção) |
| **Versão** | n8n `3.5.5` (`packages/cli/package.json`), imagem `ticopapel/n8n:3.5.5` |
| **Relacionados** | `n8n-skills` (skills lidas pelos agentes de IA desta instância) |

## O que é

Cópia do monorepo oficial do n8n com poucas mudanças da Copapel em cima. É a
instância de workflows usada pela empresa: os fluxos e credenciais ficam no
Postgres configurado no compose de produção, não neste repositório. O código
upstream continua igual; as mudanças da casa são:

- `packages/cli/src/license.ts`: as checagens de licença foram trocadas para
  liberar as features licenciadas (plano reportado como `Enterprise`, quotas
  ilimitadas), menos `API_DISABLED` e `SHOW_NON_PROD_BANNER`.
- `docker-compose.local.yml`, `docker-compose.copapel.yaml` (homologação) e
  `docker-compose.prod.yml` (cópia da stack de produção): como a imagem sobe
  em cada ambiente.
- `upgrade-prd-3.5.5.sh`: atualização de produção da 2.36.9 para a 3.5.5
  (backup, pausa para o Portainer, rollback).

Os Dockerfiles são os do upstream. A partir da 3.x, o Node vem fixo por digest
em `docker/docker-bake.hcl` (Node 26.13.1 na 3.5.5), o que já cobre a correção
de segurança do Node de 21/10/2026.

## Stack

- Linguagem / runtime: TypeScript, Node `>=24` (imagem com Node 26.13.1), pnpm 12.4.2
- Framework: monorepo n8n (turbo; `packages/cli` backend, `packages/frontend` editor)
- Banco / filas / cache: Postgres (`DB_TYPE=postgresdb`)
- Integrações externas: task runners externos (`n8nio/runners:3.5.5`) em produção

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

Não tem pipeline Woodpecker. A imagem é montada à mão, no Linux ou no WSL (os
scripts de build não funcionam no Windows):

```bash
pnpm install --frozen-lockfile
pnpm build:n8n
IMAGE_BASE_NAME=ticopapel/n8n IMAGE_TAG=3.5.5 N8N_VERSION=3.5.5 N8N_RELEASE_TYPE=stable \
  RUNNERS_IMAGE_BASE_NAME=ticopapel/runners-local node scripts/dockerize-n8n.mjs
docker push ticopapel/n8n:3.5.5
```

e a stack sobe com `docker-compose.prod.yml`. Quem faz isso e onde: `<preencher>`.
Os workflows em `.github/workflows/` vêm do upstream e não publicam a imagem
da Copapel.

Atualizar o n8n: criar uma branch a partir da tag nova do upstream
(`n8n@X.Y.Z`), aplicar com cherry-pick os commits da Copapel e trocar a versão
da imagem nos compose. Antes, leia o relatório de migração em Settings, que
mostra o que a versão nova muda nos workflows.

## Problemas conhecidos

- `docker-compose.local.yml` tem host, usuário e senha de Postgres em texto
  puro e um caminho de volume do Windows de uma máquina específica. A senha
  precisa ser trocada e sair do arquivo.
- Cada atualização vem de uma tag de release do upstream (hoje `n8n@3.5.5`),
  não da `master` do upstream.

## Para agentes de IA

- Leia este README inteiro antes de mudar código.
- Nunca grave valor de variável, token ou senha em arquivo, commit ou PR.
- Use Conventional Commits.
- Se existir `CLAUDE.md`, leia também: lá ficam as regras para agentes (aqui ele aponta para `AGENTS.md`, do upstream).
