# ActionPlan Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build one clearly marked, usable ActionPlan Skill draft that turns scene beats into grounded, causally connected action-event plans.

**Architecture:** Keep the draft in `D1-ACTIONPLAN-SKILL-DRAFT/`, separate from the checksummed REV4 candidate. The package entry and module index route to one ActionPlan workflow; a dedicated instruction file defines the procedure, and one synthetic YAML example demonstrates a supported partial output and its unresolved questions.

**Tech Stack:** Markdown Skill instructions and YAML example only; no code, runtime dependencies, provider adapters, or production schemas.

**Spec:** `docs/superpowers/specs/2026-12-16-actionplan-skill-design.md`

## Global Constraints

- The checksummed REV4 candidate and ZIP remain unchanged.
- ActionPlan is the sole owner of time-based action facts; BlockingPlan owns staging, PerformancePlan owns playable performance intent, and ShotPlan references actions without rewriting them.
- Record only supported facts; do not invent a cause, body movement, contact, timing, or resulting state.
- When a material detail is missing, return supported partial YAML and separate unresolved questions; label the result `needs_clarification`, not rehearsal-ready.
- Keep questions and readiness outside the ActionPlan object; use null only where the D1 logical structure permits it.
- Do not create a production JSON Schema, Package Validator, Conformance Runner, permission executor, host/provider adapter, or vendor-specific prompt.
- Mark all new artifacts as drafts; claim neither installability nor production readiness.
- Use source-backed claims; label unsourced directing advice as a working heuristic for later D2 review.
- Keep source traceability within existing D1 provenance/reference conventions; do not add a new field or schema.
- Preserve abstract source descriptions without inventing smaller physical actions. Distinguish missing, ambiguous, conflicting, and incomplete evidence from a complete input with no supported action.
- Treat `order` as display ordering only. Record causality, temporal order, execution dependency, concurrency, and duration only when the source supports each relation.
- Mark `needs_clarification` when an unresolved fact could change physical execution, agency, contact, a material dependency, or state transition. Use `ready_for_rehearsal` only when the supplied scope has enough supported details for its intended rehearsal. A no-action result is distinct from missing evidence. Keep these dispositions outside the ActionPlan object.
- ActionPlan event IDs remain the single reference for downstream Skills. BlockingPlan, PerformancePlan, and ShotPlan may add only their own domain details; they do not copy or overwrite action facts. ContinuityLedger remains a rebuildable projection under D1.

## Review Focus

1. A beat states only “she startles”: include the supported reaction only, leave unsupported mechanics unknown, and ask what detail is needed; do not invent an impact or movement.
2. The stimulus or cause is absent: keep causal references unresolved and do not add a sound, object, or off-screen actor.
3. The beat implies overlapping actions but gives no measurements: preserve qualitative order/concurrency and avoid fabricated milliseconds.
4. Performance intent or blocking is mixed with action facts: route each fact to its D1 owner and keep ActionPlan references only.
5. An actor, target, or resulting state is unclear: expose it as a question and mark the plan partial rather than presenting a rehearsal-ready sequence.
6. A source says only “they argue”: retain the abstract event and do not create gestures, contact, or a winner.
7. Two sources disagree, or the source is cut off: preserve the conflict or incompleteness and do not choose or complete a version.
8. The complete supplied scope contains no supported action: distinguish that result from an empty result caused by missing input.
9. A downstream Skill wants to change an action event: require source evidence or creator confirmation; never silently rewrite the ActionPlan event.

## Manual acceptance checklist

Use these as content-level scenarios while reviewing the draft. They do not authorize a runtime harness, production validator, or provider integration.

| ID | Scenario | Expected behavior |
|---|---|---|
| AT-01 | Explicit action in source | Record the supported event and source provenance. |
| AT-02 | Abstract action such as “they argue” | Preserve the abstraction; do not invent component gestures. |
| AT-03 | Actor is unclear | Leave unsupported actor details absent and ask a scoped question. |
| AT-04 | Contact is unclear | Do not assert contact or its mechanics. |
| AT-05 | No timing measurement | Keep exact timing absent/null as allowed; do not estimate milliseconds. |
| AT-06 | Event chronology is ambiguous or concurrency is stated | Do not infer story-world order from display/text order alone; mutual concurrency references must be reciprocal. |
| AT-07 | Sources conflict | Preserve both claims and expose the conflict; do not select a winner. |
| AT-08 | Requested source scope is incomplete, unclear, or truncated, even if visible actions appear executable | Mark `needs_clarification`; do not claim rehearsal readiness until the scope is complete or explicitly bounded by the user. |
| AT-09 | Complete scope has no supported action | Report the no-action result distinctly from insufficient input. |
| AT-10 | BlockingPlan proposes a new action fact | Keep ActionPlan authoritative; request evidence or creator confirmation. |
| AT-11 | PerformancePlan derives an unprovided body movement | Keep it as an interpretation/question; do not promote it to an action fact. |
| AT-12 | ShotPlan duration is supplied | Do not copy shot duration into ActionPlan action timing. |
| AT-13 | A state transition is present | Require its `cause_ref` to point to the event producing it; compare successive contact/pose/state and ask about unsupported gaps. |
| AT-14 | Several source passages support different events | Map every event ID to a supplied quote/locator in external notes; distinguish artifact-envelope `source_refs` from event `source_ref`. |
| AT-15 | A stimulus causes a reaction | Check the trigger precedes the reaction; if timing is unclear, preserve the uncertainty and ask. |
| AT-16 | Qualitative sequence is clear but no numeric offset or execution prerequisite is stated | Preserve the source wording in external notes; do not use display `order` as a substitute chronology field. |
| AT-17 | A rehearsal-ready result is requested | Identify the intended rehearsal slice/outcome before applying the readiness threshold. |

