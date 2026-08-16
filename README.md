# T3 Docker Scaffold

A reusable template repository providing a Dockerized local dev environment for
T3-stack projects (Next.js, tRPC, Drizzle, Postgres). See `CONTEXT.md` for
terminology and `docs/adr/` for the architectural decisions behind this setup.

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
