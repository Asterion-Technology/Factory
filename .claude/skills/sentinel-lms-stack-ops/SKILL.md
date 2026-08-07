---
name: sentinel-lms-stack-ops
description: >
  Diagnose and fix the nine silent-failure traps in the Sentinel LMS stack
  (D:/REPO/scorm — NestJS + Drizzle + Postgres RLS + Keycloak + a Vite React SPA
  in Docker), and in any Factory project built the same way. Load this BEFORE
  adding a tenant-scoped table, a bus consumer, or a role-guarded endpoint,
  before reporting any server-side fix as verified, and whenever you see:
  row-level security policies that exist and are ENABLED but every row is still
  visible cross-tenant; a query or evaluator that returns zero rows for data you
  can see in psql; HTTP 403 on a role-guarded route with a valid token; "null
  value in column actor_sub"; `nest build` exiting 0 while emitting no
  dist/main.js; "schema already exists" on a generated Drizzle migration; a new
  API route returning 404 although it compiled; an interaction that grades wrong
  no matter the answer; an intermittent 500 on a learner's first write; hotspot
  regions stacking on one another; or role-gated nav vanishing while the API
  still authorizes fine. Applies even when the user only says "RLS isn't
  working", "the token has no roles", "the build produces nothing", "my fix did
  nothing", or "the menu links disappeared".
license: MIT
metadata:
  author: Factory (harvested from the Sentinel LMS P0-P12 build and the authoring/demo work, 2026-08-07)
  version: "2.0"
---

# Sentinel LMS stack — the silent-failure traps

Nine independent traps in this stack fail *quietly*: no exception, no error log,
just wrong data, a missing artifact, or a feature that looks like it works and
doesn't. Traps 1–4 cost multiple diagnosis rounds during the P0–P12 build;
traps 5–7 were found only by driving the real browser after the API-level
checks had all passed; traps 8–9 are the two that make you *believe a fix
worked when it never ran*. Each is a small fix once you know the cause.

**Failure pattern:** silent misbehaviour in RLS tenancy, Keycloak claims, and
the Nest/Drizzle build — each looks like broken application logic but is
actually a platform-configuration default.
**Verified by:** all fixes confirmed against the live compose stack — 4/4
ADM-001 RLS isolation integration tests green; auth matrix returning 401 (no
token) / 403 (wrong role) / 200 (auditor) with real Keycloak password-grant
tokens; `POST /v1/requirements/evaluate` returning `{"evaluated":1}` with the
unit roll-up showing 1/1 current; `dist/main.js` present after a clean build.
For traps 5–7: all eight authorable block types graded and rendered correctly in
Chrome, eight concurrent first-page-views all returning 201, and 120 unit tests
green.

## When to use this

- Before adding **any** tenant-scoped table, bus consumer (`@OnEvent`), or
  role-guarded endpoint in `D:/REPO/scorm`.
- RLS "isn't working" — either leaking across tenants or returning nothing.
- Tokens authenticate but roles/claims are missing.
- The API builds successfully but won't start, or serves stale code.
- **Any time a feature passes API tests — verify it in a browser before calling
  it done.** Traps 5–7 were all invisible to curl.
- **Before reporting ANY server-side fix as verified**, confirm the running
  process actually loaded it (Trap 8).
- Role-gated UI vanishes while the API still authorizes correctly (Trap 9).

## Trap 1 — a superuser connection voids ALL row-level security

Postgres **superusers bypass RLS entirely**. Policies can be present, correct,
`ENABLE`d and `FORCE`d, and still every row is visible cross-tenant. Nothing
errors; isolation is simply not applied.

**Symptom:** an isolation test that inserts rows for tenant A and tenant B, sets
`app.tenant_id` to A, and asserts one row — gets all of them.

Fix — connect as a NON-superuser that owns the schemas:

