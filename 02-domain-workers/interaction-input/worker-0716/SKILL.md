---
name: worker-0716
description: Focused interaction-input web builder wired to engine-0116 and commander-0229; builds or reuses shared parts while blocking duplicate files.
---
# worker-0716 (interaction-input)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `interaction-input` - Pointer, touch, wheel, and gesture handlers.
- **Planner**: `engine-0116`
- **Lead (1:4)**: `commander-0229`
- **Area Peer**: `worker-0734` (`interaction-input`)
- **Cross-Area Peer**: `worker-0717` (`testing-qa`)

## Work Steps

1. Receive planned step from `engine-0116` and task brief from `commander-0229`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.interaction_input.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
