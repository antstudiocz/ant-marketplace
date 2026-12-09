---
name: dokploy-deployment
description: Plan or configure a Dokploy deployment for Astro, Next.js, Laravel, or Filament projects using GitLab-built images, protected runtime configuration, persistent data, and recoverable backups.
---

# Dokploy deployment

Use this skill when planning or configuring a Dokploy deployment for an Astro, Next.js, Laravel, or Filament project. Identify the requested application, service, or role using the available build and runtime evidence. This can include its CI job and build context, Dockerfile, workspace or Composer manifest and lockfile, build script or output, Compose service or image, entrypoint, and runtime command. Docker and CI files are not required for stack identification. Follow the unit's workspace and runtime boundaries. Do not infer its stack from only a root manifest, language mix, or directory name.

| Stack | Discriminating evidence | Reference |
| --- | --- | --- |
| Astro | `astro` dependency with `astro.config.*`, or a unit build script invoking `astro build` | [Astro](references/astro.md) |
| Next.js | `next` dependency with `next.config.*`, or a unit build/runtime contract invoking `next build` or serving `.next` output | [Next.js](references/nextjs.md) |
| Laravel / Filament | `laravel/framework` in Composer manifest or lockfile with `artisan` or the PHP application bootstrap. A Filament panel provider, registered resources, or active package/lock integration corroborates Filament even without a direct `filament/filament` requirement. | [Laravel and Filament](references/laravel-filament.md) |

Use available evidence rather than requiring every artifact in the map, and verify it belongs to the requested unit. For mixed or separately deployed units, read each applicable reference and map each image, runtime, and dependency to its unit. An Astro site and Payload/Next.js CMS use both references only when both are deployment units. If the CMS only supplies build-time content, do not infer a CMS runtime. If no stack-specific reference applies, say so and continue with the shared plan where applicable without choosing a default or requiring a reference URL. Ask a scoped question only when missing information materially changes the target, plan, or action.

Read the shared [deployment workflow](references/workflow.md) for target-server selection, per-step `yes/no` setup confirmations (CI image build, Dokploy env vars, DB backups to R2, persistent storage, CPU/RAM limits), Docker provider setup, and verification. It covers both first installs and updates. Then follow the reference map above.

Preserve the target's verified ports, service topology, and roles where they fit the shared workflow and the stack reference's required operational behavior. When existing configuration conflicts with a shared guardrail or a reference's failure-prevention requirement, identify the exact conflict and propose an explicit adaptation before deployment. Existing configuration alone does not make it safe. For example, the Laravel reference requires migrations to run as a controlled one-shot release job, never as an application startup side effect. If the user requested a plan only, label proposals and unknowns as such and do not apply deployment or repository changes.

Use current Dokploy and GitLab documentation for version-sensitive UI, backup, registry, and CI details. Help prepare Dokploy environment-variable entries from repository evidence, separating public values from secrets. Do not ask users to paste secret values into chat; leave secret values for secure entry in Dokploy or protected GitLab variables.
