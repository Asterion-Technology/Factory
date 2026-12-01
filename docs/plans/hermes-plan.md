# Hermes: Protective OSINT + Common Operational Picture (from scratch)

## Context

The first Hermes attempt (osiris-stack, forked from simplifaisoul/osiris) carried too much Osiris baggage. We're starting clean with a purpose-built tool: protect operational personnel and give support elements decision superiority. The core is a Common Operational Picture (COP) with Blue Force Tracking (BFT), plus alerting, overlays, social/open-source feed mining, an AI investigation agent, and reports.

Decisions locked in during planning:

- **Scale:** mid org (25-250 field users). One deployment per client, single tenant, with org units and teams inside it.
- **Portability is a hard requirement.** Clients will host it in their own tenants, so everything ships as Docker Compose (Helm later). Cloudflare is the showcase front door, not a dependency.
- **Field client:** OwnTracks (location), self-hosted ntfy (push and two-way actions), and a Hermes PWA (my map, my alerts, subscriptions, SOS, incident report).
- **Field users see only themselves** plus threats and POIs. Only ops leads see personnel.
- **Map:** 2D MapLibre GL with self-hosted Protomaps PMTiles. No tile fees.
- **Auth:** self-hosted Keycloak (OIDC/SAML, so clients can federate to Entra or Okta).
- **Stack:** TypeScript web and API, Python workers. Postgres + PostGIS + pgvector.
- **AI:** local-first on Ollama (GTX 1660 Super, 6GB, so 7-8B models at Q4), with Claude escalation for the investigation agent.
- **Feeds:** free sources first. X and Facebook come later via paid or vendor adapters (client brings keys).
- **Dark web:** search indexes (Ahmia) plus sandboxed, read-only Tor fetch of the returned pages. No logins, no marketplaces.
- **Auto-actions on a dangerous event:** push to affected users, request check-in, notify ops leads, auto-start the AI agent above a severity threshold.
- **POIs:** OSM (hospitals, fire, police, embassies) plus a private, encrypted admin layer (safehouses, rally points, vetted contacts).
- **Reports:** PDF sitreps plus CSV, GeoJSON and KML exports. Location retention is configurable, default 90 days.
- **Emergency:** SOS/panic, field incident reports, remote OwnTracks config, missed check-in escalation.
- **Showcase host:** Win11, 32GB RAM, GTX 1660S 6GB, 8TB disk, existing Cloudflare Tunnel (lan.mr-marshall.net).
- **Repo:** `Gyro06/hermes` (the org didn't allow repo creation from the cloud session), standalone at `D:/REPO/hermes`. Nothing carried over from osiris-stack. Tracking is this plan doc only for now (no Linear yet).

## Architecture

```
 Phone: OwnTracks --HTTPS(encrypted payload)--> /owntracks  ┐
 Phone: ntfy app  <--push / action callbacks-->  ntfy       │  Cloudflare Tunnel
 Phone/Desk: PWA + Ops Console (Next.js) <--WS/HTTPS-->     │  (showcase) or client
                                                            ▼  ingress (portable)
                           Caddy (reverse proxy, CSP, rate limits)
          ┌──────────────┬───────────────┬──────────────┬───────────────┐
        web (Next.js)  api (Fastify TS)  keycloak      ntfy (self-host)
                         │  REST + WebSocket realtime
                         │  OwnTracks ingest, geofence/alert engine
           ┌─────────────┴──────────── Valkey (Redis Streams job bus) ──────────┐
   Postgres16 + PostGIS + pgvector                         Python workers:
   (positions partitioned monthly, RLS by team)             ingest-connectors, nlp/geoparse,
   S3-compatible object store (Garage local; R2/S3/Blob)    event-clusterer, investigator-agent,
   Ollama (native on Windows for GPU)                       report-renderer, poi-sync, retention
   SearXNG + Tor (agent profile only, isolated network)
```

### Repo layout (pnpm workspaces + uv for Python)
- `apps/web`: Next.js (App Router) + MapLibre + terra-draw. It holds both the Ops Console and the field PWA (role-gated routes, installable manifest, Web Push fallback).
- `apps/api`: Fastify, Zod, Drizzle ORM (PostGIS types), WebSocket hub fed by Postgres LISTEN/NOTIFY and Valkey.
- `packages/contracts`: Zod schemas as the source of truth. JSON Schema is generated from them, then pydantic models from that (`datamodel-codegen`), so TS and Python never drift.
- `workers/` (Python 3.12, uv): `ingest/`, `nlp/`, `cluster/`, `agent/`, `reports/`, `poi/`, `jobs/`.
- `infra/compose/`: `compose.yml` with profiles `core`, `ai`, `mining`, `agent`, `obs`. Plus `caddy/`, `keycloak/realm-hermes.json`, `ntfy/server.yml`, and later `helm/`.
- `docs/adr/` (pattern copied from `projects/stopallcalls/docs/adr/`), `docs/threat-model.md`, `docs/install-client.md`.
- `CLAUDE.md` from the Factory new-project template, extended with the Hermes approval gates.

### Core data model (PostGIS, SRID 4326, geography for distance math)
- `org_unit`, `team`, `person` (Keycloak subject), `device` (OwnTracks tid, creds hash, payload key, ntfy topic).
- `position` (device, ts, geom, acc, batt, vel, raw). Partitioned by month, with a retention job and a latest-position materialized table.
- `event` (category, severity, status: candidate/verified/closed, geom of point/line/polygon, impact_radius_m, confidence, sources[], ttl).
- `overlay` (user-drawn objects or polygons with properties and styling, layer, classification).
- `poi` (osm or private, type, geom; private details encrypted with pgcrypto).
- `subscription` (person, AOI geom or "around me N km", categories, min severity, feeds[], quiet hours).
- `alert`, `alert_delivery`, `checkin`, `sos`, `feed`, `feed_item` (raw, dedup hash, embedding vector), `investigation`, `finding`, `report`, `audit_log` (append-only, hash-chained).
- Row-level security by team/org scope. Field-role sessions can only read their own `position` rows.

### Key mechanics
- **OwnTracks ingest (HTTP mode):**
  - Each device gets Basic auth plus OwnTracks payload encryption (libsodium secretbox), so the tunnel and proxy never see plaintext location.
  - The HTTP response carries a queued `cmd` array (`setConfiguration`, `reportLocation`, `setWaypoints`). That's how ops does remote tracking control: switch to move mode or high frequency during an incident or SOS.
- **Enrollment:** the admin creates a person and the server generates one QR / deep-link pack:
  - an OwnTracks `owntracks:///config?inline=` payload (URL, creds, key, tid)
  - an ntfy server plus personal topic subscription with an access token
  - a PWA login link
- **ntfy:**
  - Self-hosted, auth deny-all by default, per-user topic ACL and tokens.
  - Action buttons ("I'm OK" / "Need help" / "Open map") hit signed, single-use API URLs.
  - iOS: set `upstream-base-url` to ntfy.sh for instant delivery. Only message IDs relay through it, never content (document this for clients).
- **Affected-units tool:**
  - Impact zone = `ST_Buffer(event.geom::geography, radius + tolerance)`.
  - Sliders control radius, tolerance buffer, position freshness ("last seen within N min"), and accuracy padding.
  - The panel lists affected units (ops only) and POIs within zone + X km, sorted by distance, with directions links.
  - Phase 7 stretch: Valhalla isochrones ("reachable in 10 min").
- **Alert engine** (API side, runs on event create/update and on each position):
  1. Match subscriptions plus personal proximity (dynamic AOI around the user's latest position).
  2. Dedup and throttle; quiet hours apply unless the alert is critical.
  3. Fan out via ntfy, with Web Push as fallback.
  4. Open check-in requests. Unacked within the window escalates to ops leads (ladder: re-ping, then ops, then backup contact).
- **SOS:** one tap in the PWA, plus a signed SOS URL users can bind to an iOS Shortcut or Android widget. It pages ops with live location and pushes high-frequency config to OwnTracks.
- **Mining pipeline** (Python, Valkey Streams):
  1. Connectors: Reddit API, Bluesky Jetstream, Mastodon streaming, Telegram public channels (Telethon), RSS/news, GDELT 2.0 (15-min), GDACS, USGS, NASA FIRMS, ReliefWeb, ACLED (registration), State Dept advisories, plus a generic **webhook ingest** `POST /ingest/{feed}` with HMAC for client-posted feeds.
  2. Normalize, then dedup (simhash plus embedding).
  3. Classify with Ollama (category, severity, relevance to protected AOIs).
  4. Geoparse: spaCy NER plus a local GeoNames gazetteer in PostGIS, with Nominatim (cached, rate-limited) as fallback.
  5. Cluster spatio-temporally (DBSCAN plus embedding similarity) into **candidate events**.
  6. Analyst triage queue: verify, merge or dismiss. Users can subscribe to feeds.
- **Investigation agent:**
  - Triggered automatically at severity >= threshold, or manually.
  - Python agent loop on the Claude API, using the latest models (Sonnet-class for the loop, Haiku-class for triage). Ollama handles summaries.
  - Tools: SearXNG web search, fetch-and-readability, Ahmia search, Tor fetch (text-only, no JS, isolated network, no forms or logins), internal event/feed search, geocode, `propose_impact_area(polygon)`, `add_finding(source, quote, confidence)`.
  - Every source is snapshotted (hash plus copy in the object store) for audit.
  - Fetched content is wrapped as untrusted data (prompt-injection isolation). Token, time and cost budgets per run.
  - **The AI-proposed polygon is a suggestion.** An ops lead must accept it before it drives alerts.
- **Reports:**
  - The `reports` worker renders PDF (Typst) with map snapshots from headless MapLibre via Playwright.
  - Types: person/group, region/AOI over a time range, and event dossier (timeline, findings, affected units, POIs).
  - Also CSV, GeoJSON and KML exports. Watermarked with requester and time, and audit logged.
- **POIs:**
  - `poi-sync` uses osmium tags-filter on regional or planet PBF (8TB disk is plenty) into PostGIS, refreshed monthly. Fully offline and portable.
  - The Overpass API is the quick-start fallback.
- **Tiles:** a Protomaps planet PMTiles file (~120GB) on the 8TB drive, served with HTTP range requests through Caddy. Fonts and sprites are self-hosted.

## Security stack (Factory reuse + gaps closed)
- **CI:** copy and adapt Factory `.github/workflows/ci.yml`.
  - Gitleaks, Semgrep (make it **blocking** here, unlike the Factory's `|| true`), Trivy (fs and **image**), lint, typecheck, test, Playwright E2E, Snyk.
  - Python adds ruff, mypy, pytest and pip-audit.
  - Add `codex-review.yml` for independent review.
- **Supply chain:** syft SBOM plus cosign-signed images, since clients deploy our artifacts. Renovate for dependency updates.
- **Pre-commit:** lefthook (gitleaks, lint, format). The Factory has none today, so this closes the gap.
- **Secrets:** Infisical (self-hostable, already in the Factory) with a `.env` fallback for client installs. Nothing hardcoded.
- **Errors:** Sentry SDK, using Sentry cloud for the showcase. The DSN can point at self-hosted GlitchTip for clients (same SDK).
- **Observability:** OpenTelemetry to an optional `obs` profile (Grafana, Loki, Prometheus).
- **App security:**
  - Keycloak OIDC with MFA for ops roles, short sessions, CSRF protection, strict CSP plus SRI, Zod validation at every API edge, parameterized queries only, RLS.
  - Signed single-use action links, HMAC-signed webhook ingest, rate limits at Caddy and Cloudflare WAF.
  - pgcrypto for private POIs and contacts, a hash-chained audit log, BitLocker on the data volume.
- **Cloudflare (showcase):** add tunnel ingress hostnames (e.g. `hermes.`, `ntfy.`, `track.` under mr-marshall.net) pointing at Caddy.
  - Cloudflare Access in front of the Ops Console as a second layer.
  - Access bypass, with tight WAF rules, for `/owntracks`, ntfy and signed action paths. Phones can't do interactive Access.
  - Pattern reference for Access JWT verification: `projects/stopallcalls/apps/web/src/lib/staff.ts`.
- **Threat model:** STRIDE doc in phase 0. Top risks:
  - location data exfiltration (OPSEC of personnel)
  - spoofed positions or SOS
  - prompt injection via mined or fetched content
  - poisoned feed events triggering false alerts (verification gate)
  - Tor egress exposure (isolated network, no creds)
  - insider misuse (audit plus RLS)
- **Human approval gates** (from Factory CLAUDE.md) apply: auth/session logic, migrations, secrets, workflow security gates, prod deploys.

## Phases (no fixed date; each ends demoable)

0. **Foundations:**
   - Scaffold the repo via the Factory `new-project` skill (must run from your local Windows session).
   - Then: CI and security workflows, lefthook, compose `core` (postgres/postgis, valkey, caddy, keycloak, api, web), tunnel hostnames, ADRs, threat model.
   - Register in `config/repos.yaml` with role `app`.
1. **BFT core:** OwnTracks ingest plus encryption, device enrollment QR, positions and retention, live ops map (MapLibre plus PMTiles, clustering, trails, staleness), PWA "me" view.
2. **Overlays and geo tools:** terra-draw polygon/line/point creation as events or objects, layers panel, OSM POI sync plus private safehouse layer, affected-units tool with sliders.
3. **Alerting and two-way comms:** ntfy integration, subscriptions (AOI / around-me / feeds), proximity alerts, check-ins plus escalation, SOS, field incident report, remote OwnTracks config. **This is the first full showcase slice.**
4. **Mining service:** connector framework, the free connectors, webhook ingest, the NLP/geoparse/cluster pipeline on Ollama, analyst triage queue, feed subscriptions.
5. **AI investigation agent:** `agent` profile (SearXNG, Tor), tools, budgets, dossier UI, proposed-polygon accept flow, auto-trigger rules.
6. **Reports and exports:** the three PDF report types plus CSV/GeoJSON/KML, scheduled reports.
7. **Portability hardening:** Helm chart, `install-client.md`, backup and restore (pgBackRest), signed releases, load test (250 devices at 30s intervals plus a burst), external pen-test checklist, Valhalla isochrones (stretch).

## Cost (showcase)
- $0 software: everything is OSS or free tier.
- Paid only where it's worth it:
  - Claude API for investigations (budget-capped, about a few dollars per incident)
  - optional X API later
  - ACLED is free for non-commercial use but needs a license check for client/commercial use
  - the domain is already owned
- The ntfy.sh upstream relay is free.

## Verification
- **Per phase:** `pnpm lint typecheck test`, `uv run pytest`, Playwright E2E against `docker compose --profile core up`, and the CI security gates green.
- **BFT:** replay a recorded OwnTracks track with a simulator script (`scripts/sim-owntracks.ts`: N fake devices, encrypted payloads) through the real tunnel URL. Confirm markers move on the ops map within 2s and the field PWA shows only itself.
- **Real device:** enroll your phone by QR. Walk and see the track. Ops pushes move-mode config and the phone's interval changes.
- **Alerting:** draw a riot polygon over the simulated devices. Affected list and POIs appear, sliders change the count, ntfy pushes arrive with action buttons, an unacked check-in escalates after the window, SOS pages ops.
- **Mining:** inject GDELT/USGS samples and a webhook post. A candidate event appears geolocated, and verifying it fires alerts.
- **Agent:** trigger on a test event. The dossier fills with sourced findings and snapshots, the proposed polygon needs acceptance, and the budget cap is enforced.
- **Reports:** generate all three types and confirm the PDF map snapshots, watermark and audit entries.
- **Security:** a Semgrep/Trivy/gitleaks clean run, a ZAP baseline scan against the tunnel URL, an RLS test proving a field token can't read others' positions, and prompt-injection test pages for the agent.

## Phase 0 execution (approved to run from this cloud session)

**Repo creation:**
- Repo created by the user as `Gyro06/hermes` (the session couldn't create repos in the Asterion-Technology org), attached with `add_repo`, and pushed from `/home/user/hermes`.
- Seed `main` with the README and `CLAUDE.md` rendered from `templates/new-project/node/*.tmpl`. Do all other work on `feature/hermes-p0-foundations`, then PR to `main`.
- You clone it to `D:/REPO/hermes` afterwards.

**Scaffold contents:**
- **Root:** `pnpm-workspace.yaml` (with `nodeLinker: hoisted` for Windows), `package.json` scripts (lint/typecheck/test/build), `tsconfig.base.json`, ESLint and Prettier, `.editorconfig`, `.gitignore`, `.env.example` (names only, no values), `lefthook.yml` (gitleaks, lint, ruff).
- **`CLAUDE.md`:** the Factory template plus Hermes rules:
  - approval gates for auth, migrations, secrets, alert-engine thresholds and agent egress
  - OPSEC: no real coordinates in fixtures or logs
- **Thin, runnable skeletons:**
  - `apps/api`: Fastify with `/healthz` and `/readyz` (DB + Valkey check), Zod env validation, pino logs, Vitest.
  - `apps/web`: Next.js placeholder with the security headers config and a `/healthz` route.
  - `packages/contracts`: the first Zod schemas (`Position`, `Device`) plus JSON Schema export.
  - `workers/`: a uv project with ruff, mypy and pytest, and one `health` worker that pings Valkey.
- **Database:** Drizzle setup plus migration `0001` (extensions `postgis`, `pgvector`, `pgcrypto`, `uuid-ossp`; `org_unit`, `team`, `person`, `device`, `audit_log`). The migration is **written but needs your approval to apply** outside a local dev DB, per the Factory gates.
- **`infra/compose/compose.yml`, profile `core`:**
  - `postgis/postgis:16`, plus pgvector built in through a small Dockerfile
  - `valkey`
  - `keycloak` (dev-import of `realm-hermes.json` with roles admin, ops_lead, analyst, field; MFA required for ops roles)
  - `ntfy` (`auth-default-access: deny-all`)
  - `caddy`, `api`, `web`
  - Healthchecks on every service. Named volumes; nothing secret is committed.
- **`infra/compose/caddy/Caddyfile`:**
  - Routes `hermes.`, `auth.`, `ntfy.` and `track.mr-marshall.net`, plus `localhost` fallbacks.
  - Headers: strict CSP, HSTS, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`.
  - Rate limits on `track.` and the action paths.
- **`infra/cloudflare/`:**
  - `tunnel-ingress.example.yml`: the four hostnames pointing to Caddy on the host.
  - `ACCESS.md`: the Access app for `hermes.` and `auth.` admin, bypass plus WAF rules for `track.` and `ntfy.`.
  - You apply both on your box; I can't touch your tunnel from here.
- **CI (`.github/workflows/`):**
  - `ci.yml`, adapted from Factory: Gitleaks, Semgrep **blocking**, Trivy fs **blocking**, lint, typecheck, build, Vitest, ruff, mypy, pytest, pip-audit.
  - A `compose-smoke` job that boots profile `core` and hits `/readyz`.
  - Snyk, kept non-blocking until a token is set.
  - `codex-review.yml` copied from Factory. `renovate.json`.
  - Image signing (syft and cosign) waits until we publish images (phase 7).
- **Docs:**
  - `docs/adr/0001` to `0005`: single-tenant portable Compose, Keycloak, OwnTracks HTTP plus encryption, PostGIS, Python workers on a Valkey bus.
  - `docs/threat-model.md` (STRIDE), `docs/install-local.md` (Windows + WSL2 notes), and a copy of this plan as `docs/plan.md`.
  - `TODO.md`.

**Factory side (on `rdm/serene-heisenberg-mxywvw`):** add a `hermes` entry to `config/repos.yaml` (local_path `hermes`, role `app`, stack `[node, typescript, pnpm, nextjs, fastify, python, postgis, keycloak, ntfy, docker]`), and log the out-of-scope Trivy lockfile CVEs in `TODO.md`.

**Not in phase 0:** OwnTracks ingest, maps and UI (that's phase 1). No secrets get created or rotated. Dev passwords are generated into a git-ignored `.env` by `scripts/dev-env.mjs`.

**Phase 0 verification:**
1. `pnpm install && pnpm lint typecheck test build` passes.
2. `uv run ruff check && uv run mypy && uv run pytest` passes.
3. `docker compose --profile core up -d` gets every service healthy in this container, if Docker is available here. If it isn't, CI's `compose-smoke` job proves it instead.
4. `curl localhost/readyz` returns 200, the Keycloak realm loads with all 4 roles, and an anonymous ntfy publish gets a 403.
5. Gitleaks, Semgrep and Trivy are clean on the new repo, and the PR's CI is green.

## Notes / open items
- Phase 0 ran from a cloud session; the repo is cloned to `D:/REPO/hermes` afterwards.
- The 1660S has no headroom for 13B+ models. Keep local models at 7-8B, quantized.
- Docker Desktop on Windows: keep Postgres volumes on the WSL2 ext4 filesystem, not NTFS bind mounts. Put PMTiles and archives on the 8TB drive.
- Telegram connector needs a free API ID tied to a phone number. Use a dedicated research number.
