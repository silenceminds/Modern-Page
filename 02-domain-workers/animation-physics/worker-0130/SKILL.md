---
name: worker-0130
description: Focused animation-physics web builder wired to engine-0130 and commander-0082; builds or reuses shared parts while blocking duplicate files.
---
# worker-0130 (animation-physics)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `animation-physics` - Frame-rate-independent motion, springs, and physics.
- **Planner**: `engine-0130`
- **Lead (1:4)**: `commander-0082`
- **Area Peer**: `worker-0148` (`animation-physics`)
- **Cross-Area Peer**: `worker-0131` (`ui-overlay`)

## Work Steps

1. Receive planned step from `engine-0130` and task brief from `commander-0082`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.animation_physics.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
