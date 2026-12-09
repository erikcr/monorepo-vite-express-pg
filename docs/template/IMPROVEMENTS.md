# Template Improvements — Implementation Plan

Working document tracking the gap-analysis findings and their implementation.
Each item is implemented **one at a time**. Update the status checkbox as items complete so
any session can resume from this file.

Statuses: `[ ]` not started · `[~]` in progress · `[x]` done (merged)

Sources: the original gap analysis (2026-06-10) and a comparison with a production monorepo
(2026-10-18). That app is a reference, not a source of shared code: each of its patterns is
re-evaluated for a template, and adopted only where it is the best default for a new project.

---

## Decisions (2026-10-18)

| Decision | Choice | Why |
|----------|--------|-----|
| Scope | The template itself only. No product features from other apps. | Product work happens in projects spun up from the template. |
| Routing | **TanStack Router** (code-based routes) | Type-checked links, params and search params, so a broken link fails `pnpm typecheck` like every other contract in this repo. Search params validate with Zod, and route loaders integrate with the TanStack Query cache the apps already use. Code-based routes avoid a second generated file. Wouter is lighter but has no typed links, loaders or search-param handling. |
| Branching | `feature → PR → staging → promotion PR (merge commit) → main` | A proven model. `staging` holds release candidates only; `main` is production. No `develop` branch. |
| Gates | Git hooks block commits/pushes to `main` and `staging`; GitHub rulesets require a PR and the CI gate check on both, no bypass. | The hooks catch mistakes locally; the rulesets enforce it. CI, not the pre-push hook, runs the full suite. |
| Auth (2026-10-19) | Clerk for identity; our own tables for access (users, orgs, org grants, staff grants), one permission policy, server-side org resolution; staff on the same Clerk application with their own grants and a required second factor; invitations later. | Reviewed the reference app's access design and kept only its general core: the access layer is ~250 lines and closes the client-supplied `orgId` gap for any multi-tenant app. Its product-specific rules stay out. A separate staff Clerk application doubles setup for every project; the same `requireStaff()` can move to one later. |
| Test DB | Keep PGlite and `createApp(db)`. | Better for a template than a global db + Docker Postgres. |

---

## Verification Protocol (run after EVERY item)

Work on a feature branch and open a PR into `staging` (once Phase P lands). Mirror CI locally first:

```bash
pnpm lint
pnpm typecheck
DATABASE_URL=postgres://ignored pnpm db:generate && git diff --exit-code lib/db/migrations  # db:check
pnpm codegen && git status --short lib/api-zod lib/api-client-react   # generated files committed together
pnpm test
pnpm build
```

Rules:
- If an item changes `lib/api-spec/openapi.yaml`, run `pnpm codegen` and commit the regenerated
  `lib/api-zod/src/index.ts` + `lib/api-client-react/src/index.ts` in the **same commit**.
- If an item changes `lib/db/src/schema.ts`, run `pnpm db:generate` and commit the new migration
  in the **same commit**.
- One PR per item (or per coherent sub-step).

---

## Phase 0 — Bug fixes (defects in what already exists)

### 0.1 `[x]` Fix orgId leak in example route
**Problem:** `GET /api/example` returns all rows across all orgs when `orgId` is omitted —
violates the template's own "always filter by orgId" pattern. Admin app calls it this way.
**Change:** Make `orgId` required in the OpenAPI spec and the route (400 if missing). Admin app
gets an orgId filter input (default `org_1`). Update tests.
**Files:** `lib/api-spec/openapi.yaml`, `artifacts/api-server/src/routes/example.ts`,
`artifacts/admin/src/App.tsx`, tests, regenerated codegen files.
**Accept:** Request without orgId → 400. Tests prove org isolation.
**Note:** Item 1.1 (auth) later moves orgId from query param to authenticated context.

### 0.2 `[x]` Fix out-of-box onboarding
**Problem:** Fresh clone + `pnpm dev` crashes — `@repo/db` reads `DATABASE_URL` at import,
no `.env` exists, README quickstart omits Postgres/migrate steps.
**Change:** README quickstart becomes: `pnpm install` → `cp .env.example .env` →
`docker compose up -d postgres` → `pnpm db:migrate` → `pnpm dev`. Improve the missing-env error
message in `@repo/env` to say "copy .env.example to .env".
**Files:** `README.md`, `lib/env/src/index.ts` (+ its test).
**Accept:** Steps work on a fresh clone; error message is actionable.

### 0.3 `[x]` Idempotent seed
**Problem:** Every `pnpm db:seed` run inserts duplicate rows.
**Change:** `onConflictDoNothing` on a natural key — add a unique index on `(org_id, name)` for
the example table (migration) or delete-then-insert. Prefer delete-then-insert (no schema change).
**Files:** `scripts/seed.ts`.
**Accept:** Running seed twice yields same row count.

