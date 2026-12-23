# Pendência de segurança das dependências

Verificação em 23/12/2026 (anteriores: 21/11/2026, 20/11/2026, 11/10/2026).
Status: **R06 encerrada**. Em aberto, quatro alertas moderados no `frontend`, só
em ferramenta de build.

## Verificação de 23/12/2026

O `npm audit` voltou a acusar 5 pacotes no `backend` (1 crítico, 2 altos, 1
moderado e 1 baixo) e 17 no `frontend` (2 críticos, 4 altos, 10 moderados e 1
baixo). As correções abaixo não mudam a versão principal dos pacotes afetados.

- **`backend`:** `cross-spawn@7.1.2`, `semver@7.8.6`, `minimatch@11.0.22` e
  `mysql2@3.27.0`. `npm audit` e `npm audit --omit=dev` retornam zero
  vulnerabilidades.
- **`frontend`:** `vite@6.4.6`, `react-router-dom@7.18.8`, `vitest@4.1.12`,
  `undici@7.30.5`, `parse5@8.1.1`, `fast-uri@3.1.9`, `cross-spawn@7.1.2`,
  `semver@6.3.2` e `semver@7.8.6`, `serialize-javascript@7.1.6` e
  `terser@5.51.4`. `npm audit --omit=dev` retorna zero vulnerabilidades.

### Override de `mysql2`

