---
name: implementation-orchestrator
description: Use for features, fixes, refactors, migrations, remediation, or new applications that need a reviewed and verified implementation.
---

# Implementation Orchestrator

**Announce at start:** Say you are using the implementation orchestrator and will keep the workflow proportional to the task.

Use this skill for implementation work. For broad, read-only system research, use [`deep-research`](../deep-research/SKILL.md). For focused analysis or review, apply the shared [evidence and quality policy](references/lifecycle.md#evidence-and-quality) and [independent review policy](references/review.md), investigate and report without changing the repository. Keep implementation authority separate from delivery authority.

## Workflow

1. Read repository instructions, inspect the current worktree and contracts, and identify the relevant target, existing fixes, and risks. Apply the [shared preflight](references/lifecycle.md#preflight-and-outcome-evidence) and active adapter checks when those facts could change the decision.
2. Derive the original user goal, scenarios, observable completion criteria, and proportional outcome evidence using the [shared lifecycle](references/lifecycle.md#preflight-and-outcome-evidence). When automated coverage is proposed or changed, route its design through [test-design](../test-design/SKILL.md) and the shared [test-quality policy](references/test-quality.md). If consequential user-owned intent or authority is not discoverable, ask only for that decision. Resolve routine in-scope technical choices from evidence; do not run a generic questionnaire.
3. Classify the request, choose continuity (in-place, accepted integrated replacement, or isolated handoff), and establish the root-owned plan at `docs/implementation-plans/YYYY/MM/<slug>/README.md` before tracked edits. Record the selected cadence, evidence, realistic states, risk-needed early evidence/review/probes, deferred routine checks, and any user-selected [review workflow](references/lifecycle.md#selected-review-workflow) in the plan and owner/reviewer inputs. When that workflow includes plan review, complete it before dispatching the implementation it covers. Use [new-application.md](references/new-application.md) only for a new application or major app-like surface. Use [hashed-asset-retention.md](references/hashed-asset-retention.md) when the work creates or changes the build or deployment of a web project with content-hashed assets.
4. For Codex, read [codex.md](references/codex.md) and apply its Goal handling and route preflight. For Claude Code, read [claude.md](references/claude.md). The shared lifecycle is in [lifecycle.md](references/lifecycle.md); load its evidence and quality policy for analysis/review and the full lifecycle for tracked orchestration, recovery, or candidate validation.
5. Dispatch one integration owner with a complete [routing capsule](references/lifecycle.md#dispatch-capsule), preserving the user's requested delivery granularity and endpoint through follow-ups. When automated coverage is in scope, include the relevant test-quality policy and scenario context. Follow the lifecycle's [capacity recovery](references/lifecycle.md#implementation-review-and-candidate) rule. Add disjoint workers only when ownership is clear and the active adapter permits them. Every child is fresh, isolated, explicitly routed, and capped at High; the plan directory is read-only to children.
6. The owner implements and consolidates scoped source, configuration, tests, and general documentation. Root remains coordination-only; an independent opposite-provider overall reviewer reads the candidate and never fixes it. Select additional focused reviewers from actual risks when useful.
7. Apply the selected verification cadence, then verify the selected outcome evidence and realistic states. Follow the [independent review policy](references/review.md) for provider provenance, review independence, conditional specialists, finding dispositions, and affected evidence. When automated coverage is part of the candidate, the independent reviewer applies [test-design](../test-design/SKILL.md) and the shared [test-quality policy](references/test-quality.md). Complete the mandatory [simplicity and architecture review](references/lifecycle.md#simplicity-and-architecture) before freeze, repair material in-scope findings, and refresh affected evidence. Final candidate review findings or subsequent tracked mutations require affected re-review and refreshed evidence. Freeze one exact candidate and verify one risk-appropriate broad gate.
8. Classify the requested endpoint as implementation-only, draft PR/MR create/update, or explicitly merge-ready. Apply the endpoint completion and final-reporting criteria in the shared [lifecycle](references/lifecycle.md); provider descriptions and finite observation belong to [merge-request](../merge-request/SKILL.md). Root reports the endpoint-specific outcome separately from provider delivery.

## Ownership

- Root is the sole user-facing adjudicator and owns plan checkpoints, decisions, Goal lifecycle, recovery, freeze, final verification, retrospective, and readiness.
- The integration owner writes the requested implementation. Children report evidence and proposed deltas to their parent; they do not edit the plan directory or address the user.
- The independent overall reviewer reports findings to the owner/root and does not write fixes.
- Codex Goal behavior follows [codex.md](references/codex.md); shared Goal and authority rules follow [lifecycle.md](references/lifecycle.md).

Follow the shared lifecycle for authority, routing, candidate identity, handoff provenance, and endpoint-specific final reporting.
