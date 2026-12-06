# Changelog

All notable user-facing changes to `@authlock/core` and `@nest-native/lockout`
are tracked here.

This project follows semantic versioning for the published packages. Sample,
documentation, and CI-only changes may remain unreleased until the next package
release is useful for users.

## Unreleased

- **Docs: the introduction no longer states a version.** It said both packages
  were published at 0.1.0 while npm had 0.4.0; it now links both packages on
  npm with dynamic version badges, as the READMEs do, so it cannot go stale.
- **CI: the real-backend job fails when a gated spec skips.** The Postgres and
  MySQL store round-trips skip themselves without `LOCKOUT_POSTGRES_URL` /
  `LOCKOUT_MYSQL_URL`, and `store-integration` passed even when every suite
  skipped. It now runs `npm run test:integration:strict`
  (`scripts/run-integration-strict.mjs`), which fails on any skipped or todo
  test or suite and on an empty run, and names what did not run; `test:full`
  uses it too. `npm test` and `npm run test:integration` still skip without a
  database. No package change.

- **Dependency advisories, published package unchanged.** The `qs` override in
  the dev tree moves to `^6.16.1` and resolves 6.17.1. In `website/`: `qs`
  6.16.2, `joi` 17.13.9 and `follow-redirects` 1.16.2 within their ranges.
  Still open: `minimatch` in the dev tree, fixed only in the new minimatch 11
  major its parents do not admit yet; the `minimatch` 3.1.5 that
  `serve-handler` pins in `website/`, which does not contain the affected code;
  and `deepmerge` under `@svgr`, which has no fixed version.

- **Dependency advisories published on 2026-10-25, published package
  unchanged.** The dev tree takes `body-parser` 2.4.0, `fast-uri` 3.1.9 and
  `zod` 4.6.7 within their ranges, and the `multer` override moves to `^2.5.0`.
  In `website/`: `body-parser` 1.20.9, `fast-uri` 3.1.9 and `launch-editor`
  2.14.2 within their ranges, and the `serialize-javascript` override moves to
  7.1.4, which also clears the low-severity Docusaurus chain reported through
  it. Both trees now audit clean.