O `prisma@7.10.1` fixa `mysql2@3.24.4`, afetado por
[GHSA-f763-mv98-7rv9](https://github.com/advisories/GHSA-f763-mv98-7rv9)
(`mysql2 <= 3.24.6`), e a correção sugerida pelo `npm audit` é o `prisma@8.0.1`,
de outra versão principal. O `overrides` de `backend/package.json` pede
`mysql2: ^3.24.7` só dentro do `prisma` (resolvido em `3.27.0`, mesma série
`3.x`). A API usa apenas PostgreSQL, e o código do projeto não usa o `mysql2`.
Esse override poderá ser removido quando uma versão estável do Prisma deixar de
depender de `mysql2 <= 3.24.6`, ou na migração para a série 8.

### Em aberto: `glob` e `minimatch` no build do front-end

As quatro entradas moderadas vêm de uma cadeia só,
`vite-plugin-pwa@1.3.0 -> workbox-build@7.4.1 -> glob@11.1.0 -> minimatch@10.2.6`,
pelos avisos
[GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4),
[GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) e
[GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4).
Esses pacotes rodam só no `npm run build`, para listar os arquivos do próprio
projeto que o service worker guarda, e não vão para o site publicado. As versões
corrigidas (`glob` a partir da `13.0.7` e `minimatch` acima da `11.0.7`) são de
outra versão principal, e a sugestão do `npm audit` é voltar ao
`vite-plugin-pwa@1.1.0`. A pendência se encerra quando o `workbox-build` passar a
usar versões corrigidas.

### Validação

Com Node 24.15.0 e bancos descartáveis:

- `npm ci`, `npm run lint` e `npm run typecheck` sem erros nos dois projetos;
  `141` testes no `backend` e `134` no `frontend` passando.
- Suíte Playwright completa (`11` testes) e recorte no modo cookie
  (`E2E_REFRESH_COOKIE=true`, `5` testes) passando contra o build de produção,
  com o Chrome instalado (`E2E_BROWSER_CHANNEL=chrome`).
- `docker build` das duas imagens; o container da API (`NODE_ENV=production`,
  `DEMO_RESET_ON_START=true`) aplicou as 16 migrations, recriou a mesa de
  demonstração e respondeu `200` em `/health` e `/ready`.

## Resolução da R06

O back-end foi migrado de `prisma@6.19.3` e `@prisma/client@6.19.3` para
`prisma@7.10.1`, `@prisma/client@7.10.1` e `@prisma/adapter-pg@7.10.1` (versão
estável mais recente da série 7; a tag `latest` `8.0.0-rc.34` segue como prévia).

Com isso, `@prisma/config@7.10.1` passou a resolver `deepmerge-ts@8.0.2`,
eliminando o aviso de gravidade alta
[GHSA-ggr8-5vv4-36mx / CVE-2026-40345](https://github.com/advisories/GHSA-ggr8-5vv4-36mx)
(`deepmerge-ts < 8.0.0`) sem forçar override de versão principal e sem abrir
alertas novos.

### Mitigação mantida para `effect`

O `overrides` restrito a `@prisma/config` em `backend/package.json`
(`effect: ^3.22.1`, resolvido em `effect@3.22.5`, mesma série `3.x`) permanece
ativo porque `@prisma/config@7.10.1` ainda fixa `effect@3.20.0`, afetado por
[GHSA-7589-6fvf-x4pw](https://github.com/advisories/GHSA-7589-6fvf-x4pw)
(`effect <= 3.22.0`). Sem esse override, `npm audit` e `npm audit --omit=dev`
reportam três entradas altas propagadas por `effect` (`effect`,
`@prisma/config` e `prisma`); com ele, ambas as auditorias retornam zero
vulnerabilidades. Esse override poderá ser removido quando uma versão estável
do Prisma deixar de depender de `effect <= 3.22.0` (ou remover `@prisma/config`).

## Validação do critério para encerrar R06

Os quatro itens exigidos foram validados em 21/11/2026:

1. **`npm ci`, auditoria integral e auditoria com `--omit=dev`:** no `backend`,
   `npm ci` e `npm ci --omit=dev` concluíram a partir do novo
   `package-lock.json`; `npm audit` e `npm audit --omit=dev` retornaram
   `found 0 vulnerabilities` (assim como `npm audit --omit=dev` no `frontend`).
2. **`prisma validate`, `prisma generate` e aplicação das migrations em banco
   descartável:** `npx prisma validate` e `npx prisma generate` (inclusive sem
   `DATABASE_URL`, como no build) concluíram com sucesso; `npx prisma migrate
   deploy` aplicou todas as 16 migrations existentes em bancos descartáveis
   (`lojarpg_test`, `lojarpg_docker_test` e `lojarpg_render_test`) sem gerar
   migration nova nem alterar o schema.
3. **Suítes completas, lint dos dois projetos e build do front-end:**
   - `backend`: `npm run lint` e `npm run typecheck` sem erros (inclusive antes
     de gerar `src/generated/prisma`, como no CI) e `npm test` com `6` arquivos
     e `141` testes passando (incluindo cobertura para deadlock `40P01` no
     `@prisma/adapter-pg`).
   - `frontend`: `npm run lint`, `npm run typecheck`, `npm test` (`33` arquivos,
     `134` testes) e `npm run build` passando.
   - `e2e`: suíte Playwright completa (`11` testes) e recorte no modo cookie
     (`E2E_REFRESH_COOKIE=true`, `5` testes) passando contra `lojarpg_e2e`.
4. **Inicialização do container com a mesma configuração usada na publicação:**
   `docker build -f backend/Dockerfile .` concluiu sem erro; o container
   (`NODE_ENV=production`, `DEMO_RESET_ON_START=true`, `USER node`, sem
   `node_modules/typescript`) aplicou as migrations, executou `node
   prisma/seed.js`, respondeu `200` em `/health` e `/ready` e autenticou a conta
   de demonstração. O fluxo do `render.yaml` (`buildCommand` sem `DATABASE_URL`
   seguido de `startCommand`) também foi validado contra banco descartável com
   `200` em `/health` e `/ready`.

## Histórico da pendência

Em 11/10/2026 e 20/11/2026, o lockfile do back-end continha
`prisma@6.19.3 -> @prisma/config@6.19.3 -> deepmerge-ts@7.1.5`, gerando três
entradas de gravidade alta em `npm audit` e `npm audit --omit=dev`
(`deepmerge-ts`, `@prisma/config` e `prisma`) pelo aviso
GHSA-ggr8-5vv4-36mx / CVE-2026-40345 (mesclagem de objetos com referências
circulares capaz de esgotar a pilha no carregamento de configuração do Prisma).
Como `6.19.3` permanecia a última versão estável da série 6 e a correção para
`deepmerge-ts@8.0.2` saiu em `@prisma/config@7.10.1`, a pendência ficou aberta
até a migração completa e validada para a série 7.
