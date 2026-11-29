---
name: worker-0050
description: Focused interaction-input web builder wired to engine-0050 and commander-0062; builds or reuses shared parts while blocking duplicate files.
---
# worker-0050 (interaction-input)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `interaction-input` - Pointer, touch, wheel, and gesture handlers.
- **Planner**: `engine-0050`
- **Lead (1:4)**: `commander-0062`
- **Area Peer**: `worker-0068` (`interaction-input`)
- **Cross-Area Peer**: `worker-0051` (`testing-qa`)

## Work Steps

1. Receive planned step from `engine-0050` and task brief from `commander-0062`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.interaction_input.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
