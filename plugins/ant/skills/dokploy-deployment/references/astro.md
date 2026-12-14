# Astro

Check the output mode, adapter and content sources. For a static site, package the generated files (usually `dist`) in a lightweight web-server image, verify its listening port and test a page and its assets. A read-only static site can be the only service in the [stack](workflow.md#first-install-on-a-new-target). For server rendering, verify the adapter's runtime command, listening port and a rendered route.

Identify which public URLs and content are embedded at build time. Rebuild when those inputs change. Keep database, SMTP and private CMS credentials out of the bundle and web-server environment.

If the deployment includes a CMS, map it to its own service with its own image, variables, database access, media storage and health checks. Apply [Next.js](nextjs.md) for Payload running on Next.js. Establish when content publication triggers a site rebuild and when the site queries the CMS at runtime. Preserve an independently managed CMS outside the requested deployment.
