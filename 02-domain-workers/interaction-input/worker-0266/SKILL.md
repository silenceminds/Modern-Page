---
name: worker-0266
description: Focused interaction-input web builder wired to engine-0066 and commander-0116; builds or reuses shared parts while blocking duplicate files.
---
# worker-0266 (interaction-input)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `interaction-input` - Pointer, touch, wheel, and gesture handlers.
- **Planner**: `engine-0066`
- **Lead (1:4)**: `commander-0116`
- **Area Peer**: `worker-0284` (`interaction-input`)
- **Cross-Area Peer**: `worker-0267` (`testing-qa`)

## Work Steps

1. Receive planned step from `engine-0066` and task brief from `commander-0116`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.interaction_input.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
