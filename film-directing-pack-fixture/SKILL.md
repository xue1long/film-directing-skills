# Film Directing Skills

**Draft entry point — ActionPlan only.** This package contains one reviewable ActionPlan workflow. It is not an installed or production Skill package.

## Use this workflow when

- A director or collaborator asks to identify and order the physical action events supported by a supplied scene or beat.
- Action facts need to be prepared for later BlockingPlan, PerformancePlan, or ShotPlan work.
- The source is incomplete or ambiguous and a partial, evidence-grounded result is still useful.

## Do not use this workflow to

- Invent missing actions, motives, contact, causes, or outcomes to make a scene easier to stage.
- Design spatial blocking, actor strategy, or camera coverage. Those belong to their D1 owners.
- Rewrite screenplay facts or dialogue.
- Claim production schema validation, rehearsal safety, installation, or review acceptance.

## Entry

Read [`MODULE_INDEX.md`](MODULE_INDEX.md), then follow [`skills/actionplan/SKILL.md`](skills/actionplan/SKILL.md). The ActionPlan workflow is the only implemented module in this draft.

## Output contract

Return a human-readable YAML draft based on the D1 ActionPlan logical structure. Keep readiness, assumptions, and unresolved questions outside the `action_plan` object. Preserve source provenance using the existing D1 artifact/reference conventions; do not add fields to the logical structure to compensate for missing evidence.

Every event fact must be supported by the supplied material. Split an abstract description only when the source supports independently identifiable events. Separate cause, execution dependency, temporal relation, and display order. A display order alone does not prove causality or story-world chronology.

Use one of these result dispositions outside `action_plan`:

- `needs_clarification` when missing, ambiguous, conflicting, or incomplete evidence could change the physical execution, agency, contact, a material dependency, or a state transition.
- `ready_for_rehearsal` only when the supplied scope contains enough supported action detail for the requested rehearsal. This label is not a safety certification.
- `no_action_identified` only when the supplied scope is complete and contains no supported action event. An incomplete source with no extractable event remains `needs_clarification`.

The full workflow and manual acceptance checklist are in [`skills/actionplan/SKILL.md`](skills/actionplan/SKILL.md). The logical object remains a draft and is not validated against a production schema.
