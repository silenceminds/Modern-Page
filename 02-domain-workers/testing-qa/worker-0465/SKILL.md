---
name: worker-0465
description: Focused testing-qa web builder wired to engine-0065 and commander-0166; builds or reuses shared parts while blocking duplicate files.
---
# worker-0465 (testing-qa)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `testing-qa` - Unit tests, integration checks, and console-error checks.
- **Planner**: `engine-0065`
- **Lead (1:4)**: `commander-0166`
- **Area Peer**: `worker-0483` (`testing-qa`)
- **Cross-Area Peer**: `worker-0466` (`build-bundling`)

## Work Steps

1. Receive planned step from `engine-0065` and task brief from `commander-0166`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.testing_qa.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
