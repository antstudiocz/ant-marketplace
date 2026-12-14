# Next.js

Inspect `next.config.*`, CI inputs, Dockerfile, start command, required files and health routes. A static export needs a file server. For `output: 'standalone'`, verify the runtime image includes the standalone server, `.next/static` and applicable public assets. Confirm the actual bind address and port (often `0.0.0.0:3000`).

Treat `NEXT_PUBLIC_*` and values embedded during prerendering as build inputs. Rebuild when they change and distinguish images built with different inputs at the same commit. Check which settings are read per request. Apply the [frontend boundary](workflow.md#environment-and-validation) to server components and SSR, including deployments that share a process with a CMS or API.

For a CMS or SSR service, identify durable runtime writes such as uploads separately from disposable caches. Include any workers and databases in the [stack inventory](workflow.md#scope-and-decisions). Where rendering uses a runtime dependency, exercise it in the [continuity checks](workflow.md#continuity-checks). For a static export, check the exported page and its assets.
