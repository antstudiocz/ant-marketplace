# Shared deployment workflow

## Scope and decisions

Inspect CI, production Compose files, Dockerfiles, entrypoints, environment examples, health checks and release scripts across the site's repositories. Map each service to its image, command, port, dependencies, configuration, persistent writes, limits and recovery owner.

Apply the [site Stack default](../SKILL.md#dokploy-deployment) to the requested scope. Include only services the site needs. A standalone static site can run with just its web service. Separate repositories or release schedules alone do not require separate Stacks.

Check each dependency's consumers, operator and backup owner before deciding where it belongs.

- For a site-dedicated database running as a separate Dokploy resource (for example PostgreSQL), propose bringing it into the site's Stack through an [approved handoff](#existing-deployments).
- Keep verified shared dependencies and databases operated by an external provider outside the Stack. If ownership or usage is unclear, keep the current connection and resolve the uncertainty before provisioning anything for that dependency.
- For other splits, explain the constraint and tradeoffs and get explicit agreement.

Follow [Dokploy authentication](authentication.md) before panel access. Verify the panel, organization, project, environment and destination server. Ask **which server** to use unless already named. Check the selection against `GET /api/server.all` or the authorized dashboard and verify Swarm manager access and eligible nodes. Check the target versions, [Dokploy API schema](https://docs.dokploy.com/docs/api) and primary documentation before relying on version-sensitive fields or capabilities.

Before changes, propose the concrete setup and get a separate **yes/no** for each applicable step. Reuse explicit answers. Mark genuinely inapplicable steps, such as database backups for a standalone static site.

1. Target server, environment and Compose Stack configuration.
2. GitLab CI image build and publication, registry pull and release pinning.
3. Dokploy environment variables, including help preparing and entering them.
4. Daily dumps to Cloudflare R2 and independent restore checks for each database (plain SQL for SQL engines, native logical dumps for non-SQL engines).
5. Persistent data in R2 or named volumes with R2 backups.
6. CPU and RAM limits for every service.

Respect each refusal. Continue independent work and report missing, declined or unverified controls. Keep promotion or public cutover pending until required controls are verified. Setup decisions do not grant separate authority for credential changes, deployment, DNS changes, data migration, destructive recovery or changes to shared systems.

### Existing deployments

Inspect the live configuration before proposing a transition from an existing Application, plain Compose, multiple Stacks or a separate database. Map existing images, secret references, routes, volumes, data owners, schedules and rollback targets. Keep the existing deployment intact until migration, data handoff and cutover are explicitly authorized. If Stack is unavailable or the existing mode must be retained, explain the constraint and agree on the exception before changing the deployment model.

Keep the current database running and authoritative until the approved handoff. Do not provision a duplicate as part of routine Stack setup. Before migration, verify a current backup and [isolated restore](#storage-backups-and-recovery) and agree on write suspension or synchronization and rollback. Before switching clients, verify the transferred data and application connectivity. Prevent duplicate writers and scheduled jobs. Retain the source for recovery until cutover and backups are verified. Decommissioning requires separate authorization.

## Stack definition

Choose one authoritative Git repository, ref and manifest path for the Stack (typically `docker-compose.prod.yml`). Configure Dokploy to fetch this definition. Reference each repository's [pinned images](#gitlab-images-and-registry) in the same manifest. Each service pulls a registry `image:`. Exclude `build:`, checkout-dependent mounts, `profiles`, top-level service `restart`, `depends_on` and nested interpolation. Let Dokploy manage the stack name and omit `COMPOSE_PROJECT_NAME`. Use service DNS and bounded dependency retries so services tolerate arbitrary startup order.

- **One-shot tasks.** Keep migrations, seeds and imports outside the continuously reconciled services. Run each authorized task once as a controlled job with a pinned image, scoped access, resource limits and no automatic restart. Verify the result before advancing to dependent services.
- **Routing.** Map each approved HTTPS domain in Dokploy Domains to the public service's internal port. Route to a gateway when the project uses one. Keep databases, caches and workers internal. Avoid host `ports:` for Traefik routes. For shared Traefik on `dokploy-network`, use `isolatedDeployment: false` and verify the ingress service's overlay attachment and connectivity. Limit network membership to the services that need it.
- **Health.** Use a liveness check available inside the image and allow for startup time. Check dependency readiness separately. A temporary dependency outage should not restart the entire stack.
- **Rolling services.** For overlap-safe roles with spare capacity, set `order: start-first`, `parallelism: 1` and a measured monitor interval in both `deploy.update_config` and `deploy.rollback_config`. In `deploy.update_config`, use `failure_action: rollback` only with [prior rollback approval and verified compatibility](#release-outcome). Otherwise use `failure_action: pause` with an agreed recovery plan. In `deploy.rollback_config`, use `failure_action: pause`. Define a compatible `restart_policy`.
- **Exclusive roles.** Use a single replica with `stop-first` updates and rollbacks for single-writer volumes and singleton schedulers. Keep these roles separate from public HTTP. Constrain local volumes to their data-bearing node or use verified shared storage. A same-named local volume on another node can be empty.
- **Capacity.** Set `deploy.resources.limits.cpus` and `memory` for every service, including proxies, databases, caches and background roles. Set realistic `reservations` for scheduling. For example, a small web service might reserve `"0.10"` CPU and `128M` RAM with limits of `"0.50"` and `512M`. For per-service Dokploy overrides, interpolate keys such as `WEB_CPU_LIMIT`, `WEB_MEMORY_LIMIT`, `WEB_CPU_RESERVATION` and `WEB_MEMORY_RESERVATION` with tested defaults. Size from observed peaks, concurrency, startup and rollout overlap. Budget one-shot jobs and verify equivalent limits for separately managed dependencies with their owners.

### Continuous public HTTP availability

Keep a ready route serving every public HTTP role throughout updates and rollbacks, including gateways, frontends, APIs and CMS administration. If replacing a singleton dependency would interrupt traffic, keep it running and plan its transition separately. Block a planned rollout that cannot maintain service. For an existing outage, follow the [emergency recovery rules](#continuity-checks).

- Verify capacity and placement for old and new tasks together. Confirm both versions can use the same schema, sessions, keys, assets and locks safely. Isolate migrations and singleton work from HTTP startup.
- Share temporary uploads between replicas and versions as well as durable media. Verify a multi-request upload can start on one task and finish on another after replacement. Use authorized test data in an isolated environment.
- Gate traffic on each replacement's readiness, including bounded checks of the dependencies needed to serve requests. Verify actual routing through ingress and internal load balancers before retiring old capacity. If rolling updates cannot enforce this order, prepare a parallel ready pool and a controlled traffic switch.
- Withdraw retiring tasks from routing and allow for propagation before closing listeners. Verify stop signals reach the serving processes and in-flight requests finish within a measured `stop_grace_period`. Exercise long requests under representative load in both directions.

### Environment and validation

Treat unknown values as private. Prepare a table of keys, purpose, source, allowed roles, build/runtime destination, browser visibility and safe placeholders. Help fill approved public values. Keep application defaults and required-value checks in the application where supported.

- **Build.** Rebuild for inputs embedded in assets. Exclude real environment files and credentials from Git, the [Docker build context](https://docs.docker.com/build/concepts/context/), build arguments, image layers and artifacts. Check the effective `.dockerignore` for each build context.
- **Runtime.** Use secure Dokploy entry and redeploy for settings read by the server. Keep CI, registry and deployment tokens out of application environments and files. Use protected, masked GitLab variables for CI secrets.
- **Browser.** Allowlist public fields individually. Never serialize the process environment. Keep private values out of client-visible prefixes (such as `NEXT_PUBLIC_*`, `VITE_*` and `PUBLIC_*`), HTML, hydration data, browser responses, bundles and source maps.
- **Diagnostics.** Never ask for secrets in chat. Keep them out of command arguments, logs, traces and tool output, including errors. Filter inside the process before returning results. Report approved key names and check outcomes only. Never print live environment or configuration dumps or raw API bodies.

**Frontend boundary.** Storefronts, admin frontends and SSR processes may receive only explicitly approved public keys **and values** at build time and runtime. Use explicit `environment` entries and never attach an `env_file` to a frontend. Secrets are prohibited even when used only during server rendering and never sent to a browser. A public prefix or an `API_KEY` name proves nothing. Allow a widget key only after verifying that the provider designates this credential as publishable.

Route calls requiring private credentials through a separate backend. If the same process combines frontend rendering with a private API or CMS, flag the conflict and block rollout until the roles are safely separated.

- **`environment`** is the default. Allowlist only the inputs each role needs. Keep private settings confined to authorized backend roles.
- **`env_file`** imports every key. Prefer a dedicated, securely provisioned role file. Use Dokploy's generated `.env` only for a trusted backend after verifying every key against its allowlist **on each deploy**, including newly added keys. If this cannot be enforced, use explicit keys. For generated files enable **Create Env File** (`createEnvFile: true`) and verify the path beside the manifest. Prefer simple `KEY=value` lines. Stack parsers can retain quotes and inline comments literally.
- **Precedence.** Explicit `environment` assignments override matching file values, including an explicit empty string. Avoid declaring the same key both ways unless the override is intentional.

| Entry under `environment` | When to use it |
| --- | --- |
| `- PORT=8080` | Fixed internal port or role invariant. |
| `- CF_IMAGE_TRANSFORM` | Optional pass-through from the deployment environment. Check behavior when absent and let the application own its default. |
| `- LOG_LEVEL=${LOG_LEVEL:-info}` | Deployment default when the input is unset or empty. |
| `- SITE_URL=${SITE_URL:?SITE_URL required}` | Fail before deployment if the input is unset or empty. |

This example assumes the API passed the whole-file check and every web input was verified public. For local checks, the deployment process can set `PROD_ENV_FILE` to a trusted fixture path. Reject untrusted path overrides.

```yaml
services:
  api:
    image: "${API_IMAGE:?API_IMAGE required}"
    env_file: ["${PROD_ENV_FILE:-.env}"]
    environment:
      - PORT=8080
      - LOG_LEVEL=${LOG_LEVEL:-info}
  web:
    image: "${WEB_IMAGE:?WEB_IMAGE required}"
    environment:
      - SITE_URL=${SITE_URL:?SITE_URL required}
      - CF_IMAGE_TRANSFORM
      - CF_IMAGE_ORIGIN
```

[Interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/) resolves `${…}` before services run. A service's `env_file` does not supply these inputs. Check that Dokploy passes interpolation and bare pass-through keys to the Stack process. For local checks, supply them in the shell environment. Stack cannot rely on Compose CLI auto-loading `.env`. Never execute a dotenv file as shell code.

Validate the same revision in an isolated directory with a clean process environment and synthetic fixture files. Assign a unique dummy marker to each private input.

```sh
docker compose -f docker-compose.prod.yml config -q
docker stack config -c docker-compose.prod.yml > /dev/null
```

1. Check both exit statuses and warnings. Resolve ignored options and missing inputs. If a parser is unavailable, run it in GitLab CI or report validation pending. Verify images, mounts, networks, health checks and deploy policies privately.
2. With fixtures only, inspect both rendered configurations. Verify the fixed port wins, optional inputs work when present and absent, and a missing required key fails both parsers. Compare resolved keys per role against the allowlists. Add an unauthorized key to a fixture file and confirm the scope check rejects it even if both parsers accept it.
3. Check the effective frontend build and runtime environments, including inherited CI variables, image `ENV`, pass-through keys and platform or entrypoint overrides. Test both an inherited dummy secret and a dummy secret under an approved public key. Reject either before rendering, even if neither appears in browser output.
4. Check that each marker reaches only its intended role and none appear in generated assets, server-rendered pages, hydration payloads, browser responses or logs, including failure paths. Verify actual keys and values against each role’s allowlist privately before promotion. Block the affected release on leaks or unverified scope.

If a real secret escapes, stop further disclosure. Report the affected keys and destinations privately without values. Coordinate containment, authorized revocation or rotation and cleanup of exposed copies. Fix the route and repeat the checks before resuming.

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

Apply the [HTTP requirements](#continuous-public-http-availability) and start [continuity checks](#continuity-checks) before the first release change, including any preparatory migration.

Before any update, retain the previous manifest revision, runtime configuration securely, and actual running digests. Check compatibility of schemas, jobs, shared state and overlapping service versions. Establish a recovery path before data changes.

Route releases from all contributing repositories through one protected, environment-scoped manual job in a single GitLab project after image publication. Only this job updates the target. Serialize by Stack from the initial read through deployment verification (for example with one GitLab `resource_group` per target). Reject stale releases and avoid blind retries. For an independent service release, retain all other verified image pins.

**Frontend-only releases.** Recommend a release-only pipeline in that same project using the same manual job and Stack lock. Omit CMS test and build jobs from this pipeline while retaining all Stack validation and live CMS checks.

- Verify the exact frontend image digest against the trusted publishing pipeline, source revision and build inputs. Require successful frontend checks and compatibility with the deployed CMS.
  - If CI cannot fetch artifacts across projects, an authorized operator can verify locally that the pipeline and publishing job succeeded for the exact commit on the protected branch. Check the build inputs and digest against that job's trusted artifacts. Do not widen access or copy personal credentials into CI.
  - For this option, record only non-sensitive metadata in the protected release repository (ref, commit SHA, pipeline and job IDs, image digest). Under the Stack lock, verify the record matches the approved release and is still current on the protected release branch. Stop if its validity or freshness is uncertain.
- Under the lock, privately verify that the live manifest, effective environment and image pins match the last verified deployment. Allow only the frontend image pin to differ in the proposed release.
- Before writing, privately compare every service's fully rendered current and proposed specifications. Only the frontend service's `image` may change. Reject any other difference, including backend environment changes through a shared `env_file` or image changes through a shared `IMAGE_TAG`.
- Stop before any write on missing evidence or unrelated drift. For CMS or mixed releases, keep the full test and build workflow for the affected units.

Supply the verified HTTPS panel origin, Compose ID and a dedicated least-privilege automation token (for example `DOKPLOY_API_URL`, `DOKPLOY_COMPOSE_ID`, `DOKPLOY_API_TOKEN`). Keep personal keys out of CI. Disable tracing, authenticated redirects and raw response logging. Follow [authentication](authentication.md) on access denial.

1. Read `GET /api/compose.one?composeId=…`. Verify the target and manifest revision against the release. A moving Git branch can select a different definition from the image build. Pin the source when supported or verify the fetched revision and stop on drift.
2. For environment-driven pins, update only the intended image keys in the complete current environment. Deduplicate those assignments and preserve unrelated values, comments, quoting and line endings. Stop on masked, incomplete, ambiguous or concurrently changed data. Use the verified API contract, for example `POST /api/compose.update` with `{composeId, env}`. For literal pins, require the approved manifest revision containing them.
3. Read back and verify all pins before `POST /api/compose.deploy` for the same ID. A trigger alone can redeploy stale images. On a timeout or partial write, reconcile saved and running state before taking further action. Track the deployment through completion and perform the checks below.

## Storage, backups and recovery

Inventory **each database**, including in-stack, Dokploy-managed and external databases. Check existing Dokploy and external schedules, recent successful runs and R2 objects with the owner before adding jobs. Reuse verified coverage. An empty panel list leaves external coverage unknown. Check `GET /api/destination.all` for an approved private R2 destination. Use least-privilege credentials, distinct project/environment/database or volume prefixes, timestamped objects and explicit retention. Prefixes alone do not enforce access control.

- Schedule a daily logical SQL dump per SQL database to R2 (for example `0 2 * * *` in a verified timezone). For an in-stack database, verify support on this installation. In Compose **Backups**, select the database type and exact Compose service name, then set the database name, destination, prefix, schedule and retention. Use **Run Manual Backup** and check the resulting R2 object and format.
- Inspect the decompressed content. A file named `.sql.gz` can contain a PostgreSQL custom archive (`PGDMP`). Use `pg_restore --exit-on-error` for that archive. Restore plain PostgreSQL SQL with `psql -X -v ON_ERROR_STOP=1` against the isolated target.
- If the native backup is unavailable or cannot produce plain SQL, schedule a monitored dump and R2 upload with a compatible client, private network access and scoped credentials (for PostgreSQL, `pg_dump --format=plain`). Fail and alert on dump, compression, upload or freshness errors. A custom format needs explicit acceptance. A volume archive cannot replace a SQL dump.
- For a non-SQL database such as MongoDB backing Payload, schedule a daily native logical dump to R2 and test its native restore independently. Flag any explicit SQL requirement the engine cannot meet.
- Store uploads and durable generated files directly in R2 where supported. Otherwise schedule consistent R2 backups of Docker named volumes, including durable sessions and queue state. Start with daily backups and adjust the interval to the acceptable data loss window. Verify Dokploy volume backup support for the target stack and node. Bind mounts are ineligible. If unsupported, use an approved scheduled backup job or leave recovery pending. Require authorization for downtime. Exclude rebuildable caches.
- Run an initial backup and confirm each object's size, timestamp and retention. Restore each database independently into a clean, isolated compatible instance and verify schema and representative reads. Restore volume samples to separate storage and check application access. Verify recovery of direct R2 data from an independent copy or documented recoverable source. Reading live assets alone proves no recovery capability.

## Deployment verification and rollback

### Continuity checks

Before moving production to a new release strategy, require **three successful development releases and one successful development rollback** using that strategy and the checks below. Verify real task replacements and the return to the previous pinned release. Keep production pending if evidence is missing. Each deployment and [rollback](#release-outcome) still requires authority.

For a planned update, establish a healthy baseline through the real HTTPS routes before any target write. If the baseline fails or cannot be verified, preserve the evidence and stop before changing pins, configuration or data. A failed baseline alone never triggers rollback.

During an existing outage, explicitly authorized emergency recovery may proceed without a healthy baseline. Retain the original failures, monitor through restoration and report the interruption. Apply the [rollback compatibility checks](#release-outcome) before reverting a release.

1. Probe each path independently at short, recorded intervals with bounded timeouts and no retries. Continue through every rollout stage, automatic or manual rollback and a stable observation window after convergence.
2. Verify expected rendered content on a representative page. Authenticate on protected routes with approved, origin-scoped credentials. Check the actual protected content and session continuity. A login page, authentication challenge, cached shell or fallback can conceal an outage. Where the application depends on a CMS or API at runtime, check live data with a dependency-backed read.
3. Exercise each gateway through to its upstream using a verified non-writing request. Assert the expected application response, such as a specific validation error known to occur upstream before persistence, queueing or notification. Never submit a real inquiry or order.
4. Fail continuity on **any** timeout, connection loss, unexpected status, redirect, truncated response or missing content, even if the next probe passes. Stop promotion. If the rollout has started, follow [recovery](#release-outcome) and keep measuring. Missing credentials, unsafe probes or monitoring gaps leave continuity unverified and block promotion.
5. Record sanitized timing, sample counts, failures and the release identifiers for each path. Report the observed interval and sampling limits. A final healthy response cannot erase a transient failure.

### Release outcome

If verification stops after deployment, resume in read-only mode under the same Stack lock for the exact release. Never rewrite pins or redeploy to repeat a check. Allow bounded retries only for transient failures reading deployment state. Never retry writes, access denials or [continuity probes](#continuity-checks). Report current state separately from continuity. A gap in monitoring still blocks promotion.

Compare the **fetched Git manifest revision**, **configured image references** and **running task digests** independently against the release record. A deployment title or accepted API request proves none of them. Check replica convergence, update status, restarts, actual CPU/RAM limits, variables without values, volume placement and persistence across redeploys. Verify HTTPS routing, liveness, readiness, representative pages and dependency-backed operations, workers, schedules and backup evidence as applicable.

Require explicit rollback authority and proven schema, state and queue compatibility. For automatic rollback, confirm both before enabling it, including compatibility if only some services revert. Without that approval or evidence, pause on failure and follow the agreed recovery plan.

On rollout failure, preserve sanitized diagnostics and stop promotion. Inspect every service and reconcile the saved pins. Within rollback authority, restore the previous compatible manifest, configuration and immutable image set where needed, redeploy and repeat verification. Never automatically reverse migrations or restore over live data.

## Primary references

- [Dokploy Compose](https://docs.dokploy.com/docs/core/docker-compose), [registry](https://docs.dokploy.com/docs/core/registry), [database backups](https://docs.dokploy.com/docs/core/databases/backups) and [volume backups](https://docs.dokploy.com/docs/core/volume-backups)
- [Docker Stack deployment](https://docs.docker.com/engine/swarm/stack-deploy/), [deploy policies](https://docs.docker.com/reference/compose-file/deploy/) and [Stack configuration](https://docs.docker.com/reference/cli/docker/stack/config/)
- [GitLab image builds](https://docs.gitlab.com/user/packages/container_registry/build_and_push_images/), [registry authentication](https://docs.gitlab.com/user/packages/container_registry/authenticate_with_container_registry/) and [deployment safety](https://docs.gitlab.com/ci/environments/deployment_safety/)
