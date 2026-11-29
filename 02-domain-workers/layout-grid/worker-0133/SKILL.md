---
name: worker-0133
description: Focused layout-grid web builder wired to engine-0133 and commander-0083; builds or reuses shared parts while blocking duplicate files.
---
# worker-0133 (layout-grid)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `layout-grid` - Responsive CSS Grid, Flexbox, and container queries.
- **Planner**: `engine-0133`
- **Lead (1:4)**: `commander-0083`
- **Area Peer**: `worker-0151` (`layout-grid`)
- **Cross-Area Peer**: `worker-0134` (`state-store`)

## Work Steps

1. Receive planned step from `engine-0133` and task brief from `commander-0083`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.layout_grid.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