- [ ] 1. Create the role and grant it what the migrator needs.
      `CREATE ROLE sentinel_app LOGIN PASSWORD '<see docker-compose.yml>' NOSUPERUSER NOCREATEDB NOCREATEROLE;`
      then `GRANT CONNECT, TEMP, CREATE ON DATABASE sentinel TO sentinel_app;`
      — **`CREATE` on the database is required** or the Drizzle migrator fails
      with `permission denied for database` when it creates its journal schema.
- [ ] 2. Transfer ownership of every schema and table (see the loop in
      `infra/postgres/init/01-schemas.sql`; schemas use `AUTHORIZATION sentinel_app`).
- [ ] 3. Point every connection string at the new role — the API, the migrator,
      `drizzle.config.ts`, integration tests, and the seeder.
- [ ] 4. Verify: run `pnpm --filter @sentinel/api test:integration`. The
      ADM-001 tests must pass, including "no tenant context means no rows".

## Trap 2 — a table missing the service-path policy silently matches nobody

Tenant-scoped tables in this repo carry **two** policies, and both are required:

| Policy | Used by | Predicate |
|---|---|---|
| `<table>_tenant_isolation` | request handlers via `tenancy.tenantTx()` | `tenant_id = current_setting('app.tenant_id', true)` |
| `<table>_service_path` | bus consumers, evaluators, seeder via `tenancy.serviceTx()` | `current_setting('app.service', true) = 'on'` |

Code running under `serviceTx` has no request tenant context. Against a table
with only the tenant policy, every read returns **zero rows** — no error.

**Symptom:** `POST /v1/requirements/evaluate` returns `{"evaluated":0}` while
`psql` clearly shows matching learners and units. Root cause during the build:
`adm.unit` predated the service-path pattern, so the evaluator could not see
*any* units and every population rule matched nobody.

Fix: add both policies in the same migration that creates the table. See
`apps/api/drizzle/0006_unit_service_policy.sql` for the retrofit shape.

> RLS failing **closed** (invisible data) is the system working. RLS failing
> **open** (Trap 1) is the dangerous one. Treat "zero rows where rows should be"
> as a policy-coverage question before debugging query logic.

## Trap 3 — Keycloak `--import-realm` does not attach built-in scopes

Importing a realm JSON creates the realm, clients, roles, and users — but the
**built-in `roles`/`profile` scope mappers are not wired to a custom client
scope**. Tokens come back valid and signed, carrying none of:
`realm_access.roles`, `sub`, `preferred_username`.

**Symptoms, in the order they surfaced:**
- 403 from every `@Roles()`-guarded endpoint despite a correct password-grant token.
- `AUDIT WRITE FAILED: null value in column "actor_sub" violates not-null constraint`
  — which is *only* visible because the audit interceptor logs failures instead
  of swallowing them.

Fix: add explicit protocol mappers to the custom client scope in
`infra/keycloak/realm-sentinel.json` — `oidc-usermodel-realm-role-mapper`
(claim `realm_access.roles`, multivalued), `oidc-sub-mapper`, and a
`preferred_username` attribute mapper. Then recreate the container so the realm
re-imports: `docker compose --project-directory d:/REPO/scorm up -d --force-recreate keycloak`.

Verify by decoding the token, not by testing the endpoint:

```bash
TOKEN=$(curl -s -X POST http://localhost:8081/realms/sentinel/protocol/openid-connect/token \
  -d "client_id=sentinel-web&grant_type=password&username=sysadmin.demo&password=<see docs/demo-script.md>" \
  | node -pe "JSON.parse(require('fs').readFileSync(0)).access_token")
node -e "const p=JSON.parse(Buffer.from(process.argv[1].split('.')[1],'base64url').toString());
  console.log(p.sub, p.preferred_username, JSON.stringify(p.realm_access))" "$TOKEN"
```

All three must be populated. Direct-access grants must be enabled on the client
for this curl check to work at all.

## Trap 4 — `nest build` exits 0 and emits nothing

`nest build` runs with `deleteOutDir: true`. With `incremental: true` and a
stale `tsconfig.tsbuildinfo`, TypeScript concludes there is nothing to rebuild
**after** the output directory was deleted. Exit code 0, empty `dist/`.

