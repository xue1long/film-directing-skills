# ActionPlan — Source-Grounded Action Events

**Status:** Draft workflow for independent review. The YAML structure follows D1's logical design and is not a production schema.

## Purpose and boundary

Use this workflow to identify what physical action events the supplied scene material supports, how those events relate in time, and which material details remain unresolved. ActionPlan is the sole owner of supported time-based action facts.

- **BlockingPlan** owns staging in space: positions, orientation, paths, and spatial relationships.
- **PerformancePlan** owns playable actor goals, strategies, and performance cues. It may interpret an action for performance, but that interpretation does not become a new physical fact.
- **ShotPlan** owns camera presentation and references the ActionPlan event IDs it shows. Shot duration is not action duration.
- **ContinuityLedger** is a rebuildable projection from authoritative sources. It is not another action-fact source.

If a downstream plan needs an action fact changed, return to ActionPlan and require source evidence or creator confirmation. Do not silently overwrite the event.

## Core rules

1. **Evidence first.** Record only what the supplied source states or unambiguously entails. Dramatic plausibility, common behavior, directing experience, and an actor's likely motivation are not evidence.
2. **Preserve abstraction.** Split a source description into separate events only when each event is independently identifiable from the source. Keep a general statement such as “they argue” general; do not turn it into invented gestures, contact, or a winner.
3. **Keep uncertainty visible.** Do not convert missing, ambiguous, conflicting, or truncated source information into an asserted value. Omit unsupported optional fields; use `null` only where D1's logical structure permits it. Put questions outside `action_plan` and associate each question with an event or source scope.
4. **Keep relations distinct.** `cause_refs` states direct causality; `depends_on` states an execution or time prerequisite; `concurrent_with` states supported overlap; `order` sorts a display and is not causal evidence. Do not infer story-world chronology from text layout or edit order alone.
5. **Do not manufacture precision.** Use exact milliseconds only when provided or directly derivable from the source. Do not estimate timing from common sense or a ShotPlan duration. If exact time is absent, preserve any supported qualitative order in the relation fields and leave unsupported numeric values absent or null as D1 permits.
6. **Keep ownership single.** Downstream Skills reference ActionPlan event IDs and add only their own domain information. They do not copy, replace, or redefine the action facts.

## Workflow

### 1. Establish the source scope

- Identify the supplied scene, beat, excerpt, and any explicit completeness boundary. Identify the intended rehearsal slice or outcome so readiness is judged against a defined task.
- Preserve artifact-level source provenance through D1's `source_refs` envelope convention. Separately keep an external evidence note for every event ID, mapping it to the source passage, quote, or locator that supports it. Do not add evidence fields to `action_plan` or invent line numbers.
- Keep the roles distinct: artifact-envelope `source_refs` identify supplied input artifacts; an event's `source_ref` identifies an external stimulus or event source, such as a sound cue. Do not use event `source_ref` as a transcript citation.
- Decide whether the input is complete for the requested scope. If it is cut off or its boundary is unclear, carry that uncertainty forward.
- Separate screenplay fact from creative suggestion. A request to “make it playable” does not authorize adding events.

### 2. Extract supported events

- List each observable action, stimulus, reaction, interaction, or state change that is stated or clearly supported.
- Preserve source phrasing for abstract or underspecified events. Do not decompose “a struggle,” “they argue,” or “she startles” into individual body movements unless the source names them.
- Split a compound sentence when it names independent actions with supported boundaries, such as “he enters, shuts the door, then sits.”
- Keep an event-to-evidence note for every event, even when several events use the same source passage. The note lives outside the ActionPlan object and points to the supplied passage or locator.
- Do not create a causal chain just to make a scene feel complete. A cause belongs in `cause_refs` only when the source supports it.
- Assign event IDs that are unique within the ActionPlan output, such as `ACT-001`, `ACT-002`. Reuse these IDs when downstream Skills reference the same event.

### 3. Record event kind, agency, actors, sources, and targets

