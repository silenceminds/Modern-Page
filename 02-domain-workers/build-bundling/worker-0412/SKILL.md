---
name: worker-0412
description: Focused build-bundling web builder wired to engine-0012 and commander-0153; builds or reuses shared parts while blocking duplicate files.
---
# worker-0412 (build-bundling)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `build-bundling` - Import maps, ESM bundling, and asset manifests.
- **Planner**: `engine-0012`
- **Lead (1:4)**: `commander-0153`
- **Area Peer**: `worker-0430` (`build-bundling`)
- **Cross-Area Peer**: `worker-0413` (`documentation`)

## Work Steps

1. Receive planned step from `engine-0012` and task brief from `commander-0153`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.build_bundling.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
