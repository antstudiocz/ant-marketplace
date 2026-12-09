# Dokploy deployment skill

## Goal and scope

Add one instruction-only public skill (`dokploy-deployment`) serving as the team's unified deployment blueprint and interactive workflow for **Astro**, **Next.js**, and **Laravel / Filament** projects on Dokploy.

Core requirements:
- Build, test, and publish application images on GitLab CI runners (never on target application servers) and pull pinned immutable references through Dokploy's Docker provider or Compose.
- Interactive per-step `yes/no` confirmations (target server selection, CI build & image pinning, Dokploy environment variables separated into public values vs. secrets, daily R2 database backups, persistent data / R2 volume backups, container CPU/RAM limits).
- Per-user local Dokploy API authentication (`~/.config/dokploy/secrets.env`, mode `0600`, plus Windows equivalent and CLI onboarding) while keeping personal keys out of CI and repositories.
- Evidence-based stack routing across single-unit and multi-unit monorepo projects, without adding any runtime, hooks, or synthetic validator framework.

## Verification matrix

| Area | Verification evidence | Status |
| --- | --- | --- |
| Stack selection & multi-unit routing | Forward-tested across representative Astro+CMS monorepo, standalone Next.js, and Laravel/Filament checkouts (including transitive Filament detection and startup-migration conflict handling) | Passed |
| Local Dokploy API access | Verified `curl` with `x-api-key` from `~/.config/dokploy/secrets.env` (`HTTP 200` on `server.all`, `destination.all`, `registry.all`, `project.all`, `application.one`, `postgres.one`); identified bare `Python-urllib` default `User-Agent` as the cause of Cloudflare `403 / 1010` rejections | Passed |
| First install, digest pinning & limits | Live staging pilot verified GitLab CI image build, Dokploy Docker provider `@sha256` digest pinning for separate web and CMS units, preserved HTTP Basic Auth and CMS admin health (`200`), and applied string-typed byte/nanocore CPU & RAM limits across web, CMS, and PostgreSQL with post-deploy readback (`done`) | Passed |
| Daily R2 database backup & isolated restore | Configured daily scheduled PostgreSQL R2 backup (`0 2 * * *`, project/env-scoped prefix, retention `7`), triggered manual backup, verified archive arrival in R2, downloaded via `POST /api/backup.getDownloadUrl`, confirmed gzipped `PGDMP` custom-format (`*.sql.gz`), and restored cleanly (`exit 0`) into an ephemeral isolated `postgres:17-alpine` container verifying 40 restored tables | Passed |
| Live R2 volume backup | Configured daily online Docker named-volume backup (`turnOff: false`, `0 3 * * *`, retention `7`) on a development Laravel CMS unit, triggered `POST /api/volumeBackups.runManually`, verified `.tar` archive arrival in R2, and confirmed zero app downtime (`done`) | Passed |
| Laravel / Filament live topology | Audited 27 running Laravel/Filament Dokploy services; verified shared digest-pinned Docker image, separate Applications per `CONTAINER_ROLE`, one-shot `Migrate` with `restartPolicySwarm: {"Condition": "none"}`, port variations (`8080`/`8000`/custom), R2 object storage / shared named volumes, and observed CPU/RAM baselines | Passed |
| Plugin packaging, docs & public-repo hygiene | Synchronized 8 public skills across `AGENTS.md`, `README.md`, `docs/skills.md`, `docs/install.md`, Claude/Codex plugin manifests (`13.11.0`), and `agents/openai.yaml`; passed `claude plugin validate`, `jq empty`, local link/anchor checks, `git diff --check`, and public-repo confidentiality scan | Passed |

## Notes

- Version bump and release publication follow `ant-marketplace-release` separately after merge.
- No client names, internal resource IDs, staging URLs, server hostnames, or private repository URLs are retained in this public repository.
