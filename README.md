# T3 Docker Scaffold

A reusable template repository providing a Dockerized local dev environment for
T3-stack projects (Next.js, tRPC, Drizzle, Postgres). See `CONTEXT.md` for
terminology and `docs/adr/` for the architectural decisions behind this setup.

## Setup

```sh
git clone <this-repo-url>
cd t3-docker-scaffold
cp .env.example .env
docker compose up -d
npm run db:migrate   # or: docker compose exec app npm run db:migrate
```

Then open:

- The app: http://localhost:3000 (published port from the `app` service)
- Drizzle Studio: the port configured by `DRIZZLE_STUDIO_PORT` in `.env`
  (default `4983`)

The app ships with the T3 "Stock" example (a `post` router backed by a
Drizzle-managed Postgres table) so there's something real to click through
and query once the stack is up. Verify it end-to-end by creating a post from
the homepage and confirming it shows up in Drizzle Studio's `post` table.

Both migration workflows apply against the same containerized `db` service:
host-installed npm scripts (`npm run db:migrate`, primary — see
`docs/adr/0003-host-scripts-primary-migration-path.md`) or their
`docker compose exec app npm run db:migrate` equivalents (fallback, no host
Node required). See [Database: migrations and seeding](#database-migrations-and-seeding)
below for the full command table.

## Manual smoke-test checklist

CI (see `.github/workflows/`) covers lint, typecheck, build, and automated
tests, but a few properties only show up when the stack is actually running.
Check these by hand after cloning or after touching the Docker setup:

- [ ] **Hot reload on host file save** — with `docker compose up` running,
      edit a string in `src/app/page.tsx` on the host and confirm the
      browser at `http://localhost:3000` updates without a manual rebuild.
- [ ] **Postgres data survives a restart** — create a post via the app (or
      insert a row via Drizzle Studio), run `docker compose down` then
      `docker compose up -d`, and confirm the row is still there. Data lives
      in the `db-data` named volume, so it should outlive the containers.
- [ ] **Drizzle Studio reachable on its published port** — visit
      `http://localhost:${DRIZZLE_STUDIO_PORT}` (default `4983`) and confirm
      the `post` table and its rows are visible.
- [ ] **Container-only fallback works with no host Node install** — without
      running any `npm` command on the host, run
      `docker compose exec app npm run db:migrate` against a fresh `db`
      volume and confirm the app still serves working pages afterward. This
      proves the container path alone is sufficient to stand up the stack.

## Auth

NextAuth.js is intentionally **not** included in this scaffold — see
`docs/adr/0002-auth-omitted.md`. Auth strategy and provider choice vary too
much per downstream project to pick a sensible default here, and ripping out
an unused auth config is more work than adding one when it's actually
needed.

To add auth to a project created from this template, follow the [NextAuth.js
setup guide](https://next-auth.js.org/getting-started/introduction) (or
Auth.js for newer versions) directly: install the package, add the
`[...nextauth]` route handler under `src/app/api/auth/`, configure providers,
and wire `src/env.js` to validate any new auth-related environment
variables the same way it already validates `DATABASE_URL`.

## Out of scope

Per `docs/adr/0001-dev-only-docker-scope.md`, this scaffold covers local
development only. The following are explicitly left to each downstream
project to decide and implement:

- **Production deployment** (hosting platform, CI/CD to prod, etc.)
- **A production Docker build target** — the `Dockerfile` here is
  single-stage and dev-only; there is no prod stage or
  `docker-compose.prod.yml`
- **Production database provisioning** — the scaffold's Postgres is a local
  container with a named volume, not a production-ready managed database

Building these now would mean guessing at infrastructure that doesn't exist
yet, and downstream projects would likely delete or rewrite it anyway.

## Database: migrations and seeding

Drizzle migrations run via host-installed npm scripts as the **primary**
workflow (requires Node on the host, but gives full IDE/editor integration —
see `docs/adr/0003-host-scripts-primary-migration-path.md`). Every script also
has a `docker compose exec app` equivalent that works with no Node installed
on the host.

The initial migration for the Stock example's schema is already generated and
checked into `drizzle/` — a fresh clone only needs one migrate command, not a
`db:generate` first.

| Purpose                 | Host (primary)       | Container (fallback)                         |
| ------------------------ | --------------------- | ---------------------------------------------- |
| Apply migrations          | `npm run db:migrate`   | `docker compose exec app npm run db:migrate`   |
| Generate a new migration  | `npm run db:generate`  | `docker compose exec app npm run db:generate`  |
| Push schema without a migration file | `npm run db:push` | `docker compose exec app npm run db:push` |
| Open Drizzle Studio (CLI) | `npm run db:studio`    | `docker compose exec app npm run db:studio`    |

The host path connects to Postgres via its published port (`POSTGRES_PORT` in
`.env`); the container path connects to the `db` service directly. Both apply
against the same database.

The Stock example does not ship a seed script, so there is no `db:seed`
script here.

### Quick start

```sh
docker compose up -d
npm run db:migrate   # or: docker compose exec app npm run db:migrate
```

Drizzle Studio is always running at the port configured by
`DRIZZLE_STUDIO_PORT` in `.env`.
