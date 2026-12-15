---
name: prd-deploy
description: Ship this app to its one server, prd-wbm (build the Go API, migrator and web app on the laptop, upload the bundle, prepare an owner-run script under infra/prd-wbm/ops/GSD-T<n>/ that migrates, swaps with .prev kept and health-checks, then verify what is live). Use when asked to "deploy", "ship to prd", "release", "what is live", "health check the server", or to roll a release back. The full write-up is doc/320-prd-wbm-deploy.md.
---

# prd deploy

One laptop script, owner-run host-ops scripts under
`infra/prd-wbm/ops/GSD-T<n>/`, and two host scripts; this skill is the
procedure around them. Settings: `etc/prd-deploy.env` (`PRD_SSH_HOST`,
`APP_ROOT`, `SITE_URL`) — read it first; the commands below use its
values.

| | |
|---|---|
| `bin/600-deploy-prd` | laptop: refuses a dirty tree → builds `api-srv` + `stillthere-migrate` (linux/amd64, CGO off) + `web-pub.tar.gz` + `stillthere-api.revision` + `SHA256SUMS` → scp to `$APP_ROOT/incoming/<bundle>/` → prints the bundle name and install target. `--check` is read-only: live revision, unit state, public `/api/health` |
| `infra/prd-wbm/ops/GSD-T<n>/` | laptop wrapper scripts written for the owner to run (`bash <repo>/infra/prd-wbm/ops/GSD-T<n>/NN-<what>.sh`); never raw pasted `ssh ... sudo` commands |
| `infra/prd-wbm/bin/prd-stillthere-install` | host, as root (called by the ops script): checksums → migrate verify / dump / up → swap with `.prev` → restart → health; unhealthy rolls itself back |
| `infra/prd-wbm/bin/prd-stillthere-rollback` | host, as root (called by the ops script): swap live and `.prev` (code and web, never the schema) → restart → health |

**The owner runs every host step.** sudo on the host needs their
password, so Claude never runs the install or the rollback and never
hands over raw ssh/sudo paste commands; it writes the owner-run script
under `infra/prd-wbm/ops/GSD-T<n>/`, hands over the single `bash <path>`
command, and verifies afterwards.

## 1. Build and upload (Claude)

```bash
cd <repo>
git status --short        # must be empty; the script refuses otherwise
git log -1 --oneline      # the commit that will ship; confirm the branch
bin/600-deploy-prd 2>&1 | tail -12
```

Ship what the user named (normally `main` after a merge). Run
`bin/300-run-tests all` first unless it just passed on this commit.

## 2. Prepare ops script and hand off (one line)

Write an owner-run script under `infra/prd-wbm/ops/GSD-T<n>/NN-install.sh`
(for example `01-install.sh`) that guards on the laptop, invokes the
host install for the bundle `bin/600-deploy-prd` uploaded, and logs its
output. Commit the script and give the owner one line to run:

```bash
bash <absolute path>/infra/prd-wbm/ops/GSD-T<n>/NN-install.sh
```

Say which commit it ships and whether migrations are pending
(`git diff --stat <live commit>..HEAD -- src/api-srv/sql/migrations`, the
live commit from `--check`). A release with a migration is forward-only:
say so.

## 3. Verify after the owner says "done"

```bash
bin/600-deploy-prd --check
```

Pass = the revision's `commit=` is the shipped commit, the unit `active`,
`/api/health` answers `"status":"ok"`, and the script exits 0. Report it
as a short table. Claude cannot sign in to the UI; the browser check is
the owner's.

## Rollback

Write an owner-run rollback script under
`infra/prd-wbm/ops/GSD-T<n>/NN-rollback.sh` that invokes
`/srv/prd-stillthere/bin/prd-stillthere-rollback` on `prd-wbm`, hand over
`bash <absolute path>/infra/prd-wbm/ops/GSD-T<n>/NN-rollback.sh`, then
verify with `bin/600-deploy-prd --check`. It swaps, so running it twice
puts the newer release back. It never undoes a migration: if the older
code cannot run on the new schema, the way back is the pre-migrate dump
(doc/320, Rollback) — the owner's call.

## Gotchas

- Working directory resets between turns: always `cd` into the repo.
- The upload fails with "not writable by this login" until the staff
  login is in the deploy group (doc/320, first install).
- Old bundles stay in `$APP_ROOT/incoming/`; the owner prunes them.
- prd-wbm also runs a neighbour site (`NEIGHBOUR_SITE_URL`; its own site, API on 8088, database and
  fail2ban jail). Nothing in this procedure touches them; this app is
  `/srv/prd-stillthere`, port 8090.
