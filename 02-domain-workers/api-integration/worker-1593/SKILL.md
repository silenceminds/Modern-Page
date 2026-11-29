---
name: worker-1593
description: Focused api-integration web builder wired to engine-0193 and commander-0448; builds or reuses shared parts while blocking duplicate files.
---
# worker-1593 (api-integration)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `api-integration` - Typed fetchers, adapters, and error handling.
- **Planner**: `engine-0193`
- **Lead (1:4)**: `commander-0448`
- **Area Peer**: `worker-1611` (`api-integration`)
- **Cross-Area Peer**: `worker-1594` (`asset-pipeline`)

## Work Steps

1. Receive planned step from `engine-0193` and task brief from `commander-0448`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.api_integration.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
