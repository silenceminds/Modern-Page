---
name: engine-0138
description: Behind-the-scenes Planner (telemetry) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0138 (telemetry)

- **Role**: Planner (`1` of `200`)
- **Area**: `telemetry` - Track step completion, file reuse counts, and errors.
- **Lead (1:4)**: `commander-0034`
- **Peer Planners**: `engine-0139`, `engine-0148`
- **Assigned Builders (9)**: `worker-0138`, `worker-0338`, `worker-0538`, `worker-0738`, `worker-0938`, `worker-1138`, `worker-1338`, `worker-1538`, `worker-1738`

## Duties

1. Sync behind the scenes with `engine-0139` and `engine-0148` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0034` and assign dependency-ordered steps to builders.
