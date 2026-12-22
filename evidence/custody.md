# Chain of custody

Collector: James Mardi (@Brago475), acting as Operations. Method for every item: HTTPS download from GitHub (release assets or REST API) to the collector's workstation, then committed to branch feature/unit14. Hashes: `evidence/SHA256SUMS`; verify with `sha256sum -c evidence/SHA256SUMS` (or `shasum -a 256 -c`).

| Artifact | Collector | Collected (UTC) | Method | Source | SHA-256 |
|----------|-----------|-----------------|--------|--------|---------|
| v1.0.0-cougar-advising.tar.gz | James Mardi | 2026-12-22 03:33:47 | curl, release asset | releases/download/v1.0.0 | 51d69952942212d2c5dc5f04ba1c50af9008c0e44c063ca091da430f5227fa17 |
| v1.0.0-artifact-hash.txt | James Mardi | 2026-12-22 03:33:47 | curl, release asset | releases/download/v1.0.0 | 9892a9a697ab01d22925512ebd6e3d3e553265772fe17a6b99498cec7bf4c432 |
| v1.0.0-release-sbom.json | James Mardi | 2026-12-22 03:33:47 | curl, release asset | releases/download/v1.0.0 | 2ddd623a6f13231130059b42762963b784229d2d162018fcba31eebb748d1ca8 |
| v1.0.0-release-identity.json | James Mardi | 2026-12-22 03:33:47 | curl, release asset | releases/download/v1.0.0 | d39b2ce3e726696a2e4f7d1530bde46c41581558912b317e3d2361df48d5f5ed |
| v1.0.0-package-lock.json | James Mardi | 2026-12-22 03:33:47 | copy of main at ccbafc0 | git working tree | 68f822131e2692f3ee543bff0a66bc400697ab478b91261afa310b8e8124b739 |
| v1.0.0-implant-found.txt | James Mardi | 2026-12-22 03:33:47 | tar extract + grep of preserved tarball | v1.0.0-cougar-advising.tar.gz | 2c45b08cdbbf056f9606936864632f3ab88afe1a50da21777114fd36d0013e14 |
| release-v1.0.0.json | James Mardi | 2026-12-22 03:33:47 | curl, REST API | /releases/tags/v1.0.0 | 25e8c38d6c797a7c14c4a6c4183efbdb007a3bb112d7d967297e1cea21648e67 |
| actions-runs.json | James Mardi | 2026-12-22 03:33:47 | curl, REST API | /actions/runs | f33e9be787ec5470ab666c79d52b22db867050fa792faaa1952e2711179a5995 |
| incident-issue.json | James Mardi | 2026-12-22 03:33:47 | curl, REST API | /issues/1 | ec897ca5d154766e134ba387b70cb706db1245736ff426612cae814b29420ecb |
| incident-issue-comments.json | James Mardi | 2026-12-22 03:33:47 | curl, REST API | /issues/1/comments | d263a4555fc880cebe8fe8f8c3c8296a48a4009db2e75a39752485fc9245b0f0 |
| v1.0.1-* (6 files) | James Mardi | after 03:39:02 (commit 2d23d42) | curl, release asset and REST API; tar scan | releases/download/v1.0.1 | see SHA256SUMS (appended; v1.0.0 lines unchanged) |