**Symptom:** `npx nest build; echo $?` prints 0, then `ls dist/main.js` says no
such file — or, worse, the app boots old code and your change appears to have no
effect.

Fix: `"incremental": false` in `apps/api/tsconfig.json` (already applied). If it
recurs, delete `apps/api/tsconfig.tsbuildinfo` and rebuild. Always confirm the
artifact exists rather than trusting the exit code:

```bash
cd d:/REPO/scorm/apps/api && npx nest build && ls dist/main.js
```

## Trap 5 — the client posts a response shape the server never parses

**Symptom:** an interaction grades as wrong no matter what you answer, with a
generic message ("Select an answer.") instead of the authored feedback.

**Cause:** the grader parses `{ [key]: value }` (`choiceIds`, `assignments`,
`regionIds`, `order`) but the player posted the bare value. Zod's `safeParse`
fails, and the grader's "no answer given" branch returns `correct: false` — on
screen indistinguishable from a genuinely wrong answer. Nothing logs.

This survived because the API tests hand-built correct payloads: they tested the
server against itself, never against what the client sends.

**Fix:** one exported mapping, `Record<InteractiveBlockType, string>`, so a new
block type fails to compile until it declares its key; build the payload in one
place. Then a test asserting **both** directions — wrapped grades, bare does not:

```ts
expect(gradeInteraction(block, { [key]: correctValue }).correct).toBe(true);
expect(gradeInteraction(block, correctValue).correct).toBe(false);  // the bug
```

**Diagnose it by reading the request body**, not the response — the response is
a plausible-looking `correct: false`.

## Trap 6 — `ON CONFLICT DO NOTHING` then `SELECT` returns no row

**Symptom:** intermittent 500 on a learner's *first* write to a per-learner row.
React StrictMode double-invokes effects, so the opening click sends two
near-simultaneous requests.

**Cause, in two layers:**

1. Read-then-insert: both requests see no row, the second `INSERT` violates the
   unique index.
2. The obvious fix — `INSERT … ON CONFLICT DO NOTHING`, then `SELECT` — **still
   500s**. `DO NOTHING` may skip *without waiting* for the concurrent inserter to
   commit, so the following `SELECT` (read committed) sees nothing and the code
   dereferences `undefined`.

**Fix:** `ON CONFLICT DO UPDATE … RETURNING`. It blocks until the other
transaction commits, always returns exactly one row, and leaves it row-locked so
concurrent updates serialize instead of clobbering each other.

```ts
const [row] = await tx.insert(t).values({...})
  .onConflictDoUpdate({ target: [t.a, t.b], set: { updatedAt: new Date() } })
  .returning();
```

**Reproduce with concurrency, not a single call** — a lone request always passes:

```bash
for i in $(seq 1 8); do curl -s -o /dev/null -w "%{http_code} " -X POST ... & done; wait
```

## Trap 7 — an SVG with only a `viewBox` lays out at 0x0

**Symptom:** overlaid absolutely-positioned elements (hotspot regions) all
collapse onto the same few pixels; Playwright reports one button "intercepts
pointer events" for another. The image itself looks fine — `naturalWidth` is
non-zero and it renders elsewhere.

**Cause:** an `<img>` whose SVG declares only `viewBox` has no intrinsic size.
Inside a shrink-to-fit container (`inline-block`, `max-w-full`) the image waits
on the parent's width and the parent waits on the image's — both settle at 0, so
percentage-positioned children all compute to the same point.

**Fix:** give generated SVGs explicit `width` and `height` alongside the
`viewBox`. Raster uploads always carry intrinsic dimensions, so this only bites
generated or hand-written SVG.

**Diagnose by measuring the container, not the image:**

```js
document.querySelector('article img').clientWidth   // 0 while naturalWidth is 600
```

## Trap 8 — the API serves stale code because it is not running a watcher

**Symptom:** a server-side change has no effect. New routes 404. Worse, an
intermittent bug *appears* fixed because your test happened not to race.

