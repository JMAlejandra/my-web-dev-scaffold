# Migration/seed commands run via host-installed npm scripts by default, not container-only

The scaffold's original goal was a fully containerized dev environment requiring no local Node or Postgres install (`docker compose up` alone should be enough). We decided to deviate from that for one workflow: Drizzle migration/seed commands run via host-installed npm scripts as the *primary* path (requires Node on the host), with `docker compose exec app ...` documented as a no-host-Node fallback.

Better IDE/editor integration and faster iteration with Drizzle Kit outweighed strict adherence to the zero-install goal for this specific workflow. The Postgres port is published to the host (configurable via `.env`) specifically to support this. This is a deliberate reversal of the scaffold's original "no local install required" framing — worth knowing so it isn't mistaken for an inconsistency.
