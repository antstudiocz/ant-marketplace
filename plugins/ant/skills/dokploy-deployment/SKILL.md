---
name: dokploy-deployment
description: Plan, configure, update or verify a Dokploy Compose deployment in Stack mode (Docker Swarm) for Astro, Next.js, Laravel or Filament, with GitLab CI images, per-service environment settings, R2 backups, resource limits and optional Cloudflare image optimization.
---

# Dokploy deployment

Use **Dokploy Compose → Stack** (Docker Swarm) as the standard for a single site and for coordinated multi-service deployments. Follow the [shared workflow](references/workflow.md) for target selection, per-step decisions, first install, releases and recovery. A plan is read-only. Distinguish repository facts, verified platform state, proposals and unresolved prerequisites.

Identify each requested deployment unit from its workspace, manifests, lockfiles, build output, Dockerfile, CI context, runtime command or entrypoint. Docker and CI files may still need to be created. A repository name, language mix or root manifest alone cannot establish the framework or the units to deploy.

| Framework | Evidence within the unit | Reference |
| --- | --- | --- |
| Astro | `astro` with `astro.config.*` or a script invoking `astro build` | [Astro](references/astro.md) |
| Next.js | `next` with `next.config.*`, a `next build` script or a runtime serving `.next` | [Next.js](references/nextjs.md) |
| Laravel / Filament | `laravel/framework` with `artisan` or PHP bootstrap. Panel providers, registered resources or active package integration can identify Filament even without a direct dependency. | [Laravel and Filament](references/laravel-filament.md) |

Read each applicable reference. Map images, roles and dependencies to the units that use them. A CMS supplying build-time content alone adds no runtime to the site deployment. If no framework matches, report that and apply the shared workflow where supported. Preserve verified ports, roles and runtime contracts. Flag conflicts and propose the required adaptation before deploying.

Apply the [environment rules](references/workflow.md#environment-and-validation) before build or deployment. Frontends, including admin and server-side rendering (SSR), accept only verified public configuration. If its audience is uncertain, keep it private and block the affected rollout. For projects using or considering Cloudflare image optimization, read [Cloudflare Image Transformations](references/cloudflare-images.md).