**Cause:** the API was started as `nohup node dist/main.js` (a plain background
start), not `nest start --watch`. Node loaded `dist/main.js` into memory once;
later rebuilds overwrite the file on disk and the running process never notices.
Everything that normally reassures you stays green: `pnpm typecheck` passes,
`dist/*.js` timestamps are current, the rebuilt code is genuinely on disk.

**Diagnose with the RUNNING process's route table, never the filesystem:**

```bash
curl -s http://localhost:3000/docs-json   | node -pe "Object.keys(JSON.parse(require('fs').readFileSync(0)).paths).join('
')"
```

A route you just wrote that is present in `dist/` but absent here proves the
process predates your edit. Confirm which process owns the port and how it was
launched:

```bash
netstat -ano | grep ':3000.*LISTEN'
powershell.exe -NoProfile -Command "Get-CimInstance Win32_Process -Filter \"ProcessId=<pid>\" | Select-Object CreationDate,CommandLine | Format-List"
```

`CommandLine` ending in `node dist/main.js` means **no watcher** — nothing will
reload. Rebuild and restart explicitly:

```bash
cd apps/api && npx nest build && kill <pid> && nohup node dist/main.js > /tmp/api.log 2>&1 &
```

**Why it matters beyond the inconvenience:** this trap produces *false
verification*. A concurrency fix was reported as confirmed on the strength of a
passing test that had actually exercised the OLD binary; the test only passed
because an earlier call had already created the row the race needed. Re-run
every server-side verification after confirming the process restarted.

## Trap 9 — roles live in the access token but not the ID token

**Symptom:** role-gated navigation disappears — an authoring link gone for
content managers, a whole admin section gone for admins, everyone routed to the
learner home — while the API authorizes those same users correctly.

**Cause:** the `realm_roles` protocol mapper has `id.token.claim=false` (the
Keycloak default for the built-in realm-roles mapper). The API reads the
**access** token and sees roles; an SPA using oidc-client-ts reads
`user.profile`, which is the **ID** token, and sees none. Nothing errors — the
client simply believes the user holds zero roles.

**Diagnose by decoding both tokens in the browser, not by auditing nav code:**

```js
const u = JSON.parse(sessionStorage.getItem(
  Object.keys(sessionStorage).find(k => k.startsWith('oidc.'))));
const dec = t => JSON.parse(atob(t.split('.')[1].replace(/-/g,'+').replace(/_/g,'/')));
({ id: dec(u.id_token).realm_access, access: dec(u.access_token).realm_access })
```

`access` populated + `id` undefined is this trap, conclusively.

**Fix** — set `id.token.claim` to `true` in the realm import, then apply it to
the RUNNING realm through the admin API so no container recreate is needed
(recreating `start-dev` Keycloak drops its H2 database, minting new `sub` values
and orphaning every seeded enrolment):

```bash
AT=$(curl -s -X POST http://localhost:8081/realms/master/protocol/openid-connect/token   -d "client_id=admin-cli&grant_type=password&username=admin&password=$KC_ADMIN_PW"   | node -pe "JSON.parse(require('fs').readFileSync(0)).access_token")
# mappers live on the client SCOPE (sentinel-attrs), NOT on the client
SID=$(curl -s -H "Authorization: Bearer $AT" http://localhost:8081/admin/realms/sentinel/client-scopes   | node -pe "JSON.parse(require('fs').readFileSync(0)).find(x=>x.name==='sentinel-attrs').id")
# GET the mapper, flip id.token.claim to 'true', PUT it back (expect 204)
```

Users must re-authenticate: an already-issued ID token does not gain the claim.

## Gotchas

- **Generated Drizzle migrations need patching before they run.** `drizzle-kit
  generate` emits bare `CREATE SCHEMA "x";`, but compose pre-creates every schema
  in `infra/postgres/init/01-schemas.sql` → `error: schema "x" already exists`,
  which aborts the whole boot migration. Change it to
  `CREATE SCHEMA IF NOT EXISTS "x";` and append the two RLS policies (Trap 2) in
  the same file. Every migration `0001`–`0010` follows this shape — copy one.
