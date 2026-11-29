---
name: worker-0916
description: Focused build-bundling web builder wired to engine-0116 and commander-0279; builds or reuses shared parts while blocking duplicate files.
---
# worker-0916 (build-bundling)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `build-bundling` - Import maps, ESM bundling, and asset manifests.
- **Planner**: `engine-0116`
- **Lead (1:4)**: `commander-0279`
- **Area Peer**: `worker-0934` (`build-bundling`)
- **Cross-Area Peer**: `worker-0917` (`documentation`)

## Work Steps

1. Receive planned step from `engine-0116` and task brief from `commander-0279`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.build_bundling.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
