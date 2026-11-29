---
name: worker-1188
description: Focused scene-geometry web builder wired to engine-0188 and commander-0347; builds or reuses shared parts while blocking duplicate files.
---
# worker-1188 (scene-geometry)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `scene-geometry` - 3D meshes, simple shapes, and spatial layout.
- **Planner**: `engine-0188`
- **Lead (1:4)**: `commander-0347`
- **Area Peer**: `worker-1206` (`scene-geometry`)
- **Cross-Area Peer**: `worker-1189` (`shaders-materials`)

## Work Steps

1. Receive planned step from `engine-0188` and task brief from `commander-0347`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.scene_geometry.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
