---
name: worker-0594
description: Focused scene-geometry web builder wired to engine-0194 and commander-0198; builds or reuses shared parts while blocking duplicate files.
---
# worker-0594 (scene-geometry)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `scene-geometry` - 3D meshes, simple shapes, and spatial layout.
- **Planner**: `engine-0194`
- **Lead (1:4)**: `commander-0198`
- **Area Peer**: `worker-0612` (`scene-geometry`)
- **Cross-Area Peer**: `worker-0595` (`shaders-materials`)

## Work Steps

1. Receive planned step from `engine-0194` and task brief from `commander-0198`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.scene_geometry.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
