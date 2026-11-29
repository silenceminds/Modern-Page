---
name: worker-1308
description: Focused performance-budget web builder wired to engine-0108 and commander-0377; builds or reuses shared parts while blocking duplicate files.
---
# worker-1308 (performance-budget)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `performance-budget` - DPR clamping, draw-call caps, and bundle size limits.
- **Planner**: `engine-0108`
- **Lead (1:4)**: `commander-0377`
- **Area Peer**: `worker-1326` (`performance-budget`)
- **Cross-Area Peer**: `worker-1309` (`responsive-adapt`)

## Work Steps

1. Receive planned step from `engine-0108` and task brief from `commander-0377`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.performance_budget.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
