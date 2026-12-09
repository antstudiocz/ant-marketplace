# Shared workflow

## Discover the deployment shape

Inspect the repository's CI pipeline, Dockerfiles and entrypoints, Compose files, runtime roles, health checks, environment examples, persistence paths, database ownership, and rollback procedure. Label source facts, platform observations, assumptions, and unknowns separately.

Before using the Dokploy API, follow [Dokploy authentication](authentication.md). That reference also covers when an authorized dashboard session can be used. Keep access read-only for a plan. Credential setup requires its own authority.

Confirm the currently deployed source and image in Dokploy when access is available.

Choose **Application** for separately managed single-container roles. Choose **Docker Compose** when the project needs coordinated multi-service configuration, network or dependency behavior, or its existing supported deployment contract is Compose. Preserve an existing working topology unless the requested outcome requires changing it.

Confirm the Dokploy version and target setup before making changes. Identify the panel and organization, project, environment, exact destination server, and application or Compose service. Use a server the user already named for that environment after verifying it via `GET /api/server.all`. Ask only if the destination or another material decision remains unresolved. Preserve existing environment keys and apply the smallest required edit.

Before making changes, identify each service, image, target server, port and health check, required variables and storage, limits, and applicable backup controls. Confirm `yes/no` with the user for each applicable setup step not already explicitly decided in the request:

1. **Target server & environment** — verify active servers via `GET /api/server.all` and confirm the destination server when not already named.
2. **GitLab CI build & Dokploy image pull** — configure/verify GitLab runner image publishing and Dokploy Docker provider or Compose `image:` pinning.
3. **Dokploy environment variables** — review the repository-derived variable table and populate public runtime values (leaving secrets for secure entry).
4. **Daily database backup to R2** — configure scheduled backup to a verified R2 destination (skip if the unit has no database).
5. **Persistent data storage & backup** — configure R2 object storage or a Docker named volume with scheduled R2 volume backup (skip if stateless).
6. **Container resource limits (CPU & RAM)** — apply agreed per-service limits.

Do not re-ask steps already answered in the prompt or genuinely inapplicable to the unit. Ask separately when an action needs extra authority (new credential, wider permissions, external dependency or DNS change outside scope, or destructive migration/recovery). If a decision is missing, continue work that does not depend on it. If an applicable control cannot be verified or established, report it and keep promotion or public cutover pending. Existing verified controls and genuinely inapplicable controls satisfy this gate.

## Images and GitLab variables

Build, test, and publish application images on GitLab CI runners. Use GitLab's job-scoped registry credential only in the publishing job. Dokploy pulls and runs published images. For private images, inspect `GET /api/registry.all` first and verify whether an existing approved shared registry configuration with `read_registry` already covers the intended registry and repository. Reuse an existing approved shared registry configuration in place when its scope and pull access for the target are verified. For an Application that needs its own pull configuration, use its Docker provider. Create shared registry configuration only when the deployment needs it and the change is authorized. Pull database, cache, proxy, and third-party images from their intended source.

Before revealing or transferring a pull token, verify a private path that keeps it out of tool inputs and outputs, browser captures, clipboard output, logs, and chat. If there is no private transfer path, have the authorized user enter the token directly into the Application's Docker provider password field or the appropriate Compose registry settings. Resume after checking the registry configuration without revealing the token. Never copy credentials from another application or persist the GitLab job token in Dokploy. A missing valid pull credential blocks the pull.

Prefer an image digest. If the workflow uses a tag, use a unique tag bound to both pipeline and deployment environment, and verify the registry prevents overwrites; a commit SHA alone is not immutable when that commit can be rebuilt with different inputs. Keep CI and runtime secrets out of Docker build args, image layers, artifacts, logs, and repository files. Use protected/masked GitLab variables only for values consumed by CI; set application runtime variables in Dokploy. Provide a table of required variable name, purpose, source, destination (build, runtime, or both), whether secret, and a safe example or placeholder. Do not copy an entire Dokploy environment into CI merely to build an image.

For Compose, specify registry `image:` references without `build:` for the deployment. Bind required runtime variables to each service explicitly. Variables available to interpolate the Compose file do not automatically become container environment variables. For Docker Swarm **Stack** mode (`composeType: "stack"`), keep `isolatedDeployment: false` when Traefik routes to stack services over `dokploy-network`, because enabling isolated deployments breaks Swarm overlay routing to Traefik. Verify the resulting service configuration without exposing secret values.

