---
name: worker-1578
description: Focused performance-budget web builder wired to engine-0178 and commander-0444; builds or reuses shared parts while blocking duplicate files.
---
# worker-1578 (performance-budget)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `performance-budget` - DPR clamping, draw-call caps, and bundle size limits.
- **Planner**: `engine-0178`
- **Lead (1:4)**: `commander-0444`
- **Area Peer**: `worker-1596` (`performance-budget`)
- **Cross-Area Peer**: `worker-1579` (`responsive-adapt`)

## Work Steps

1. Receive planned step from `engine-0178` and task brief from `commander-0444`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.performance_budget.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
