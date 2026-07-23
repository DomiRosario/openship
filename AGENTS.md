# AGENTS.md

## Cursor Cloud specific instructions

Openship is a Bun + Turborepo monorepo (self-hostable deployment platform). Standard
dev/setup commands live in `CONTRIBUTING.md`, `README.md`, and the root `package.json`
scripts — read those first. Notes below are the non-obvious, cloud-environment-specific
caveats discovered during setup; they are not a full setup guide.

### Toolchain
- Runtime is **Bun** (pinned `bun@1.3.10` via `packageManager`); Node 22 is also present.
  Bun is pre-installed on the VM and symlinked to `/usr/local/bin/bun` (already on PATH).
- The startup update script runs `bun install --frozen-lockfile --linker isolated` — see
  the isolated-linker note below for why `--linker isolated` is required.

### Non-obvious: dashboard dev needs the isolated linker
- `apps/dashboard`'s dev script (`package.json`) launches Next via the **literal path**
  `node_modules/next/dist/bin/next` (relative to `apps/dashboard`). Bun's default hoisted
  linker puts `next` only in the root `node_modules`, so that path does not exist and
  `bun dev` fails with `ERR_MODULE_NOT_FOUND` for `next`.
- Fix: install with **`bun install --linker isolated`** (pnpm-style), which symlinks each
  workspace's direct deps into its own `node_modules`. Lint, tests, build, and both dev
  servers all pass under this layout. The update script already does this — do NOT run a
  plain `bun install` (hoisted), or the dashboard dev server will break.

### Non-obvious: benign nested-lockfile churn
- Any `bun install` re-adds a `"configVersion": 0` line to `apps/email/client/bun.lock`
  and `apps/email/server/bun.lock` (the optional email sub-app's own lockfiles were
  committed by an older Bun). This is harmless format normalization. Leave it uncommitted
  — `git checkout -- apps/email/client/bun.lock apps/email/server/bun.lock` to clean it.

### Running the app (dev)
- `bun dev` runs the two core services concurrently: **API** on `http://localhost:4000`
  (routes are under `/api/...`, e.g. health is `GET /api/health`) and the **dashboard** on
  `http://localhost:3001`. (`CONTRIBUTING.md` mentions `bun dev:local`, which does not
  exist — use `bun dev`.) Other targets: `bun dev:web` (:3009), `bun dev:email`.
- Env files are required and git-ignored: `apps/api/.env` and `apps/dashboard/.env`
  (copied from the matching `.env.example`). The API dev command uses `node --env-file=.env`
  and will hard-fail if `apps/api/.env` is missing. The update script recreates both with
  `cp -n` if absent.

### Non-obvious: zero external services needed for core dev
- With the default `apps/api/.env` (`DEPLOY_MODE=desktop`), the API runs **without Docker,
  Postgres, or Redis**:
  - Database falls back to **embedded PGlite** (a real Postgres) stored at
    **`~/.openship/data`** (NOT in the repo; `DATABASE_URL=file:./dev.db` is effectively
    ignored — PGlite uses `PGLITE_DATA_DIR` or that default dir). Migrations auto-run on
    API boot.
  - Redis is optional: the API logs a harmless `ioredis ECONNREFUSED` then uses an
    in-process fallback (`backup runner: in-process (no Redis required)`).
- Because of `DEPLOY_MODE=desktop`, the dashboard is **auto-authenticated** as a single
  local user ("Local") — there is no login/registration step in local dev; `/register`
  redirects to the dashboard. Actual project *deploys* still need Docker/SSH (or a GitHub
  connection), which are not set up here.

### Verify (canonical commands)
- Lint/typecheck: `bun run --cwd apps/api lint` (API) and, in `apps/dashboard`,
  `npx tsc --noEmit` (CI filters out pre-existing `fumadocs` type errors — see
  `.github/workflows/ci.yml`).
- Tests: `bun run test` (Turbo → vitest; ~720 API tests, no external DB needed).
- Build: `bun run build` (Turbo, all 12 tasks).
