# Hashed asset retention

Read this reference when a web project serves content-hashed build assets (for example Vite `/assets/*-<hash>.*` or Next.js `/_next/static/*`) and the work creates or changes its build, container, or deployment.

## Why it matters

- Session replay and heatmap tools (Microsoft Clarity, Hotjar, and similar) record the DOM but not CSS or fonts. On playback they load them from the live site by the URL recorded at the time.
- Each release replaces the hashed files. Without retention, replays and heatmaps of older sessions render unstyled, and pages or tabs still open from before the release request missing files.

## Decide

- Retain assets when the site is production-facing and session replay is installed or plausible, whether directly or through a tag manager. Retention is cheap: a few MB per release.
- When replay use is unknown and the answer changes the deployment design, ask the user. Do not ask for prototypes, internal tools, or sites without hashed assets.
- Retain assets only in production by default. Staging needs no archive; the fallback below may apply everywhere.
- Record the decision and its reason in the plan, including a decision not to retain.

## Pattern

Adapt to the serving stack; keep the archive outside the image so it survives deploys.

1. **Archive.** Mount a persistent volume only in production (Dokploy: Advanced → Volumes → Volume Mount). At container start, before the server lists its files, copy the current build's hashed files into the volume. Copying refreshes their mtime. Then delete files that have not been live for a retention period (default 90 days, configurable through an environment variable). Serve the archive behind the current build.
2. **Enable by mount.** Without the volume, serve the current build only. Detect the mount, for example in `/proc/mounts`, instead of adding a separate on/off flag.
3. **Fallback.** For a file missing even from the archive, redirect (302) to the current file of the same logical name when the name carries one (Vite `name-<hash>.ext`, Next.js media `name.<hash>.ext`). Hash-only chunk names (Turbopack) have no successor: serve the current CSS for CSS requests and return 404 for JS, which replay tools do not execute. Use `no-cache` on fallback responses and keep real hashed files `immutable`.
4. **CORS.** Send `Access-Control-Allow-Origin: *` on hashed assets, because the replay player runs on another origin and loads fonts.
5. **Fail open.** A failed archive step must not stop the server. Log it and serve the current build.

## Stack notes

- **nginx static site:** an entrypoint script in `/docker-entrypoint.d/` copies the build into the archive, and `try_files $uri @archive` serves it. A generated `map` from old to current names drives the redirect.
- **Next.js standalone:** the router lists `.next/static` once at startup. Build into another directory, for example `.next/static-current`, and let the entrypoint symlink `.next/static` to the archive or to the build. Do not use `mv`, which copies across overlay layers. Route missing files with an `afterFiles` rewrite to a route handler. A `fallback` rewrite loses to catch-all pages.
- **Volume ownership:** a non-root server needs the mount point created in the image and owned by its user, so that a new named volume inherits the ownership. Bind mounts do not inherit it.

## Evidence

- Build two releases with different asset hashes. Run them in sequence on one volume and request a hashed file of the first release from the second: expect 200 from the archive.
- Without the volume, expect the fallback: a redirect for named files, the current CSS for CSS, and 404 for JS.
- Backdate archived files with a short retention override and expect them to be deleted at the next start.
- After the production deploy, confirm the start log reports the archive.
