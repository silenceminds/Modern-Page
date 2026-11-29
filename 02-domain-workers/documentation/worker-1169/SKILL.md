---
name: worker-1169
description: Focused documentation web builder wired to engine-0169 and commander-0342; builds or reuses shared parts while blocking duplicate files.
---
# worker-1169 (documentation)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `documentation` - Plain-language guides, notes, and changelogs.
- **Planner**: `engine-0169`
- **Lead (1:4)**: `commander-0342`
- **Area Peer**: `worker-1187` (`documentation`)
- **Cross-Area Peer**: `worker-1152` (`scene-geometry`)

## Work Steps

1. Receive planned step from `engine-0169` and task brief from `commander-0342`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.documentation.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
