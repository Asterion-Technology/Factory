---
name: npm-lockfile-windows
description: >
  Regenerate or update package-lock.json for an npm-workspaces repo from this
  Windows machine without breaking Linux CI. Use whenever CI's `npm ci` fails
  with "Missing: <pkg> from lock file" (especially @emnapi/runtime or
  @emnapi/core), whenever main goes red right after merging a BATCH of
  dependabot group PRs, whenever a new "overrides" entry in package.json is
  not showing up in the lock after regeneration, whenever a dependency must be
  force-bumped past a CVE that Trivy flags, or before committing any lockfile
  change made on Windows — even if the user only says "the lockfile is out of
  sync" or "CI install is red".
license: MIT
metadata:
  author: factory-claude
  version: "1.2"
---

# Clean-room lockfile generation on Windows (npm workspaces)

npm silently corrupts lockfiles for Linux CI in two independent ways whenever
it regenerates IN the repo. Originally diagnosed as a Windows bug; re-testing
in a Linux container on 2026-08-08 reproduced both failures identically, so the
real cause is npm seeding resolution from the existing lock/node_modules — the
OS is incidental and the clean scratch directory is what actually fixes it.
The fix is always the same: generate the lock in a clean scratch directory
containing only the package.json files, then copy it back.

**Failure pattern:** (1) Linux CI `npm ci` fails `Missing: @emnapi/runtime@x
from lock file` after any Windows-side `npm install` — Windows npm prunes the
wasm32-wasi platform-optional entries (`@emnapi/core`, `@emnapi/runtime`,
deps of `@img/sharp-wasm32`, `@tailwindcss/oxide-wasm32-wasi`, etc.).
(2) Newly added `"overrides"` never appear in the regenerated lock — npm seeds
resolution from the existing `node_modules` tree and quietly keeps the old
versions.
**Verified by:** Haven PR #230 (2026-07-22) — clean-room lock passed
`npm ci --dry-run`, a node script confirmed the CVE-pinned versions were gone
and both `@emnapi/*` entries present; the in-repo regen reproduced the broken
lock on every attempt. Re-verified + extended Haven PRs #260/#261 (2026-07-25):
see the toolchain-float and stale-scratch-dir gotchas below, proven by a fully
green CI run including E2E on #261.

## When to use this

- CI red on `npm ci` with "Missing: … from lock file" after work done here.
- **Main red immediately after merging several dependabot group PRs** — see
  the dependabot-batch gotcha below; the symptom is identical but nothing was
  done on this machine at all.
- Adding/changing `overrides` (CVE bumps, Trivy gate failures) in any
  npm-workspaces repo (Haven at `D:/REPO/Haven` is the proven case).
- Any lockfile regeneration on this machine that will be committed.

## Procedure

- [ ] 1. Edit `overrides` in the ROOT package.json. For a dep on the 0.x line,
      a name-wide range override silently no-ops (`^0.34.5` excludes 0.35.x —
      caret = patch-only below 1.0.0). Use exact-version, per-parent nested
      overrides instead:

      ```json
      "overrides": {
        "next":     { "sharp": "0.35.3" },
        "miniflare": { "sharp": "0.35.3" },
        "@node-minify/core": { "brace-expansion": "2.1.2" }
      }
      ```

- [ ] 2. Build a clean-room copy in the session scratchpad (package.json files
      only — the absence of `node_modules` is the whole point):

      ```bash
      SCRATCH=<scratchpad>/lockgen
      mkdir -p "$SCRATCH"/{frontend,worker,shared}   # mirror the workspaces
      cp <repo>/package.json "$SCRATCH/"
      cp <repo>/<ws>/package.json "$SCRATCH/<ws>/"   # for each workspace
      cd "$SCRATCH" && npm install --package-lock-only
      ```

