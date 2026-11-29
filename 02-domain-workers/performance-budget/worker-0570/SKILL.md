---
name: worker-0570
description: Focused performance-budget web builder wired to engine-0170 and commander-0192; builds or reuses shared parts while blocking duplicate files.
---
# worker-0570 (performance-budget)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `performance-budget` - DPR clamping, draw-call caps, and bundle size limits.
- **Planner**: `engine-0170`
- **Lead (1:4)**: `commander-0192`
- **Area Peer**: `worker-0588` (`performance-budget`)
- **Cross-Area Peer**: `worker-0571` (`responsive-adapt`)

## Work Steps

1. Receive planned step from `engine-0170` and task brief from `commander-0192`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.performance_budget.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
