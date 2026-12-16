# ActionPlan Skill Design

**Date:** 2026-12-16  
**Status:** Approved approach; design write-up for implementation planning  
**Project:** D1 Director Skills, first end-to-end core Skill draft

## Intent

Create the first usable draft in the Film Directing Skills project: an ActionPlan Skill that helps a director or AI collaborator turn a scene beat into a grounded sequence of physical action events. Link causes only where the source supports them. The result should be useful for rehearsal and later shot design while preserving the screenplay as the authority for story facts.

The current package's `SKILL.md` and `MODULE_INDEX.md` are scaffolds. D1 defines ActionPlan as the sole authority for time-based action facts. BlockingPlan owns spatial staging, PerformancePlan owns playable performance goals and strategies, and ShotPlan references selected ActionPlan events rather than rewriting their facts. The ActionPlan structure in D1 is a logical design, not a production JSON Schema.

## Goals

- Define a repeatable workflow for extracting observable actions from a scene or beat.
- When a material detail is missing, return a partial YAML containing only supported facts and a separate unresolved-questions list. Mark the result `needs_clarification`, not rehearsal-ready. Do not invent a cause, body movement, contact, timing, or resulting state.
- Represent events with stable IDs, event kind, agency, actor/source/target references, causes, timing/dependencies/concurrency, body motion, interactions, and state transitions where applicable.
- Keep physical facts, performance intent, blocking, and camera decisions in their D1 ownership boundaries.
- Include one synthetic worked example based on a stimulus and involuntary body response, plus a concise self-check list.
- Mark the Skill as a draft and keep it usable without a specific host, model, provider, or production validator.

## Non-goals

- Implement the full D2 directing knowledge base or the complete D3 Skill suite/router.
- Create a production JSON Schema, Package Validator, Conformance Runner, permission executor, or real host/provider adapter.
- Generate a ShotPlan, StoryboardPlan, PerformancePlan, or complete script revision.
- Claim installation, production readiness, or REV4 acceptance.
- Encode vendor-specific prompts, model parameters, or workflow hooks.

## Anti-goals

- Inventing events, motivations, props, or outcomes unsupported by the supplied scene.
- Treating guessed millisecond values as facts when only qualitative order is known.
- Duplicating ActionPlan event timelines inside ShotPlan or PerformancePlan.
- Rewriting screenplay dialogue or story facts to make the plan easier to stage.
- Returning a superficially detailed event list with unresolved causal links or continuity changes.

## Approaches considered

1. **D2 knowledge foundation first.** Build source-backed directing principles, claim records, and case studies before any Skill. This offers the strongest research base but delays a usable workflow.
2. **One end-to-end ActionPlan Skill draft (selected).** Build one complete workflow, a synthetic example, and checks, adding only the knowledge notes needed by that workflow. This produces a concrete object to evaluate while limiting premature architecture.
3. **D3 router and all-module skeleton first.** Define the main entry and every module boundary before filling them in. This offers breadth but would mostly create empty scaffolding before the first workflow is validated.

The user selected approach 2 and approved the scope in conversation.

## Design

The user-facing entry will live in a separate draft package at `D1-ACTIONPLAN-SKILL-DRAFT/film-directing-pack-fixture/SKILL.md`. The checksummed REV4 candidate and its ZIP remain unchanged. The draft module index will identify ActionPlan as the only implemented draft module and list other D1 concepts as not yet implemented. A dedicated ActionPlan module document will contain the full procedure. One synthetic fixture will show a sound stimulus causing an involuntary bodily response, following the D1 example; it will distinguish facts, assumptions, and references.

The Skill flow will: (1) identify the scene beat and intended outcome; (2) preserve supplied story facts and flag ambiguities; (3) list observable events and agency; (4) link causes, sources, targets, and dependencies; (5) arrange sequence, overlap, and timing without false precision; (6) record body movement, contact, and state changes; (7) run continuity and ownership checks; and (8) return the ActionPlan plus unresolved questions and assumptions.

Output is a human-readable ActionPlan YAML draft that follows D1's logical structure and explicitly says it is not validated against a production schema. Any timing value not supplied or calculable from the scene remains qualitative or null. Stable event IDs are required within the output. The example is synthetic and is not evidence of runtime integration.

## Constraints and decisions

- Follow D1 v0.1.4 boundaries and the current candidate Manifest; do not alter the Manifest or claim the REV4 review is complete.
- The user's instruction to develop the draft authorizes this preparation work before the review gate; it does not authorize publishing or production integration.
- Use Markdown Skill instructions and YAML examples already present in the project; add no runtime dependencies.
- Use source-backed claims only where reliable references are available. If the draft uses a directing principle without a supplied source, label it as a working heuristic for later D2 review rather than as an established standard. The Skill will represent unknown values only when the D1 logical structure permits null; it will not add production-schema fields for unknown or unresolved state. Questions and readiness status remain outside the ActionPlan object.
- Builder choices remain open for exact headings, ID prefix, and whether the sample is YAML or JSON, provided the ownership and traceability rules above hold.

## External review closure rules

An independent reviewer examined the approved design summary, not the full D1 source or implementation plan. Treat its findings as design clarifications to check against D1, not as a new architecture approval. The following rules close the actionable gaps without expanding the package:

- **Evidence first:** Preserve the source wording or an existing source reference for each supported event. Do not infer physical details, agency, contact, cause, timing, or result from dramatic plausibility. Keep source provenance in the existing artifact/reference conventions; do not invent a new schema field.
- **Conservative event boundaries:** Split only events independently supported by the supplied material. Preserve abstract descriptions such as “they argue” as abstract events; do not turn them into unmentioned gestures or contact.
- **Temporal semantics:** Distinguish explicit chronology, causality, execution dependency, and display order. `order` is not causal evidence. Text order is not automatically story-world chronology. Do not turn a shot duration or an estimate into ActionPlan timing.
- **Uncertainty classes:** Distinguish missing information, ambiguous wording, conflicting sources, incomplete/truncated input, and a complete input with no supported action. Keep unresolved questions outside the ActionPlan object and associate them with the affected event or source scope.
- **Readiness:** Use `needs_clarification` when an unresolved issue could change what an actor or object physically does, the agency/contact, a material dependency, or a required state transition. Use `ready_for_rehearsal` only when the supplied scope contains enough supported action detail for the intended rehearsal. A complete source with no supported action is reported separately from an incomplete source. Readiness and questions remain outside the ActionPlan object and do not imply safety certification or schema validation.
- **Single ownership:** ActionPlan owns supported time-based action facts. BlockingPlan owns spatial staging; PerformancePlan owns playable goals and strategies; ShotPlan references ActionPlan event IDs and owns camera presentation; ContinuityLedger is a rebuildable projection. A downstream design may request a supported change but must not silently overwrite ActionPlan facts.
- **Acceptance review:** Add a manual boundary checklist covering explicit actions, abstract actions, missing actor/contact/time, ambiguous order, conflicting sources, incomplete input, no-action versus insufficient input, and downstream attempts to rewrite ActionPlan facts. This is a content review checklist, not a runtime validator or harness.

## Success criteria

- A reader can follow the Skill from scene input to a coherent ActionPlan without needing hidden context.
- The worked example demonstrates stimulus, cause links, concurrent or sequential motion as appropriate, and resulting state without contradictory ownership.
- The self-check catches dangling event references, unresolved causality, unsupported facts, ungrounded numeric timing, duplicated camera decisions, and missing state consequences.
- All new files are clearly marked as drafts; no production capability or independent review result is implied.

