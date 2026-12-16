# Film Directing Skills — ActionPlan Draft

**Status:** Draft for independent review. This package is not installed, schema-validated, or production-ready.

## Audience

Directors, writers, and AI collaborators who need a source-grounded account of the physical action events in a scene beat.

## Scope

This first draft implements one workflow: **ActionPlan**. It records supported time-based action facts in a human-readable YAML draft that follows the D1 logical structure. It keeps the screenplay and supplied scene material as the authority for story facts.

When the source omits a material detail, the workflow preserves only supported facts, reports scoped unresolved questions, and marks the result `needs_clarification`. It does not invent movement, contact, causes, timing, or resulting states. A complete source scope with no supported action is reported distinctly as `no_action_identified`.

## Entry point

Start with [`SKILL.md`](SKILL.md). It describes when to use the workflow and routes to [`skills/actionplan/SKILL.md`](skills/actionplan/SKILL.md), the single procedural definition. [`MODULE_INDEX.md`](MODULE_INDEX.md) shows what is and is not included.

The synthetic example is [`examples/actionplan-sound-response.yaml`](examples/actionplan-sound-response.yaml). It is an instructional example, not evidence of a running system.

## Limits

- This is a documentation-only draft. It has no production JSON Schema, validator, runner, permission executor, host/provider integration, or model-specific behavior.
- D1 v0.1.4 supplies logical object fields and ownership boundaries; this package does not promote them to a validated production schema.
- `ready_for_rehearsal` describes the completeness of the supplied action information for the requested rehearsal scope. It is not a safety certification or production approval.
- BlockingPlan owns spatial staging, PerformancePlan owns playable goals and strategies, ShotPlan owns camera presentation, and ContinuityLedger is a rebuildable projection. Those modules are not implemented here.
- Do not copy this draft into the checksummed REV4 candidate or treat this package as a REV4 disposition.
