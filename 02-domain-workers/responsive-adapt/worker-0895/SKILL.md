---
name: worker-0895
description: Focused responsive-adapt web builder wired to engine-0095 and commander-0273; builds or reuses shared parts while blocking duplicate files.
---
# worker-0895 (responsive-adapt)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `responsive-adapt` - Mobile, tablet, and desktop viewport adaptation.
- **Planner**: `engine-0095`
- **Lead (1:4)**: `commander-0273`
- **Area Peer**: `worker-0913` (`responsive-adapt`)
- **Cross-Area Peer**: `worker-0896` (`interaction-input`)

## Work Steps

1. Receive planned step from `engine-0095` and task brief from `commander-0273`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.responsive_adapt.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