- **Hand-written migrations must be registered** in
  `apps/api/drizzle/meta/_journal.json` or Drizzle silently skips them.
- **Postgres is on host port 5433**, not 5432 — a native Windows PostgreSQL
  service commonly owns 5432 and intercepts localhost ahead of Docker's forward.
- **Every env var is `SENTINEL_`-prefixed** (`SENTINEL_DATABASE_URL`). A
  machine-wide `DATABASE_URL` exists on this workstation (pointing at Neon) and
  dotenv never overrides a real env var, so an unprefixed name silently wins.
- **Credentials live in `.env.example` and `docker-compose.yml`** (local demo
  only); demo persona logins are listed in `docs/demo-script.md`. Never copy
  those values into new files.
- **Use `docker compose --project-directory d:/REPO/scorm …`** — the
  `cd <dir> && docker compose …` compound form gets permission-denied in this
  environment.
- **The audit interceptor must log its own failures.** It writes fire-and-forget
  off the response path; swallowing the error hides real bugs (Trap 3 was found
  *because* it logs `AUDIT WRITE FAILED`). Never "clean this up" into a silent
  `.catch(() => undefined)`.
- **Ollama cold-loads a model in >30s.** The assistant warms it at boot and pins
  it with `keep_alive`; without that, first-call timeouts trigger the degraded
  fallback path and look like a bug.

## What didn't work

- **Re-checking policy syntax for Trap 1.** The `USING` / `WITH CHECK`
  predicates and `ENABLE`+`FORCE` statements were correct the whole time — the
  connection role was the variable. Don't audit SQL first; run
  `SELECT rolsuper FROM pg_roles WHERE rolname = current_user`.
- **`REASSIGN OWNED BY sentinel TO sentinel_app`** — fails with *"cannot
  reassign ownership of objects owned by role sentinel because they are required
  by the database system"*. Loop `ALTER TABLE … OWNER TO` per table instead, and
  skip sequences: they raise *"cannot change owner of sequence … linked to
  table"* and follow their table's ownership automatically.
- **Adding only the realm-roles mapper for Trap 3.** It fixed the 403s, then the
  audit alarm exposed that `sub` and `preferred_username` were *also* missing.
  Add all three mappers at once and verify by decoding the token.
- **Re-running `nest build` repeatedly for Trap 4.** It exits 0 every time and
  emits nothing every time; the cache, not the compiler invocation, is the
  problem.
- **`vitest run "src/**/*.integration.test.ts"`** — vitest CLI filters are
  substring matches, not globs, and this reports "No test files found" (exit 1).
  Use a substring: `vitest run integration.test`.
- **Trusting API-level curl checks as proof a feature works.** Every interaction
  type graded correctly over HTTP with hand-built payloads while being 100%
  broken in the browser (Trap 5). Curl proves the server; only a browser proves
  the contract between them.
- **`ON CONFLICT DO NOTHING` as the fix for an insert race** (Trap 6). It removes
  the constraint violation and introduces a null-dereference in its place. Reach
  for `DO UPDATE … RETURNING`.
- **Testing an insert race with a single request.** It passes every time. The
  race needs genuine concurrency to surface.
- **Trusting `dist/` timestamps, a clean `nest build`, or a green typecheck as
  evidence that the running API has your change** (Trap 8). All three were
  current while the live process was 90 minutes stale. Only the running route
  table is evidence.
- **Auditing the nav/role-filter code for Trap 9.** The filtering logic was
  correct the entire time; the roles array reaching it was empty. Decode the
  tokens before reading a line of UI code.
- **Re-importing the realm to fix a mapper.** `--import-realm` skips a realm that
  already exists, and forcing a recreate drops Keycloak's dev H2 database — new
  `sub` for every user, orphaning seeded learner rows and enrolments. Patch the
  running realm through the admin REST API instead.