### 0.4 `[x]` Liveness vs readiness split
**Problem:** `/health` returns 200 with `db: "error"`; Railway healthcheck passes while DB is down.
**Change:** `/health` stays liveness (200, used by frontends) and also reports the deployed commit
(`sha`, from Railway's `RAILWAY_GIT_COMMIT_SHA`) so a deploy can be confirmed live. Add
`/health/ready`: checks the DB with a timeout, caches the result briefly (~30s) so probes can't
hammer the DB, returns 503 when unreachable. Point `railway.toml` `healthcheckPath` at
`/health/ready`. Add both to the OpenAPI spec.
**Files:** `artifacts/api-server/src/routes/health.ts`, `railway.toml`, `lib/api-spec/openapi.yaml`,
codegen, tests.
**Accept:** Test: ready → 200, broken db → 503; liveness reports `sha`.

### 0.5 `[ ]` A staff account's first two requests together: one is refused
**Problem:** found in Jig & Kerf (2026-10-29), where its E2E admin test got 403 "Staff access
required" now and then. `loadStaff()` links a staff grant to the account on its first staff
request. When two arrive together (admin's first page makes several), both read the grant as
unlinked. One links it; the other's `UPDATE … WHERE clerk_user_id IS NULL` then matches no row,
and that request is refused.
**Change:** when the update returns no row, read the grant by `clerk_user_id` again, since the
other request has just linked it. Built in Jig & Kerf (`lib/authz/access.ts`), ready to copy.
**Files:** `artifacts/api-server/src/lib/authz/access.ts`, `access.test.ts`.
**Accept:** a test makes two first staff requests at once, holding the profile lookup until both
have read the grant unlinked; both are admitted. In Jig & Kerf it failed before the fix.

### 0.6 `[ ]` Jobs: each queue takes one job every 2 seconds
**Problem:** `startWorker()` uses pg-boss's defaults, so each queue fetches one job (`batchSize` 1)
per 2-second poll. One API instance sends at most 30 emails a minute, and a burst (inviting a
team, a digest) waits in line. Jig & Kerf's E2E hit it first: several tests' emails queued at
once, and the last one arrived after its test's 5-second wait. Its fix covers only the E2E server:
`startWorker(boss, db, { pollingIntervalSeconds })`, 0.5 there (pg-boss's minimum), production
unchanged.
**Change:** copy that option and the E2E server's 0.5. Then decide production's, from pg-boss 12's:
- `notify: true` on each queue, so sending a job wakes the worker through LISTEN/NOTIFY, with
  polling only as a backstop (recommended: one job per fetch is kept);
- `localConcurrency`, several workers per queue in each instance;
- `batchSize` with `burstWhenBatchFull`. But today a batch fails as a whole: the handler rethrows
  the first failure, so the jobs already done in it would run again (an email sent twice).
  Batches first need each job failed on its own.
**Files:** `jobs/worker.ts`, `jobs/queue.ts`, `e2e-server.ts`, `jobs.test.ts`.
**Accept:** `jobs.test.ts`: the options reach every queue, and none are passed when unset (as in
Jig & Kerf); a burst of jobs finishes without waiting a poll for each.

---

## Phase P — Merge & promotion process

Lands first: every later item then goes through it. P.1–P.3 merge straight into `main` (the
`staging` branch is created in P.3).

### P.1 `[x]` Git hooks
**Problem:** `simple-git-hooks` runs the full suite on every push (slow, duplicates CI) and
nothing stops a commit or push to `main`.
**Change:** Replace `simple-git-hooks` with a committed `.githooks/` directory
(`"prepare": "git config core.hooksPath .githooks || true"`). `pre-commit`: block commits on
`main` and `staging`, then `biome check --staged`. `pre-push`: block pushes to `main` and
`staging`. Each message says how to fix it (`git switch -c …`); `--no-verify` is the documented
(discouraged) bypass.
**Files:** `.githooks/pre-commit`, `.githooks/pre-push`, root `package.json`, README.
**Accept:** Commit on `main` → blocked; badly formatted staged file → blocked; feature branch → passes.

### P.2 `[x]` CI hardening
**Change:** Run on push/PR for `main` and `staging`. One gate job (`CI passed`) that needs every
other job, including e2e, runs with `if: always()` and fails unless every needed job succeeded
(a *skipped* required check counts as passing). `concurrency` cancels superseded PR runs, never
`main`/`staging` runs. `permissions: contents: read`. Actions pinned to commit SHAs with a version
comment.
**Files:** `.github/workflows/ci.yml`.
**Accept:** A failing job makes the gate fail; the gate is the only check rulesets need.

### P.3 `[x]` Branch protection + `staging` branch
**Change:** New `/provision-github` command: creates `staging` from `main` (via the API, since the
pre-push hook blocks pushing it), sets merge settings, and creates rulesets via `gh api` — both
branches require a PR and the `CI passed` check, no bypass (admins included), no force-push or
deletion. `main` allows only merge commits; `staging` only squash. The default branch stays
`main` (Railway and Vercel treat it as production); instead a `Promotion source` CI job, part of
`CI passed`, fails any PR into `main` whose head isn't `staging`.
**Files:** `.claude/commands/provision-github.md` (new), `.github/workflows/ci.yml`, README.
**Accept:** Run against a scratch repo (not this one: the template repo doesn't use its own
process); a direct push and a feature PR into `main` are both refused.
**Verified 2026-10-18** on a private scratch repo: direct push to `main` rejected (GH013); feature
PR into `main` blocked by Promotion source → CI passed; merge commit refused on `staging`, squash
accepted; squash refused on the promotion PR, merge commit accepted; re-run updates in place.

### P.4 `[x]` Staging environment in the provisioning commands
**Change:** `/provision-railway` creates the API service from the repo and a `staging`
environment duplicated from `production` (own Postgres, deploys `staging`); Wait for CI is a
dashboard step. It no longer writes the production `DATABASE_URL` into the local `.env`.
`/provision-vercel` sets `VITE_API_URL` for production and for the `staging` branch (preview
scope), then `CORS_ORIGIN` per Railway environment. `/new-project` commits on a branch.
**Files:** `.claude/commands/provision-railway.md`, `.claude/commands/provision-vercel.md`,
`.claude/commands/new-project.md`.
**Not verified live:** no Railway/Vercel projects were created; CLI flags checked against
Railway CLI 5.70 / Vercel CLI 54.10 help and Railway's docs. Verify on the first real project.

### P.5 `[x]` Document the process
**Change:** `docs/DEPLOYMENTS.md`: new-project setup order, branch model, promotion rules, gates,
hotfix path, rollback, and the rules that make it safe: **migrations are additive** and **the
API stays compatible with the previous frontend for one release**. Linked from CLAUDE.md (new
Git workflow section) and README.
**Files:** `docs/DEPLOYMENTS.md` (new), `CLAUDE.md`, `README.md`.

### P.7 `[x]` Migrate `railway.toml` to Railway Infrastructure as Code — deadline 2026-12-01
Railway (docs checked 2026-10-18): Config as Code is deprecated, existing files stop being read on
2026-12-01, and **new services can't use it at all** — so projects provisioned from the template
were already getting none of its settings.
**Done:** `.railway/railway.ts` defines Postgres + the `api` service: Dockerfile build, watch
patterns, pre-deploy migrations, `/health/ready`, `drainingSeconds: 30`, restart policy, Wait for
CI (`checkSuites`, previously a manual dashboard step), variables (`DATABASE_URL` reference;
`CORS_ORIGIN` preserved, set per environment by `/provision-vercel`). `production` deploys `main`,
other environments `staging`. `railway.toml` removed; `/provision-railway` creates the project and
applies the file to both environments; README/DEPLOYMENTS/CLAUDE.md updated; `pnpm typecheck` covers it.
**Template's own deployment migrated (2026-10-18):** service renamed `@repo/api-server` → `api`,
plan showed updates only (no deletes, no variable changes), applied; `main` without
`railway.toml` deployed after CI and serves `/health/ready` 200. Caught first: the file set
`PORT=3000` while the service's domains route to Railway's injected port (8080) — now unset.
**`/provision-railway` tested end to end** on a throwaway project + scratch repo: production
(`main`) and staging (`staging`) each got Postgres + api, healthy in about a minute, separate
databases, a staging-only push redeployed only staging, and a CI-failing commit was SKIPPED.
Found: Railway drops `checkSuites` when it creates the service (a second apply sets it; the
command now re-plans until clean). `ON_FAILURE` restart policy reads back as unset (removed).
**Later (optional):** Railway's `railwayapp/config` GitHub Action plans on PRs and applies on
merge, which would replace the manual apply step.

### P.6 `[x]` Deploy sequencing (done 2026-10-19)
CI → migrations → API → sites, on `staging` and `main` alike. A common alternative holds production with
Vercel Deployment Checks and triggers staging with deploy hooks; the template uses deploy hooks for
both, so one mechanism and no Vercel token:
- `.github/workflows/deploy-sites.yml` + `.github/scripts/deploy-sites.sh`: on Railway's successful
  `deployment_status`, poll `/health` until it reports the commit, then trigger each site's deploy
  hook. Skips if the branch has moved on (a hook builds the head). `workflow_dispatch` releases by
  hand when Railway never reports success.
- `vercel.json`: `git.deploymentEnabled` off for `main` and `staging`; PR previews unchanged.
- `.railway/railway.ts`: no `watchPatterns` (clearing the live ones took one apply of `[]`), so every commit has an API deploy for the sites to follow.
- `/provision-vercel` creates the hooks and stores them (secrets `VERCEL_HOOK_*`) with the
  `API_URL_*` repository variables.

---

## Phase U — Dependency upgrades

Before porting the reference app's patterns, which assume current versions (e.g. pg-boss v12's `createQueue`).

### U.1 `[x]` Upgrade the toolchain
**Done (2026-10-18), each layer verified locally + CI + Vercel previews:**
- **Node 24 + pnpm 12.** CI reads pnpm from `packageManager` and Node from `.nvmrc`; Dockerfile
  installs the pinned pnpm. `onlyBuiltDependencies` → `allowBuilds`. Removed `.npmrc`
  (`node-linker=hoisted`, ignored since pnpm 11): the repo now uses pnpm's isolated layout, which
  exposed two undeclared-dependency bugs (fixed).
- **Biome 2** (`biome migrate`; CSS now checked, Tailwind directives enabled).
- **Vite 8, plugin-react 6, Vitest 5, jsdom 30**, Testing Library (+ `@testing-library/dom`, a
  jest-dom 7 peer), Playwright 1.64.
- **Zod 4 + Orval 8.** PascalCase schema names; fetch-style `apiFetch(url, init)` mutator; hooks
  return the body (`includeHttpResponseReturnType: false`). Also fixed web/admin `typecheck`, which
  was a no-op (`tsc --noEmit` on a references-only tsconfig → `tsc -b`).
- **TypeScript 7** (native; full typecheck < 1s). `lib/api-spec` keeps TypeScript 6 for orval's
  typedoc (needs the JS API, due in 7.1); Renovate holds it below 7. TS 7 no longer auto-includes
  `@types/*`, so Node packages list `types: ["node"]`.
- **Server:** express 5.3, pino 10, pg-boss 12 (`createQueue` before `work`), drizzle-orm 0.45 /
  drizzle-kit 0.31, PGlite 0.5. dotenv replaced by Node's `process.loadEnvFile()`.
- **React 19.3.1** pinned exactly; `pnpm audit` clean (lockfile updates + one scoped esbuild
  override for drizzle-kit's `@esbuild-kit` loader); docker-compose Postgres 16 → 18 (an existing
  local pg16 volume won't start under 18: `docker compose down -v` to reset).
- **Found while verifying:** bundled `dist/*.js` crashed outside production (in-process pino-pretty
  transport); dev now pipes through the pino-pretty CLI.

### U.2 `[x]` Pin Node for local dev (was 2.6)
`"engines": { "node": ">=24" }` + `.nvmrc` (`24`, the active LTS).

### U.3 `[x]` Renovate config (was 2.5)
`renovate.json`: weekly, non-major grouped, majors separate, React grouped, 1-day release age,
GitHub Action digests pinned, PRs target `staging`. Validated with `renovate-config-validator`.
Projects install the Renovate GitHub app themselves.

---

## Phase 1 — Tier 1 (every project needs these on day one)

### 1.1 `[x]` Auth + authorization
**Problem:** No identity layer; `orgId` is client-supplied (honor-system tenancy).
**Decided (2026-10-19, after reviewing the reference app's access design):** Clerk proves identity; our database
alone grants access; staff use the same Clerk application with their own grants; invitations wait
for an email provider (1.6). Not taken: the reference app's product-specific rules; a separate staff Clerk app.

**Design**
- **Tables:** `users` (uuid id, `clerk_user_id` unique, primary verified email, name), `orgs`
  (uuid id, name), `org_users` (org, user, role; PK org+user), `platform_staff` (email unique
  case-insensitive, `clerk_user_id` linked on first sign-in, role, status). `example.org_id` becomes
  a uuid FK to `orgs` (migration drops the demo `org_1`-style rows).
- **One identity module** (`src/lib/identity.ts`) verifies the Clerk session token
  (`authorizedParties` = the allowed origins) and returns `{ clerkUserId, factorAge }`. Under
  `NODE_ENV=test` it also accepts `test:<json claims>` tokens, so API tests stay provider-free.
  Nothing else imports Clerk on the server.
- **Policy** (`src/lib/authz/policy.ts`): org roles `org_admin` / `org_member`; staff roles
  `staff_admin` / `staff_support`; each maps to permissions (`example.read`, `example.write`,
  `org.settings.write`, `platform.orgs.read`, …). Routes declare a permission, never a role.
- **Pipeline:** `authenticate` (any `/api` route; 401 without a valid session) → `requireOrg(permission)`:
  load grants (one query), resolve the org from `X-Org-Id` **checked against the grants** (one org:
  header optional; several: required, else 400 `org_required`), check the permission (403), hand
  the handler `req.ctx = { user, org, role, permissions }`. `signedIn` for person-level routes
  (`/api/me`, creating an org). `requireStaff(permission)` for `/api/admin/*`: an active
  `platform_staff` grant plus a completed second factor (`fva` claim; `MFA_REQUIRED=false` only
  for local/test).
- **Route coverage test:** walks the routers; every route under `/api` must declare
  `requireOrg`/`signedIn`/`requireStaff`, and the expected permission per route is one table.
- **Self-serve:** `GET /api/me` (user + their orgs and roles), `POST /api/orgs` (create an org;
  the creator becomes `org_admin`). First staff grant via `pnpm staff:grant <email> <role>`.
- **Example routes** drop the `orgId` query/body param and read `req.ctx.org`. Spec: bearer
  security scheme + an `X-Org-Id` header parameter; codegen.
- **Frontends:** Clerk React in both apps; `apiFetch` attaches the session token and the selected
  org (`X-Org-Id`); web gets sign-in, an org picker/creator and a sign-out; admin requires a staff
  grant (403 screen otherwise). Env: `CLERK_SECRET_KEY` (server, required in production),
  `VITE_CLERK_PUBLISHABLE_KEY` (apps); IaC `preserve()`s the secret; provisioning gains a Clerk step
  (dev instance for local/staging, production instance for production).

**Tasks** (one PR each)
1. `[x]` Schema + migration: users, orgs, org_users, platform_staff (additive). The
   `example.org_id` → uuid FK conversion moved to task 3, so each PR stays green on its own.
2. `[x]` Identity module + `authenticate` + test tokens; env vars (`CLERK_SECRET_KEY`,
   `STAFF_MFA_REQUIRED`: on by default in production only).
3. `[x]` Policy, grants loader, `resolveTenant`, `requireOrg` / `signedIn` / `requireStaff`, route
   coverage test; example routes on `req.ctx`; `example.org_id` → uuid FK to `orgs` (drops the
   demo rows); seed creates real orgs; spec + codegen. Admin's org filter removed (task 5 moves
   admin to staff endpoints and brings back a validated search param); the two admin E2E data
   tests are `fixme` until tasks 5–6.
4. `[x]` `GET /api/me`, `POST /api/orgs`, `GET /api/admin/orgs` (staff; paginated, member counts,
   `q` name search); `pnpm staff:grant` / `staff:revoke` / `org:grant`, also bundled into the image
   for `railway ssh`.
5. `[x]` Frontends: `@clerk/react` (Core 3) in both apps; `configureApiClient()` plugs the token and
   org into `apiFetch` (which throws `ApiError`; Orval's `ErrorType` makes hooks say so). Web:
   `/sign-in`, `/app` (create org, switch org, records list/add). Admin: staff-only, orgs list with a
   Zod-validated `?q=` search, 403 → staff-required / second-factor screens. Found: a failing
   Clerk load made `getToken` throw, breaking even public API calls; now it falls back to signed
   out. E2E uses a placeholder Clerk key until task 6 (3 sign-in tests are `fixme`).
6. `[x]` E2E + provisioning: E2E signs in through a real Clerk development instance with
   `@clerk/testing` (decided 2026-10-19): test users created by the global setup, the E2E API
   verifies real tokens and grants the staff user per run; CI gets the development keys as secrets
   and fails without them. IaC preserves `CLERK_SECRET_KEY`; provisioning sets keys per environment
   (development instance for staging/previews, production instance for production); DEPLOYMENTS,
   AGENTS.md and the new-feature skill updated. Template's own deploy: development keys (decided).

**Accept:** unauthenticated → 401; a user without a grant in org B gets 403 there; another org's
record is 404; a route without an access rule fails CI; staff routes refuse non-staff and staff
without a second factor; a client-supplied org id is only ever checked, never trusted.

### 1.2 `[x]` Client-side routing + SPA rewrites
**Done:** TanStack Router (code-based) in both apps: `src/router.tsx` with a root layout + nav,
`src/pages/`, a placeholder second route (`/about`, `/settings`) and a 404 page. The router context
carries the QueryClient. Admin's org filter is a Zod-validated search param (`/?orgId=…`) whose
loader prefetches the first page. Verified a typo'd `<Link to>` and a misspelled search param both
fail typecheck — which first required declaring routes as separate consts (inline `createRoute()`
in `addChildren` silently degrades to `string`). Checked in headless Chromium against the real
API: filter → URL, Load more, deep links, 404, no console errors. SPA rewrites already existed.

### 1.3 `[x]` Complete CRUD example + pagination convention
**Done:** `GET/PATCH/DELETE /api/example/{id}` (404 when missing or another org's; 400 for a bad id
or body) and a paginated list: `limit` (1–100, default 20) + opaque `cursor` →
`{ items, nextCursor }`, newest first, keyset on `(createdAt, id)` via `src/lib/pagination.ts`.
Timestamps moved to millisecond precision (migration 0001) so cursors round-trip exactly through
JS Dates. Shared `OrgId`/`ExampleId` parameters and `BadRequest`/`NotFound` responses in the spec;
Orval coerces numeric query params and generates `useListExamplesInfinite`; `apiFetch` handles
204. Admin table pages with it ("Load more"). Tests cover ordering, ties, every row visited once
(mutation-checked: dropping the id tiebreak fails it), bounds, cross-org 404s.

### 1.4 `[x]` Make the worker real
**Done:** `src/jobs/` — a registry of job definitions (name, handler, optional cron schedule,
queue options), `startBoss()` (creates every queue: required since pg-boss v11), a `JobQueue`
the API gets injected (`createApp(db, queue)`; tests use `createFakeQueue()`), and
`startWorker()` with a wrapper that logs failures before pg-boss retries. POST /api/example
enqueues `example-created`; `example-daily-count` runs on a cron. The worker runs in the API
process unless `RUN_WORKER=false`, then `node dist/worker.js` runs it as a second service (same
image) — so no separate compose service or dev script is needed.
**Tests:** pg-boss runs on PGlite in-process (custom `executeSql` adapter), so the worker is
tested end to end: processing, failure logging, schedules. Also verified against Postgres: in-process
and split modes both process jobs.

### 1.5 `[x]` Graceful shutdown
**Done:** `onShutdown()` on SIGTERM/SIGINT: close the HTTP server (in-flight requests finish), stop
pg-boss gracefully (active jobs finish), close the DB pool; force-exit after 25s. Railway's default
draining time is 0 (immediate SIGKILL), so `railway.toml` sets `drainingSeconds = 30`. Verified:
`docker stop` → exit code 0 after "shutdown complete".

---

### 1.6 `[x]` Invitations + email provider (after 1.1)
Several users per org needs invitations: single-use, stored hashed, expiring (7 days), accepted
only by a signed-in user whose **primary verified** email matches; an org users page (list,
change role, remove; never remove the last `org_admin`). Needs an email provider in the template
(decide: e.g. Resend) and its provisioning step.

**Done (2026-10-22):** decided with Erik: every member sees the member list and pending
invitations (`org.members.read`); org admins invite, revoke, change roles and remove
(`org.members.manage`); a page of its own, `/app/members`; inviting an email again replaces its
pending invitation (and so resends). Tokens are 32 random bytes, stored as SHA-256, in the link's
`#` (never sent to a server); accepting is single use (row-locked delete), only for the invited
email (`users.email`, the primary verified one), 410 when expired; an existing member keeps their
role. `src/lib/memberships.ts` locks the org's row for every membership change (leave, remove,
role) and refuses to leave an org without an org_admin. Links need the API's new `WEB_URL`
(`/provision-vercel` sets it). E2E: an inviter invites, the invitee follows the emailed link (the
E2E server stands in for Resend) and joins. Not covered by E2E: following a link while signed out
(Clerk's sign-in redirect back to `/invite#…`).

## Phase 2 — Tier 2 (strongly recommended defaults)

### 2.1 `[x]` Validation helper middleware
**Change:** `validate(schema)` Express middleware (body/query/params variants) replacing
hand-rolled `safeParse` blocks; consistent 400 shape `{ error: { fieldErrors, formErrors } }`.
**Files:** `artifacts/api-server/src/middleware/validate.ts` (new), routes, tests.

### 2.2 `[x]` Request logging + request IDs
**Change:** `pino-http` with request-id generation (accept inbound `x-request-id`), wired to the
existing pino logger. Logged URLs drop query strings; `authorization` and `cookie` headers redacted.
**Files:** `app.ts`, `logger.ts`, `package.json`, tests for redaction.

### 2.3 `[x]` helmet, rate limiting, request limits
**Change:** `helmet()`, `express-rate-limit` (env-tunable, off in tests), `trust proxy` set for
Railway (so rate limits key on the client IP), explicit JSON body size limit.
**Files:** `app.ts`, `@repo/env`, `package.json`, tests.

### 2.4 `[x]` React ErrorBoundary + QueryClient defaults + client error reports
**Change:** A crash screen in each app; reports posted to `POST /api/client-errors` (spec'd,
rate-limited, logged server-side). QueryClient with explicit defaults (retry: 1, staleTime 30s,
refetchOnWindowFocus false). Shared code lives in `@repo/api-client-react`.
**Files:** both apps' `main.tsx`, `lib/api-client-react`, route + spec + codegen, tests.

### 2.5 `[x]` Typed server env
**Change:** `@repo/env` becomes a Zod schema validated once at startup (`validateServerEnv()` in
`index.ts`/`migrate.ts`), reporting every bad variable at once, with a list of variables required
only in production. Replaces the per-getter checks.
**Done:** one Zod schema; typed getters (`PORT` number, `CORS_ORIGIN` list, `RUN_WORKER` boolean);
`validateServerEnv()` lists every problem, run first by each entry point via `validate-env.ts`.
**Decided against "required only in production":** the only candidate, `CORS_ORIGIN`, can't be
set until after the first deploy (Vercel URLs come later), so requiring it would fail every fresh
provision. Instead production defaults to no allowed origins and the API logs a warning.

### 2.6 `[x]` Validated responses
**Change:** `sendValidated(res, schema, data)` parses each response through the generated Zod
schema, stripping fields the spec doesn't declare, so returning a full DB row can't leak a
server-only column. Example routes use it.
**Files:** `artifacts/api-server/src/lib/send-validated.ts` (new), routes, tests.

### 2.7 `[x]` Stricter TypeScript
**Change:** `noUncheckedIndexedAccess`, `noUnusedLocals`, `noUnusedParameters`,
`noImplicitReturns` in the base tsconfig; fix what they flag.

### 2.8 `[x]` knip + coverage thresholds
**Change:** `knip.json` + `pnpm knip` CI job (unused files, exports, deps, catalog entries);
coverage thresholds in each package's vitest config, enforced in CI.

### 2.9 `[x]` (Decided 2026-10-18: not in the template) Error recording + audit log
One option records errors in Postgres (grouped by fingerprint, emails/IDs scrubbed) instead of a
third-party service, and has an `audit_events` table + helper. Both add schema to every project.
Decide whether they ship in the template or stay a documented pattern.
**Decision:** leave both out. Server and client errors already reach the logs with request ids
(and the error handler marks where an error tracker plugs in); an audit log's events and
retention are product decisions, so a project that needs one designs it as a feature.

---

## Phase 3 — Tier 3 (nice to have)

### 3.1 `[x]` Serve API reference at /docs
**Change:** Serve `openapi.yaml` + Scalar API reference from the API server (non-production only,
or always — decide at implementation).
**Done:** Scalar at `/docs` (spec at `/docs/openapi.yaml`, copied into the image). `API_DOCS`
defaults to on except in production; `.railway/railway.ts` turns it on for every non-production
environment, so staging has docs. Scalar's CDN bundle is pinned (its default URL serves the
latest release); only `/docs` drops helmet's CSP (the page needs an inline bootstrap script).

### 3.2 `[x]` Real full-stack E2E
**Change:** Playwright test hitting the real server (PGlite-backed `createApp` via a test boot
script) instead of stubbed routes; cache Playwright browsers; add admin smoke test.
(CI concurrency moved to P.2.)

### 3.3 `[x]` Typed frontend env
**Change:** Validate `VITE_API_URL` at app boot in production builds.
**Done:** a malformed value (not absolute http(s), or a trailing slash) throws at load; a missing
one in a production build logs a console error instead of silently calling the site's own
origin. Not a hard failure when missing: PR previews deliberately have no API URL. Typed in each
app's `ImportMetaEnv`. Live sites' values checked first (valid).

### 3.4 `[x]` (Decided: no action) Shared UI package
Theme CSS + small components are duplicated between web and admin. Fine at 2 apps.
**No action by default.**
**Decision (2026-10-18):** no action; revisit at a third app.

### 3.5 `[x]` (Decided) Template changelog/versioning
`docs/TEMPLATE-CHANGELOG.md` so spun-up projects know what they're behind on. Also decide where
template-only docs (like this plan) live so they aren't copied into new projects.
**Decision:** no separate changelog — commit messages already describe each change. Template-only
docs live in `docs/template/`, which `/new-project` deletes, and `PROJECT.md` records the template
and the date it was created from (a commit hash wouldn't survive GitHub's "Use this template").
`git log --since=<date>` in the template lists what a project is behind on.

### 3.6 `[x]` Agent setup
**Change:** `AGENTS.md` holds the instructions with `CLAUDE.md` pointing to it; project skills
for diagnosing bugs, executing a plan and adding a feature (written for the template, not copied);
a `docs/plans/` + status-board layout that `/new-project` sets up.
**Done:** `AGENTS.md` (8 KB; `CLAUDE.md` imports it); skills in `.agents/skills/` with
`.claude/skills` linked to it: the four commands became skills, plus `new-feature`,
`execute-plan`, `diagnosing-bugs` and `grilling`, written for this template. `docs/README.md` is
the board, plans go in `docs/plans/`.

---

## Phase T — Testing framework (2026-10-19)

The layers exist (API on PGlite, jobs, components, real-Clerk E2E, coverage floors, the
route-access table), but what a change must test was one line in each of three places, plans had
no test lines, and nothing noticed code arriving without tests. The template writes tests with the code from the
first commit, rather than adding them in waves afterwards.

**Decisions (Erik, 2026-10-19):** CI enforces tests-with-code, with an explicit opt-out line in
the PR description; a post-deploy check layer is included.

### T.1 `[x]` Test infrastructure gaps
- Contract parity: every `openapi.yaml` operation has a mounted route, and every mounted route is in the spec.
- Shared component render helper per app (`src/test/render.tsx`), used by the existing tests.
- `pnpm test:coverage` summary of current coverage against each floor, to make raising floors routine.
- Playwright: no retries in CI (they hide flakes); fail on a flaky pass.
**Done:** `contract.test.ts` (spec ↔ mounted routes, sharing `test-helpers/mounted-routes.ts`
with the route-access test); `src/test-helpers/render.tsx` (`renderAt(path)`) in web and admin;
`pnpm coverage:ratchet` (Vitest's `autoUpdate`, rounded down) — its first run raised every floor,
which had drifted 10–20 points below actual (API 80→95 statements); Playwright keeps one CI retry
only to record a trace, with `failOnFlakyTests`.

### T.2 `[x]` `docs/TESTING.md`
The one standard: layers and what each is for, what is never mocked, the required-tests matrix by
change type, conventions (helpers, isolation, determinism, naming), proving tests, coverage
ratchet, flaky-test policy.
**Done:** plus two structural tests the matrix needed: `tenancy-schema.test.ts` (every table but
`GLOBAL_TABLES` has `org_id uuid NOT NULL` → `orgs`) and `migrations.test.ts` with
`createTestDbAt(tag)` (a migration run on old-shape data; covers 0003, which was only checked by
hand during 1.1). Both proven red.

### T.3 `[x]` Tests in every workflow
`AGENTS.md` testing section; plan template with a **Tests:** line per task; `execute-plan`
(tests in the task's commit), `new-feature` (tests at each layer, not last), `new-project`
(success criteria map to E2E acceptance tests), `diagnosing-bugs` (link); PR template.

### T.4 `[x]` `testing` skill
Choose the tests a change needs from the matrix, write them with the template's helpers, prove
them red, and audit a diff or branch for missing tests.

### T.5 `[x]` CI: tests come with the code
A PR job: a package whose source changed without its tests changing fails, unless the PR
description has `Tests: none needed — <reason>`. Part of **CI passed**.
**Done:** new `@repo/ci` package (`lib/ci`, no dependencies; CI runs its `src/bin/*.ts` with
Node 24's type stripping, no install). Rules and tests in `tests-with-code.ts`; a package's tests
can live elsewhere (`lib/db` → API tests, pages → E2E too). Fetches the description instead of
reading the event, so editing it and re-running the job works. In `ci.yml`, PRs into `staging`
only; not exercised on a live PR (the template repo has no `staging`), but its API calls were run
against the repo's PRs #1 and #2. Proving the tests red found that the HTML-comment case passed
without the stripping it was meant to test; fixed.

### T.6 `[x]` Post-deploy check
After **Deploy sites**: each live site's JavaScript has the environment's API address (https),
the right Clerk key type, and no secret keys; the API's `/health/ready` passes. Alerts, doesn't
block. Tested with fixtures of known misconfigurations.
**Done:** `lib/ci/src/deploy-check.ts` (+ `deploy-targets.ts`, `bin/deploy-check.ts`) and
`.github/workflows/deploy-check.yml`, on each Vercel production deploy (staging: a preview built
from `staging`'s head), checking only the site that deployed. Fixtures for common build
misconfigurations (missing / http / other environment's API, wrong Clerk instance, secret key in
the publishable key's variable) plus other secret kinds; Clerk keys are recognised by decoding
them, so Clerk's own prefix strings don't count. Dropped the `/health/ready` part: Deploy sites
already waits for the API to serve the commit. No daily schedule: a site's build config only
changes when it deploys. Both live sites pass. Staging sites need a Vercel bypass secret
(`VERCEL_BYPASS_<SITE>`), otherwise skipped with a warning.

## Phase O — Operations and hardening (2026-10-20)

What a real project needs once people use it: hearing about errors and outages, getting data back,
and the browser-side protections the API already had. **Decisions (Erik, 2026-10-20):** do
O.1–O.3 and O.5–O.7; feature switches (the `ship it switched off` pattern for `VITE_*` builds)
wait for a project that needs them.

### O.1 `[x]` Error tracking and uptime
**Done:** Sentry on the API only (`src/lib/error-tracker.ts`, `@sentry/node` 11), on when
`SENTRY_DSN` is set. The sites already sent their crashes to `POST /api/client-errors`, which now
forwards them, so one DSN covers the API, jobs and both sites and no SDK ships to browsers. 500s,
failed jobs, uncaught crashes; tagged with environment, commit, request or job id. Sentry's
defaults attached the request (body, query string, IP): the test caught it, so the SDK runs with
an explicit integration list and `dataCollection` off. Bundling it broke the API build (Sentry
imports `createRequire`, which the esbuild banner also declared); `build.ts` now parses every
bundle with `node --check`, which fails the build on that bug (proven). Uptime monitor and the DSN
are `/provision-railway` steps; `SENTRY_DSN` is `preserve()`d in `railway.ts`.

### O.2 `[x]` Database backups and restore runbook
**Done:** Railway's IaC can't declare backup schedules (checked `railway@3.16.0`'s types), so
`/provision-railway` sets them with `railway postgres pitr schedule set`; the restore runbook is in
`docs/DEPLOYMENTS.md`. The template's own database has no schedule (one manual backup from
2026-08-22); not changed. The restore steps haven't been run.

### O.3 `[x]` Security headers and Content-Security-Policy on the sites
**Done:** `vercel.json` headers (frame-ancestors/X-Frame-Options, nosniff, Referrer-Policy,
Permissions-Policy, HSTS). The CSP is generated at build time by `lib/csp` (a Vite plugin) from the
site's own `VITE_API_URL` and Clerk key (decoded to its Frontend API host), so nothing per
project or environment is edited by hand. No `unsafe-inline`/`unsafe-eval` for scripts. The deploy
check verifies the headers and that the CSP allows the environment's API.

### O.4 `[ ]` Feature switches (deferred)
A switch the API and both sites read at runtime (e.g. via `/me`), since `VITE_*` variables are
fixed per build. Add when a project first ships something switched off.

### O.5 `[x]` Accessibility checks
**Done:** `expectAccessible(page)` (axe, WCAG 2.1 A/AA, light and dark mode) on every page the E2E
suite visits. Its first run failed every page on contrast: muted text 4.47:1, success 3.0:1,
destructive 4.26:1, and in dark mode the brand button 2.8:1. Tokens fixed in both apps (all ≥ 4.6:1).
E2E now runs production builds (`vite build` + `vite preview`) calling the API cross-origin, and
fails on any CSP violation (both proven red).

### O.6 `[x]` Security scanning
**Done:** CI's `Dependency audit` job (`pnpm deps:audit`: high/critical advisories in production
dependencies, from the lockfile; proven against a vulnerable lodash); `/provision-github` turns on
Dependabot alerts and secret scanning + push protection. On this repo, secret scanning and push
protection were already on; Dependabot alerts were turned on (0 alerts).

### O.7 `[x]` Playwright reports in CI
**Done:** in CI, an HTML report with each failure's trace, uploaded as an artifact on failure,
**private repos only**: traces record the test users' Clerk session cookies, and a public repo's
artifacts are public. So this repo (public) never uploads them.

### O.8 `[x]` Email and account webhooks
**Done:** email through Resend, sent only by the `send-email` job (an idempotency key per job, so
a retry never sends twice); `html` tag that escapes what it inserts; subjects forced to one line;
every email tagged with its environment. `POST /api/webhooks/resend` logs undelivered emails and
ignores other environments' events; `POST /api/webhooks/clerk` deletes a deleted account's user
and grants and disables its staff grant. Both check Svix signatures on the raw body. Each design
point answers a failure seen in the reference app: a rejected send counted as sent, a subject
with a line break refused, links cut at a bare `&`, staging and production recording each
other's events. Not verified live (no Resend account or webhooks on the template's deployment).

---

## Phase A — Addresses (2026-10-23)

### A.1 `[x]` The org in the address

**Status:** done 2026-10-24. Proposed 2026-10-23; D1 and D2 decided by Erik the same day, D3 and D4 on 2026-10-24. **Origin:** Trust XP's Plan 51 ("Everything in the address"). This would be the template's version, built here first so Trust XP can port it.

**Why.** Today the org a person works in lives in browser storage (`selectedOrgId`, `artifacts/web/src/org.ts`) and travels as `X-Org-Id`, which the API checks against their grants. That keeps access safe, but the address doesn't say which org is on screen:
- a link can't point at an org's data;
- a refresh relies on storage;
- someone in two orgs can't keep one in each tab after a refresh, since the last tab to switch wins.

Every project built from the template inherits this. Moving it later is a breaking change for its users, which is what Trust XP is paying for now, so the template is the cheapest place to decide it. (Unlike Trust XP, the template doesn't mix orgs across open tabs: each tab keeps the org it loaded in memory.)

**The shape.**
- **Addresses:**
  - `/o/<handle>` is the org scope; its places sit under it. Today's `/app` becomes `/o/<handle>`, and later places become `/o/<handle>/<place>`.
  - Overlays stay query parameters (`docs/UI.md`, "Layers"): `/o/acme?settings=members`.
  - `/app` becomes home: the last org used, if the person still reaches it, else their first, else the create form.
- **The scope layout** resolves the handle through `/me`, and the API client takes `X-Org-Id` from it instead of from storage. The API's access checks don't change.
  - A handle the person can't reach, or that doesn't exist, shows one "Not found, or you don't have access" screen that doesn't say which. It never silently switches org.
- **Switching org** is a link to `/o/<other>`. Every cached response except `/me` is dropped, as today.
- **Settings over a page with no org** (`/about?settings=`) show only "You". Org settings open from inside the org, so they're always for the org on screen (Trust XP's Plan 48 D4).

**Decisions.**
- **D1 (decided 2026-10-23): B, a chosen, human-readable handle.**

  | Option | Looks like | For | Against |
  |---|---|---|---|
  | A. Generated from the name plus a suffix | `/o/acme-k3f9a2` | Nothing to choose; never collides | Reads as machine-made |
  | **B. Chosen, like GitHub, Slack or Linear** | `/o/acme` | Reads like the org's name; prefilled from the name, so most people just accept it | A field in the create form, checked as typed; rules; a "taken" answer shows that a handle exists, as GitHub's does |
  | C. The id | `/o/0f8c…` | Nothing to build | Unreadable |

  B's rules: 3–40 characters, lowercase letters, digits and single hyphens, no hyphen at either end. Reserved words (`new`, `settings`, `api`, `admin`, `app`, `invite`, `sign-in`, …) aren't allowed. The list also holds words a public area might want later (`public`, `explore`, `search`, `about`), so a handle can become a public address without clashing (`ARCHITECTURE.md`, "What the template assumes").
- **D2 (decided 2026-10-23): fixed once chosen, for now.** Renaming, with the old handles kept as redirects, goes in `docs/CAPABILITIES.md` until a project needs it.
- **D3 (decided 2026-10-24): the API keeps `X-Org-Id`.** Requests stay keyed by id, and `OrgMembership` gains `handle`, which covers `/me`, `POST /orgs` and accepting an invitation in one place. Added fields only, so the previous frontend keeps working during a deploy.
- **D4 (decided 2026-10-24): settings stay in the query.** Trust XP puts them in the path (`/o/<org>/settings/<section>`). The template keeps the query, since it's an overlay that opens over any place. No change.

**Tasks** (one commit each, every test shown red):
1. **Schema:** `orgs.handle text`, unique, added as nullable. The migration backfills existing orgs from their names: lowercased, hyphenated, deduplicated with a counter, reserved words suffixed. New orgs always get one. A later release makes it `NOT NULL`, since the running API inserts orgs without it during the deploy.
   **Tests:** `migrations.test.ts` with `createTestDbAt(tag)`: orgs named alike, a reserved name, a name with no letters. The rows the API writes, through the API.
2. **API:**
   - `OrgMembership.handle`.
   - `POST /orgs` takes `handle` and answers 409 `handle_taken` or 400 for one breaking the rules.
   - `GET /orgs/handle-available?handle=` for checking as the person types; signed in and rate-limited.
   - Spec, then codegen.

   **Tests:** API: happy paths with exact bodies, 401, each 400 class, 409 taken (including a different case), a reserved word, and `/me` and accepting an invitation returning the handle. `route-access.test.ts` row.
3. **Web, the scope:**
   - The `/o/$org` layout route resolves the handle, then provides the org to requests and to `useActiveOrg`.
   - The not-found-or-no-access screen.
   - `/app` redirects home.
   - The org switcher, the create form (handle field, prefilled, checked as typed) and the invite page navigate to `/o/<handle>`.
   - `org.ts` only remembers the last org, for home.

   **Tests:** component tests through `renderAt`:
   - each address resolves;
   - an unknown handle and an unreachable one show the same screen;
   - switching drops the cache;
   - home's three cases;
   - settings over `/about` show only "You";
   - the create form's handle field and its four states.
4. **E2E:**
   - the existing flows through addresses;
   - a deep link to `/o/<handle>?settings=members` after a refresh;
   - two tabs on two orgs, each saving to its own after a refresh;
   - an invitee lands on `/o/<handle>`.

   **Tests:** these, with `expectAccessible` on the not-found screen.
5. **Docs:**
   - `docs/UI.md`'s layers table: Scope moves into the path.
   - AGENTS.md's tenancy line: the client's `X-Org-Id` comes from the address.
   - `ARCHITECTURE.md`.
   - Renaming handles added to `CAPABILITIES.md`.

   **Tests:** none, as these are docs.

**Exit criteria.**
- Every org screen worth sharing is an address, and a refresh or a link restores it exactly (E2E).
- No request's org comes from browser storage (a component test with storage holding another org).
- Two tabs on two orgs each read and write their own (E2E).
- An unknown handle and one without access look identical (component test).
- `/me`, creating an org and accepting an invitation return the handle (API tests).

### A.2 `[x]` Handles become `NOT NULL`

**Status:** done 2026-10-24, in the release after A.1's (migration 0007). **Why:** `orgs.handle` was added nullable, since the API running during A.1's deploy inserted orgs without one. Once every running API sets it, a migration first gives any org still without one a handle (the same backfill as 0006, for orgs created during that deploy), then makes the column `NOT NULL`. `OrgMembership.handle` already promises one.
**Tests:** `migrations.test.ts`: an org without a handle at 0006 gets one, and an insert without a handle is refused.

---

## Phase F — Feature switches (2026-10-27)

### F.1 `[ ]` The API says which features are on

**Status:** proposed 2026-10-27, decisions open. Phase O deferred feature switches until a project needed them; Trust XP now has six (`PARTNERS_ENABLED`, `AI_CHAT_ENABLED`, `MFA_REQUIRED`, …), and it shows what the template's pattern is missing. Jig & Kerf's `SELF_SERVE_ORGS` (2026-10-29) is built to this shape with one boolean, `Me.canCreateOrg` (`CAPABILITIES.md`, "Staff set up each org"); once F.1 lands it becomes an entry in the list. **Origin:** a review of Trust XP's switches against flag services (LaunchDarkly, Railway Feature Flags). Per-org targeting and rollouts went to `CAPABILITIES.md`, since no project needs them yet.

**Why.** "Ship it switched off" (`DEPLOYMENTS.md`) uses an environment variable per switch, which is right for a switch per environment. But the sites read their own `VITE_*` copy:
- flipping one means redeploying the site as well as setting the API's variable;
- the two copies can disagree, so a site shows a feature whose API answers 404, or hides one that's on;
- the workarounds are ad hoc: Trust XP's admin app infers "partners are off" from a 404, and the API has an endpoint just to say whether its AI features are on.

**The shape.**
- **One list of switches in the API**, `src/lib/features.ts`: each feature's name and the `env` getter that turns it on. Each variable is declared once in `@repo/env` with the existing `flag()` helper, off by default, and added to `.env.example`.
- **`/me` reports them:** `Me.features`, an object with one boolean per feature, declared in the spec so the generated types name each one. The sites read it through a `useFeature("x")` hook and never from `VITE_*`. Flipping a switch is setting one Railway variable; the API redeploys and the sites follow on the next `/me`.
- **Routes of a feature that's off answer 404**, through `requireFeature("x")`, which comes after the route's access rule. The route-access test keeps the access rule first.
- **Removing a switch** once the feature is on everywhere is part of the release: the variable, its entry and its checks. A switch is temporary; anything permanent is configuration and stays out of `features`.
- Security policy (Trust XP's `MFA_REQUIRED`) is configuration, not a feature, and stays out of `/me`.

**Decisions.**
- **D1: where the sites read them.**

  | Option | For | Against |
  |---|---|---|
  | **A. `Me.features` (recommended)** | No new request: every signed-in page loads `/me`. Per-org features (`CAPABILITIES.md`) later sit next to it on `OrgMembership`. | Signed-out pages can't read them |
  | B. A public `GET /api/features` | Signed-out pages can read them | Another request and another public route, for pages that rarely need a switch |
- **D2: what the template ships with.** A. An empty list, with the tests using a switch defined only in tests (recommended: the template has no feature to switch). B. An example switch on the example routes, removed by `/new-project`.

**Tasks** (one commit each, every test shown red):
1. **API:** `features.ts`, `requireFeature`, `Me.features` in the spec, then codegen.
   **Tests:** API: `/me` reports each switch on and off; a switched-off route answers 404 to someone with access, after 401 and 403 as usual. `contract.test.ts` covers the new field.
2. **Web and admin:** `useFeature`, reading `/me`'s cached response.
   **Tests:** component tests: a feature's link hidden while off and shown while on.
3. **Docs:**
   - `DEPLOYMENTS.md`'s "Ship it switched off": one API variable, no site redeploy, and removing the switch afterwards.
   - AGENTS.md's code patterns gain a line on switches.
   - The `new-feature` skill says where a switch goes.

   **Tests:** none, as these are docs.

**Exit criteria.**
- Turning a feature on is one API variable, with no site redeploy (component test against `/me`'s answer).
- A switched-off feature's routes answer 404 and its UI is hidden (API and component tests).
- No `VITE_*` variable turns a feature on or off (`DEPLOYMENTS.md`, and a review of both apps' `vite-env.d.ts`).

---

## Phase L — Local development (2026-10-28)

### L.1 `[x]` Several projects running side by side

**Status:** copied here from Jig & Kerf on 2026-10-30, with one addition, `pnpm ports assign` (below). **Origin:** that project's E2E run failed at once: another project's dev server held 5174, and the ports are fixed. Its Postgres had already moved to 5434 with a hand-written `docker-compose.override.yaml`.

**Why.** Every project made from the template wants the same ports: Postgres 5432, the API 3000, web 5173, admin 3001, E2E 3100, 5174 and 3002. Running a second project means editing configs by hand. Vite makes it worse: web's dev server quietly moves to the next free port, which the API's `CORS_ORIGIN` then refuses.

**The shape.**
- **One list of ports**, `lib/env/src/ports.ts` (`@repo/env/ports`, no side effects on import): `DB_PORT`, `PORT`, `WEB_PORT`, `ADMIN_PORT`, `E2E_API_PORT`, `E2E_WEB_PORT`, `E2E_ADMIN_PORT`, each overridable in the repo-root `.env`, defaults unchanged. `localPort()` reads one, and pure `planPortMoves()` and `applyPortMoves()` decide and write the moves (unit-tested, 100% coverage).
- **Everything reads it:** both Vite configs (`loadEnv` from the root, `strictPort`, the proxy's API port); admin's `dev` script loses `--port 3001`; `playwright.config.ts`; docker compose (`${DB_PORT:-5432}:5432`, `${PORT:-3000}:3000`); and `@repo/env`'s `CORS_ORIGIN` and `WEB_URL` defaults. `.env.example` lists the ports commented out and leaves `CORS_ORIGIN` to its default.
- **`pnpm ports [dev|e2e]`** (`scripts/ports.ts`):
  - It finds ports in use by trying to listen on 127.0.0.1, ::1, 0.0.0.0 and ::.
  - It leaves alone a port this project holds itself: a process whose working directory is in the repo (`lsof`), or its own Postgres container (`docker compose port`).
  - Any other held port moves to the next free one that isn't another of the project's ports. The new value goes into `.env`, and so do the `localhost:<port>` addresses in `DATABASE_URL`, `CORS_ORIGIN` and `WEB_URL`.
  - `pnpm dev` runs it for its group first, and so does the E2E script (`pnpm -w ports e2e`). It skips itself under `CI`.
- **One app at a time:** root aliases `pnpm api:dev`, `pnpm web:dev` and `pnpm admin:dev`, beside `pnpm dev`. Each runs the same `dev` group check, then that app's own `dev` script through `pnpm --filter`. The check covers all three ports, which is harmless: the project's own running servers are left alone, so starting web while the API runs moves nothing. Modelled on Trust XP's root `<app>:dev` aliases, without its ports on the command line (`vite --port 5174`), which `.env` can't override and which caused the clash.
- **Docs:** README's "Several projects at once" and the one-app aliases, `TESTING.md`'s Running tests, AGENTS.md's Commands.

**Added here: `pnpm ports assign`, a step for every new project.** `pnpm ports` only sees what is listening right now, so two stopped projects both sit on the defaults (this template and Jig & Kerf did). Worse, `pnpm dev` leaves `DB_PORT` alone, and on one machine a native PostgreSQL 16 held 5432: the API connected to it, to an old `appdb` with one migration applied, so `/health` passed and every signed-in request answered 500. `assign` gives a project a block of seven ports at 20000 + 10 × a number from 0 to 999 hashed from its folder name (`projectBlock`, `blockPorts`, `portMoves`): no registry, the same block every time, and well away from the defaults. If another program is on a port in the block, it takes the next block. It's a step in `/new-project`, `DEPLOYMENTS.md`'s setup and the README's quickstart. Hashing can pick the same block for two projects (one pair in a thousand); the `pnpm dev` check is what catches that.

**Verified there:**
- With 5174 held by another project, the full E2E suite passed on 5175.
- With 5173 held by a dummy server, `pnpm dev` moved web to 5177 (skipping two other held ports) and rewrote `CORS_ORIGIN`. The proxy reached the API, and the API allowed the new origin.
- A second `pnpm ports` changes nothing, and the project's own Postgres on 5434 stayed put.
- An `ADMIN_PORT` override is honoured.
- lint, typecheck, knip and every test pass.

**Verified here:** this template went from 3000/5173/3001 on the native Postgres to 21570–21576 on its own Postgres 18 container. The same signed-in `GET /api/me` answered 500 before and 200 after. A second `assign` changes nothing. With 21571 held it took the next block, and went back once released, leaving `.env` byte-identical. `pnpm dev` served both sites through their proxies with the ports overridden, and the API refused the old 5173 origin. The full E2E suite passed on 21574–21576 (8 of 8, signed in through Clerk).

**Fixed in the copy:** two `env.test.ts` tests and one in `members.test.ts` asserted port 5173 or 3001, but `@repo/env` loads the developer's `.env`, so they failed as soon as a project set `WEB_PORT`. Jig & Kerf has the same tests and would fail the same way after `assign`; it passes today only because `WEB_PORT` is unset there.

**Tasks** (one commit): copy `lib/env/src/ports.ts` and its test, `scripts/ports.ts`, and the changes to `lib/env` (`index.ts`, its test, `package.json`), both Vite configs and `package.json`s, `e2e/playwright.config.ts` and `package.json`, `docker-compose.yaml`, `.env.example`, root `package.json` (`ports` and the three `<app>:dev` aliases), README, `TESTING.md` and AGENTS.md, then run `pnpm install`. **Tests:** `ports.test.ts` and the env defaults test, each shown red there; the E2E suite under a held port.

**Open.**
- The owner check uses `lsof`, so on Windows a project's own running servers look like another program's and get moved. That's harmless but noisy.
- One run in Jig & Kerf had the invitation E2E test fail on Back, waiting for "Discard unsaved changes?". It passed alone three times and in the next two full runs. The test is flaky under parallel load, which `TESTING.md` counts as a bug to fix, separate from this item.

---

## Phase S — From Trust XP's security and cost work (2026-11-10)

A review of Trust XP's changes from 2026-10-22 to 2026-11-10 (Plans 53–58). Six defects it found
were also the template's, and are fixed (Session Log, 2026-11-10). These are the rest that every
project should have; what only some projects need went to `CAPABILITIES.md`.

### S.1 `[ ]` Sites: hashed assets cached for a year, and a missing one a real 404
**Problem:** both `vercel.json`s rewrite every path but `/api/` to `index.html` and set no
`Cache-Control`. Checked on `web.template.erikcr.com`: a hashed JS file answers `max-age=0,
must-revalidate`, so every visit revalidates every file, and `/assets/index-DOESNOTEXIST.js`
answers 200 with `index.html`. The rewrite also catches `/.well-known/`.
**Change:** from Trust XP `e5b0b688` and `72284082`: one `routes` list per site, `filesystem` first,
then the rewrite with `check: true` and outside `assets/` and `.well-known/`, then
`public, max-age=31536000, immutable` on `/assets/` in the `hit` phase only, so a 404 never gets
the year-long header. The security headers move into the first route, since Vercel runs `routes`
before `headers` and `rewrites`. Vercel marks `handle` deprecated but has no other way; proven in
Trust XP's production.
**Files:** `artifacts/{web,admin}/vercel.json`, `lib/ci/src/deploy-check.ts` (it already fetches a
chunk: assert both headers), README's "How the vercel.json works".
**Accept:** the deploy check sees `immutable` on a hashed file, a 404 for a missing one, and the
security headers on both and on `index.html`.

### S.2 `[ ]` CI: a third of the minutes
**Problem:** `ci.yml` runs 12 jobs, each billed separately and rounded up to the minute, and every
change runs them four times: its PR, the push to `staging`, the promotion PR and the push to
`main`. Pushes to `claude/**` run them again, alongside the PR. Trust XP's Plan 53 went from 1,347
to 442 billed minutes a week (−67%) with the changes below, most of it from the push skip, and 22
of 23 pushes skipped with none skipped wrongly. Private repos pay for minutes, and a spending
limit reached blocks all CI (Trust XP, 2026-10-28).
**Change**, in this order:
1. Drop `claude/**` from the push trigger: a merge is gated on the PR's run anyway.
2. One "Static checks" job: lint, typecheck, knip, codegen, migration drift and audit, one
   install, each step `if: ${{ !cancelled() }}` so every failure shows.
3. **Skip a push whose tree a passing PR run already tested.** `CI passed` records the tree
   (`tested-tree-<sha>` artifact) once every job it needs has passed, E2E included. A push's first
   job looks for it, and the expensive jobs skip when it's there; `CI passed` accepts `skipped`
   only then, and only for those jobs. `tests-with-code` and `promotion-source` never skip.
   Identical trees are identical code, workflow included; a PR merged onto a moved `staging` gets
   a new tree and a full run. A failed lookup or an expired artifact runs everything. Accept only
   artifacts from this repository (`head_repository_id`), since a fork's run can upload one.
4. **Skip docs-only changes:** only `docs/**` and root `*.md`, never `AGENTS.md`, `CLAUDE.md`,
   `.agents/` or `.claude/`, compared with `--no-renames` so code moved into `docs/` still runs. As
   `lib/ci/src/docs-only.ts` with a test, like `tests-with-code`.

**Added 2026-12-09** (Phase M's review: Trust XP's Plans 53 D2 and 61, its audit's A26 and A28):
- **Step 2 goes further.** Today E2E waits for Build (`ci.yml:136`), and Build waits for every
  check (`ci.yml:122`), though E2E builds its own sites (`e2e/playwright.config.ts:27`). E2E needs
  no other job, so it runs beside Test. Static checks build the bundles with `vite build`, without
  the second `tsc -b` that the sites' `build` scripts run after Typecheck, and the Build job goes.
  Estimated: E2E's result about 2 minutes sooner. Trust XP `dc28b903`: a 7.2-minute median PR run,
  down from 9.5–15.
- **Step 3 covers PRs too.** The lookup runs on every event, so a promotion PR, whose tree is
  `staging`'s, skips what `staging`'s PR passed. Trust XP's promotions went from about 13 minutes
  to under 20 seconds (`23e93b13`).
- **Step 3 trusts only a run that passed.** A PR run uses the PR's own `ci.yml`, so any branch can
  upload an artifact with that name. Find the artifact through the run that made it, and accept it
  only from this workflow, on this repository, in a run whose `CI passed` succeeded.
- **Step 4 protects every file agents load.** A nested `.claude/` or `.agents/`,
  `CLAUDE.local.md`, and any capitalisation of these names count as code, not docs (macOS doesn't
  tell `claude.md` from `CLAUDE.md`). A docs-only push skips only when the branch's last run
  passed, so a red branch stays red.
- **Step 5, not yet:** a test job runs only when the PR touches its packages or what they depend
  on, from the PR's own `--no-renames` diff (Trust XP's `affected-jobs.sh` and `test-jobs.json`,
  `a1be66a8`). A guard test fails when a test reads another package's file without declaring it
  (`978b4141`), and any failure in the detection runs everything. The template's test job takes
  2:13; it's worth building once a project's takes about 5 minutes.

**Files:** `.github/workflows/ci.yml`, `lib/ci/src/`, `docs/DEPLOYMENTS.md` (the push run may now
skip; Railway's "Wait for CI" still sees `CI passed`).
**Accept:** on a scratch repo, as P.3 was: a PR with a lint error fails; a docs-only PR skips; a
docs and code PR runs everything; a promotion runs and deploys; a push after a passing PR skips
and still deploys.

### S.3 `[ ]` `.gitignore`: Claude Code's worktrees and local settings
**Problem:** Claude Code puts session worktrees in `.claude/worktrees/`. Unignored, the main
checkout sees each as an untracked repository (`git add -A` embeds it) and Biome (`"**"`) scans
it. `.claude/settings.local.json` is ignored only by a personal global gitignore.
**Change:** `/.claude/worktrees/` (anchored: unanchored, knip run inside a worktree fails, as
Trust XP's `65dd7c0a` found) and `.claude/settings.local.json`.
**Files:** `.gitignore`. **Accept:** `git check-ignore` on both, with no global gitignore.

### S.4 `[ ]` The org switcher is links
**Problem:** with two orgs or more, `OrgHomePage.tsx` shows a `<select>` that navigates on change.
It can't open another org in a new tab, which is what A.1's org-in-the-address was for, it
replaces the page's `<h1>`, and a select that navigates on change fails WCAG 3.2.2 (On Input).
**Change:** a menu of `<Link>`s, like `AccountMenu`, beside the heading (Trust XP `dda471b2`).
**Files:** `artifacts/web/src/pages/OrgHomePage.tsx`, a component test, the E2E org switch.
**Accept:** each org is a link to `/o/<handle>`; the heading stays; axe passes.

### S.5 `[ ]` Security checks that run by themselves
**Problem:** nothing scans for committed secrets, checks the workflows, or fuzzes the API.
`/provision-github` notes that private repos get no secret scanning. Trust XP's tool trial (Plan 56):
Schemathesis gave the best return of anything tried, 10 real 500s, a 30-second stall and 19 inputs
wrongly accepted, in seconds.
**Change:**
- Schemathesis against the E2E server's API in CI: fail on a 5xx, report the rest.
- gitleaks in the pre-commit hook and CI.
- zizmor on workflow changes, and `persist-credentials: false` on every checkout.
- pnpm's `trustPolicy: no-downgrade`, `blockExoticSubdeps` and `strictDepBuilds`, after
  confirming a clean frozen install.
- **Added 2026-12-09, check first** (Trust XP audit A27, unverified in either repo):
  `deploy-sites.yml` (the four deploy hooks) and `deploy-check.yml` (the bypass secrets) start on
  every `deployment_status` event, Vercel's previews included. If GitHub runs the workflow file
  from the deployed commit, a pushed branch with a preview runs its own copy, `if:` included, with
  those secrets. If it does, move them into `production` and `staging` GitHub environments that
  only their branches can use.
**Files:** `.github/workflows/ci.yml`, the git hooks, `pnpm-workspace.yaml`, `docs/TESTING.md`.
**Accept:** each check fails on a planted problem (a fake key, a 500 route, an unpinned action).

### S.6 `[ ]` What agents may do, enforced rather than asked
**Problem:** AGENTS.md says agents don't change deployed infrastructure or print secrets, and
that's the only control. Trust XP's Plan 44 (a Railway security incident) and Plan 56 G8 found
agents holding production keys, and `railway variables` printing every secret.
**Change:** a committed `.claude/settings.json` with `ask` or `deny` rules for reading secret
values (`railway variables`, `.env`), `railway config apply`,
`railway ssh` and database shells; `/provision-railway` marks secrets sealed where Railway allows.
**Files:** `.claude/settings.json`, `provision-railway` skill, AGENTS.md (one line, if it fits).
**Accept:** each rule prompts or refuses in a session; ordinary work isn't interrupted.

### S.7 `[ ]` Email outside production says so
**Problem:** staging sends from the same address and name as production, so its emails look real,
and can reach real people if real addresses are in staging's data. Only the `environment` tag
differs, which nobody reading the email sees.
**Change:** a `[Staging]` prefix on the sender's name outside production; an optional `replyTo` on
`Email` (an invitation's goes to the inviter); and a staging allow-list of recipient domains, where
other addresses are only logged (Trust XP Plans 56 G15 and 58).
**Added 2026-12-09** (Trust XP audit A41): an org's name reaches the subject (`Join ${orgName}`,
`routes/members.ts:379`), and `oneLine` (`lib/email.ts:89`) only folds whitespace. Strip format
and control characters (`\p{Cf}`, `\p{Cc}`) from names that reach email: U+202E reverses the text
after it.
**Files:** `lib/email.ts`, `@repo/env`, `email.test.ts`, `.env.example`.
**Accept:** tests for each; production's sender unchanged.

### S.8 `[ ]` A security baseline every project starts with
**Problem:** `DEPLOYMENTS.md` says to rotate a leaked secret and nothing more. There's no incident
process, no list of what each secret allows, and nothing on email or DNS security, which matter
most to a product whose main action is "click the link in this email" (Trust XP Plan 56 G11, G12).
**Change:**
- `docs/SECURITY.md`, pre-filled: what the template already does, scored against MVSP v3.0
  (re-scored yearly); each secret, what its leak allows, and how to rotate it (create, deploy,
  then revoke the old one); reviewing logs before they expire; the 72-hour notice customers expect;
  fix times by severity; a promises table (what the site and contracts say about deletion,
  cookies, second factors, reviews), checked each release.
- `/provision-railway` and `/provision-vercel`: DMARC at `p=none` with reports to a shared mailbox,
  then `quarantine`; CAA records listing every issuer in use; no wildcard DNS records; remove
  subdomains that point at nothing.
- A `security.txt` and a short `SECURITY.md` at the root, with scope and safe harbour.
- **Added 2026-12-09: accounts, before anything is created** (Trust XP Plan 64). Trust XP is moving
  every service out of personal accounts and shared teams, which costs seats and means redoing
  deploy hooks, bypass secrets and preview origins. A first step in `DEPLOYMENTS.md`'s "Setting up
  a new project":
  - each service in an account that holds only this project, owned by a project address, with a
    second admin, both using 2FA;
  - vendor mail (billing, alerts, security notices) goes to an owner's address, never `support@`;
  - staff grants and alert addresses are project addresses, not personal ones.

  `docs/SERVICES.md`, filled in by the provisioning skills, says what each service does, which
  account holds it, and where the code and config use it. Credentials go in a password manager,
  never there.
**Files:** `docs/SECURITY.md`, `docs/SERVICES.md`, `SECURITY.md`, `DEPLOYMENTS.md`, the
provisioning skills, `new-project` (the promises table). **Accept:** a project made from the
template has each, filled in by the skills.

### S.9 `[ ]` Smaller API items
- **Clerk calls have no timeout** (`identity.ts`), and a Clerk outage answers 401, as if signed
  out. Time them out and answer 503.
- **Unhandled rejections behave differently with and without Sentry:** Sentry's
  `onUnhandledRejectionIntegration` defaults to `warn`, so with `SENTRY_DSN` set the process keeps
  running, and without it Node exits. Choose one (Sentry's `strict`, or our own fatal log and exit).
- **The invitation link sits in `pgboss.job` for 7 days** (pg-boss keeps completed jobs that long),
  while `org_invitations` keeps only its hash. Accepting also needs the invited, verified email,
  so the risk is low; delete the job's data once sent, or shorten its retention.
- **Added 2026-12-09** (Trust XP audit A40): **webhooks share the API's rate limiter** (`app.ts:97`
  skips only `/health`). A large send's delivery events, from a few Resend addresses, can be
  refused and retried, which delays the bounce handling. Skip the limiter for `/api/webhooks/`,
  whose requests are signed.
- **Added 2026-12-09** (A5): **Resend's webhook accepts unsigned events whenever `NODE_ENV` isn't
  `production`** (`routes/webhooks.ts:62`). Refuse them whenever `RAILWAY_ENVIRONMENT_NAME` is set
  too, so no deployed environment accepts them.
**Files:** `lib/identity.ts`, `lib/error-tracker.ts`, `jobs/`, `app.ts`, `routes/webhooks.ts`.
**Accept:** a test for each.

### S.10 `[ ]` Agent process: a session's scope, and a review on every PR
- **A `session-charter` skill** (Trust XP `e672cc76`, `20483204`): each session has one kind of
  work and one outcome, says when it drifts, and hands off with a ready prompt; parallel sessions
  each use their own worktree. Without Trust XP's own steps. AGENTS.md has 318 bytes left, so at
  most a one-line pointer.
- **A Claude review on every PR into `staging`**, comment-only, as an optional `/provision-github`
  step, plus one after any change to auth or billing (Trust XP Plan 56 D7). The `security-review`
  skill exists; nothing runs it.
- **Not taken:** Trust XP's batched PRs (2dd0b516, cbe59abd). The template promotes small and
  often, and S.2 makes small PRs cheap. `DEPLOYMENTS.md` gains one line instead: every push to an
  open PR is a full CI run, so push when the PR is ready.

---

## Phase M — From Trust XP's phone, CI and audit work (2026-12-09)

A review of Trust XP's changes from 2026-11-11 to 2026-12-09: Plans 59–67, which cover its second
security audit, settings and layout on phones, a faster CI, and tracking work in GitHub Issues.
Three of its findings were also the template's, and open PRs already fix them:
- #8: a staff email granted again goes back to the account it was linked to (A12);
- #9: the query cache survives a sign-out in the same tab (A30);
- #10: `freeHandle` runs one query per taken handle (A37).

Findings that change an item not yet built are written into that item, each marked "Added
2026-12-09": S.2, S.5, S.7, S.8 and S.9. The new items are below. What only some projects need
went to `CAPABILITIES.md`.

### M.1 `[ ]` Fields are 16 px on phones
**Problem:** iOS Safari zooms in on a focused field whose text is under 16 px, and leaves the
page zoomed. Both apps' fields are `text-sm`, 14 px (`artifacts/web/src/components/ui.tsx:60`), and
admin's org search is `text-xs` (`artifacts/admin/src/pages/DashboardPage.tsx:146`).
**Change:** from Trust XP `f6e90c31`. Add one unlayered rule to each app's `index.css`, so it beats
Tailwind's utilities:

```css
@media (width < 48rem), (pointer: coarse) {
  input, textarea, select { font-size: 16px; line-height: 1.25rem; }
}
```

Desktop sizes don't change, and fields keep their height. Check Clerk's own fields (sign-in,
Profile, Security) and, if they're smaller, set them through `appearance`. `UI.md` gains a rule:
a field never sets its own font size.
**Files:** `artifacts/{web,admin}/src/index.css`, `docs/UI.md`.
**Accept:** at 375 px every field's computed font size is 16 px (M.2's run asserts it); at
1280 px nothing changes.

### M.2 `[ ]` Every page checked at phone width
**Problem:** E2E runs on Desktop Chrome only (`e2e/playwright.config.ts:44,48`), and its layout
checks (no scrollbar, no layout shift) look at the desktop page. Nothing would notice a page wider
than a phone, or content cut off by an `overflow-hidden` ancestor. Admin's org table in its card is
a likely first case.
**Change:** from Trust XP `e61afc9e`. Copy `findLayoutProblems()`
(`artifacts/platform/src/test/layout.ts`, about 160 lines, no dependencies). It reports a page
wider than its viewport, controls or text cut off by an ancestor that clips them, content running
out of its box, and SVG text under 10 px, ignoring whatever is inert behind a modal.
- In the template it goes in `e2e/tests/fixtures.ts` as `expectFits(page)`, beside
  `expectAccessible`.
- Each page runs at 375 and 1280 px, with settings open at both.
- Trust XP runs it in a Vitest browser project. The template's Playwright E2E needs no second
  runner.
- Tests assert "no problems", never a width.

`UI.md` gains "Checking a change":
- screenshots at 375 and 1280 px on the PR;
- anything at the screen's edges, the keyboard or scrolling checked on a real iPhone through the
  PR's preview (M.4), since Chromium has neither safe areas nor the iOS keyboard;
- touch targets at least 44 px on a phone.
**Files:** `e2e/tests/fixtures.ts`, `e2e/tests/{web,admin}.spec.ts`, `docs/UI.md`,
`docs/TESTING.md` (each page fits at 375 px).
**Accept:** shown red by an element wider than 375 px, and by text clipped inside an
`overflow-hidden` box.

### M.3 `[ ]` Settings fill the screen below 1024 px, and margins fit a phone
**Problem:** from `md` (768 px) the settings dialog is a centred window, with its 224 px list
beside the section. At 768 px that leaves the section about 480 px, while `UI.md:84` says it's
"about 750 px wide". And `--spacing-page-x` is 2rem at every width (`artifacts/web/src/index.css:41`,
admin's `:40`): 64 px of a 375 px screen.
**Change:** from Trust XP `9d462237` and `dc2652b1`.
- The dialog's `md:` classes become `lg:` (`SettingsDialog.tsx:110,122,166,182,193,199`). Below
  1024 px it fills the screen and shows the list first, as it does on a phone today.
- `UI.md:84` gives the narrowest a section gets beside the list: about 670 px, at 1024.
- `--spacing-page-x` is 1rem below `sm`, in a `@media` block on `:root` as dark mode does it. Both
  apps, so headers and pages stay aligned.
- The settings list's items are 44 px tall on touch screens.
**Files:** `artifacts/web/src/settings/SettingsDialog.tsx`, `artifacts/{web,admin}/src/index.css`,
`docs/UI.md`; the dialog's E2E at 768 px.
**Accept:** at 768 px settings fill the screen; M.2's check passes at 375 px.

### M.4 `[ ]` PR previews reach the staging API
**Problem:** `DEPLOYMENTS.md:163`: previews have no API. `CORS_ORIGIN` lists exact origins, and
so does Clerk's `authorizedParties` (`lib/identity.ts:60`). So a change can't be tried on a phone,
or shown to anyone, until it's on `staging`.
**Change:** from Trust XP `684d942e`.
- A `CORS_ORIGIN` entry may hold a `*`. It matches one run of lowercase letters and digits (a
  preview's hash), never a hyphen or a dot, so another Vercel team whose name ends like ours can't
  match.
- `cors` takes the patterns as RegExps.
- `identity.ts` drops `authorizedParties` and checks the token's `azp` against the same matcher. A
  token without `azp` passes, as it does with Clerk.
- `/provision-vercel` gives Preview the staging API's `VITE_API_URL` and the staging Clerk key, and
  adds `https://<project>-*-<team>.vercel.app` to staging's `CORS_ORIGIN`.
- Previews stay behind Vercel's login. The `-git-<branch>-` address isn't covered.
**Files:** `lib/env/src/index.ts`, `.env.example`, `artifacts/api-server/src/app.ts`,
`lib/identity.ts`, `provision-vercel`, `DEPLOYMENTS.md`.
**Tests:** the matcher (a preview matches; another team, a dot or a hyphen doesn't); a token whose
`azp` is another site is refused.
**Accept:** a preview signs in and lists records from staging.

### M.5 `[ ]` A writing style guide
**Problem:** `UI.md` says how pages behave, not how they're worded, so each project and each agent
words things its own way. Trust XP wrote its guide (`docs/reference/i18n.md` §8b, 2026-12-07)
after a pass over every English string found title case, "1 pulses", and one promise given as
different figures in different places (`fcedc3f7`, `5c97ed51`, `d9b96c78`, `c9888a33`).
**Change:** a "Writing" section in `UI.md`, the generic part of Trust XP's guide:
- **Case:** sentence case for titles, headings, buttons, tabs, labels and email subjects. Capitals
  only for names.
- **Numbers:**
  - numerals for counts and measures;
  - a singular for 1 ("1 member"), and zero takes the plural;
  - units as words ("minutes", not "min");
  - one figure everywhere for what the product promises in several places, from code where it can
    be;
  - dates and numbers come from the formatter, never typed into a string.
- **Voice:**
  - "you" for the reader, and "we" only for something the product did;
  - plain words, short sentences, active voice;
  - an error says what happened and what to do, without blaming the reader;
  - no exclamation marks, and no sales words.
- **Punctuation:** "…" (one character) for work in progress and for fields that invite typing. Full
  stops end sentences, even one standing alone, and nothing else: not buttons, labels or headings.
- **Length:** a button is a verb and its object, one to three words; navigation and tabs one or
  two.
- `new-project` asks for US or UK spelling and records it in `PROJECT.md`. Only copy follows it:
  code and API fields keep theirs.
**Files:** `docs/UI.md`, the `new-project` skill, and both apps' copy where it breaks a rule.
**Accept:** every string in both apps follows it, checked once by hand.

### M.6 `[ ]` Tracking work in GitHub Issues (revisit in January 2027)
**Problem:** Trust XP's Plan 67 found its plan files hard to follow:
- 18 files and about 3,300 lines, each mixing context, decisions, backlogs and tasks;
- a hand-kept board that drifted;
- reviewing status meant reading every file, and each planning change cost a commit.

A project made from the template starts with the same `docs/plans/` and board.
**What Trust XP did (2026-12-08):**
- One GitHub Project. A goal issue (label `goal`) holds what the work is for, **Done when** and
  **Decisions**; under it are sub-issues of one commit or one step each.
- An Owner field (each person, and `dev` for agents) replaces the step tags.
- Six statuses: Proposed, Ready, In progress, On staging, Waiting, Done.
- Commits end with `Closes #N`, which closes the issue when the promotion reaches `main`.
- `execute-issues` replaces `execute-plan`, and `scripts/issue-status.sh` sets a Project field.
- Decisions about the system still go into `docs/` in the PR that implements them.
**Why wait:** Trust XP moved on 2026-12-08 and hasn't used it yet. In January, check how it held:
whether statuses stayed current, whether agents took the right item, and what needing `gh`'s
`project` scope costs.
**If adopted:**
- `/provision-github` creates the Project, its fields and labels;
- `issue-status.sh` reads the owner and project from the repo;
- `new-project` writes the first goal instead of a plan;
- the board leaves `docs/README.md`, and `AGENTS.md`'s "Start of a session" and `execute-plan`
  change.
**Now, either way:** the board's `(deferred)` status goes. Work that waits for an outside event
sits in a "Waits for <event>" list in the live plan it belongs to (Trust XP, 2026-12-07), rather
than in a plan of its own that nobody reads.

---

## Session Log

| Date | Items completed | Notes |
|------|-----------------|-------|
| 2026-06-10 | Plan created; 0.1, 0.2, 0.3 | orgId required on list; README quickstart; seed was entirely broken (CJS top-level await + missing root deps) — now fixed and idempotent |
| 2026-10-18 | Plan revised | Added Phase P (merge/promotion) and Phase U (upgrades) from the reference-app comparison; routing → TanStack Router; folded its patterns into 0.4, 1.1, 1.4, 2.2–2.9 |
| 2026-10-18 | P.1–P.5 | Hooks, CI gate + Promotion source, `/provision-github` (verified on a scratch repo), staging in provisioning commands (not verified live), `docs/DEPLOYMENTS.md`. Template repo itself doesn't use the process |
| 2026-10-18 | U.1–U.3 | Full toolchain upgrade (see U.1); Renovate. The flaky api-server test seen once under Orval 8 didn't recur in later runs |
| 2026-10-18 | 0.4, 1.2–1.5 | Health split, routing, CRUD + pagination, real worker, graceful shutdown. Found: Railway draining defaults to 0s (SIGKILL), config-as-code deprecated (P.7) |
| 2026-10-18 | 2.1, 2.2, 2.3, 2.5, 2.6 | Typed env, validate()/sendValidated(), pino-http + request ids, helmet/rate limit/trust proxy. Fixed: 500s leaked err.message; API tests' PGlite cold start could exceed vitest's 5s timeout under load (the earlier flake) |
| 2026-10-18 | 2.9 (decided: out), 3.1–3.6 | API reference at /docs, full-stack E2E, VITE_API_URL validation, AGENTS.md + skills, docs/template + plan board. CI's coverage floor caught untested env additions |
| 2026-10-19 | 1.1 (auth, tasks 1–6) | Reviewed the reference app's access design and took its general core; Clerk + own grant tables + permission policy + server-side org + route-access test; web workspace and staff-only admin; E2E through real Clerk in CI. Found: Clerk load failure broke public API calls; admin /health proxy; Vercel preview env needs an explicit branch arg |
| 2026-10-19 | P.6, T.1–T.6 | Deploy sequencing (CI → migrations → API → sites), live-verified twice; Railway leaves a setting removed from railway.ts in place (clear with its empty value). Testing framework: TESTING.md, workflows, `testing` skill, Tests-with-code CI check, post-deploy check. Ratchet found floors 10–20 points under actual; proving tests red found two that passed without the code they covered. First CI run of T: `lib/env`'s coverage depended on the machine having a `.env` (ratcheted locally to 100%, 97.7% in CI); `loadEnvFiles()` is now tested against temp dirs |
| 2026-10-20 | O.1–O.3, O.5–O.7 | Sentry (API-only, request data off), backups runbook, CSP + headers, axe in E2E (found contrast failures on every page), dependency audit, report upload. Found: Sentry's bundle broke the API build (now caught by `node --check`); Sentry 11 collects request bodies by default |
| 2026-10-20 | Final QA + alignment | Phase O verified live (deploy checks pass with headers + CSP; live sites load Clerk with no CSP violations). Found: a project made from the template would run the deploy check against the *template's* sites and pass (now fails until `DEPLOY_REPO` names the repo); `/provision-vercel`'s deploy-targets PR and `/new-project`'s brand-color PR would both fail Tests-with-code (deploy-targets excluded as data; new-project's PR carries the opt-out line); `/new-project` never committed its brand-color edits. `ARCHITECTURE.md` rewritten (still described TEXT org ids and `createApp(db)`); README gets a "start a project" path; skill descriptions match what they do |
| 2026-10-20 | End-to-end run on a scratch project | `erikcr/template-scratch` taken through all three provisioning skills, `/new-project`, a feature PR with a migration, and a promotion; then deleted. Worked as documented: hooks, rulesets, Tests-with-code (failed the feature until its tests were added; accepted the brand-color opt-out and the deploy-targets data file), Promotion source (blocked a feature branch into `main`), backups, deploy order (CI → migration → API → sites → check) on staging and production, staging checks through the bypass secrets, live sites clean. Found, in `/provision-vercel`: the first deploy hung (Root Directory was a dashboard step *after* it; now set by `vercel api` first, and first deploys go through the hooks); `vercel git connect` needs the repo URL from the app folder; `vercel link` leaves an app `.gitignore`; **CLI-created projects don't report deployments to GitHub, so the deploy check never ran** (now enabled in step 5, with a DEPLOYMENTS row); bypass secrets and settings checks now CLI, not dashboard. `/provision-railway` uses `--environment` for staging. Not template issues: a Railway build pause delayed the run; `railway.ts` pins no region (the workspace default applies) |
| 2026-10-21 | O.8 | Email (Resend) and the Resend and Clerk webhooks, from the reference app's recent email fixes. Every new test shown red against a broken version of its behaviour; one (the signature version check) passed broken at first and was rewritten |
| 2026-10-22 | Review fixes | A review found, and this fixed (each test shown red first): crafted pagination cursors answered 500 (ids that aren't uuids, dates Postgres rejects); the error handler passed through any error's `status`, so Clerk's 429/401 reached users as our 4xx and never reached Sentry (now only `expose`d errors keep theirs); every non-staff request to `/api/admin` called Clerk's API (now only while a grant awaits linking); `/health` queried the DB on every unthrottled call (now one shared, single-flight check); no statement timeout (now 30s; migrations use their own client without it, verified on Postgres 18 in Docker); the image ran as root (now `node`, verified migrate + serve); `NODE_ENV=test` on Railway now fails at startup; example names capped at 100. Still open from the review: `users.email`/`name` never sync from Clerk (`user.updated`), unverified accounts call Clerk on every request, `Cache-Control: no-store` on API responses, a staff second-factor max age, org deletion/leaving, `security.txt` |
| 2026-10-22 | Review follow-ups | The rest of the review's open items, decided with Erik: `Cache-Control: no-store` on every API response; staff second factors count for 12 hours (the admin app's sign-in-again screen handles the rest); an account without a verified email is checked with Clerk at most once per 30s; `users.email`/`name` stored at first sign-in and kept current by Clerk's `user.updated` webhook (the webhook must subscribe to it; `/provision-railway` says so); `security.txt` from `VITE_SECURITY_CONTACT` (unset: none, as on the template's own sites); deleting the current org (org_admin, name repeated) and leaving it (never the last org_admin), API + web + E2E. The org row lock on leaving can't be shown by PGlite, which runs one transaction at a time: on Postgres 18, two admins leaving at once stranded 99/100 orgs without it, 0/100 with it. `tenancy-schema` now requires `ON DELETE CASCADE`. Found and fixed: `admin.test.ts` was flaky (two orgs created in the same millisecond tie on `created_at` and order by random id; 1 in 10 coverage runs). Still open: invitations and member management (1.6) |
| 2026-10-22 | 1.6 | Invitations and member management (see 1.6). Found while proving tests red: the new members and invitations list tests had the same-millisecond tie as `admin.test.ts` (fixed before commit). The template's own production needs `WEB_URL=https://web.template.erikcr.com` on Railway before invitations work there |
| 2026-10-22 | Security review | A security review (`security-review` skill) found one exploitable issue: anyone signed in could create an org, name it with phishing text, and invite any address, so our domain emailed that text with only the per-IP rate limit in the way. Fixed: at most 50 invitations per person a day across their orgs, counted on `users` (`invitations_sent`, `invitations_window_start`) rather than from `org_invitations`, so revoking them or deleting the org gives none back; 429 `invitation_limit`. Each test shown red three ways (no cap, a day that never ends, nothing counted). Also fixed (the review's one item to verify): accepting an invitation trusted `users.email`, only as current as Clerk's last `user.updated` webhook, so an address someone gave up (and someone else then claimed) still let them accept invitations to it. Accepting now checks the current verified email with Clerk (`req.identity.profile()`, attached by `signedIn`/`requireOrg`) and brings the row up to date; shown red three ways |
| 2026-10-22 | `security-review` skill | Sentry's `security-review` skill (`getsentry/skills`, CC BY-SA; `skills-lock.json` records the source) is now one of the template's skills, trimmed to this stack: the Python guide dropped, and SKILL.md no longer points to the Go, Rust, Java, Kubernetes, Terraform, CI/CD and cloud guides, which never came with it. Updating it through the skills tool brings the original back |
| 2026-10-23 | Settings dialog | Settings now open as a dialog over whatever page is open, as in Claude and Slack, rather than as pages (`docs/UI.md`, after Trust XP's Plan 48). `?settings=<section>` on any route opens it; the account menu has Settings, and Clerk's own "Manage account" is hidden because Clerk's `<UserProfile>` is the Profile section. Sections are Workspace (Organization: leave or delete; Members: roles and invitations, formerly the `/app/members` page) and You (Profile). An invitation typed but not sent asks before the dialog closes. The rule for which features get a page and which go in settings is in AGENTS.md, `new-feature`, `new-project` and TESTING.md's required-tests table. Every new test was shown red by breaking its behaviour; E2E covers the account menu, a section's own address, and Clerk's pages inside the dialog. Not changed: the admin app's placeholder `/settings` page |
| 2026-10-23 | Settings dialog follow-ups | A review of the settings dialog against current practice. Built: (1) unsaved changes are now held by a router blocker, so Back and links elsewhere ask too, and leaving the site gets the browser's prompt (E2E, since tests' memory history has neither); (2) `Confirmation`, an inline status for what an explicit action did ("Invitation sent to …"); (3) an E2E check that Clerk's own menus work inside the dialog, shown red by stacking the dialog over them; (5) ⌘, / Ctrl+, opens settings. Each new test shown red. Escape inside Clerk's menu never reaches the dialog, so that check passes with or without its guard. Listed for when they're needed, not built: preferences that save as they change, search in settings, a side panel for a record's details, a command palette (`docs/CAPABILITIES.md`) |
| 2026-10-23 | Trust XP review | From Trust XP's new docs (Plan 48 Phase 4, Plans 49–52, `platform-ui.md`). Built: the settings group is named after the org, so nobody changes the wrong org's settings (shown red); a settings section is a container (`@md:`), since the dialog is narrower than the window. `docs/UI.md` gains a second test ("what is it about?") and the layers model, "the address is the state", with its history rule. Six entries added to `CAPABILITIES.md`: a row's "…" menu, one explicit save for a group of fields, a small dialog for short creation forms (the template's "New organization" already fits), an attention queue, a hosted demo, and choosing where someone lands after sign-in. The org in the address is proposed as A.1. Checked and not needed: one org per tab (the template keeps the org in page memory, so tabs don't mix) and naming the avatar button (Clerk's is "Open user menu"). Two notes for Trust XP: the template's router blocker fixes Plan 48's Back limit, and Plan 51's "switching section adds history" contradicts Plan 48's replace |
| 2026-10-23 | AGENTS.md trim; marketplace notes | AGENTS.md from 12,287 to 11,459 bytes, keeping every rule nothing else would catch. The test-helper details (already in `docs/TESTING.md` and the `testing` skill), the database, codegen and grant commands (named in their sections, or now in DEPLOYMENTS.md's new "Granting access by hand"), and the order of the setup skills (in DEPLOYMENTS.md's setup) now live in those places. Its intro now says what belongs in it. Admin's placeholder `/settings` page removed, and its crash screen tested. A.1's handle decisions recorded (chosen, readable, fixed for now), with reserved words kept free for a future public area. ARCHITECTURE.md gains "What the template assumes" (orgs are private), and CAPABILITIES.md a Structure part: public org profiles, reading across orgs, people without an org and data a person owns, and pages search engines can read |
| 2026-10-24 | A.1 | The org is in the address, `/o/<handle>`, in five commits on `feat/org-in-address`. Schema: `orgs.handle`, unique and nullable, with migration 0006 backfilling existing orgs from their names, in SQL that matches the API's `handleFromName()` (a test checks the two agree). API: `OrgMembership.handle`; `POST /orgs` takes an optional handle (400 for the rules or a reserved word, 409 `handle_taken`), making one from the name when a client from before handles sends none; `GET /orgs/handle-available` checks it as typed, covered by the global rate limiter rather than one of its own. Web: the `/o/$org` layout makes the org on screen the one requests are for, in memory per tab; `/app` is home (last org, else first, else the create form); settings over a page outside an org show only "You"; the create form has a handle field, prefilled and checked as typed. URLs match handles whatever their case. E2E shown red by taking the request's org from storage again: a second tab then lists the other org's record. Follow-up A.2 makes handles `NOT NULL`. Commits went on a branch: auto mode wouldn't allow `--no-verify` past the hook guarding `main` |
| 2026-10-24 | A.2 | `orgs.handle` is `NOT NULL` (migration 0007), after a backfill like 0006's for any org the previous API created during A.1's deploy. Shown red twice: without the backfill the migration fails on the null, and without `NOT NULL` an insert without a handle succeeds. The API's create route no longer re-adds the handle to the row it returns, now that the type says it's there. A.1 also needed a `body-parser` 2.4.0 lockfile bump (GHSA-27r3-jxmh-p828, published while it was in CI) before it could deploy |
| 2026-10-24 | Docs alignment | A last pass after A.1 and A.2. The `new-feature` skill's worked example is now `OrgHomePage.tsx`, and it and `UI.md`'s place layer say an org's pages are children of `orgRoute`, at `/o/$org/<place>`, reading the org with `useOrgOnScreen()`. `CAPABILITIES.md`'s "where someone lands" notes that `/app` already does it for one kind of person. Every file path the docs and skills name was checked: the only ones missing are made later (`docs/PROJECT.md`), belong to Trust XP, or are placeholders. Open: O.4 (deferred) |
| 2026-10-27 | Desktop app note | Asked whether the template should support Tauri: not built in, since most projects never need a desktop shell, and sign-in through Clerk inside a webview is a decision each project makes for itself. `CAPABILITIES.md`'s Structure part gains "A desktop app (Tauri)": when it's worth building (native features or a store listing; a PWA covers an icon and a window of its own), and its shape: a shell around `web`, its origins in `CORS_ORIGIN` (which Clerk's `authorizedParties` also reads), signing in through the system browser chosen first, the CSP, and a release workflow of its own |
| 2026-10-27 | Feature switches review | Asked whether to build a flag system or use LaunchDarkly. Trust XP's six switches are environment variables, which is right for a switch per environment; security policy (`MFA_REQUIRED`) stays one. Two gaps: turning a feature on for some orgs or people, and sites reading their own `VITE_*` copy of a switch. The first went to `CAPABILITIES.md` ("Turning a feature on for some orgs or people": our own tables for per-org grants, Railway Feature Flags before LaunchDarkly for rollouts). The second is proposed as F.1 (the API says which features are on, through `/me`), revisiting Phase O's deferral; D1 and D2 open |
| 2026-10-27 | Native shells unsupported | Replaces the "Desktop app note" row above. A Tauri and a Capacitor shell around `web` were tried on an iPad simulator in a project made from the template. Sign-in failed until each shell's URL scheme was allowed as a Clerk redirect, and the session was lost on restart (Clerk keeps it in cookies, which WebKit doesn't store for a custom-scheme page). Clerk has no SDK for either. `CAPABILITIES.md` loses "A desktop app (Tauri)"; `ARCHITECTURE.md` gains "Browsers only, no native shells": unsupported unless the identity provider changes, or a native app uses one of Clerk's native SDKs |
| 2026-10-27 | Native app with Expo | Tested an Expo app with `@clerk/expo` on an iPad simulator in a project made from the template: sign-in, a session that survived restarting the app and the simulator, and the generated hooks calling `/api/me` all worked. It needed the workspace on Expo's React version, a `baseUrl` option on `configureApiClient`, and `identity.ts` checking `azp` itself (native tokens have none). `ARCHITECTURE.md`'s "Browsers only, no native shells" becomes "Web first; a native app is a second codebase"; `CAPABILITIES.md` gains "A native app (Expo)", with the web/admin split for native left open; the `new-project` skill asks early whether a project needs a native app. The code changes stay in projects until one plans a native app |
| 2026-10-27 | Installable web app (PWA) | Asked whether the template should make the sites PWAs by default. No: installable is cheap, but a service worker can keep serving old code after a deploy and offline data needs a sync design, and `admin` doesn't need it. Each project decides per app instead. The `new-project` skill's Section 3 becomes "Browser, installable, or native", recorded one line per app in `PROJECT.md`'s Platforms; `ARCHITECTURE.md`'s "Web first" section lists the three levels; `CAPABILITIES.md` gains "An installable web app (PWA)": online-only installable first (manifest, icons, iOS meta tags), offline as a second step, and the iOS details (Add to Home Screen, separate storage and sign-in, web push, `Permissions-Policy`) |
| 2026-10-27 | White label and custom domains | Asked what a white-label, domain-level version of a multi-tenant app needs. `CAPABILITIES.md` gains "An org under its own brand and domain (white label)" in three levels: the org's brand on our domain, a subdomain of ours (wildcard domain; Clerk needs nothing new), and the customer's own domain (verified `org_domains`, Vercel's domains API, origins and `azp` from the database, Clerk satellite domains with a paid plan and a CNAME per customer, a per-host CSP, Clerk's emails not per org). The domain only chooses the org on screen; grants still decide access. A separate deployment per customer is noted as the alternative |
| 2026-10-27 | Org in the path, not a subdomain | Researched why Slack moved from `<workspace>.slack.com` to `app.slack.com/client/<id>`. Slack published no reason for the URL change; its engineering posts on the 2019 one-client rewrite, its same-origin service worker and Unified Grid point to one origin for an app that holds many workspaces. The white-label entry in `CAPABILITIES.md` gains "Why the org is in the path, not a subdomain", with the sources, when subdomains fit instead, and a redirect-only vanity subdomain |
| 2026-10-27 | Change history | From planning a project's estimate-against-actual tracking: the template has no change history. `CAPABILITIES.md` gains "A change history for org data": baselines kept as immutable versions with original values beside current ones, actuals as append-only ledgers corrected by offsetting entries, and a `change_events` table written in the same transaction through one helper (not a trigger, which loses who and why), with reasons on the changes that matter and no hard deletes for records that matter |
| 2026-10-27 | One product, many ways of working | From planning a project where shops pay crews differently (hourly, per piece, per crew for installs). `ARCHITECTURE.md` gains "One product, many ways of working": facts recorded in one shape for every org, per-org dated rules that interpret them, results someone relied on kept as versions, and only the first customer's rules built until a second org needs another kind |
| 2026-10-27 | Sharing without an account | From planning a project's customer links (estimates approved by people with no account). `CAPABILITIES.md` gains "Sharing with people who have no account": a link per outside person, an `access.sharedLink` rule beside the other three, hashed and revocable tokens, a separate `/api/shared/…` read path whose response types leave internal fields out, a one-time email code before any approval, frozen approved versions, view times, and keeping tokens out of logs and referrers |
| 2026-10-28 | File uploads | From planning a project's job photos and drawings: the template stores no files. `CAPABILITIES.md` gains "File uploads to a private bucket": a private Railway bucket per environment, keys by org and file id that are never overwritten, a `files` table with a visibility per file, uploads straight to the bucket through presigned POSTs checked before they count, short-lived presigned URLs handed out after the record's access checks (shared links too), untrusted types served as downloads, photos resized in the browser (which also strips location), and removal that hides at once and erases after a grace period |
| 2026-10-28 | L.1 proposed | From Jig & Kerf, whose E2E run hit another project's server on 5174. Ports become variables in `.env` with today's defaults (`lib/env/src/ports.ts`), and `pnpm ports` moves any another program holds, rewriting the `localhost` addresses that use them; `pnpm dev`, the per-app `api:dev`/`web:dev`/`admin:dev` aliases and the E2E run check theirs first. Built and verified in that project; copying it here is L.1's one task |
| 2026-10-29 | Staff set up orgs | From Jig & Kerf's plan 02, where shops are billed outside the app. `CAPABILITIES.md` gains "Staff set up each org, with self-serve creation switched off": staff create the org and invite its owner (who can already have an employee record the invitation names), `SELF_SERVE_ORGS` off by default with `POST /api/orgs` answering 404, `/me`'s `canCreateOrg` the one value the sites read, and tests that run with it off. `ARCHITECTURE.md`'s Access points to it, and F.1 notes it as a second instance of its shape |
| 2026-10-30 | Admin and settings fixes | Non-staff saw the dashboard's frame for a second before "Staff access required": the shared query client retried the 403, and the page rendered while it waited. No org data reached them (the API answered 403 each time). The client no longer retries the API's 4xx answers, and the dashboard shows nothing until the API has said the person is staff. Settings: the account menu opens on Profile rather than `?settings=`; Clerk's profile is now the Profile and Security sections with its own navigation hidden. Still one Clerk application: separate staff sign-in is now a `CAPABILITIES.md` entry, for when a project needs it |
| 2026-10-30 | UI basics | Both apps get a small `src/components/` (`Header`, `AccountMenu`, `Page`, `Card`, `Button`, `Field`…) using only theme tokens. Fixed: the header resized when Clerk's button arrived (now a fixed height, and a skeleton in the button's own box); "Loading…" sat against the left edge (every state is in `Page`); Home scrolled by exactly the header's height (`min-h-screen` under a header); admin was uncentered. `AccountMenu` replaces Clerk's `UserButton`, from TrustXP's, with full keyboard use, so axe now checks it too. E2E checks no scrollbar and zero layout shift. The header takes the page's background: with always-visible scrollbars, a raised one stopped short of the reserved gutter. Open: 2 of 23 full E2E runs failed. The one captured sat on "Loading…" at `/app` past the 5-second wait (`/api/me` usually answers in 350 ms); the other's log was lost, and it happened with the new layout test skipped. 12 runs with network logging all passed, so the cause isn't known |
| 2026-10-30 | L.1 | Copied from Jig & Kerf, plus `pnpm ports assign`: each project's own block of ports, hashed from its folder name, as a step in `/new-project`, setup and the quickstart. Found through a 500 on every signed-in request: a native PostgreSQL 16 on 5432 answered in place of the project's container, with a stale `appdb`, while `/health` passed |
| 2026-10-29 | 0.5 and 0.6 proposed | Two defects Jig & Kerf's E2E turned up. 0.5: a staff account's first two requests at once, one refused 403 (fixed there, ready to copy). 0.6: the worker takes one job per queue every 2 seconds, so a burst of emails waits in line; the E2E server's polling is fixed there, production's choice is open |
| 2026-11-10 | Trust XP review; six fixes, two tests | Trust XP's changes since 2026-10-22 reviewed. Fixed, each test shown red: (1) sign-in passed `forceRedirectUrl`, which beats `redirect_url`, so a signed-out invitee lost their invitation (now `fallbackRedirectUrl`; the E2E opens the link signed out, first run in CI since this machine has no Clerk keys); (2) the code Clerk emails to trust a new browser counted as staff's second factor (now also `twoFactorEnabled`); (3) drizzle's failed-query errors put the query's values in logs, Sentry and pg-boss job rows, and a NUL in a request made a 500 at will; (4) the rate limiter keyed on Railway's proxy, not the client (now `X-Real-IP`); (5) a removed, demoted or departed admin's invitations stayed valid (migration 0008 cascades `invited_by`); (6) a database down at startup left the API down after Railway's 3 restarts (startBoss retries for 5 minutes), and Resend had no timeout. New tests: a record is reached only from its own org even by someone in both; every request string has a `maxLength` (found the page cursor unbounded; now 200). Proposed S.1–S.10. Eight entries to `CAPABILITIES.md` (loading pages by route, a searchable dropdown, row-level security, a security event log, other languages, billing, AI, schedules per org), and the demo and handle-rename entries amended |
| 2026-12-09 | Trust XP review 2; Phase M proposed | Trust XP's changes from 2026-11-11 to 2026-12-09 reviewed (Plans 59–67). Three of its audit's findings were also the template's and already have open PRs: #8 (a re-granted staff email), #9 (the cache after sign-out), #10 (`freeHandle`). Proposed M.1–M.6: 16 px fields on phones, every page checked at 375 px, settings full screen below 1024 px with phone margins, PR previews on the staging API, a writing style guide, and GitHub Issues for tracking (revisit in January 2027). Added to S.2 (E2E beside Test with no Build job, promotion PRs skip, the tested-tree artifact trusted only from a passing run, every agent file counted as code, per-package test jobs for later), S.5 (secrets in `deployment_status` workflows, to check), S.7 (control characters in org names), S.8 (accounts and `docs/SERVICES.md`) and S.9 (webhooks off the rate limiter, Resend unsigned events refused on Railway). `CAPABILITIES.md` gains settings as a sheet on phones, staff re-confirming before sensitive actions, suspending an org, our own orgs marked internal, and usage analytics; the PWA and row-level security entries are amended. Not taken: translations, anonymity and scoring, the partner demo, Ask the Book's side panel, the fixed top bar, chart values on tap, a show-password button (Clerk has one), running frontend tests one package at a time |
