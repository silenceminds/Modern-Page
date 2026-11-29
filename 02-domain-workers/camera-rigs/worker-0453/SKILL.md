---
name: worker-0453
description: Focused camera-rigs web builder wired to engine-0053 and commander-0163; builds or reuses shared parts while blocking duplicate files.
---
# worker-0453 (camera-rigs)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `camera-rigs` - Orbit, scroll-driven, and smooth camera controls.
- **Planner**: `engine-0053`
- **Lead (1:4)**: `commander-0163`
- **Area Peer**: `worker-0471` (`camera-rigs`)
- **Cross-Area Peer**: `worker-0454` (`animation-physics`)

## Work Steps

1. Receive planned step from `engine-0053` and task brief from `commander-0163`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.camera_rigs.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