## First install on a new target

1. Verify the exact target and the scope of the initial install. Select the deployment units from source. For a web-only non-production install, use only its required runtime and dependencies. A standalone static image with no runtime writes or dependencies needs neither a database nor a persistence or backup service. For a separate CMS, establish its runtime secrets, database access and schema setup, and any required media storage and backups before deploying it. Scope each unit independently and apply its stack reference.
2. Publish the scoped image from GitLab CI before configuring the Dokploy target to deploy it. Confirm the pipeline ran for the intended source revision and build environment, and verify the exact published registry path and digest against registry metadata. If a deploy job assumes an existing target, run the authorized publish path independently for bootstrap. Keep the affected install pending if no verified artifact can be published or found within scope.
3. Create or select the intended service on the verified server. For an **Application**, open **General → Provider → Docker** and save the full registry image reference and the authorized registry configuration. The **GitLab** provider uses a repository as the build source. For **Docker Compose**, configure the verified `image:` references in the Compose definition. Read back the selected provider or Compose definition, configured image, and registry host. Apply the unit's port, health check, limits, runtime configuration, and any authorized routing before deploying.
4. Deploy the pinned image, verify the target's successful pull, and check the running result as described below. Once the first install is verified, wire subsequent authorized GitLab deploys to the correct app or service and have them select the published immutable reference before triggering a deployment.

For subsequent CI deploys, use a separate authorized Dokploy automation credential with the least privileges needed for the target and operations. Store it in a protected and masked GitLab CI/CD variable scoped to the deployment environment. Verify that the deploy job runs on a protected ref that receives the variable. Keep `~/.config/dokploy/secrets.env` and its personal key out of CI. If the automation API path is denied or unavailable, leave CI deployment pending until legitimate automation access is established and verified. Follow [Dokploy authentication](authentication.md) for denial handling and dashboard authority.

### Separate Application images from a monorepo

In a monorepo with independent web and CMS units (for example `apps/web` and `apps/cms`), separate GitLab CI jobs build and publish each image from the repository root and pass their run-specific immutable image references to separate deploy jobs. Each deploy job looks up its own Dokploy Application, verifies that its source is Docker and that private registry access is configured, preserves existing credentials for that application, pins the new image reference, and triggers deployment. Scope each unit's port, environment variables, persistence, backups, and rollout checks independently, and keep provider responses that contain credentials private.

## Storage, backups, and recovery

Inventory databases and determine each owner's role: Dokploy-managed, in the project Compose stack, or external. Record existing ownership and backup status, and confirm the required backup path with its owner. Do not silently provision or reconfigure a pre-existing external dependency outside the agreed scope. Inspect existing S3/R2 backup destinations via `GET /api/destination.all` before proposing a new one, and configure daily backups for in-scope databases (`POST /api/backup.create`) with a daily cron schedule (for example `0 2 * * *`), a project-and-environment-scoped prefix (for example `/<project>/<env>/`, never bare `/`), and explicit retention (`keepLatestCount`, for example `7` or higher). Trigger an initial verification run (`POST /api/backup.manualBackupPostgres` or the matching database type endpoint) and confirm object arrival via `GET /api/backup.listBackupFiles?destinationId=...&search=...&serverId=...`. Dokploy's built-in database backup writes to the S3/R2 destination on that schedule, but its PostgreSQL backup uses gzipped custom-format (`PGDMP` from `pg_dump -Fc`) even though the file is named `*.sql.gz`. Restore and verify it with `gunzip -c <file> | pg_restore --no-owner --no-privileges --exit-on-error` (not `psql`), fetching the archive via `POST /api/backup.getDownloadUrl` when running an isolated restore drill. Confirm whether custom-format meets the project's requirement; if a plain-text `.sql` dump is strictly required, use a scheduled, monitored `pg_dump --format=plain` job with credentials supplied securely, upload to R2, fail the job on dump or upload errors, and verify object size and timestamp. Do not claim recovery readiness until a sample dump has been restored to an isolated database and checked. If the target cannot run or schedule this safely, stop that step and report the needed capability.

