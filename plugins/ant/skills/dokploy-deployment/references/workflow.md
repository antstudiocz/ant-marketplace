# Shared deployment workflow

## Scope and decisions

Inspect CI, production Compose files, Dockerfiles, entrypoints, environment examples, health checks and release scripts. Map each service to its image, command, port, dependencies, configuration, persistent writes, limits and recovery owner. Group services released together into one stack per environment. Preserve independent release boundaries and existing external dependencies.

Follow [Dokploy authentication](authentication.md) before panel access. Verify the panel, organization, project, environment and destination server. Ask **which server** to use unless already named. Check the selection against `GET /api/server.all` or the authorized dashboard and verify Swarm manager access and eligible nodes. Check the target versions, [Dokploy API schema](https://docs.dokploy.com/docs/api) and primary documentation before relying on version-sensitive fields or capabilities.

Before changes, propose the concrete setup and get a separate **yes/no** for each applicable step. Reuse explicit answers. Mark genuinely inapplicable steps, such as database backups for a standalone static site.

1. Target server, environment and Compose Stack configuration.
2. GitLab CI image build and publication, registry pull and release pinning.
3. Dokploy environment variables, including help preparing and entering them.
4. Daily dumps to Cloudflare R2 and independent restore checks for each database (plain SQL for SQL engines, native logical dumps for non-SQL engines).
5. Persistent data in R2 or named volumes with R2 backups.
6. CPU and RAM limits for every service.

Respect each refusal. Continue independent work and report missing, declined or unverified controls. Keep promotion or public cutover pending until required controls are verified. Setup decisions do not grant separate authority for credential changes, deployment, DNS changes, data migration, destructive recovery or changes to shared systems.

For an existing Application or plain Compose deployment, inspect the live configuration before proposing a transition. Map existing images, secret references, routes, volumes, data owners, schedules and rollback targets. Keep it intact until a migration, data handoff and cutover are authorized. Prevent duplicate writers and scheduled jobs. If Stack is unavailable or the existing mode must be retained, explain the constraint and agree on the exception before changing the deployment model.

## Stack definition

Keep the production definition in the repository (typically `docker-compose.prod.yml`). The Dokploy Git source supplies the manifest. Each service pulls a registry `image:`. Exclude `build:`, checkout-dependent mounts, `profiles`, top-level service `restart`, `depends_on` and nested interpolation. Let Dokploy manage the stack name and omit `COMPOSE_PROJECT_NAME`. Use service DNS and bounded dependency retries so services tolerate arbitrary startup order.

- **Routing.** Map each approved HTTPS domain in Dokploy Domains to the public service's internal port. Route to a gateway when the project uses one. Keep databases, caches and workers internal. Avoid host `ports:` for Traefik routes. For shared Traefik on `dokploy-network`, use `isolatedDeployment: false` and verify the ingress service's overlay attachment and connectivity. Limit network membership to the services that need it.
- **Health.** Use a liveness check available inside the image, allow for startup time and set `stop_grace_period` for draining. Check dependency readiness separately. A temporary dependency outage should not restart the entire stack.
- **Rolling services.** For overlap-safe stateless roles with spare capacity, use `deploy.update_config` with `order: start-first`, `parallelism: 1`, a measured monitor interval and `failure_action: rollback`. Define compatible `rollback_config` and `restart_policy`. Verify continuity under load before claiming uninterrupted service.
- **Exclusive roles.** Use a single replica with `stop-first` updates and rollbacks for single-writer volumes and singleton schedulers. Account for downtime. Constrain local volumes to their data-bearing node or use verified shared storage. A same-named local volume on another node can be empty.
- **Capacity.** Set `deploy.resources.limits.cpus` and `memory` for every service, including proxies, databases, caches and background roles. Set realistic `reservations` for scheduling. For example, a small web service might reserve `"0.10"` CPU and `128M` RAM with limits of `"0.50"` and `512M`. For per-service Dokploy overrides, interpolate keys such as `WEB_CPU_LIMIT`, `WEB_MEMORY_LIMIT`, `WEB_CPU_RESERVATION` and `WEB_MEMORY_RESERVATION` with tested defaults. Size from observed peaks, concurrency, startup and rollout overlap. Budget one-shot jobs and verify equivalent limits for separately managed dependencies with their owners.

### Environment and validation

Prepare a table from the project's actual configuration with key, purpose, source, consuming service, build/runtime destination, secrecy and safe example or placeholder. Help fill approved public values. Keep application defaults and required-value checks in the application where supported. Reserve Compose overrides for topology and runtime invariants. Avoid duplicating defaults in Dokploy. Never ask users to paste secrets into chat. Keep secrets out of repository files, build arguments, image layers, artifacts, traces and diagnostics. Use secure Dokploy entry for runtime secrets and protected, masked GitLab variables for CI secrets.

Dokploy interpolation inputs do not automatically reach containers. Use explicit `environment` allowlists, especially for frontend services. Only a trusted backend entitled to **every** key may load the generated `.env` through `env_file`. In that case enable **Create Env File** (`createEnvFile: true`), verify the path beside the manifest and check how the installed Stack parser treats quotes, inline comments and special characters. Explicit `environment` values override file entries.

Validate the same revision with both parsers using non-secret fixture values. Supply required interpolation variables in the process environment for both commands and provide any referenced fixture files. Stack cannot rely on Compose CLI auto-loading `.env`. Never execute a dotenv file as shell code.

```sh
docker compose -f docker-compose.prod.yml config -q
docker stack config -c docker-compose.prod.yml > /dev/null
```

Check both exit statuses and warnings. Resolve ignored options and missing inputs before deploying. Privately check resolved images, service variables, networks, mounts, health checks and deploy policies. If either parser is unavailable, run it in GitLab CI or report validation pending.

## GitLab images and registry

Build, test and publish all project images **only on GitLab CI runners**. Use each unit's verified build context and Dockerfile. Separate verification without publishing from publication on protected refs. Use job-scoped registry credentials only for publishing. Pull third-party images from their intended registry.

Record the source revision, build inputs, pipeline and registry digest for each image. Prefer full `image@sha256:…` references, for example via `image: "${WEB_IMAGE:?WEB_IMAGE required}"`. A shared `REGISTRY_IMAGE` and `IMAGE_TAG` works only if every required image exists under that immutable release tag. Require registry overwrite protection and unique tags per pipeline and build environment when tagging. Reject `latest` fallbacks and SHA tags that can be rebuilt with different inputs. Retain the prior release's images for rollback.

For private images, check `GET /api/registry.all` for an approved registry with verified pull access. Reuse it or arrange an authorized GitLab deploy token with `read_registry` in Dokploy Registry. Verify pulls on eligible Swarm nodes. Keep the token out of tool arguments, output, clipboard and browser captures. If private transfer is unavailable, have the user enter it securely. Never persist a CI job token in Dokploy or copy another application's credentials.

## First install on a new target

1. Validate the manifest and publish or verify the complete pinned image set. If CI expects a Compose ID, run the publication stage independently. A missing artifact or inaccessible registry blocks deployment.
2. Create or select **Compose → Stack** (`composeType: "stack"`) on the verified server. Set the Git repository, approved ref and production manifest path. Verify read access and the exact revision Dokploy will fetch. Prevent automatic push triggers from racing the release job.
3. Configure the approved variables, pins, storage, backup paths, limits and routing. Read back the target ID, type, Git source, settings and resolved image set privately. For a fresh in-stack database, use an approved staged definition to start dependencies first when schema setup requires it. Follow the framework's release order before enabling traffic or workers.
4. Deploy within scope. Verify pulls, convergence and [recovery](#storage-backups-and-recovery) before public cutover. Wire later releases to the verified Compose ID.

## Updates and GitLab releases

Before any update, retain the previous manifest revision, runtime configuration securely, and actual running digests. Check compatibility of schemas, jobs, shared state and overlapping service versions. Establish a recovery path before data changes.

Use a protected, environment-scoped manual release job after successful publication. Serialize by target (for example GitLab `resource_group`), reject stale releases and avoid blind retries. Supply the verified HTTPS panel origin, Compose ID and a dedicated least-privilege automation token (for example `DOKPLOY_API_URL`, `DOKPLOY_COMPOSE_ID`, `DOKPLOY_API_TOKEN`). Keep personal keys out of CI. Disable tracing, authenticated redirects and raw response logging. Follow [authentication](authentication.md) on access denial.

1. Read `GET /api/compose.one?composeId=…`. Verify the target and manifest revision against the release. A moving Git branch can select a different definition from the image build. Pin the source when supported or verify the fetched revision and stop on drift.
2. For environment-driven pins, update only the intended image keys in the complete current environment. Deduplicate those assignments and preserve unrelated values, comments, quoting and line endings. Stop on masked, incomplete, ambiguous or concurrently changed data. Use the verified API contract, for example `POST /api/compose.update` with `{composeId, env}`. For literal pins, require the approved manifest revision containing them.
3. Read back and verify all pins before `POST /api/compose.deploy` for the same ID. A trigger alone can redeploy stale images. On a timeout or partial write, reconcile saved and running state before retrying. Track the deployment through completion and perform the checks below.

## Storage, backups and recovery

Inventory **each database**, including in-stack, Dokploy-managed and external databases. Check existing Dokploy and external schedules, recent successful runs and R2 objects with the owner before adding jobs. Reuse verified coverage. An empty panel list leaves external coverage unknown. Check `GET /api/destination.all` for an approved private R2 destination. Use least-privilege credentials, distinct project/environment/database or volume prefixes, timestamped objects and explicit retention. Prefixes alone do not enforce access control.

- Schedule a daily logical SQL dump per SQL database to R2 (for example `0 2 * * *` in a verified timezone). For an in-stack database, verify support on this installation. In Compose **Backups**, select the database type and exact Compose service name, then set the database name, destination, prefix, schedule and retention. Use **Run Manual Backup** and check the resulting R2 object and format.
- Inspect the decompressed content. A file named `.sql.gz` can contain a PostgreSQL custom archive (`PGDMP`). Use `pg_restore --exit-on-error` for that archive. Restore plain PostgreSQL SQL with `psql -X -v ON_ERROR_STOP=1` against the isolated target.
- If the native backup is unavailable or cannot produce plain SQL, schedule a monitored dump and R2 upload with a compatible client, private network access and scoped credentials (for PostgreSQL, `pg_dump --format=plain`). Fail and alert on dump, compression, upload or freshness errors. A custom format needs explicit acceptance. A volume archive cannot replace a SQL dump.
- For a non-SQL database such as MongoDB backing Payload, schedule a daily native logical dump to R2 and test its native restore independently. Flag any explicit SQL requirement the engine cannot meet.
- Store uploads and durable generated files directly in R2 where supported. Otherwise schedule consistent R2 backups of Docker named volumes, including durable sessions and queue state. Start with daily backups and adjust the interval to the acceptable data loss window. Verify Dokploy volume backup support for the target stack and node. Bind mounts are ineligible. If unsupported, use an approved scheduled backup job or leave recovery pending. Require authorization for downtime. Exclude rebuildable caches.
- Run an initial backup and confirm each object's size, timestamp and retention. Restore each database independently into a clean, isolated compatible instance and verify schema and representative reads. Restore volume samples to separate storage and check application access. Verify recovery of direct R2 data from an independent copy or documented recoverable source. Reading live assets alone proves no recovery capability.

## Deployment verification and rollback

Compare the **fetched Git manifest revision**, **configured image references** and **running task digests** independently against the release record. A deployment title or accepted API request proves none of them. Check replica convergence, update status, restarts, actual CPU/RAM limits, variables without values, volume placement and persistence across redeploys. Verify HTTPS routing, liveness, readiness, representative pages and dependency-backed operations, workers, schedules and backup evidence as applicable.

On failure, preserve sanitized diagnostics and stop promotion. Swarm may roll back individual services while others remain updated. Inspect every service and reconcile the saved pins. With rollback authority and proven schema, state and queue compatibility, restore the previous compatible manifest, configuration and immutable image set, redeploy and repeat verification. Otherwise stop for an approved recovery plan. Never automatically reverse migrations or restore over live data.

## Primary references

- [Dokploy Compose](https://docs.dokploy.com/docs/core/docker-compose), [registry](https://docs.dokploy.com/docs/core/registry), [database backups](https://docs.dokploy.com/docs/core/databases/backups) and [volume backups](https://docs.dokploy.com/docs/core/volume-backups)
- [Docker Stack deployment](https://docs.docker.com/engine/swarm/stack-deploy/), [deploy policies](https://docs.docker.com/reference/compose-file/deploy/) and [Stack configuration](https://docs.docker.com/reference/cli/docker/stack/config/)
- [GitLab image builds](https://docs.gitlab.com/user/packages/container_registry/build_and_push_images/), [registry authentication](https://docs.gitlab.com/user/packages/container_registry/authenticate_with_container_registry/) and [deployment safety](https://docs.gitlab.com/ci/environments/deployment_safety/)
