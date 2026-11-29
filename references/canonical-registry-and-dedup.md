# Shared Code Registry & Duplicate Prevention

Single source of truth shared by all 3,000 units so nobody writes duplicate or uncoordinated code.

## Contract-First Rule

Every generated part must map to a registered rule (`cap.<domain>.build`) with explicit `inputs`, `outputs`, and `owner_agent_id`.

## Duplicate Check

1. Compute the shared key (`module.<domain>.core`) and signature (`domain :: contract_id :: normalized_spec`).
2. If the key or signature already exists, reuse and import the existing file instead of creating a duplicate.
3. If it does not exist, register it once and share it with connected peer areas.
