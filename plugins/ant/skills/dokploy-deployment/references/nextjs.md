# Next.js

Inspect `next.config.*`, CI inputs, Dockerfile, start command, required files and health routes. A static export needs a file server. For `output: 'standalone'`, verify the runtime image includes the standalone server, `.next/static` and applicable public assets. Confirm the actual bind address and port (often `0.0.0.0:3000`).

Treat `NEXT_PUBLIC_*` and values embedded during prerendering as build inputs. Rebuild when they change and distinguish images built with different inputs at the same commit. Check which server-side settings are actually read per request. Keep private credentials out of client code, image layers and static output.

For a CMS or SSR service, identify durable runtime writes such as uploads separately from disposable caches. Include any workers and databases in the [stack inventory](workflow.md#scope-and-decisions). After a [pinned release](workflow.md#updates-and-gitlab-releases), test a representative dependency-backed route alongside liveness.
