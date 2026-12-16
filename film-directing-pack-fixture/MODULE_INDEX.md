# Module Index

**Draft package status:** Only ActionPlan is implemented as a reviewable workflow. Every other D1 module listed below is a boundary reference, not an available module.

| D1 concept | Status here | Ownership summary |
|---|---|---|
| ActionPlan | Draft workflow: [`skills/actionplan/SKILL.md`](skills/actionplan/SKILL.md) | Supported time-based action events, causes, temporal relations, physical interactions, and state transitions. |
| BlockingPlan | Not implemented | Spatial staging, positions, orientation, paths, and spatial relationships. |
| PerformancePlan | Not implemented | Playable actor goals, strategies, and performance cues. |
| ShotPlan | Not implemented | Camera presentation; references ActionPlan event IDs without rewriting the action facts. |
| StoryboardPlan | Not implemented | Shot sequence and visual sequence organization. |
| ContinuityLedger | Not implemented | Rebuildable state projection from authoritative sources; not a second action-fact source. |
| DirectorialIntent | Not implemented | Directorial purpose, audience information, and emotional direction. |
| ReviewReport | Not implemented | Findings and review outcomes for director artifacts. |
| RepairPlan | Not implemented | Proposed revisions linked to findings and decisions. |
| DecisionRecord | Not implemented | Authoritative record of creative decisions; other artifacts reference it. |
| AssetRef | Not implemented | Reference to an external asset using the D1 conventions. |

## Cross-module rule

ActionPlan event IDs are the references used by downstream work. A downstream module may add facts within its own D1 domain, but it may not copy, silently replace, or redefine an ActionPlan event. If a change to an action fact is needed, return to ActionPlan and require source evidence or creator confirmation.
