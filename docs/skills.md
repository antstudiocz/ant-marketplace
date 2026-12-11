# Skills

The plugin exposes eight public entry points. Choose the one that owns the requested outcome.

## `implementation-orchestrator`

Use for features, fixes, refactors, migrations, remediation, and new applications that need a reviewed and verified implementation. It establishes a root-owned durable plan, tracks required outcome scenarios, preflights the relevant checkout and target, selects proportional evidence, and preserves user delivery preferences through recovery. It delegates one integration owner, obtains independent whole-outcome review, repairs in-scope findings, and verifies one risk-appropriate candidate gate. The canonical [review policy](../plugins/ant/skills/implementation-orchestrator/references/review.md) covers cross-provider reviewer selection, conditional specialists, evidence-based findings, and affected review refresh. Missing or stale required evidence remains pending. Read the [orchestrator guide](orchestrator.md) for the lifecycle and host adapters.

When automated coverage is proposed, changed, or reviewed, the orchestrator routes through [test-design](../plugins/ant/skills/test-design/SKILL.md) and the shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md). [test-maintenance](../plugins/ant/skills/test-maintenance/SKILL.md) applies only to requested or in-scope cleanup, repair, or optimization.

## `deep-research`

Use for read-only, end-to-end investigation of a codebase, architecture, or incident when broad discovery and independent specialists can improve a decision. It keeps research aligned with the open question, pins a shared evidence baseline, matches evidence to claims, distinguishes facts, measurements, inference, and unknowns, and reports alternatives with ranked next steps. It does not authorize changes to the investigated system; use [implementation-orchestrator](../plugins/ant/skills/implementation-orchestrator/SKILL.md) when code changes are part of the requested outcome.

## `test-design`

Use to decide whether automated coverage adds distinct protection and design or review meaningful scenarios, oracles, test layers, mocks, and synchronization for a specific change. A test is not required for every change; the shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md) is canonical.

## `test-maintenance`

Use for requested cleanup, repair, or optimization of existing tests, or when required by the agreed implementation. It does not trigger broad cleanup during unrelated implementation. The shared [test-quality policy](../plugins/ant/skills/implementation-orchestrator/references/test-quality.md) distinguishes mechanical optimization from authorized value-first cleanup, defines meaningful protection and proportional fault sensitivity, and limits performance claims to measured evidence.

## `merge-request`

Use for PR/MR Preview, Create/update, Observe/status, exact-head checks, and local or remote conflict resolution. Preview and Observe/status are read-only. An explicit Create/update request authorizes the safely scoped commit, push, provider create/update, and matching observation for the already agreed repository scope and targets resolved from the instructions, repository/provider context, or safe defaults. Conflict preparation, readiness change, merge, release, deployment, and history rewrite retain separate authority. The shared lifecycle owns implementation-only, draft, and explicit merge-ready completion; provider descriptions with concise visible summaries, consumer-compatible captioned screenshots, explicit post-deployment actions, proportionate description review, parser-ready release notes, and finite exact-head observation are defined in the [provider-delivery reference](../plugins/ant/skills/merge-request/references/provider-delivery.md). See the [merge-request skill](../plugins/ant/skills/merge-request/SKILL.md) for mode routing.

## `brand-design`

Use for `(ant)` design direction, asset selection, or brand-fit review across websites, apps, UI, documents, decks, and visuals. If the intended purpose is unclear, ask one short purpose question. The source manual and manifest are under `plugins/ant/skills/brand-design/assets/source/`. Implemented product work still follows the normal orchestrated repository workflow.

## `ant-marketplace-release`

Use only for releases of this marketplace. Preview is read-only and assembles the verified versions, complete merged-PR inventory, notes, and a Czech Google Chat Cards v2 preview. On request, one combined card can announce two or more already published releases, each verified separately. GitHub writes follow [merge-request](../plugins/ant/skills/merge-request/SKILL.md) under your authority; a Chat send needs separate authorization for an already approved destination and exact content. See the [ant-marketplace-release skill](../plugins/ant/skills/ant-marketplace-release/SKILL.md).

## `smart-prioritization`

**Set an individual SMART work goal.** Start with what you want to achieve. SMART helps you describe success in your own words and work out how that change could support the agreed company goal, even indirectly. It checks Ant Brain for the current goal or uses the agreed wording you supply. If the connection is unclear, you can explore a different formulation or keep your intent as a separate personal goal. A change you can recognize is a valid sign of success. Once the outcome and sign are clear, SMART gives you one goal sentence.

**Choose everyday priorities.** Describe what is competing for your time. SMART compares what each option enables, who relies on it and what delay would cost. If everything feels urgent, it can help you choose what to do now and what to shrink, defer or drop. It can weigh removing a recurring obstacle against finishing the task at hand, using comparable work and expected interruptions when feasibility matters. If a measure could change the choice, it asks once. A rough estimate or observation suffices, and you can continue without tracking time. Asana can supply task status, dependencies and deadlines. See the [skill](../plugins/ant/skills/smart-prioritization/SKILL.md) and [two worked examples](smart-prioritization-examples.md).

Invoking SMART expresses a preference to track your objective throughout this chat until you opt out. On hosts that select skills afresh each turn, you can put that preference in persistent host instructions so it also applies between invocations. If a new request could set unfinished work aside, SMART asks what you want to do about the open point before exploring the request. It follows a deliberate change directly. A quick factual aside gets an immediate answer, with a return question only if the next step is still open.

SMART keeps replies brief by default and flags work that would undermine the agreed company goal. When company work and personal development compete for time, it can recommend either based on the consequences of postponing the other. See [company direction and individual goals](../plugins/ant/skills/smart-prioritization/SKILL.md#company-direction-and-individual-goals).

When you resume or take over a project, reorder agreed work, take on a new commitment or choose among tasks, SMART checks available context for competing commitments in the same project. If the new work could delay a deliverable and the next move is unclear, it asks who is waiting on whom. Local Claude Code and Codex can share a short project handoff in `SMART-focus.md` at the project root. Ask SMART to save a commitment there for the next chat. See [project context by host](../plugins/ant/skills/smart-prioritization/references/project-focus.md).

Local Claude Code and Codex can use the same personal decision journal on one machine under one OS account. Each entry is saved on request or confirmation. In a chat without access to the file, SMART can draft an entry to copy or review excerpts you choose to provide. See [journal locations and consent](../plugins/ant/skills/smart-prioritization/references/personal-journal.md) and [standalone installation for Claude](install.md#standalone-smart-for-claude).
