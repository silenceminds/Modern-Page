---
name: engine-0143
description: Behind-the-scenes Planner (deduplication-audit) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0143 (deduplication-audit)

- **Role**: Planner (`1` of `200`)
- **Area**: `deduplication-audit` - Check new files against the shared list and block duplicates.
- **Lead (1:4)**: `commander-0035`
- **Peer Planners**: `engine-0144`, `engine-0153`
- **Assigned Builders (9)**: `worker-0143`, `worker-0343`, `worker-0543`, `worker-0743`, `worker-0943`, `worker-1143`, `worker-1343`, `worker-1543`, `worker-1743`

## Duties

1. Sync behind the scenes with `engine-0144` and `engine-0153` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0035` and assign dependency-ordered steps to builders.
