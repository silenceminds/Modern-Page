---
name: engine-0195
description: Behind-the-scenes Planner (resource-scheduling) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0195 (resource-scheduling)

- **Role**: Planner (`1` of `200`)
- **Area**: `resource-scheduling` - Balance work across all 18 web build areas.
- **Lead (1:4)**: `commander-0048`
- **Peer Planners**: `engine-0196`, `engine-0005`
- **Assigned Builders (9)**: `worker-0195`, `worker-0395`, `worker-0595`, `worker-0795`, `worker-0995`, `worker-1195`, `worker-1395`, `worker-1595`, `worker-1795`

## Duties

1. Sync behind the scenes with `engine-0196` and `engine-0005` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0048` and assign dependency-ordered steps to builders.
