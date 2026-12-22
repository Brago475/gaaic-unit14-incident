# Blameless Postmortem - Unit 14 deliverable

> Records what the CONTROLS did under pressure, not what a person did. Simulated exercise (CPS 5981 Unit 14). Incident: issue #1.

## Summary
- Impact: release v1.0.0 of cougar-advising shipped an implanted dependency (@cps5981-lab/tz-helper 2.4.1, inert in this exercise). No deployment and no data were affected; anyone who downloaded v1.0.0 received it.
- Duration: 03:24:12 (published) to 03:37:27 (clean v1.0.1 published), 13 min 15 s. Declared 03:26:26; contained by 03:33:25.
- Severity: SEV-1 (confirmed malicious code in a published release).

## Timeline
> See incident-timeline.md. Every row points to a GitHub record or a hashed file in evidence/.

## Contributing factors (plural, systemic, mapped to controls)
- Factor: the dependency was added by a direct push to main with no review → control: change control (branch ruleset, PR + approval, CODEOWNERS on lockfile and workflows). Action #3.
- Factor: the lockfile accepted a range (^2.4.0) from a non-approved registry and nothing checked it → control: dependency pinning and registry allow-list in CI (SLSA, NIST SSDF PW.4). Action #2.
- Factor: the release identity held write access by default and secrets were repo-wide → control: least privilege for CI identities and environment-scoped secrets. Action #4.
- Factor: provenance was produced but not enforced; v1.0.0 was correctly signed by release.yml even though its source was bad → control: provenance proves origin, not correctness; verification must be paired with source review. Action #3.
- Factor: no immutable backup or rehearsed restore → control: recovery readiness (Object Lock / Bucket Lock, RTO and RPO, drills). Action #4.

## What went well (controls that held)
- The incident template made minute zero a form: roles, severity and the preserve-first rule were recorded at 03:26:26.
- Containment cut reach in 5 min 24 s without deleting the evidence (v1.0.0 kept).
- The preserve gate held: evidence was hashed at 03:33:47, before the first eradication action at 03:35:36, and every hash still verifies.
- Deterministic builds and keyless signing let us rebuild v1.0.1 with fresh provenance instead of rolling back to a compromised release.

## What did not go well
- One containment action (GITHUB_TOKEN to read-only) was logged late, so its time is approximate.
- Who downloaded v1.0.0 cannot be determined; GitHub keeps only a count.
- One person held all four roles. The IC was never fully off the keyboard, which the playbook warns against.

## Action items (fewer, each OWNED and DATED, tracked to closure)
| Action | Owner | Due | Control repaired | Tracking |
|--------|-------|-----|------------------|----------|
| Pin and verify dependencies in CI; block unknown registries | @Brago475 | 2027-01-15 | Dependency pinning and integrity | issue #2 (open) |
| Require reviewed PR for lockfile and workflow changes; enforce provenance at deploy | @Brago475 | 2027-01-31 | Change control and build integrity | issue #3 (open) |
| Least privilege for release identity; restore drill with RTO/RPO | @Brago475 | 2027-02-15 | Least privilege and recovery readiness | issue #4 (open) |

AssuranceGraph was not used (third-party GitHub access not granted). The control mapping above, with each action tracked as a GitHub issue, stands in for it.