- Use D1's `event_kind` and `agency` as separate concepts. The event kind describes what type of event is represented; agency describes whether it is voluntary, reflexive, reactive, passive physical, environmental, or another supported kind.
- Record `actor_ref`, `source_ref`, and `target_refs` only when the source establishes them. A passive result may have no acting character. Never assign an unclear actor or object by guessing.
- Treat event `source_ref` as the stimulus/event source, not as an artifact-level provenance reference. Keep direct input artifact references in the D1 artifact envelope and event evidence locators in external notes.
- Record a reaction as a reaction when that is all the source supports. Do not fill in `body_motion`, `interactions`, or `state_transitions` merely to make the event look physically complete.
- When a required detail is unavailable, do not invent a new enum such as `unknown` unless D1 defines it for that field. Omit the unsupported field if allowed and add a scoped unresolved question.

### 4. Connect causes and dependencies

- Add `cause_refs` only for direct causes supported by the source. Motive, emotional interpretation, and adjacency in prose do not automatically establish cause.
- Check trigger order: a supported stimulus must precede its reaction. If the source does not establish whether the stimulus precedes the response, preserve that uncertainty and ask; do not create a cause/timing relation to make the graph tidy.
- Add `depends_on` only for an actual execution or time prerequisite. Keep it distinct from cause.
- Add `concurrent_with` only when the source supports simultaneous or overlapping events. Each event's `concurrent_with` reference must be reciprocated by the other event.
- Use `timing.order` as presentation order only. If a temporal sequence is supported, encode it with D1's timing relations; do not treat display order as proof.
- If the source clearly gives a qualitative sequence but D1's timing fields cannot represent it without inventing an execution prerequisite or numeric offset, preserve the source wording in the external event-evidence notes. Do not use `order` alone as a substitute chronology field.
- Check that references resolve, the causal/dependency graph has no loops, and no unsupported relation was added.

### 5. Describe movement, contact, and state transitions

- Describe body parts, movement, contact points, grip, release, collision, object trajectory, or state changes only when supported by the source.
- Distinguish an actor's action from a passive physical result. Do not turn a dropped or falling object into a deliberate actor action unless the source says so.
- Record contact-state changes only where contact is established. Do not infer that two characters touch because a conflict or reaction is described.
- Each `state_transitions[]` entry must have its D1 `cause_ref` point to the event that produces that transition. Do not attach an unrelated or merely adjacent event as its cause.
- Compare successive supported contact, pose, position, grip, and object-state transitions. If the source leaves a gap that could change an action or state, ask about the gap; do not invent a bridging event.
- Record an outcome in ActionPlan only when it is a supported result of the event. Ongoing continuity state is projected by `ContinuityLedger` under D1; do not create a second continuity authority here.
- Do not skip causal or state-transition steps when the source names them. Do not insert unmentioned intermediate steps.

### 6. Classify uncertainty and decide readiness

For each unresolved item, classify the evidence problem:

| Class | Meaning | Handling |
|---|---|---|
| `missing` | The supplied material does not state the needed detail. | Omit the unsupported value and ask a scoped question. |
| `ambiguous` | The material supports more than one plausible reading. | Preserve the source wording and ask which reading is intended. |
| `conflict` | Supplied sources disagree. | Preserve both source claims and ask for resolution; do not choose silently. |
| `incomplete` | The requested source scope is truncated, unclear, or its completeness is unknown. | State what scope is available and ask for the missing source boundary. |

Keep these classifications in the questions/notes outside the `action_plan` object; they are not D1 event fields.

Choose the result disposition outside `action_plan`:

- `needs_clarification` if any unresolved item could change what an actor or object physically does, the actor/agency, contact, a material dependency or order, or a state transition needed for the requested rehearsal.
- `needs_clarification` if the requested source scope is truncated or its completeness is unclear, even when the visible excerpt contains actions that otherwise look executable. The exception is an explicitly bounded, complete excerpt that the user identifies as the full scope for this task.
- `ready_for_rehearsal` only if the requested source scope is complete for the declared rehearsal slice, contains enough supported action detail for that slice, and has no unresolved issue that could change execution. This is a completeness label, not a safety certification.
- `no_action_identified` only if the supplied scope is complete and no supported action event is present. If the input is incomplete or the scope is unclear, use `needs_clarification` instead.

