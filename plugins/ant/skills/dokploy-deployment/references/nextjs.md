# Next.js

Inspect `next.config.*`, the Dockerfile, CI build inputs, start command, required runtime files, and any existing deployment script. Confirm whether the app is standalone/server-rendered or static, its container port, readiness endpoint, and which values are public build-time inputs versus runtime secrets.

For standalone Next.js (`output: 'standalone'`), the runtime image copies `.next/standalone` along with static and public assets and typically listens on `0.0.0.0:3000`. Verify the actual port and start command from the repository's Dockerfile.

Watch for two common pipeline gaps:
- **Trigger-only deploy scripts:** If an existing CI script only calls Dokploy's deploy endpoint without updating/pinning the Application's Docker provider image, Dokploy may redeploy a stale or mutable tag. Follow the [shared image verification and rollback workflow](workflow.md#deployment-verification-and-rollback) to pin an immutable reference (digest or pipeline+environment tag) and read back the running revision.
- **Build-time vs. runtime variables:** `NEXT_PUBLIC_*` values (and any build-time `ARG`s) are baked into the client bundle at image build time; changing them requires a rebuild, not just a Dokploy env edit. Reusing the same commit-SHA tag across environments with different build-time inputs makes the tag non-immutable.

A basic `/api/health` endpoint proves liveness only; also verify a representative backend- or CMS-dependent route after deploy. Keep secrets out of build inputs, image layers, and generated artifacts. Use a persistent volume only for data the Next.js runtime actually writes; otherwise use a supported R2 integration or no persistent mount. Include every separately running worker or database in the environment, resource, backup, and health inventory.
