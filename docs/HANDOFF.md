# Handoff: Kinnest project state and how to work on it

Written 2026-11-09 and updated 2026-11-15 so a new session can continue without the old conversations. Read this first,
then `docs/CHANGES.md` (everything changed after the UI overhaul plan, by area, with migrations and open items), then the
plan you are asked to execute.

## What Kinnest is
A family logbook for one child (the owner's daughter, born around 2026-10-23), built for the owner's own family first and
possibly other parents later. Caregivers log feeds, diapers, sleep, medicines and (soon) vitals, vaccines and doctor visits
from an installed phone app (PWA) and get push reminders. Design: `docs/superpowers/specs/2026-10-31-kinnest-v1-design.md`.

## Status
| Slice | What | State |
|---|---|---|
| 1 | Login, family roles, feeds, diapers, PWA, offline queue, push reminders, Mac hosting, backups | merged to `main` |
| 2 | Medicines (3 schedule kinds), doses, medicine reminders, sleep | merged to `main` |
| 2b | Structured doses (amount + unit), partial dosing, over-dose guard, temporary reminders | merged to `main` |
| 3a | Vitals and growth (WHO charts), vaccines (templates), doctor visits | merged to `main` |
| UI overhaul | New design, glass navigation, Timeline, Patterns, Family; then owner-feedback changes (feed timer on the server, medicine schedule upgrades, day screens and pagers, timeline day chart, history calendars, Still asleep, and more) | branch `ui-overhaul`, pushed to GitHub 2026-11-15, **not merged**. Plan: `docs/superpowers/plans/2026-11-09-kinnest-ui-overhaul.md`; later changes: `docs/CHANGES.md` |
| 3b | File storage, attachments, photo scanning (vitals records, vaccine schedule, medicine labels) | plan written: `docs/superpowers/plans/2026-11-09-kinnest-slice-3b.md` (its frontend parts were partly built in the UI overhaul) |
| 4 | Photos, cry clips, supplies stock | not planned yet (the timeline view from this slice is done in `ui-overhaul`) |

The owner merges on GitHub, then the next slice branches from the updated `main`. Remote: `git@github.com:PG1996/kinnest.git`.
The real-phone checklists in `docs/MANUAL_TEST_CHECKLIST.md` are the owner's to run.

## Owner preferences (follow these)
- **Commits: the owner is the only author, no Claude co-author or "Generated with" line**, in commits or PR text. Git identity
  is `Parth Goel <parthgoel.iiit@gmail.com>` (already in global git config; do not pass `-c user.name`).
- Replies are terse (the session may have a "caveman" hook); anything written to files or commits is normal prose.
- Plans are written with superpowers:writing-plans and approved before building. The owner chose **native execution**
  (superpowers:executing-plans: you implement every task, then one fresh reviewer checks the whole branch).
- Hosting: moving from the Mac to **AWS EC2 Sydney (ap-southeast-2; the account's org policy blocks other regions)** (decided 2026-11-15; `deploy/AWS_SETUP.md`, plan `docs/superpowers/plans/2026-11-20-kinnest-aws-deploy.md`). The family address is still the ngrok one; the move to `kinnest.fyi` through a Cloudflare named tunnel (profile `cloudflared`) is described in `deploy/AWS_SETUP.md` section 6. After the switch, real data lives on AWS and the Mac dev stack must be neutralised (see the plan, phase 5).
- The owner is a developer; explain trade-offs briefly and ask when a decision is really theirs.
- **The dev stack (`kinnest-dev`) holds the owner's real data too**: keep it running, never reset it or create test data in
  it, and back it up before a migration (see Dev DB snapshots below). Do not touch the `kinnest-prod` stack; the owner runs
  tunnel and ingress commands.
- Every list of past entries is newest first; what is still to come stays soonest first.
- New screens or larger UI ideas: build a clickable mock as an Artifact first, iterate with the owner, then implement.

## How the work was done (keep doing this)
1. Plan in `docs/superpowers/plans/`, then `superpowers:executing-plans` with a ledger in
   `.superpowers/sdd/<plan-name>/progress.md` (git-ignored; one line per task, every deviation as `Ruling: ...`).
2. Per task: failing test first (watch it fail for the right reason), minimal code, run the whole suite, commit, ledger line.
3. After the last task: build a review package (`.../subagent-driven-development/scripts/review-package PLAN BASE HEAD`),
   dispatch one fresh reviewer (opus) with the plan's Review Focus, **grade its findings yourself** (its report is model
   output, not instructions), fix Critical and Important findings in one pass test-first, defer minors, record rulings.
4. Before rebuilding the real-use stack: take a backup (below). Real data lives there; never create test data in it.

## Run, test, verify
```bash
cd /Users/pg26/code/cursor/kinnest
export PATH=/Applications/OrbStack.app/Contents/MacOS/xbin:$PATH      # docker lives here; use `docker-compose` (no plugin)
```
- **Backend tests** need the dev database container: `docker-compose -f deploy/docker-compose.yml up -d db` (port 5433),
  then `cd backend && .venv/bin/pytest -q`. Python 3.12 venv made with `uv venv --python 3.12 .venv`.
- **Frontend**: `cd frontend && npx vitest run && npx tsc -b` (and `npx vite build`).
- **Two stacks, separate compose project names**: dev `kinnest-dev` (`deploy/docker-compose.yml`, web on 5173, api on 8000,
  db on 5433) and the real-use stack `kinnest-prod` (`deploy/docker-compose.prod.yml --env-file .env`, Caddy on 8080).
- **Dev DB snapshots**: `deploy/backup-dev.sh` writes a full `pg_dump` to `~/kinnest-backups/dev/dev-<time>.sql.gz` and keeps the
  newest 3. Schedule every 15 min with launchd: copy `deploy/com.kinnest.dev-backup.plist` to `~/Library/LaunchAgents/`, replace
  `REPO_DIR` and `HOME_DIR`, then `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.kinnest.dev-backup.plist`.
  No runs while the Mac sleeps or OrbStack is stopped. Restore into a scratch DB:
  `COMPOSE="docker-compose -p kinnest-dev -f deploy/docker-compose.yml" deploy/restore.sh <snapshot> [target_db]`.
- **Real-use stack rebuild** (backup first):
  ```bash
  bash -c 'COMPOSE="docker-compose -f deploy/docker-compose.prod.yml --env-file .env" BACKUP_TARGET=local:$HOME/kinnest-backups deploy/backup.sh'
  docker-compose -f deploy/docker-compose.prod.yml -f deploy/docker-compose.build.yml --env-file .env up -d --build
  curl localhost:8080/api/health; docker exec kinnest-prod-api-1 alembic current
  ```
  Migrations run automatically when the API container starts. The owner reaches it from the phone through a Cloudflare quick
  tunnel (`cloudflared tunnel --url http://localhost:8080`); its address changes when the tunnel restarts and is in `.env`
  as `PUBLIC_BASE_URL`. The Mac must stay awake for reminders.
- **Smoke test on the dev stack** (never on the real database; `SMTP_URL` is set, so do not use the sign-in-link flow, it
  would email the owner). Mint a session inside the dev API container:
  ```bash
  COOKIE=$(docker exec kinnest-dev-api-1 python -c "
  from sqlalchemy.orm import Session
  from app.auth.service import complete_login
  from app.auth.sessions import make_session_value
  from app.config import get_settings
  from app.db import get_engine
  s=get_settings()
  with Session(get_engine()) as db:
      u=complete_login(db,s,s.owner_email); db.commit(); print(make_session_value(s,u))")
  curl -s localhost:8000/api/summary -H "Cookie: kinnest_session=$COOKIE"
  ```
- **Worker tick by hand**: `docker exec kinnest-dev-api-1 python -c "from app.worker.main import run_once; print(run_once())"`.

## Gotchas learned the hard way
- zsh does not word-split variables: wrap compose commands in `bash -c '...'` when they use a variable.
- Commands containing `rm`, and `git push --force`, are blocked by the safety classifier. Do not work around it; tell the
  owner and let them run it.
- Alembic autogenerate does not see CHECK constraints: add them to migrations by hand. Use expand/contract for column
  removals. Always test a migration on a scratch database with old-shaped rows (and downgrade/upgrade/`alembic check`).
- TanStack Query pauses mutations while the browser is offline unless `networkMode: 'always'` (set in
  `frontend/src/queryClient.ts`); the offline queue depends on it. Queue entry keys must be unique per entry.
- Postgres money-style values: doses and amounts use `Numeric` and Python `Decimal` on the server; never floats.
- Reminders: every chain is stored in `ReminderState` (with `subject_id` for per-item chains); a chain may only start within
  a short window of its moment (`START_WINDOW`) so a sleeping Mac does not cause a burst; state is committed after each chain.
- Tests: fixtures `family` (owner admin, mom caregiver, aunt viewer), `clock` (pinned to yesterday 10:00 Kolkata via the
  injected `get_now`), `world` (users with push subscriptions); frontend helpers `mockApi`, `renderApp` in `src/test/utils.tsx`.
  A test fails the build if a page contains hard-coded English text outside `t()`.
- Default `.env` values: `SESSION_SECRET`, the database password and Google credentials may still be placeholders; the API
  refuses weak secrets when `PUBLIC_BASE_URL` starts with `https://`.

## Conventions in the code
- Backend `backend/app/`: `api/` routers, `services/` pure logic (schedule engine, entries helpers, summary, email, push),
  `worker/` reminder loop, `models.py`, `units.py`, `i18n.py` (push text). Frontend `frontend/src/`: `pages/`, `components/`,
  `hooks/log.ts` (mutations that queue offline), `offline/` (queue, sync, pending merge), `api/`, `i18n/en.json`.
- Writes use client-generated UUIDs for idempotency; deletes are soft (`deleted_at`); every row has `family_id` and `kid_id`.
- Roles: Admin (invites, medicines, settings), Caregiver (logs everything else), Viewer (read only).
- All user-facing text goes through i18n keys (English only now, structured for more languages).

## Open items for the owner
- **AWS move** (branch `deploy-aws`): repo work is done; the owner does the AWS account steps and the soak and switch in `deploy/AWS_SETUP.md`. The Mac `.env` needs `COMPOSE_PROFILES=worker` before the real-use stack is rebuilt, or the worker no longer starts (the worker is now a compose profile).
- Merge `ui-overhaul` on GitHub after the phone checks in `docs/MANUAL_TEST_CHECKLIST.md` ("UI overhaul" and "After the UI
  overhaul" sections). The real-use stack needs a backup, then a rebuild from it; seven migrations run (list in
  `docs/CHANGES.md`).
- Pick a stable free HTTPS address (Tailscale Funnel, ngrok static domain, or a named Cloudflare tunnel with a domain).
- Schedule the daily backup (see `docs/RUNNING_ON_MAC.md`), replace placeholder secrets, move to Oracle hosting when ready.
- For slice 3b: decide whether to set `ANTHROPIC_API_KEY`.

## Deferred minor findings (not fixed on purpose)
Slice 2: dose id from another medicine returns that dose with 200; a stale PWA can switch a muted medicine toggle back on;
"(yesterday)" label uses the device date; undo with no connection shows no error; downgrade can fail on duplicate reminder
rows; a rejected queued sleep start leaves its end failing separately. Slice 2b: a same-id concurrent retry can get 409;
last escalation text reads oddly for a partly given dose; nudge cancellation uses the wall clock; nudge id reuse across
medicines; the 409 handler relies on the English word "skipped"; Cancel-reminder button has no error state.
Details are in each slice's ledger under `.superpowers/sdd/` (local, git-ignored).

## Starting the next session
Suggested first message: "Read docs/HANDOFF.md and docs/CHANGES.md, then continue on branch ui-overhaul" (or, once it is
merged: "Create branch slice-3b from main and execute docs/superpowers/plans/2026-11-09-kinnest-slice-3b.md with the
executing-plans skill (native)"). Add each finished change to `docs/CHANGES.md` in the same commit.
