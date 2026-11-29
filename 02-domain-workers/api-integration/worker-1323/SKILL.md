---
name: worker-1323
description: Focused api-integration web builder wired to engine-0123 and commander-0380; builds or reuses shared parts while blocking duplicate files.
---
# worker-1323 (api-integration)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `api-integration` - Typed fetchers, adapters, and error handling.
- **Planner**: `engine-0123`
- **Lead (1:4)**: `commander-0380`
- **Area Peer**: `worker-1341` (`api-integration`)
- **Cross-Area Peer**: `worker-1324` (`asset-pipeline`)

## Work Steps

1. Receive planned step from `engine-0123` and task brief from `commander-0380`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.api_integration.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
