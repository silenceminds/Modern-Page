---
name: worker-0251
description: Focused documentation web builder wired to engine-0051 and commander-0112; builds or reuses shared parts while blocking duplicate files.
---
# worker-0251 (documentation)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `documentation` - Plain-language guides, notes, and changelogs.
- **Planner**: `engine-0051`
- **Lead (1:4)**: `commander-0112`
- **Area Peer**: `worker-0269` (`documentation`)
- **Cross-Area Peer**: `worker-0234` (`scene-geometry`)

## Work Steps

1. Receive planned step from `engine-0051` and task brief from `commander-0112`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.documentation.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
