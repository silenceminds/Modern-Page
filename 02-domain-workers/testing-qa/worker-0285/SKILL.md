---
name: worker-0285
description: Focused testing-qa web builder wired to engine-0085 and commander-0121; builds or reuses shared parts while blocking duplicate files.
---
# worker-0285 (testing-qa)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `testing-qa` - Unit tests, integration checks, and console-error checks.
- **Planner**: `engine-0085`
- **Lead (1:4)**: `commander-0121`
- **Area Peer**: `worker-0303` (`testing-qa`)
- **Cross-Area Peer**: `worker-0286` (`build-bundling`)

## Work Steps

1. Receive planned step from `engine-0085` and task brief from `commander-0121`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.testing_qa.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
