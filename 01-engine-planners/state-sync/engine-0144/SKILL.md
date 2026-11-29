---
name: engine-0144
description: Behind-the-scenes Planner (state-sync) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0144 (state-sync)

- **Role**: Planner (`1` of `200`)
- **Area**: `state-sync` - Keep shared state, stores, and event payloads aligned.
- **Lead (1:4)**: `commander-0036`
- **Peer Planners**: `engine-0145`, `engine-0154`
- **Assigned Builders (9)**: `worker-0144`, `worker-0344`, `worker-0544`, `worker-0744`, `worker-0944`, `worker-1144`, `worker-1344`, `worker-1544`, `worker-1744`

## Duties

1. Sync behind the scenes with `engine-0145` and `engine-0154` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0036` and assign dependency-ordered steps to builders.
