# Changelog

Todas as alteracoes relevantes deste projecto sao documentadas neste ficheiro.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o projecto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

> **Nota:** Este projecto e um MVP. Enquanto a versao for `0.x.y` nao ha
> garantia de estabilidade de API. A `1.0.0` fica reservada para o produto
> final/producao estavel.

## [Nao lancado]

### Por fazer (ver `SECURITY-TODO.md`)
- Race condition na atribuicao de jobs — usar transactions (CRITICO #3)
- Ordem das verificacoes no middleware (BUG #4)
- Signin/signout via GET em vez de POST (#5)
- Mapear rotas de API no `roleRoutes` (#6)
- Verificar historico git do `.env` e rodar secrets (CRITICO #1)

---

## [0.3.2] - 2026-12-07

### Corrigido
- Producao dava `500` em todas as paginas desde a 0.3.0:
  `ERR_REQUIRE_ESM` ao arrancar a funcao SSR. O `firebase-admin` 14 traz o
  `jwks-rsa` 4, que faz `require()` do `jose` 6 (so ESM); isso so funciona em
  Node >= 20.19 / 22.12 e o runtime das funcoes na Netlify e mais antigo.
  `overrides`: `jwks-rsa` -> `^3.2.2` (usa `jose` 4, CommonJS). O
  `firebase-admin` so usa `JwksClient`/`getSigningKeys()`, iguais na v3.
  Testado com o bundle da funcao em Node 20.18 e 22.11.

---

## [0.3.1] - 2026-12-07

### Seguranca
- `overrides` com scope para fechar os ultimos alertas Dependabot (moderados,
  cadeia de build da Netlify via `@netlify/zip-it-and-ship-it`):
  `minimatch@^10` -> `^11.0.10` e `glob@^13` -> `^14.0.8`.
- `npm audit`: 0 vulnerabilidades.

---

## [0.3.0] - 2026-12-07

### Alterado
- `firebase-admin` 12 -> **14.5.1** (Firestore v9 por baixo, requer Node 22+).
  O codigo ja usava os entry points modulares; so o `import type
  { ServiceAccount }` passou para `firebase-admin/app`. Os codigos de erro
  continuam no formato `auth/...`.
- `zod` passa a dependencia directa (`^4.6.7`). Antes era resolvido por
  acaso via `@shadcn/ui` (zod 3). `@hookform/resolvers` 4 -> 5 (suporte zod 4).
  `validation.error.errors` -> `validation.error.issues` (API do zod 4) nas
  paginas de education/skills.

### Removido
- `@shadcn/ui@0.0.4` (CLI antiga, nao usada em runtime; usar `npx shadcn@latest`).

### Seguranca
- `overrides`: `@grpc/grpc-js` -> `^1.14.7` (o `@firebase/firestore` do SDK
  cliente fixa `~1.9.0`, vulneravel).
- `npm audit`: de 23 para 9 vulnerabilidades, todas moderadas e na cadeia de
  build da Netlify (`minimatch`/`glob`).

---

## [0.2.0] - 2026-12-07

### Alterado
- Upgrade para **Astro 7** (`astro` 6.4 -> 7.4.14), `@astrojs/react` 5 -> 7.1.9,
  `@astrojs/netlify` 7 -> 8.2.14. Resolve o alerta critico do `astro`.
- `compressHTML: true` no `astro.config.mjs` para manter o tratamento de
  espacos em branco do Astro 6 (o default do v7 passou a `'jsx'`).
- Adicionado `.nvmrc` (Node 24): o Astro 7 exige Node >= 22.23.4 e a Netlify
  usa este ficheiro para escolher a versao de Node no build.

---

## [0.1.4] - 2026-12-07

### Seguranca
- `npm audit fix` (sem breaking changes): `cross-spawn`, `node-forge`,
  `follow-redirects`, `@fastify/busboy`, `devalue`, `axios`, `fast-uri`
  actualizados para versoes corrigidas.
- `overrides` adicionais no `package.json`:
  - `tar` -> `^8.1.4` (os dependentes pedem `^7`, sem fix na 7.x; requer Node 22+).
  - `sharp` -> `^0.35.6` (o Astro 6 pede `^0.34`, fix so a partir da 0.35.5).
- Ficam por resolver alertas que exigem upgrades major (astro 7,
  @astrojs/netlify 8, firebase-admin 14, firebase, @shadcn/ui, zod).

---

## [0.1.3] - 2026-12-07

### Seguranca
- Dependencia transitiva `websocket-driver` (via `firebase` ->
  `@firebase/database` -> `faye-websocket@0.11.4`) forcada para `^0.8.3`
  atraves de `overrides` no `package.json`. Resolve 8 alertas Dependabot
  (2 criticos, 5 altos, 1 moderado). O Firebase continua a fixar
  `faye-websocket@0.11.4`, cujo range (`>=0.5.1`) aceita a versao corrigida.

---

## [0.1.2] - 2026-06-23

### Corrigido
- Scheduled function `promote-jobs-scheduled` falhava com `403 Cross-site POST
  form submissions are forbidden`: a proteccao CSRF do Astro (`checkOrigin`)
  bloqueia POSTs sem `Content-Type` que nao sejam same-origin. A chamada
  server-to-server passou a enviar `Content-Type: application/json` (nao
  form-like), pelo que o check deixa de a bloquear. A proteccao CSRF
  mantem-se activa para formularios reais do browser.

---

## [0.1.1] - 2026-06-23

### Seguranca
- Endpoint `/api/jobs/send-now`: adicionado guard de autenticacao e role no
  servidor (401 sem sessao, 403 se o role nao for `super_admin` nem
  `property`). Antes dependia apenas do middleware (SECURITY-TODO #2).

---

## [0.1.0] - 2026-06-23

Primeiro release versionado. Migracao do cron para infra fiavel e primeiras
correccoes de seguranca. Tudo antes desta versao e considerado a baseline MVP
nao versionada (`0.0.1`).

### Adicionado
- Netlify Scheduled Function (`netlify/functions/promote-jobs-scheduled.mts`)
  que promove jobs `level_1` -> `level_2` a cada 5 minutos, a correr server-side
  na infra do Netlify.
- `CHANGELOG.md` para rastrear alteracoes a partir desta versao.

### Alterado
- Endpoint `/api/cron/promote-jobs`: passou de `GET ?secret=...` para
  `POST` com autenticacao via header `Authorization: Bearer`, mantendo o
  secret fora de URLs, logs e analytics (SECURITY-TODO #8).
- Endpoint do cron devolve mensagem de erro generica ao cliente em vez de
  expor `err.message` (SECURITY-TODO #9, parcial).
- Dependencias: `npm audit fix` reduziu as vulnerabilidades de 44 para 24
  (aplicadas apenas as correccoes compativeis com semver; as restantes sao
  transitivas da toolchain Netlify/Firebase e exigiriam breaking changes).

### Removido
- Workflow `.github/workflows/promote-jobs.yml` (cron migrado para Netlify).
- Workflow `.github/workflows/keepalive.yml` — deixou de ser necessario o
  workaround da regra dos 60 dias de inatividade do GitHub Actions.

### Corrigido
- Promocao de jobs deixou de depender do cron do GitHub Actions, que era
  desativado apos 60 dias sem actividade no repositorio (causa de os jobs
  ficarem presos em Festvertrag sem passar a Stundenvertrag).

[Nao lancado]: https://github.com/DIG-ID/erlenhof-resource-pool/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/DIG-ID/erlenhof-resource-pool/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/DIG-ID/erlenhof-resource-pool/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/DIG-ID/erlenhof-resource-pool/releases/tag/v0.1.0
