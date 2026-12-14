# Skills

The plugin exposes eight public entry points. Choose the one that owns the requested outcome.

## `implementation-orchestrator`

Use for features, fixes, refactors, migrations, remediation, and new applications that need a reviewed and verified implementation. It establishes a root-owned durable plan, tracks required outcome scenarios, preflights the relevant checkout and target, selects proportional evidence, and preserves user delivery preferences through recovery. It delegates one integration owner, obtains independent whole-outcome review, repairs in-scope findings, and verifies one risk-appropriate candidate gate. The canonical [review policy](../plugins/ant/skills/implementation-orchestrator/references/review.md) covers cross-provider reviewer selection, conditional specialists, evidence-based findings, and affected review refresh. Missing or stale required evidence remains pending. Read the [orchestrator guide](orchestrator.md) for the lifecycle and host adapters.

When automated coverage is proposed, changed, or reviewed, the orchestrator routes through [test-design](../plugins/ant/skills/test-design/SKILL.md) and the shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md). [test-maintenance](../plugins/ant/skills/test-maintenance/SKILL.md) applies only to requested or in-scope cleanup, repair, or optimization.

## `deep-research`

Use for read-only, end-to-end investigation of a codebase, architecture, or incident when broad discovery and independent specialists can improve a decision. It pins a shared evidence baseline, matches evidence to claims, preserves the difference between source facts, runtime measurements, inference, and unknowns, and reports alternatives with ranked next steps. It does not authorize changes to the investigated system; use [implementation-orchestrator](../plugins/ant/skills/implementation-orchestrator/SKILL.md) when code changes are part of the requested outcome.

## `test-design`

Use to decide whether automated coverage adds distinct protection and design or review meaningful scenarios, oracles, test layers, mocks, and synchronization for a specific change. A test is not required for every change; the shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md) is canonical.

## `test-maintenance`

Use for requested cleanup, repair, or optimization of existing tests, or when required by the agreed implementation. It does not trigger broad cleanup during unrelated implementation. The shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md) distinguishes mechanical optimization from authorized value-first cleanup, defines meaningful protection and proportional fault sensitivity, and limits performance claims to measured evidence.

## `merge-request`

Use for PR/MR Preview, Create/update, Observe/status, exact-head checks, and local or remote conflict resolution. Preview and Observe/status are read-only. An explicit Create/update request authorizes the safely scoped commit, push, provider create/update, and matching observation for the already agreed repository scope and targets resolved from the instructions, repository/provider context, or safe defaults. Conflict preparation, readiness change, merge, release, deployment, and history rewrite retain separate authority. The shared lifecycle owns implementation-only, draft, and explicit merge-ready completion; provider descriptions with concise visible summaries, consumer-compatible captioned screenshots, explicit post-deployment actions, proportionate description review, parser-ready release notes, and finite exact-head observation are defined in the [provider-delivery reference](../plugins/ant/skills/merge-request/references/provider-delivery.md). See the [merge-request skill](../plugins/ant/skills/merge-request/SKILL.md) for mode routing.

## `brand-design`

Use for `(ant)` design direction, asset selection, or brand-fit review across websites, apps, UI, documents, decks, and visuals. The source manual and manifest are under `plugins/ant/skills/brand-design/assets/source/`. Implemented product work still follows the normal orchestrated repository workflow.

## `ant-marketplace-release`

Use only for releases of this marketplace. Preview is read-only and assembles the verified versions, complete merged-PR inventory, notes, and a Czech Google Chat Cards v2 preview. On request, one combined card can announce two or more already published releases, each verified separately. GitHub writes follow [merge-request](../plugins/ant/skills/merge-request/SKILL.md) under your authority; a Chat send needs separate authorization for an already approved destination and exact content. See the [ant-marketplace-release skill](../plugins/ant/skills/ant-marketplace-release/SKILL.md).

## `dokploy-deployment`

Use for first installs, updates and recovery of Astro, Next.js, Laravel or Filament projects. The [default](../plugins/ant/skills/dokploy-deployment/SKILL.md) is one Dokploy Compose **Stack** (Docker Swarm) per site per environment, including its dedicated database. Separate repositories can publish images independently through GitLab CI. One release job coordinates updates to the Stack. Dokploy reads one manifest from Git and pulls the pinned images.

The skill confirms the target server and each setup step, helps prepare runtime variables and covers CPU and RAM limits, daily SQL dumps to R2, persistent storage and isolated restore checks. It explains when to use `environment` or `env_file` per service and how to verify optional [Cloudflare image optimization](../plugins/ant/skills/dokploy-deployment/references/cloudflare-images.md). The skill proposes moving a site's dedicated Dokploy database into the Stack, subject to explicit approval and a tested recovery path. Shared and provider-operated databases stay external. See the [deployment workflow](../plugins/ant/skills/dokploy-deployment/references/workflow.md) and [Dokploy authentication](../plugins/ant/skills/dokploy-deployment/references/authentication.md).
