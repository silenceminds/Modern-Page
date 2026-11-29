---
name: worker-0548
description: Focused state-store web builder wired to engine-0148 and commander-0187; builds or reuses shared parts while blocking duplicate files.
---
# worker-0548 (state-store)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `state-store` - Client state, URL sync, and reactive stores.
- **Planner**: `engine-0148`
- **Lead (1:4)**: `commander-0187`
- **Area Peer**: `worker-0566` (`state-store`)
- **Cross-Area Peer**: `worker-0549` (`api-integration`)

## Work Steps

1. Receive planned step from `engine-0148` and task brief from `commander-0187`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.state_store.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
