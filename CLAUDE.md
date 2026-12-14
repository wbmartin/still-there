# still-there

Still There (`APP_SLUG=stillthere`, `APP_DISPLAY_NAME="Still There"` in
`etc/app.env`): a Raspberry Pi base-station monitor (`src/pi-agent/`)
that watches a BLE wristband and checks in with a Go stdlib `net/http` +
`pgx` API (`src/api-srv`), a React 19 / TypeScript / Vite / Mantine web
app (`src/web-app`), and a shared inbound Telnyx SMS relay
(`src/sms-relay`) for contact replies.

## Layout

- `bin/` — numbered scripts: `1xx` build, `2xx` run, `3xx` tests, `4xx`
  certs, `5xx` db, `6xx` deploy. Each one: `doc/902-project-commands.md`.
- `etc/app.env` — the app's identity (`APP_SLUG`, `APP_DISPLAY_NAME`);
  every `bin/` script derives names from it. `DERIVING.md` + `bin/000-rebrand`
  record how it was derived.
- `etc/` — environment files. `prd-deploy.env` drives the laptop half
  of the deploy, `bin/600-deploy-prd` (no inline defaults in the script).
- `infra/prd-wbm/` — mirror of `/srv/prd-stillthere/{bin,etc}` on the one
  host, `prd-wbm` (shared with gsd): the install and rollback scripts,
  env files, unit, nginx sites, fail2ban jail. Scripts deploy verbatim
  (no secrets, no per-host values); every value comes from `etc/*.env`,
  whose repo copies are redacted `SERVERONLY`. Names derive from the app
  root's basename (`bin/300-run-tests infra` checks the scripts and runs
  them on a fake root). Owner-run host-ops scripts live under
  `infra/prd-wbm/ops/GSD-T<n>/` (one directory per work item, e.g.
  `NN-<what>.sh`).
- `src/api-srv/cmd/` — only shipped binaries (`server`, `migrate`); a
  tool or load generator lives outside it (`src/load-test`).
- `src/api-srv/sql/` — `migrations/NNNN_name.sql`, embedded in
  `cmd/migrate`. This is the **only** way a schema change reaches a
  database; never hand-run DDL. Seed and test data are `fixtures/`,
  never a migration. Also `roles.sql` (local dev roles).
  Read the resulting schema in `doc/003-schema-reference.sql` (generated
  by `bin/510`; the gate fails when it is stale). Dev database:
  `bin/205-migrate-db`.
- `doc/` — reference docs. Runbooks: `doc/320-prd-wbm-deploy.md` (first
  install, every release, rollback), `doc/340-db-host-setup.md`,
  `doc/350-repository-reset.md`, `doc/310-api-srv-cert-renewal.md`.
  Accepted guideline exceptions: `doc/990-guideline-exception-register.md`.
- `scripts/` — repo checks the gate calls: `check-doc-paths.sh` (every
  backticked repo path in a doc exists; `bin/300-run-tests docs`) and
  `check-prd-install.sh` (`bin/300-run-tests infra`).

## Conventions

The rules that bite on every change. Long form: `doc/900-database-guidelines.md`
(schema, tenant isolation, and `stillthere-migrate`),
`doc/905-config-guidance.md` (flat `KEY=VALUE` env files, no env-var lookups),
`doc/904-python-guidance.md` (pytest and scripts), and
`doc/110-security-architecture.md` (trust boundaries and per-table isolation
tests). Accepted exceptions to the `doc/` guidelines live only in
`doc/990-guideline-exception-register.md`.

- Security checks are called explicitly in each handler (JWT → rate limit →
  CSRF → authorization → `CheckAllChecksComplete`); exceptions are written in
  the handler, not hidden in middleware. Non-negotiable.
- A list is `fooList` / `foo_list`, never a plural — variables, functions
  (`getUserList`), endpoints (`/exampleList`). Verbose names over terse
  (`tagCache`, not `tc`); a variable holding an `ExampleRepository` is
  `exampleRepository` (Go receivers may be one letter).
- Go gate (`bin/300-run-tests go`, every module): `gofmt -l` empty,
  `go vet` and pinned `staticcheck` with zero findings. Fix the code;
  `//lint:ignore <check> <reason>` only where the finding is wrong.
- Web gate (`bin/300-run-tests unit`): `eslint . --max-warnings 0` before
  vitest; check only, never `--fix`.
- A gate run leaves `git status` as it found it (checked at the end):
  test output goes under `tmp/` or is gitignored.
- Tests (`tests/README.md`, Writing tests): a "not in Y" check first
  proves Y was read; OS probes work on macOS and Linux; detectors are
  anchored; a missing prerequisite fails. The gate fails any skipped
  test but a live one (`TestLive...` / `test_live_...`, run only with
  `<SERVICE>_LIVE=1`, which nothing in the gate sets).
- Docs gate (`bin/300-run-tests docs`): a backticked repo path in a doc
  exists. A deleted file is named in prose without backticks; a real
  name outside the tree (bundle, host) goes in
  `scripts/doc-paths-allow.txt` with its reason; a placeholder is
  written `<entity>`.
- Web: call the API only through `apiJson` (`utils/api.ts`); `console.*`
  only in `utils/report-error.ts`; file names kebab-case; a file that
  mirrors a Go file names it in its header (`constants/api.ts`,
  `constants/grants.ts`).
- Go and web mirrors are hand-coded and drift-tested: Go writes a fixture,
  vitest replays it (`src/web-app/tests/contract.test.ts`;
  `bin/305-update-grants-fixture` after a grant change).
- Go dependencies: pin below a release that raises the `go` line in
  `src/api-srv/go.mod`, unless that bump is the point of the change.
- Host steps: any host-side change is packaged as an owner-run script under
  `infra/prd-wbm/ops/GSD-T<n>/` (one directory per work item, run locally
  with `bash <script>`). Agents never run sudo host steps directly.
- Customer data never in git: source exports and anything derived from
  them live outside the repo; fixtures and mock data are synthetic
  (`DERIVING.md` section 2). That includes the customer's people: docs
  and commit messages name them by person id or role, never by name. A
  leak costs a new repository; a committed name stays in history until a
  reset (`doc/350-repository-reset.md`).
- Show only what the code verified: a count counts confirmed results, a
  metric is measured or absent, a missing value stays missing. Nothing
  fabricated reaches a screen, report or log.
- Git: summarize a PR from `git diff`, not memory, in markdown with headings.

## Work items

Work items and release plans are tracked externally, not in the repo.
Never commit tracker URLs, UUIDs, or tokens.

## Branches

`main` is the default branch and what deploys to `prd-wbm`
(`doc/320-prd-wbm-deploy.md`); there is no `uat` branch or UAT host.
`dev` is the integration branch, shared on `origin`. Feature branches
are `feature/<slug>`, cut from `dev` and merged back into `dev` when
their work is done. `dev` reaches `main` by a PR, opened only with staff
approval after the full gate (`bin/300-run-tests all`) passes on `dev`;
only staff advance `main`, and agents never merge into it without that
approval.
