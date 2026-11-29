---
name: worker-1300
description: Focused animation-physics web builder wired to engine-0100 and commander-0375; builds or reuses shared parts while blocking duplicate files.
---
# worker-1300 (animation-physics)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `animation-physics` - Frame-rate-independent motion, springs, and physics.
- **Planner**: `engine-0100`
- **Lead (1:4)**: `commander-0375`
- **Area Peer**: `worker-1318` (`animation-physics`)
- **Cross-Area Peer**: `worker-1301` (`ui-overlay`)

## Work Steps

1. Receive planned step from `engine-0100` and task brief from `commander-0375`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.animation_physics.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
