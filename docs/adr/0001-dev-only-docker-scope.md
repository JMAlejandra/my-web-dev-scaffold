# Docker environment is dev-only; no prod Dockerfile stage or compose file

The scaffold's production Postgres/hosting target is undecided and will vary per downstream project (possibly Neon, possibly something else entirely) — it is not something the scaffold itself can know in advance. We decided the scaffold ships only a dev-only, single-stage Dockerfile and a single `docker-compose.yml` scoped to local development: no prod build target, no `docker-compose.prod.yml`.

Building a prod Docker setup now would mean guessing at infrastructure that doesn't exist yet, and downstream projects would likely delete or rewrite it anyway. Production deployment is explicitly left to each downstream project to decide and implement.