Identify all runtime-created data (uploads, generated files, SQLite, application state). Store it in R2 when the application supports object storage and the required configuration is known; otherwise use a persistent volume with a scheduled Dokploy volume backup (`POST /api/volumeBackups.create` + `POST /api/volumeBackups.runManually`) to the same R2 destination. Dokploy volume backups require Docker named volumes; bind mounts are not eligible. Set `turnOff: false` unless stopping the service during backup is explicitly required and authorized; Dokploy writes a `.tar` archive under `<prefix>/<appName>/`. Keep private backup objects separate from public static assets. Scope R2 credentials to the bucket and operations they need; treat object prefixes as naming/retention boundaries, not access controls, unless the credential provider explicitly enforces prefix scope. Avoid putting rebuildable caches or immutable application files in persistent storage. Do not assume R2 supports S3 bucket versioning. Use distinct backup keys/prefixes and configured retention where available. A successful recovery check requires restoring a database backup to an isolated database and verifying representative reads. Reading a live R2 asset proves persistence/access, not recovery; verify recovery from a separate backup/copy or another documented recoverable source. Report any retention or immutability gap.

Set CPU and memory limits for each running app, worker, scheduler, and managed database based on observed usage, concurrency, startup behavior, and host capacity. In Dokploy's REST API (`POST /api/application.update`, `POST /api/postgres.update`), pass `memoryLimit` and `memoryReservation` as **strings in bytes** (for example `"1073741824"` = 1 GiB) and `cpuLimit` and `cpuReservation` as **strings in nanocores** (`"1000000000"` = 1 vCPU). Updating limits saves configuration only; trigger a redeploy (`POST /api/application.deploy` / `POST /api/postgres.deploy`, keeping the pinned immutable image) so Docker applies the limits to the running containers. Use these observed starting baselines only to frame initial proposals — adjust them to the project's actual load and host headroom rather than treating them as universal defaults:

| Role | Starting RAM baseline | Starting CPU baseline |
| --- | --- | --- |
| Static web (Nginx) / small utility | 512 MiB – 1 GiB | 0.5 – 1.0 vCPU |
| Next.js SSR frontend | 1 – 2 GiB | 1.0 – 2.5 vCPU |
| Payload / Node CMS | 1.5 GiB | 1.5 vCPU |
| Managed PostgreSQL | 1 – 1.25 GiB | 1.0 – 2.0 vCPU |
| Laravel app / Horizon worker | ~2 GiB | 2.0 vCPU |
| Laravel scheduler | 768 MiB | 1.0 vCPU |

Verify the selected Dokploy deployment mode's units and read back the applied limits after redeploy.

## Deployment verification and rollback

Before changing an existing deployment, record its exact running image digest and retain it as the rollback candidate. Confirm the Application or Compose service is configured to pull the intended immutable image before triggering deploy. If existing deployment automation only calls a trigger, fix the pinning within the agreed scope or report the gap. After deployment, read back the actual running image revision and check health and representative application behavior. For a static web unit, smoke-test a page and its assets. Test a representative dependency-backed operation for a unit with runtime dependencies. Verify applicable runtime variables without exposing values, resource limits, persistence across redeploys, and backup schedule and object arrival. Test backup restoration in an isolated target before relying on it. For an unsuccessful deployment, preserve logs. Roll application code back to the recorded immutable image only after checking schema and queued-work compatibility. Never automatically reverse a production database migration or restore over live data. Report skipped, declined, unsupported, and unverified items explicitly.

## Primary references

- [Dokploy Applications and resource limits](https://docs.dokploy.com/docs/core/applications/advanced)
- [Dokploy Docker provider for Applications](https://docs.dokploy.com/docs/core/Docker)
- [Dokploy permissions](https://docs.dokploy.com/docs/core/permissions)
- [Dokploy Docker Compose and volumes](https://docs.dokploy.com/docs/core/docker-compose)
- [Dokploy registry](https://docs.dokploy.com/docs/core/registry)
- [Dokploy database backups](https://docs.dokploy.com/docs/core/databases/backups)
- [Dokploy volume backups](https://docs.dokploy.com/docs/core/volume-backups)
- [GitLab container image builds](https://docs.gitlab.com/user/packages/container_registry/build_and_push_images/)
- [GitLab registry authentication](https://docs.gitlab.com/user/packages/container_registry/authenticate_with_container_registry/)
- [GitLab deployment safety and protected variables](https://docs.gitlab.com/ci/environments/deployment_safety/)
