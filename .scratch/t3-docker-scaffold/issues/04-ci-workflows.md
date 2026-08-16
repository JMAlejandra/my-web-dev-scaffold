# 04 — CI workflows (lint, typecheck, build, test)

**What to build:** Every pull request gets four independent CI checks — lint, typecheck, build, and test — with the test workflow exercising real Drizzle queries against a real Postgres instance.

**Blocked by:** 01, 03

**Status:** ready-for-agent

- [ ] Four separate workflow files — `lint.yml`, `typecheck.yml`, `build.yml`, `test.yml` — each independently triggerable/removable
- [ ] Shared setup (checkout, `setup-node`, `npm ci`) factored into a composite action used by all four, not copy-pasted
- [ ] `test.yml` runs a real Postgres via a GitHub Actions `services:` container, applies the checked-in initial migration (from ticket 03), then runs Jest (Node environment only, no jsdom/RTL) against it
- [ ] `build.yml` runs `next build` (or the Docker image build, or both) to prove the app builds
- [ ] All four workflows run on pull requests and pass against the current state of the repo (Stock example + Docker setup from tickets 01–03)
