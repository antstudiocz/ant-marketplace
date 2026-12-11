# Personal decision journal

Use this reference when deciding whether to offer journal use for a meaningful event, when the user asks to record or update a decision, confirms a proposed entry, or requests a retrospective. The journal is personal evidence for the person who owns it; never send its contents or excerpts to Asana, Ant Brain, or another service, and do not export or upload it.

## Consent

Offer journaling once per conversation for a meaningful decision or an observed or user-reported drift, if the user's choice is unknown. Defer the offer until the open decision or drift is resolved. Simply formulating or accepting a goal ends as described in [Clarify the goal](../SKILL.md#clarify-the-goal). An opt-in allows later entry proposals. Each write requires an explicit request to record or update that entry, or confirmation of a specific proposal. A direct request suffices. A retrospective authorizes only a read. Offers, enrollment alone and silence do not authorize journal access.

## Select and use the local file

Local Claude Code and Codex sessions under the same OS account on the same machine can share one personal Markdown file. Use a persistent local folder outside repositories, accessible to the user and available to the session with the necessary permissions. A hosted chat's temporary home or artifact area cannot stand in for the user's journal.

1. For an authorized journal task, use the local file the user specifies. Otherwise resolve `~` against the user's local OS home and check whether `~/Documents/Codex/SMART/denik.md` exists. If it does, continue using it in place, even when both defaults exist. Use `~/Documents/Ant/SMART/denik.md` only when the old path is known to be absent. Do not copy, move or merge journals when selecting a file. If existence is uncertain or the selected file is inaccessible, use the fallback below.
2. Read the selected file before an update or append if it exists. Append a new entry or edit the matching entry in place, preserving unrelated text. Reread and reconcile a concurrent change, and avoid duplicate entries on retries. Create a missing file only for an authorized write, with owner-private permissions where supported. Preserve existing permission restrictions.
3. If local access is unavailable, give the user the concise entry or update to copy manually. For a review, work from any relevant text the user chooses to provide and identify the period or material covered. Report a save only after a successful write to the selected local file.

## Entries and updates

Use one dated entry for each distinct decision or intervention. Keep it concise and include what is known:

```markdown
## YYYY-MM-DD — short decision or intervention
- Goal:
- Chosen scope / deferred work and reason:
- Noticed by and timing: (when relevant, include late, missed, or false alarm)
- Expected sign of progress:
- Review: (date or trigger, only when useful)
- Later result and evidence: (or unknown / not reviewed)
```

Record the current goal, the preferred option, and what was scaled or deferred with the reason. Preserve uncertainty and the user's wording where useful. On a later user-requested update, reread the file, add actual outcome/evidence and its date to the matching entry, or record what changed as a separate dated decision. Do not turn an expectation into a result or fill gaps with invented history.

## Retrospectives

Review only the month or period the user selects. Read the journal as personal evidence and return a concise set of useful examples, separating:

- decisions that changed work, including what was scaled or deferred;
- thoughtful nonchanges where the decision was to keep course;
- missed, late, or false-alarm interventions, when recorded;
- expected progress from later evidenced results, unreviewed expectations, and unknown outcomes.

Use the evidence to explain what seems useful and what remains uncertain. Do not treat entry counts, changed decisions, or activity as proof of benefit. Do not infer success from a missing follow-up.