- [ ] 3. Verify the generated lock BEFORE copying it back — check that the
      vulnerable/old versions are gone and the platform-optional entries exist:

      ```bash
      node -e "
      const l=require('./package-lock.json');
      for(const [k,v] of Object.entries(l.packages)) {
        if(k.endsWith('<dep>') && v.version==='<bad-version>') console.log('STILL BAD:',k);
      }
      console.log('emnapi:', 'node_modules/@emnapi/runtime' in l.packages,
                             'node_modules/@emnapi/core' in l.packages);"
      ```

- [ ] 4. Copy the lock into the repo and validate against the real tree:

      ```bash
      cp "$SCRATCH/package-lock.json" <repo>/package-lock.json
      cd <repo> && npm ci --dry-run    # must exit clean; does not touch disk
      ```

- [ ] 5. Commit. Never run another in-repo `npm install` before committing —
      it re-prunes the emnapi entries (step 3's check is cheap; re-run it if
      anything touched the lock).

## Gotchas

- **Merging a BATCH of dependabot group PRs desyncs main's lock — no Windows
  involvement needed** (Haven 2026-08-01, fixed by PR #282): each dependabot
  PR carries a lockfile generated against pre-batch main, so after merging
  #272/#277/#278/#279 sequentially, main's package.json wanted all four PRs'
  bumps but the surviving lock only knew about one — every `npm ci` failed
  `Missing: jsdom@30.0.1 / miniflare@… / sharp@… from lock file`, blocking all
  deploys. Two-part fix, both required:
  1. **Reconcile override pins with the dependabot bumps first.** A dependabot
     bump of a tool you pinned via an overrides `"."` self-key (e.g. worker's
     miniflare 4.20260722.1 vs the pinned 4.20260710.0) leaves package.json
     self-contradictory. Keep the pin MECHANISM (it's what stops the tool's
     internal copy floating) but move its value to the dependabot-chosen
     version.
  2. Then the standard clean-room regen with CI's npm; verify single-copy for
     every pinned tool before copying back (step 3 script).
  Verified: `npm ci --dry-run` clean under npm 10.9.3 + system npm, worker
  797/797 on the new miniflare pool, frontend suites + lint + tsc green.
  Prevention: merge dependabot group PRs one at a time with `@dependabot
  rebase` between them (see github-pr-check-refresh), or expect to run this
  repair after any batch merge.
- **A name-wide `brace-expansion: "5.0.8"` override breaks every dependency
  chain whose minimatch (v8/v9) default-imports it** (Haven #265→#274,
  2026-07-26): BE 5 dropped the default export, so any chain still on
  minimatch 8/9 dies at module load with `SyntaxError: The requested module
  'brace-expansion' does not provide an export named 'default'`. Fix is NEVER
  downgrading BE (the advisory has no safe backports) — bump that chain's
  minimatch via a nested override `"<parent>": { "minimatch": "10.2.5" }`
  (minimatch 10 imports BE 5 correctly). Proven twice: six eslint-chain
  parents (#265, lint green), then `@node-minify/core` under
  @opennextjs/aws (#274, deploy build green). Diagnose the parent with
  `npm ls minimatch` and look for entries below 10.x.
- **Validate the regenerated lock with EVERY build the repo deploys with,
  not just what PR CI runs** (#265's escape): Haven's OpenNext build
  (`npm run build:cf --workspace=frontend`) only ran inside the deploy
  workflow, so a lock that passed 15 PR checks broke the staging deploy.
  #274 added build:cf to PR CI; until a repo has that, run the deploy
  build locally after any lock regen (on Windows it may stop at the known
  OpenNext EPERM-symlink limitation — getting PAST module load is the
  signal; the module that used to throw can be probed directly:
  `node -e "import('<parent-pkg>')"`).

- **Clean-room regen re-resolves EVERY range — it silently floats your
  toolchain** (Haven #260→#261, 2026-07-25): the regen bumped wrangler
  ^4.112.0 → 4.114.0 and wrangler's INTERNAL miniflare dependency floated
  independently — result: `wrangler dev` died mid-E2E-suite
  (`ECONNREFUSED :8787` from ~spec 37 onward), deterministic, 2× reproduced.
  Fixes, all three needed:
  1. Pin the tool **exact** in BOTH the workspace AND the root package.json —
     the ROOT devDependency is the hoisted copy that actually runs
     (`worker` pinned 4.112.0 but root `^4.112.0` still hoisted 4.114.0).
  2. A tool's *internal* dep (wrangler→miniflare) ignores your direct pins;
     force it with an overrides `"."` self-key, which coexists with nested
     overrides: `"miniflare": { ".": "4.20260710.0", "sharp": "0.35.3" }`.
  3. Before copying the lock back, verify a SINGLE copy of each pinned tool:
     `node -e "...Object.keys(l.packages).filter(k=>k.endsWith('wrangler'))..."`
     — a nested second copy means a pin didn't take.
- **Use a FRESH scratch directory for every regen attempt** (Haven #261): a
  scratch dir that already contains a package-lock.json seeds the next
  `npm install --package-lock-only` from it — observed effect: the top-level
  `@emnapi/runtime`/`core` entries silently re-nest under the wasm32 parents,
  changing placement npm-version-sensitively. `lockgen2`, `lockgen3`, … per
  attempt; never reuse.
- `npm install --package-lock-only`, `--force`, and deleting only
  `package-lock.json` ALL still seed from the existing `node_modules` — they
  cannot pick up new overrides or restore pruned optional entries in-repo.
- npm MAJOR version mismatch is a second, independent cause of the same
  `Missing: … from lock file` symptom (Haven AST-110/114, PR #95): a lock from
  npm 11 can be rejected by CI's bundled npm (Node 22 runners → npm 10.9.x) —
  nested wasm-optional placement differs between majors. If the clean-room
  lock still fails CI, regenerate the clean room with CI's npm:
  `npx -y npm@10.9.3 install --package-lock-only`, and validate with BOTH
  `npx npm@10.9.3 ci --dry-run` and system `npm ci --dry-run`.
- Range-selector override keys (`"pkg@^2.0.0": "2.1.2"`) did not apply on
  npm 11.6.1 — use exact-version nested per-parent overrides.
- A minimal repair (no override changes) is possible without full regen:
  graft the missing `node_modules/@emnapi/*` entries from `git show
  main:package-lock.json` into the current lock with a node script — but the
  clean-room regen is the default; grafting is the escape hatch when the diff
  must stay tiny.
- Trivy's npm scan skips devDependencies by default, but `devOptional` and
  plain optional prod-graph entries ARE scanned — "it's only pulled by a build
  tool" is not automatically safe.
- Related but different trap (worth knowing here): miniflare/`wrangler dev`
  emulates Cloudflare and stamps `CF-Connecting-IP: 127.0.0.1` on every local
  request — code branching on that header's absence behaves differently in
  E2E than expected, and the whole E2E suite shares one rate-limit bucket.

## What didn't work

- **In-repo regen** (with or without deleting the lock first): npm reused the
  installed tree as its ideal-tree seed — overrides ignored, emnapi pruned,
  every single attempt.
- **`npm install --package-lock-only --force`**: same result; `--force` does
  not bypass the node_modules seeding.
- **Running the same in-repo regen inside a Linux container** (`node:22-bookworm`
  bind-mounting the repo, npm pinned to the repo's own 11.6.1): identical
  failure — overrides for `brace-expansion`/`nanoid` ignored, the four
  `@emnapi` wasm32-wasi entries pruned, 174 lines deleted. Re-verified
  2026-08-08 on Haven. This rules out the tempting "it's a Windows npm bug, so
  do it on Linux" shortcut: the seeding is what breaks it, NOT the OS, and a
  bind-mounted repo still has the existing lock and node_modules to seed from.
  The clean scratch directory is load-bearing on every platform — do not
  substitute a container for it. (Container npm 10.9.8 instead rewrote 5,795
  lines, so mismatching the repo's npm makes it worse, not better.)
- **Name-wide `"sharp": "^0.35.0"` override**: silently no-oped for `next`
  because its declared `^0.34.5` (0.x caret) cannot reach 0.35.x.
