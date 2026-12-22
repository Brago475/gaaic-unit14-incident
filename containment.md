# Containment - Unit 14 deliverable

> What was done to STOP it, and the evidence PRESERVED before remediating. Incident: issue #1. Simulated exercise.

## Contain (cut reach - do not destroy)
- Compromised identity disabled at (UTC): 03:31:50, release workflow disabled (the publishing identity can no longer run); ~03:32, default GITHUB_TOKEN reduced to read-only (logged late, see timeline finding).
- Sessions / tokens revoked: 03:33:25, REGISTRY_TOKEN revoked at issuer (simulated). The per-job GITHUB_TOKEN of run 50962678323 had already expired when the job ended.
- Resources isolated (kept running): release v1.0.0 and tag v1.0.0 kept published and untouched as evidence; not deleted.
- Deploys / CI frozen: release workflow disabled 03:31:50 to 03:36:41; no deployment workflow exists in this repository.

## Preserve (before any change)
- Snapshots taken (disks / memory / image digests): no hosts or containers in scope (static release artifact). The artifact itself was preserved by digest: v1.0.0 `51d69952942212d2c5dc5f04ba1c50af9008c0e44c063ca091da430f5227fa17`.
- Logs copied out: Actions run list, release record, incident issue and comments exported as JSON into evidence/ on feature/unit14 (03:33:47).
- Evidence hashed on collection: see `evidence/SHA256SUMS` (v1.0.0 set at 03:33:47; v1.0.1 set appended after the rebuild, earlier lines unchanged).
- Chain of custody: `evidence/custody.md`.
- Write-once note: the evidence is held in Git history on a pushed branch, which shows any later change as a new commit. It is not an Object Lock / WORM store; that gap is action #4.

## Preserve gate
- [x] Snapshots and logs copied out and hashed BEFORE eradication began (03:33:47 hashed; first eradication action 03:35:36)
- Confirmed by IC: @Brago475 (issue #1 comment, 03:34:39)