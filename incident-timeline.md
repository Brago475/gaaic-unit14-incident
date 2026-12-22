# Incident Timeline - Unit 14 deliverable

> Simulated exercise (CPS 5981 Unit 14). Incident: issue #1. All times UTC, 2026-12-22, taken from GitHub records (issue comments, Actions runs, commits), not memory.

| UTC time | Event | How established | Evidence ref (hash) |
|----------|-------|-----------------|---------------------|
| 03:23:44 to 03:24:12 | Release v1.0.0 built from ccbafc0 and published, carrying @cps5981-lab/tz-helper 2.4.1 | Actions run 50962678323 | evidence/release-v1.0.0.json, v1.0.0-cougar-advising.tar.gz `51d69952...5227fa17` |
| 03:26:26 (00:00) | Incident declared; roles assigned (IC, Comms, Ops, Scribe); SEV-1; preserve-first rule recorded | issue #1 created_at | evidence/incident-issue.json |
| 03:26:26 | Detection: lockfile lists an unknown package from a non-approved registry (registry.example.invalid) | review of app/package-lock.json at ccbafc0 | evidence/v1.0.0-package-lock.json |
| 03:31:50 | Containment: release workflow disabled (releases frozen) | issue #1 comment | evidence/incident-issue-comments.json |
| ~03:32 (logged late) | Containment: default GITHUB_TOKEN set to read-only | Settings change; late issue comment | issue #1 (late entry) |
| 03:33:25 | Containment: REGISTRY_TOKEN revoked at issuer (simulated); v1.0.0 kept published as evidence | issue #1 comment | evidence/incident-issue-comments.json |
| 03:33:47 | Preservation: v1.0.0 assets, lockfile, run records and issue log copied out and hashed | `date -u` at collection; commit ac0312d | evidence/SHA256SUMS |
| 03:34:39 | Preserve gate passed (recorded by IC) | issue #1 comment | evidence/incident-issue-comments.json |
| 03:33:47 | Scope determined: implant marker LAB14-IMPLANT found in v1.0.0 (vendor/tz-helper.js, lines 2 and 5); only build: v1.0.0; no deployment existed | tar scan of preserved artifact | evidence/v1.0.0-implant-found.txt `2c45b08c...0e14` |
| 03:35:36 | Eradication: REGISTRY_TOKEN rotated; dependency removed and pinned lockfile restored on main (commit 8384b21) | issue #1 comment; git log | commit 8384b21 |
| 03:36:41 | Release workflow re-enabled for the from-source rebuild only | issue #1 comment | evidence/incident-issue-comments.json |
| 03:37:00 to 03:37:27 | Rebuild from source complete: v1.0.1 from 8384b21 with SLSA provenance and SBOM attestations | Actions run 50964666404 | evidence/v1.0.1-cougar-advising.tar.gz `6aedd7bc...2f07548c` |
| 03:39:02 | Restore to known-good point: v1.0.1 is the published release; rollback to v1.0.0 refused | issue #1 comment | evidence/v1.0.1-implant-scan.txt (0 matches) |
| after 03:39 | Recovery declared complete by IC | issue #1 comment | issue #1 |

Time to contain: 5 min 24 s from declaration. Time to clean release: 11 min 1 s from declaration.

**Where the investigation could NOT reconstruct a fact (a finding):**
- Who downloaded v1.0.0 while it was the latest release. GitHub records only a download count (evidence/release-v1.0.0.json), not who or when, so downstream exposure cannot be scoped.
- The exact time the GITHUB_TOKEN permission was reduced. The action was taken but logged late, so the timeline holds an approximate time only.

**One field we would add to logging/telemetry next time:**
- `dependency.resolved_registry` (with integrity hash) for every package in every build, emitted by the release job. It would have flagged registry.example.invalid at build time, before publication.