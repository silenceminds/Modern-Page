---
name: worker-1247
description: Focused ui-overlay web builder wired to engine-0047 and commander-0361; builds or reuses shared parts while blocking duplicate files.
---
# worker-1247 (ui-overlay)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `ui-overlay` - HUD, navigation bars, dialogs, and interactive controls.
- **Planner**: `engine-0047`
- **Lead (1:4)**: `commander-0361`
- **Area Peer**: `worker-1265` (`ui-overlay`)
- **Cross-Area Peer**: `worker-1248` (`typography-tokens`)

## Work Steps

1. Receive planned step from `engine-0047` and task brief from `commander-0361`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.ui_overlay.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
