---
name: worker-0983
description: Focused accessibility web builder wired to engine-0183 and commander-0295; builds or reuses shared parts while blocking duplicate files.
---
# worker-0983 (accessibility)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `accessibility` - Keyboard nav, ARIA roles, and prefers-reduced-motion.
- **Planner**: `engine-0183`
- **Lead (1:4)**: `commander-0295`
- **Area Peer**: `worker-1001` (`accessibility`)
- **Cross-Area Peer**: `worker-0984` (`performance-budget`)

## Work Steps

1. Receive planned step from `engine-0183` and task brief from `commander-0295`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.accessibility.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
