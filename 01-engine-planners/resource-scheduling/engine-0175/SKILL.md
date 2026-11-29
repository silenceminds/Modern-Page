---
name: engine-0175
description: Behind-the-scenes Planner (resource-scheduling) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0175 (resource-scheduling)

- **Role**: Planner (`1` of `200`)
- **Area**: `resource-scheduling` - Balance work across all 18 web build areas.
- **Lead (1:4)**: `commander-0043`
- **Peer Planners**: `engine-0176`, `engine-0185`
- **Assigned Builders (9)**: `worker-0175`, `worker-0375`, `worker-0575`, `worker-0775`, `worker-0975`, `worker-1175`, `worker-1375`, `worker-1575`, `worker-1775`

## Duties

1. Sync behind the scenes with `engine-0176` and `engine-0185` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0043` and assign dependency-ordered steps to builders.
