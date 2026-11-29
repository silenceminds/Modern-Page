---
name: worker-1073
description: Focused accessibility web builder wired to engine-0073 and commander-0318; builds or reuses shared parts while blocking duplicate files.
---
# worker-1073 (accessibility)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `accessibility` - Keyboard nav, ARIA roles, and prefers-reduced-motion.
- **Planner**: `engine-0073`
- **Lead (1:4)**: `commander-0318`
- **Area Peer**: `worker-1091` (`accessibility`)
- **Cross-Area Peer**: `worker-1074` (`performance-budget`)

## Work Steps

1. Receive planned step from `engine-0073` and task brief from `commander-0318`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.accessibility.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