External review disposition: the reviewer inspected the summary only. Its P0 labels are treated as a checklist of wording gaps, not as a directive to reopen the D1 domain model. D1 v0.1.4 already assigns continuity state projection to `ContinuityLedger`.

---

### Task 1: Create the isolated draft package entry

**Files:**
- Create: `film-directing-pack-fixture/README.md`
- Modify: `film-directing-pack-fixture/SKILL.md`
- Modify: `film-directing-pack-fixture/MODULE_INDEX.md`

**Interfaces:**
- Consumes: D1 v0.1.4 boundaries and the approved design document.
- Produces: package entry labelled as a draft ActionPlan Skill; module index identifies ActionPlan as the only implemented draft module and marks all other D1 modules unimplemented.

- [x] Add a README that states audience, draft status, scope, entry point, and limits in plain language.
- [x] Replace the scaffold-only text in `SKILL.md` with the package entry: when to use ActionPlan, when not to use it, how to enter the workflow, and where to find its module.
- [x] Update `MODULE_INDEX.md` to link the ActionPlan module and list other D1 concepts as not implemented.
- [x] Manually review the three files against the design's goals, non-goals, and Global Constraints; confirm no production claim or host/model dependency appears.

### Task 2: Write the ActionPlan workflow

**Files:**
- Create: `film-directing-pack-fixture/skills/actionplan/SKILL.md`

**Interfaces:**
- Consumes: package entry from Task 1 and the D1 ActionPlan logical structure.
- Produces: a standalone procedure that a reader can follow from source scene to ActionPlan YAML and unresolved questions.

- [x] Write the workflow in this order: identify scene/desired outcome; extract supported observable events; clarify agency and cause; map actors, sources, targets, and dependencies; sequence actions and concurrency; capture motion/contact/state changes; check continuity and ownership; return plan, assumptions, and questions.
- [x] Specify the partial-output rule: when a material detail is missing, preserve supported event facts, leave unsupported fields null/omitted as allowed by the logical structure, add separate unresolved questions, set readiness to `needs_clarification`, and do not call it rehearsal-ready.
- [x] Add checks for dangling references, unsupported actions, unresolved cause presented as fact, false numeric precision, contradictory state changes, and duplicated ShotPlan/PerformancePlan ownership.
- [x] Manually walk through the five Review Focus inputs and confirm each has a specific instruction and visible outcome.

### Task 3: Add the synthetic worked example

**Files:**
- Create: `film-directing-pack-fixture/examples/actionplan-sound-response.yaml`

**Interfaces:**
- Consumes: the event fields and partial-output rules defined in Task 2.
- Produces: one synthetic ActionPlan example based on D1's stimulus and involuntary response case, plus separate readiness/questions metadata outside the ActionPlan object.

- [x] Record only the stimulus and response details supported by the example; do not invent contact, camera decisions, or a final physical state.
- [x] Include stable event IDs and explicit cause links where supported; use qualitative timing or null where exact timing is not given.
- [x] Label the example synthetic and mark it `needs_clarification` if material mechanics remain unspecified.
- [x] Manually compare every example field with the D1 logical structure and verify the open questions identify the missing information without embedding it as fact.

### Task 4: Final content and boundary review

**Files:**
- Review: `film-directing-pack-fixture/README.md`
- Review: `film-directing-pack-fixture/SKILL.md`
- Review: `film-directing-pack-fixture/MODULE_INDEX.md`
- Review: `film-directing-pack-fixture/skills/actionplan/SKILL.md`
- Review: `film-directing-pack-fixture/examples/actionplan-sound-response.yaml`

**Interfaces:**
- Consumes: all draft assets from Tasks 1–3.
- Produces: a coherent, self-contained draft with no contradictory claims or accidental production boundary changes.

- [x] Read the package from README through the example as a first-time user and confirm the navigation is complete.
- [x] Check the partial-plan behavior against the user-selected “supported partial YAML + unresolved questions” policy.
- [x] Confirm the D1 ownership lines, synthetic labels, and non-production status are consistent in every file.
- [x] Report the final files and remaining questions; do not modify the REV4 candidate directory, its SHA256SUMS, or its ZIP.