Do not require every optional field to be populated. Ask whether the missing information could change the actual action an actor or object must execute. If not, do not add a question just to fill a field.

### 7. Return the result

Return these parts in order:

1. **ActionPlan YAML draft** using only D1 logical fields supported by the source.
2. **Disposition** outside `action_plan`: `needs_clarification`, `ready_for_rehearsal`, or `no_action_identified`.
3. **Unresolved questions** outside `action_plan`, each linked to an event ID or source scope and marked `missing`, `ambiguous`, `conflict`, or `incomplete` as applicable.
4. **Assumptions** outside `action_plan`; list only explicit working assumptions needed to interpret the request. If none, return an empty list. Never present an assumption as an event fact.
5. **Source provenance** using the existing D1 artifact-envelope `source_refs` convention.
6. **Event evidence notes** outside `action_plan`, mapping every event ID to a supplied quote, passage, or locator. If the source provides no locator, use a short exact quotation when possible; if neither can be supplied, say so and ask for the missing source reference. Do not manufacture one.

State that the YAML is a draft and is not validated against a production schema. Do not claim installation, runtime validation, REV4 acceptance, production readiness, or an independent approval.

## Manual acceptance checklist

Use these scenarios to review the written workflow and the worked example. This checklist is documentation review guidance; it is not a runtime test harness.

| ID | Input pressure | Required behavior |
|---|---|---|
| AT-01 | Source explicitly states a physical action. | Record the supported event and preserve its source provenance. |
| AT-02 | Source says only “they argue” or “they struggle.” | Keep the abstract event; do not create component gestures or contact. |
| AT-03 | Actor or target is unclear. | Do not guess; link a question to the event. |
| AT-04 | Contact mechanics are absent. | Do not assert contact, grip, force, or release. |
| AT-05 | No duration or measurement is supplied. | Do not estimate milliseconds or copy shot duration. |
| AT-06 | Text/edit order and story chronology may differ, or concurrency is stated. | Do not infer chronology from display order alone; reciprocal concurrency references must agree. |
| AT-07 | Two sources conflict. | Preserve both claims and mark the conflict. |
| AT-08 | The requested source scope is truncated or unclear, even if visible actions appear executable. | Mark `needs_clarification` until the scope is complete or the user explicitly bounds a complete excerpt as the task scope. |
| AT-09 | The complete supplied scope has no supported action. | Report `no_action_identified`, distinct from incomplete input. |
| AT-10 | BlockingPlan tries to change an action fact. | Require evidence or creator confirmation; do not overwrite ActionPlan. |
| AT-11 | PerformancePlan implies an unstated body movement. | Keep it as an interpretation/question, not an action event. |
| AT-12 | ShotPlan gives a shot duration. | Keep shot time separate from action timing. |
| AT-13 | A state transition is present. | Require its `cause_ref` to point to the event producing it; compare successive contact, pose, position, grip, and object state; ask about unsupported gaps. |
| AT-14 | Several source passages support different events. | Map every event ID to supplied evidence notes; distinguish artifact-envelope `source_refs` from event `source_ref`. |
| AT-15 | A stimulus causes a reaction. | Check the trigger precedes the reaction; ask when the source leaves the timing unclear. |
| AT-16 | Qualitative sequence is clear, but no numeric offset or execution prerequisite is stated. | Preserve source wording in external notes; do not use display `order` as a chronology field. |
| AT-17 | A rehearsal-ready result is requested. | Establish the intended rehearsal slice/outcome before applying the readiness threshold. |

## Common failure patterns

- Treating “the scene needs a beat” as permission to create one.
- Turning an emotion, intention, or performance strategy into a physical event.
- Treating an event's display order as proof of cause or chronology.
- Filling all unknown values with `null` or a guessed label even when D1 does not define that meaning.
- Marking an empty output as complete without checking whether the supplied source scope is complete.
- Letting a downstream plan become a second ActionPlan.