- **Dependency advisories, published package unchanged.** The dev tree takes
  `proxy-addr` 2.0.8 (GHSA-jqcg-44mw-7w3h, critical, through Express). In
  `website/`: `shell-quote` 1.12, `compression` 1.8.2, `source-map-js` 1.2.2 and
  `proxy-addr` 2.0.8 within their ranges, and overrides for `tinypool` `^2.1.2`
  and `postcss-selector-parser` `^7.1.6`, past the major their parents ask for
  (see the guidelines' security section for how the build proves them). `braces`
  is still the one advisory with no fix.

- **Tooling: the cognitive complexity gate moved from ESLint to Biome**, as
  `@nest-native/jobs` did. No change to the published package: this repo only
  used ESLint for `sonarjs/cognitive-complexity`, with `@typescript-eslint/parser`
  there to parse TypeScript, and that parser refuses TypeScript 7 outright, so a
  lint dependency was gating the compiler. Biome enforces the same ceiling of
  15 with `complexity/noExcessiveCognitiveComplexity` (config in `biome.json`),
  has no TypeScript dependency, and drops the ESLint toolchain from the dev
  tree. Its metric is its own implementation of the SonarSource definition and
  scores slightly higher at identical code, and it cannot report below 2, so
  `complexity:report` lists the non-trivial functions.

CI, docs, and Dependabot only — no package change; both packages remain at
0.4.0.

- **NestJS 12 support is now a tested claim, not a declared one.** The adapter
  already published `@nestjs/common` / `@nestjs/core` peers of
  `^10.0.0 || ^11.0.0 || ^12.0.0`, so nothing changes for consumers, and the
  devDependencies and the lockfile stay on 11.x. What changed: the
  informational 12-alpha canary (typecheck only, `continue-on-error`) is
  replaced by a blocking `nestjs-latest-major` CI leg that installs
  `@nestjs/*@^12` on top of the 11.x lockfile in every workspace (`--no-save`),
  proves from inside every workspace that each `@nestjs/*` package it
  installed resolved to 12 from the root `node_modules`, and runs the adapter
  typecheck, both suites, and the sample matrix.
- **Every end of the peer range is now a CI leg, with the floors pinned and
  explained.** The `nestjs-latest-major` leg above and the typecheck-only
  10/11 matrix (whose `^10` floated and whose `11` entry was the lockfile
  again) are replaced by one `nestjs-compat` matrix: `10 floor` pinned
  exactly to `10.3.2` (the first 10.x whose `reflect-metadata` peer admits
  the `^0.2` this repo pins), `11 floor` pinned exactly to `11.0.0`, and `12`
  on `^12.0.0`, each running the adapter typecheck, both suites, and the
  sample matrix. `scripts/check-nestjs-resolution.mjs` (replacing
  `check-nestjs-major.mjs`) proves the exact version from inside every
  workspace and checks every peer range in the NestJS ecosystem against the
  final tree; it also runs against the lockfile in `release:check`. No
  published range changed.
  Nothing was broken on 12: the adapter has no deep `@nestjs/*` imports
  (NestJS 12 is ESM-only, so a directory import such as
  `@nestjs/common/interfaces` would not resolve) and no lifecycle hooks (12
  reordered them by module level). Dependabot's peer group now includes majors,
  so the next NestJS major arrives as one installable PR rather than one
  `ERESOLVE` per package. Docs gained a support-policy page with the
  compatibility table and the peer-major recipe. The 12 end of the range
  needs Node.js `>=22.12`, where `require(esm)` is no longer behind a flag
  (the adapter is CommonJS and loads the ESM-only 12 through it); `engines`
  stays `>=22` because the 10 and 11 ends do not need more, and every
  compatibility table says so. A new `release:check:compat-tables` step pins
  those tables, the adapter README, and the guidelines' support line to the
  manifests' `engines` floor and peer ranges.

## 0.4.0

A feature release: an identity-normalization control (closing a case/whitespace
lockout bypass), a bulk administrative unlock, and an audit-logging recipe —
from a feature-by-feature comparison against django-axes.

### `@authlock/core`

- **Added per-dimension identity `normalize`** — a `Record<dimension, (value) =>
  string>` on the policy, applied to each identity value before key derivation
  on every path (check / record / reset). Without it, `Alice`, `alice`, and
  `alice ` hash to three different counters, so a case-insensitive login could
  be brute-forced past the limit by varying case or whitespace — a bypass the
  docs previously only warned about. Normalizers are validated at construction
  (each entry must be a function). Fully backward compatible: omit `normalize`
  and behaviour is unchanged.
- **Added `LockoutManager.resetAll()`** and a `clearAll()` method on the
  `LockoutStore` seam (implemented by the in-memory and all three Drizzle
  stores) — a bulk administrative "unlock everyone" for incident response,
  distinct from the window-based `pruneExpired()`. Additive: the default
  behaviour is unchanged unless you call it. (Unlocking a single identity
  across a combination-key parameter remains unsupported by design — the
  hashed key can't be reversed to a dimension; use `reset(id)` for
  single-dimension parameters or `resetAll()` for the whole store.)

### `@nest-native/lockout`

- **Added `LockoutService.resetAll()`** — the adapter pass-through for the bulk
  unlock above.

- Docs: an "Audit logging" recipe — how to build a forensic trail from your own
  `reportFailure`/`reportSuccess` call site plus the `onLockout` and `logger`
  hooks (there is no per-failure hook by design), always recording identity
  dimensions and never the credential.

## 0.3.1

`@nest-native/lockout` only (`@authlock/core` unchanged at 0.3.0).

- **`LockoutModule.forRootAsync` `useFactory` is now typed `(...args: any[])`**,
  matching NestJS's own `FactoryProvider.useFactory`. Previously it was
  `(...args: unknown[])`, so a factory declared with a **typed** injected
  parameter — the common case, e.g. `(db: MyDatabase) => ({ store: ... })` fed by
  `inject` — did not assign under `strictFunctionTypes` and forced callers to
  widen to `unknown` and re-narrow. Surfaced while integrating the adapter into a
  real app. No runtime change.
- Docs: a note that on non-HTTP transports (tRPC, GraphQL, WebSocket) you use
  `LockoutService` in your handler rather than `LockoutGuard`, since the guard's
  default extractor assumes the credential is in the HTTP request body.

## 0.3.0

A security-hardening release from a design review + an adversarial audit against
the django-axes/DRF vulnerability history. **Includes one behavior change and a
store-schema change — see Migrating below.**

### `@authlock/core`

- **Fixed: escalating (tiered) cooloff leaked unthrottled guesses.** The cooloff
  now cools off from the MOST RECENT failure (`lastFailureAt`), not the window
  start, so every failed attempt re-locks the identity — closing a gap where, in
  a tiered config, an attacker got a burst of free guesses between the base lock
  and the next tier. The window (and the maximum lockout duration) is still
  measured from the first failure, so a sustained attacker cannot keep a victim
  locked out beyond `windowMs`.
- **Added `last_failure_at`** to `FailureRecord` and every Drizzle table.
- **Tier validation.** The constructor now rejects tier configs that would
  silently weaken the control: non-integer / non-positive / `NaN` `atFailures`,
  non-finite / non-positive `cooloffMs`, duplicate thresholds, and — importantly
  — a **non-monotonic** schedule (a higher failure count that would lock for
  *less* time, which an attacker could use to self-unlock early).
- **`onLockout` now fires on tier escalations**, not just the initial lock (once
  per escalation; best-effort under MySQL concurrency).
- Docs: a security section covering the `X-Forwarded-For` / proxy-trust spoofing
  class (bypass and victim-DoS), identity normalization, store-growth bounding
  via scheduled `pruneExpired` + upstream rate limiting, and the fail-open
  behavior during a store outage.

### Migrating from 0.2.x

The Drizzle stores gained a `last_failure_at` column. The lockout table is
ephemeral (transient counters), so the simplest migration is to **drop and
recreate it** from the updated `*LockoutTable()` factory. To migrate in place
instead: `ALTER TABLE lockout_attempts ADD COLUMN last_failure_at <bigint|integer> NOT NULL DEFAULT 0`
(the in-memory store needs nothing). The `LockoutManager` API is unchanged; if
you read `FailureRecord` directly, note the added `lastFailureAt` field.

## 0.2.0

Completeness + safety follow-up after a design review of 0.1.0.

### `@authlock/core`

- **Added `LockoutManager.reset(identifiers)`** — administratively unlock an
  identity by clearing its counters unconditionally (ignores `resetOnSuccess`
  and the whitelist). `recordSuccess` remains the "a login succeeded" call; this
  is the "an admin unlocked this user" call, which the API previously lacked.
- **Config validation** — the constructor now throws when `limit < 1` or
  `cooloffMs <= 0`, instead of silently accepting a configuration that would
  disable the lockout entirely. A security control that quietly does nothing is
  worse than a startup error.
- Docs: a prominent warning that locking by `['username']` alone is a
  denial-of-service vector (an attacker can lock a victim out by name) with
  mitigations, and how to unlock an identity.

### `@nest-native/lockout`

- **Added `LockoutService.reset(identifiers)`** — the adapter pass-through for
  the administrative unlock above.
- Docs: fixed the API reference (the adapter exports `VERSION`, not the
  previously-documented `CORE_VERSION`); documented `reset`.

## 0.1.0

The first published release (both packages).

### `@authlock/core`

- **The lockout engine.** `LockoutManager` with `check` (read-only pre-auth
  gate), `recordFailure`, `recordSuccess`, and `pruneExpired`. Failure limit →
  lockout, base + **tiered cooloff** (escalating by failure count), a
  failure-counting window, reset-on-success, a whitelist predicate, a
  `Retry-After` hint, and an `onLockout` transition hook. Multi-key evaluation:
  a lock trips if **any** configured parameter (e.g. `['username']`, `['ip']`)
  reaches the limit; the decision reports the most restrictive retry-after.
- **fail-open by default**, `failMode: 'closed'` to deny on store error. Keys
  are derived by hashing identity dimensions with `node:crypto`, so raw
  credentials never reach a store.
- **Stores.** `InMemoryLockoutStore` (single-instance) plus Drizzle stores at
  `@authlock/core/{drizzle,postgres,sqlite,mysql}` — each an atomic
  create-or-increment-with-window-reset in a single statement, so concurrent
  attempts across instances count exactly once. `drizzle-orm` stays an OPTIONAL
  peer; the root entry is zero-dependency.
- 100% coverage; verified against real Postgres + MySQL (incl. a concurrency /
  no-lost-updates test) as well as in-process pglite/better-sqlite3.

### `@nest-native/lockout`

- **The NestJS adapter.** `LockoutModule.forRoot` / `forRootAsync`,
  `LockoutGuard` (reject-if-locked → HTTP 429 + `Retry-After`, applied
  pre-authentication; Express and Fastify responses), and `LockoutService`
  (`check` / `reportFailure` / `reportSuccess`) — the explicit call site an app
  uses, since NestJS has no ambient auth-failure signal. Default identity
  extractor (body username, `req.ip`, user-agent; no `X-Forwarded-For` trust)
  with an override hook, and `failMode` wiring. Builds on stable Nest primitives
  so the same code runs on NestJS 10, 11, and 12.

### Samples & docs

- A framework-free `@authlock/core` showcase, a bare-**Express** neutrality app,
  and a **NestJS** reference app — all three drive the full lockout flow (two
  over real HTTP) and run in CI. READMEs document quick-start usage, the Drizzle
  store story, and a Passport recipe.
