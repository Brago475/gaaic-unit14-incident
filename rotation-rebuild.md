# Rotation & Rebuild - Unit 14 deliverable

> Incident: issue #1. Simulated exercise; REGISTRY_TOKEN values are fake lab credentials.

## Credentials rotated (everything the identity could reach)
| Class | Rotated | Old revoked | Notes |
|-------|---------|-------------|-------|
| API keys / service accounts | REGISTRY_TOKEN rotated 03:35:36 | Yes, 03:33:25 (simulated at issuer) | Repo secret. Preserved release.yml does not reference it, so the build job could not read it; rotated anyway because any workflow with write access could. |
| Signing / provenance keys | Not applicable | Not applicable | Keyless Sigstore signing via GitHub OIDC; no long-lived key exists. Future builds are re-attested (v1.0.1). |
| User sessions / tokens | GITHUB_TOKEN | Expired at job end | Per-job token; default permission reduced to read-only during containment. |
| Secrets in config / env | config/app.env checked | Not applicable | Holds no secret (rotated out in Lab 12). History scan: only the fake lab token class exists. |

## Affected builds / environments
- Affected build(s): release v1.0.0 (run 50962678323, commit ccbafc0, sha256 `51d69952...5227fa17`). Implant marker found at vendor/tz-helper.js lines 2 and 5.
- Environments running them: none deployed (no Pages or deploy workflow in this repository); exposure is anyone who downloaded the v1.0.0 asset.
- Treated as suspect until proven clean: [x] v1.0.0 marked suspect; kept as evidence, not reused.

## Rebuild from verified source (NOT rollback)
- Known-good source commit: 8384b21 on main (removes @cps5981-lab/tz-helper and vendor/tz-helper.js; restores the lockfile with only dayjs 1.11.13 and dompurify 3.2.4 from registry.npmjs.org, each with an integrity hash).
- Dependencies pinned & verified: [x] exact versions with sha512 integrity in package-lock.json
- Build provenance / attestation (SLSA): release v1.0.1, run 50964666404, SLSA provenance and CycloneDX SBOM attestations signed by release.yml@refs/heads/main. Artifact sha256 `6aedd7bcfc79b0fdb89e38f5aa4a1a31780855b2137df73aa825c76a2f07548c`.
- Verification: v1.0.1 contains app.env, app.js, index.html, package-lock.json, package.json, styles.css (no vendor/); LAB14-IMPLANT matches: 0 (evidence/v1.0.1-implant-scan.txt).
- Why rollback-to-prior was NOT used: the prior release is v1.0.0, which carries the implant. Rolling back would redeploy the compromise. There is no earlier clean release, so only a rebuild from verified source restores a known-good state.
- ShipShield verdict on rebuilt artifact: not run (third-party GitHub access not granted). Substitute: the implant scan above and the hash check in evidence/SHA256SUMS.

## Restore to known-good point
- RTO target / actual: 4 h / 11 min (declaration 03:26:26 to clean v1.0.1 at 03:37:27).
- RPO target / actual: 24 h / 0 (static front end; no data store, so no data loss).
- Immutable backup used (Object Lock / bucket lock): none exists in this repository; the restore point is the from-source rebuild. Gap tracked in action #4.
- Two-cloud note (paper comparison, no cloud accounts used):

| Need | AWS | Google Cloud | What must be enabled first |
|------|-----|--------------|----------------------------|
| Immutable artifact or backup | S3 Object Lock (compliance mode) on the artifact bucket | Cloud Storage Bucket Lock (locked retention policy) | Must be set when the bucket is created (AWS) or locked before the incident (GCP); cannot be added after the fact to protect old objects |
| Point-in-time data restore | RDS / DynamoDB PITR (up to 35 days) | Cloud SQL PITR (binary logs) | PITR switched on per database in advance |
| Provenance enforced at deploy | Signer / container image signing checks | Binary Authorization with attestors | A policy that rejects unsigned images |

Both platforms can meet RTO 4 h / RPO 24 h for this service, but only if Object Lock or Bucket Lock and PITR were enabled before the incident. Capability not enabled in advance is capability you do not have.