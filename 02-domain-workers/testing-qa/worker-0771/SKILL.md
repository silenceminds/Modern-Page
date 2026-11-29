---
name: worker-0771
description: Focused testing-qa web builder wired to engine-0171 and commander-0242; builds or reuses shared parts while blocking duplicate files.
---
# worker-0771 (testing-qa)

- **Role**: Builder (`1` of `1,800`)
- **Area**: `testing-qa` - Unit tests, integration checks, and console-error checks.
- **Planner**: `engine-0171`
- **Lead (1:4)**: `commander-0242`
- **Area Peer**: `worker-0789` (`testing-qa`)
- **Cross-Area Peer**: `worker-0772` (`build-bundling`)

## Work Steps

1. Receive planned step from `engine-0171` and task brief from `commander-0242`.
2. Check `../../../references/canonical-registry-and-dedup.md` for `module.testing_qa.core`.
3. Reuse the existing file if present; never create duplicate files or buzzword-heavy copy.
