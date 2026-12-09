# Astro

Use this path for Astro projects, with or without a CMS. First confirm `output` mode and deployment adapter: a static site needs its GitLab-built image/server, while SSR needs the configured server adapter, runtime command, and actual listening port. A CMS or API is a separate runtime only if the project architecture confirms it. Confirm whether content changes trigger a site rebuild, runtime request, or both; this changes which service is deployed and what needs health checks.

For a static Astro deployment, GitLab CI builds the static bundle (`dist`) and packages it into a lightweight web-server image (typically Nginx listening on container port `80`). A separately deployed headless CMS (such as Payload/Next.js) runs as its own Dokploy Application with its own image, runtime secrets, database, media storage, and rebuild trigger when content is published.

Verify build-time public URL and content inputs separately from the runtime web-server port. Keep CMS, database, and SMTP secrets out of the static build. Rebuild and publish the frontend when the generated files embed changed CMS content or configuration. If needed, use the shared [first-install workflow](workflow.md#first-install-on-a-new-target) to check the scope and prerequisites of any separately deployed CMS.
