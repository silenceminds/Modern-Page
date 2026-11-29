---
name: worker-0361
description: Focused shaders-materials web builder wired to engine-0161 and commander-0140; builds or reuses shared parts while blocking duplicate files.
---
# worker-0361 (shaders-materials)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `shaders-materials` - PBR materials, custom shaders, and surface properties.
- **Planner**: `engine-0161`
- **Lead (1:4)**: `commander-0140`
- **Area Peer**: `worker-0379` (`shaders-materials`)
- **Cross-Area Peer**: `worker-0362` (`lighting-env`)

## Work Steps

1. Receive planned step from `engine-0161` and task brief from `commander-0140`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.shaders_materials.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
