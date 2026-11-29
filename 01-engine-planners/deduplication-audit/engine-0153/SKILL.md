---
name: engine-0153
description: Behind-the-scenes Planner (deduplication-audit) coordinating dependencies, shared rules, and 9 connected builders without duplicate files.
---
# engine-0153 (deduplication-audit)

- **Role**: Planner (`1` of `200`)
- **Area**: `deduplication-audit` - Check new files against the shared list and block duplicates.
- **Lead (1:4)**: `commander-0038`
- **Peer Planners**: `engine-0154`, `engine-0163`
- **Assigned Builders (9)**: `worker-0153`, `worker-0353`, `worker-0553`, `worker-0753`, `worker-0953`, `worker-1153`, `worker-1353`, `worker-1553`, `worker-1753`

## Duties

1. Sync behind the scenes with `engine-0154` and `engine-0163` before emitting build steps.
2. Register or reuse `cap.<domain>.build` rules in `../../../references/canonical-registry-and-dedup.md`.
3. Follow scoped tasks from `commander-0038` and assign dependency-ordered steps to builders.
