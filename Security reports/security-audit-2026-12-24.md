# Security Audit — 2026-12-24

## Summary
- Issues found: 12 (5 scanner, 7 Codex review) | Auto-fixed: 1 | Unresolved: 11; none HIGH or CRITICAL
- Status: ISSUES REMAINING
- Merged: `origin/develop` @ a73d9bb7 into `fork/develop` @ 11def699 (37 commits). Merge commit 0c5ad943.
- The merge had a conflict in `.github/workflows/ci.yml`, so the run stopped before commit. The user then chose the CI resolution (keep both, below) and it was pushed to `fork/develop`.

## Fixed Issues
| # | Component | Advisory | Change |
|---|-----------|----------|--------|
| 1 | `.github/workflows/ci.yml` | semgrep `run-shell-injection` | Upstream's file inlines `github.base_ref` in `run:`. Restored the fork's `BASE_REF` env var. |

## Unresolved Issues
| # | Component | Advisory | Severity | Reason |
|---|-----------|----------|----------|--------|
| 1 | libsqlite3-sys 0.32.0 (`proxy/Cargo.lock`) | RUSTSEC-2026-0459 | Medium (6.8) | Fix 0.39.0 needs a rusqlite upgrade; rusqlite is pinned on purpose. |
| 2 | chrono 0.4.45 (both lockfiles) | RUSTSEC-2026-0543 | Informational (unmaintained) | No patched version. |
| 3 | GitHub Actions in workflows | semgrep `github-actions-mutable-action-tag` | Low | Upstream files use version tags, not commit SHAs. |
| 4 | `cd.yml` lines 99, 134 | semgrep `secrets-inherit` (ERROR) | Low (judgment) | Passes secrets only to this repo's own `release.yml`. |
| 5 | `src/hooks/init/mod.rs` ~1903 (new upstream) | Codex M1: first telemetry prompt defaults to Yes, docs still say opt-in | Medium | Upstream product behaviour; user decision. |
| 6 | project-scope init/uninstall (`mod.rs:1982`, `guided.rs:849`, `pipeline_cmd.rs:799`) | Codex M2: follows symlinks out of the project | Medium | Needs a design fix (reuse containment check in `codex.rs:317-354`); not patched unattended. |
| 7 | `src/core/telemetry_cmd.rs:212` | Codex L1: `telemetry forget` reports success when opt-out not saved | Low | Upstream code. |
| 8 | `src/core/deps.rs:450` | Codex L2: dependency update deletes old install directory | Low | Upstream code. |
| 9 | `src/hooks/init/dependency.rs:241` | Codex L3: uninstall removes a user-set env key equal to RTK's value | Low | Upstream code. |
| 10 | `src/hooks/init/guided.rs:532` | Codex L4: pipeline names not filtered for control characters (partly checked) | Low | Upstream code. |
| 11 | `src/hooks/init/mod.rs:1614` (pre-existing) | Codex: `ANTHROPIC_BASE_URL` written before daemon confirmed up | Low to Medium | Pre-existing; now also project scope. |

## Reviewed, judged false positive
- gitleaks / TruffleHog: placeholders, test fixtures, model-file checksums, and quotes inside old audit reports. TruffleHog: 0 verified, 20 unverified.
- skill-audit CRITICAL/HIGH (`ship`, `performance`, `security-guardian`) and skillspector 100/100 on `.claude/`: documentation quoting dangerous commands. Pre-existing, unchanged by this merge.
- config-audit HIGH on `CLAUDE.md`: example `curl` to a placeholder URL.
- bandit: 9 Low.

## Validators
- Jev: "no unresolved HIGH/CRITICAL, no live credential" returned **contradicted** twice (confidence 0.33, then 0.48; both flagged for human review). Severity calls above are not confirmed by Jev.
- Codex: **no HIGH or CRITICAL blocker found**; findings 5-11 above are its own, only M1 spot-checked by me. Its separate Jev check on M1 returned `contradicted` (0.43, needs review).

## CI conflict resolution (user choice: keep both)
Kept the fork's SHA-pinned `actions/setup-python` step on Windows and upstream's version-pinned `unzip` step. The fork's tool-presence printout (commit 02e2eede) was not restored. Not yet verified by a CI run.

## Other sync runs
- 2026-12-19 (branch `claude/beautiful-nightingale-0d389c`, pushed to fork as a side branch, not `develop`): same upstream head, merge conflicts, so not merged into `develop`. Its bumps of cookie, rustls and tokio are not in this tree; OSV lists no advisory for the current versions (cookie 0.18.3, rustls 0.23.48, tokio 1.54.1).
- 2026-12-18 (worktree `sync-2026-12-18`): same merge, left uncommitted audit files.

## Build
`cargo install --path . --force` succeeded (rtk 0.49.0).

## Not run
mcp-scan, skillspector LLM mode, CodeQL, runtime/business-logic review.

## Raw Scanner Output
ANSI codes stripped. Secret values redacted. `config-audit` output is omitted: it mostly lists this machine's personal Claude settings and plugins, which do not belong in a public fork.

### gitleaks
````
9:40AM INF 2723 commits scanned.
9:40AM INF scanned ~25769963 bytes (25.77 MB) in 11.8s
9:40AM WRN leaks found: 42
9:40AM INF scanned ~13740571 bytes (13.74 MB) in 2.62s
9:40AM WRN leaks found: 36
````

### trufflehog
````
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-24T09:41:03+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "fb4ea", "with_units": true}
Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 141
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 92
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 128
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: egress blocked: non-public address
Detector Type: URI
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 148289892d074c70091e61ef4d0eb22ea6775e47
File: tests/init_dependency_test.rs
Line: 476
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-12-15 18:42:48 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: a21df4cff711104cacfe9769c9010eb22f8893e4
File: Security reports/security-audit-2026-11-06.md
Line: 36
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-21627-261619034
Timestamp: 2026-11-06 05:52:46 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: fc9ce3dcde5a7dbb52759a9953d4fb3bec553eac
File: Security reports/security-audit-2026-10-31.md
Line: 26
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-21627-261619034
Timestamp: 2026-10-31 03:34:03 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 9053d33f874d3d92493948ee52d22f9aa0eb0503
File: Security reports/security-audit-2026-10-11.md
Line: 26
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-21627-261619034
Timestamp: 2026-10-11 15:24:43 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
File: src/filters/liquibase.toml
Line: 78
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-21627-261619034
Timestamp: 2026-04-05 13:28:02 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
File: src/filters/liquibase.toml
Line: 73
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/competent-wu-ec687f
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-21627-261619034
Timestamp: 2026-04-05 13:28:02 +0000

2026-12-24T09:41:05+07:00	info-0	trufflehog	finished scanning	{"chunks": 33491, "bytes": 28020943, "verified_secrets": 0, "unverified_secrets": 20, "scan_duration": "3.351419625s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":14,"Misses":7,"HitsWasted":0,"AttemptsSaved":14,"VerificationTimeSpentMS":952}}
````

### osv-scanner
````
Scanning dir .
Starting filesystem walk for root: /
Scanned proxy/Cargo.lock file and found 327 packages
Scanned tests/fixtures/multi-module-fail-skeleton/pom.xml file and found 1 package
Scanned tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml file and found 1 package
Scanned tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml file and found 1 package
Scanned tests/fixtures/multifail-skeleton/pom.xml file and found 1 package
Scanned tests/fixtures/multi-module-skeleton/pom.xml file and found 0 packages
Scanned tests/fixtures/multi-module-skeleton/child-b/pom.xml file and found 0 packages
Scanned tests/fixtures/multi-module-skeleton/child-a/pom.xml file and found 0 packages
Scanned Cargo.lock file and found 349 packages
End status: 160 dirs visited, 1266 inodes visited, 9 Extract calls, 54.197125ms elapsed, 54.198ms wall time
Warning: enricher transitivedependency/pomxml may be risky when run on untrusted artifacts. Please ensure you trust the source code and artifacts.

Total 3 packages affected by 3 known vulnerabilities (0 Critical, 0 High, 1 Medium, 0 Low, 2 Unknown) from 1 ecosystem.
1 vulnerability can be fixed.

+-----------------------------------+------+-----------+----------------+---------+---------------+------------------+
| OSV URL                           | CVSS | ECOSYSTEM | PACKAGE        | VERSION | FIXED VERSION | SOURCE           |
+-----------------------------------+------+-----------+----------------+---------+---------------+------------------+
| https://osv.dev/RUSTSEC-2026-0543 |      | crates.io | chrono         | 0.4.45  | --            | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0543 |      | crates.io | chrono         | 0.4.45  | --            | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0459 | 6.8  | crates.io | libsqlite3-sys | 0.32.0  | 0.39.0        | proxy/Cargo.lock |
+-----------------------------------+------+-----------+----------------+---------+---------------+------------------+
````

### trivy
````
2026-12-24T09:40:17+07:00	INFO	[vulndb] Need to update DB
2026-12-24T09:40:17+07:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-24T09:40:17+07:00	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
239.25 KiB / 148.22 MiB [>___________________________________________________________] 0.16% ? p/s ?1.91 MiB / 148.22 MiB [>_____________________________________________________________] 1.29% ? p/s ?4.16 MiB / 148.22 MiB [->____________________________________________________________] 2.80% ? p/s ?4.53 MiB / 148.22 MiB [->_______________________________________________] 3.06% 7.21 MiB p/s ETA 19s7.99 MiB / 148.22 MiB [-->______________________________________________] 5.39% 7.21 MiB p/s ETA 19s10.69 MiB / 148.22 MiB [--->____________________________________________] 7.21% 7.21 MiB p/s ETA 19s11.59 MiB / 148.22 MiB [--->____________________________________________] 7.82% 7.51 MiB p/s ETA 18s14.16 MiB / 148.22 MiB [---->___________________________________________] 9.55% 7.51 MiB p/s ETA 17s15.31 MiB / 148.22 MiB [---->__________________________________________] 10.33% 7.51 MiB p/s ETA 17s16.88 MiB / 148.22 MiB [----->_________________________________________] 11.39% 7.59 MiB p/s ETA 17s18.56 MiB / 148.22 MiB [----->_________________________________________] 12.52% 7.59 MiB p/s ETA 17s19.66 MiB / 148.22 MiB [------>________________________________________] 13.26% 7.59 MiB p/s ETA 16s21.31 MiB / 148.22 MiB [------>________________________________________] 14.38% 7.58 MiB p/s ETA 16s21.59 MiB / 148.22 MiB [------>________________________________________] 14.57% 7.58 MiB p/s ETA 16s21.78 MiB / 148.22 MiB [------>________________________________________] 14.70% 7.58 MiB p/s ETA 16s23.28 MiB / 148.22 MiB [------->_______________________________________] 15.71% 7.30 MiB p/s ETA 17s23.69 MiB / 148.22 MiB [------->_______________________________________] 15.98% 7.30 MiB p/s ETA 17s24.94 MiB / 148.22 MiB [------->_______________________________________] 16.82% 7.30 MiB p/s ETA 16s26.75 MiB / 148.22 MiB [-------->______________________________________] 18.05% 7.21 MiB p/s ETA 16s27.94 MiB / 148.22 MiB [-------->______________________________________] 18.85% 7.21 MiB p/s ETA 16s31.00 MiB / 148.22 MiB [--------->_____________________________________] 20.92% 7.21 MiB p/s ETA 16s32.38 MiB / 148.22 MiB [---------->____________________________________] 21.84% 7.35 MiB p/s ETA 15s34.47 MiB / 148.22 MiB [---------->____________________________________] 23.26% 7.35 MiB p/s ETA 15s36.56 MiB / 148.22 MiB [----------->___________________________________] 24.67% 7.35 MiB p/s ETA 15s37.53 MiB / 148.22 MiB [----------->___________________________________] 25.32% 7.43 MiB p/s ETA 14s39.00 MiB / 148.22 MiB [------------>__________________________________] 26.31% 7.43 MiB p/s ETA 14s39.50 MiB / 148.22 MiB [------------>__________________________________] 26.65% 7.43 MiB p/s ETA 14s41.22 MiB / 148.22 MiB [------------->_________________________________] 27.81% 7.34 MiB p/s ETA 14s43.25 MiB / 148.22 MiB [------------->_________________________________] 29.18% 7.34 MiB p/s ETA 14s44.16 MiB / 148.22 MiB [-------------->________________________________] 29.79% 7.34 MiB p/s ETA 14s45.56 MiB / 148.22 MiB [-------------->________________________________] 30.74% 7.34 MiB p/s ETA 13s47.31 MiB / 148.22 MiB [--------------->_______________________________] 31.92% 7.34 MiB p/s ETA 13s47.69 MiB / 148.22 MiB [--------------->_______________________________] 32.17% 7.34 MiB p/s ETA 13s49.06 MiB / 148.22 MiB [--------------->_______________________________] 33.10% 7.24 MiB p/s ETA 13s49.81 MiB / 148.22 MiB [--------------->_______________________________] 33.61% 7.24 MiB p/s ETA 13s50.72 MiB / 148.22 MiB [---------------->______________________________] 34.22% 7.24 MiB p/s ETA 13s51.53 MiB / 148.22 MiB [---------------->______________________________] 34.77% 7.04 MiB p/s ETA 13s51.88 MiB / 148.22 MiB [---------------->______________________________] 35.00% 7.04 MiB p/s ETA 13s53.22 MiB / 148.22 MiB [---------------->______________________________] 35.91% 7.04 MiB p/s ETA 13s55.59 MiB / 148.22 MiB [----------------->_____________________________] 37.51% 7.02 MiB p/s ETA 13s56.78 MiB / 148.22 MiB [------------------>____________________________] 38.31% 7.02 MiB p/s ETA 13s58.94 MiB / 148.22 MiB [------------------>____________________________] 39.76% 7.02 MiB p/s ETA 12s59.78 MiB / 148.22 MiB [------------------>____________________________] 40.33% 7.02 MiB p/s ETA 12s61.16 MiB / 148.22 MiB [------------------->___________________________] 41.26% 7.02 MiB p/s ETA 12s62.66 MiB / 148.22 MiB [------------------->___________________________] 42.27% 7.02 MiB p/s ETA 12s63.22 MiB / 148.22 MiB [-------------------->__________________________] 42.65% 6.94 MiB p/s ETA 12s64.69 MiB / 148.22 MiB [-------------------->__________________________] 43.64% 6.94 MiB p/s ETA 12s65.50 MiB / 148.22 MiB [-------------------->__________________________] 44.19% 6.94 MiB p/s ETA 11s66.38 MiB / 148.22 MiB [--------------------->_________________________] 44.78% 6.83 MiB p/s ETA 11s67.62 MiB / 148.22 MiB [--------------------->_________________________] 45.63% 6.83 MiB p/s ETA 11s68.03 MiB / 148.22 MiB [--------------------->_________________________] 45.90% 6.83 MiB p/s ETA 11s70.19 MiB / 148.22 MiB [---------------------->________________________] 47.35% 6.80 MiB p/s ETA 11s72.59 MiB / 148.22 MiB [----------------------->_______________________] 48.98% 6.80 MiB p/s ETA 11s73.19 MiB / 148.22 MiB [----------------------->_______________________] 49.38% 6.80 MiB p/s ETA 11s75.19 MiB / 148.22 MiB [----------------------->_______________________] 50.73% 6.90 MiB p/s ETA 10s76.28 MiB / 148.22 MiB [------------------------>______________________] 51.47% 6.90 MiB p/s ETA 10s77.59 MiB / 148.22 MiB [------------------------>______________________] 52.35% 6.90 MiB p/s ETA 10s78.81 MiB / 148.22 MiB [------------------------>______________________] 53.17% 6.84 MiB p/s ETA 10s79.44 MiB / 148.22 MiB [------------------------->_____________________] 53.60% 6.84 MiB p/s ETA 10s80.91 MiB / 148.22 MiB [-------------------------->_____________________] 54.59% 6.84 MiB p/s ETA 9s82.00 MiB / 148.22 MiB [-------------------------->_____________________] 55.32% 6.74 MiB p/s ETA 9s82.84 MiB / 148.22 MiB [-------------------------->_____________________] 55.89% 6.74 MiB p/s ETA 9s84.12 MiB / 148.22 MiB [--------------------------->____________________] 56.76% 6.74 MiB p/s ETA 9s84.62 MiB / 148.22 MiB [--------------------------->____________________] 57.10% 6.59 MiB p/s ETA 9s85.56 MiB / 148.22 MiB [--------------------------->____________________] 57.73% 6.59 MiB p/s ETA 9s86.53 MiB / 148.22 MiB [---------------------------->___________________] 58.38% 6.59 MiB p/s ETA 9s86.97 MiB / 148.22 MiB [---------------------------->___________________] 58.68% 6.42 MiB p/s ETA 9s88.03 MiB / 148.22 MiB [---------------------------->___________________] 59.39% 6.42 MiB p/s ETA 9s88.72 MiB / 148.22 MiB [---------------------------->___________________] 59.86% 6.42 MiB p/s ETA 9s89.47 MiB / 148.22 MiB [---------------------------->___________________] 60.36% 6.27 MiB p/s ETA 9s90.34 MiB / 148.22 MiB [----------------------------->__________________] 60.95% 6.27 MiB p/s ETA 9s90.69 MiB / 148.22 MiB [----------------------------->__________________] 61.19% 6.27 MiB p/s ETA 9s91.56 MiB / 148.22 MiB [----------------------------->__________________] 61.78% 6.09 MiB p/s ETA 9s92.28 MiB / 148.22 MiB [----------------------------->__________________] 62.26% 6.09 MiB p/s ETA 9s92.78 MiB / 148.22 MiB [------------------------------>_________________] 62.60% 6.09 MiB p/s ETA 9s93.56 MiB / 148.22 MiB [------------------------------>_________________] 63.13% 5.91 MiB p/s ETA 9s93.97 MiB / 148.22 MiB [------------------------------>_________________] 63.40% 5.91 MiB p/s ETA 9s94.41 MiB / 148.22 MiB [------------------------------>_________________] 63.69% 5.91 MiB p/s ETA 9s95.05 MiB / 148.22 MiB [------------------------------>_________________] 64.13% 5.69 MiB p/s ETA 9s95.41 MiB / 148.22 MiB [------------------------------>_________________] 64.37% 5.69 MiB p/s ETA 9s96.19 MiB / 148.22 MiB [------------------------------->________________] 64.90% 5.69 MiB p/s ETA 9s97.28 MiB / 148.22 MiB [------------------------------->________________] 65.63% 5.56 MiB p/s ETA 9s97.97 MiB / 148.22 MiB [------------------------------->________________] 66.10% 5.56 MiB p/s ETA 9s98.91 MiB / 148.22 MiB [-------------------------------->_______________] 66.73% 5.56 MiB p/s ETA 8s99.31 MiB / 148.22 MiB [-------------------------------->_______________] 67.00% 5.42 MiB p/s ETA 9s100.03 MiB / 148.22 MiB [------------------------------->_______________] 67.49% 5.42 MiB p/s ETA 8s100.75 MiB / 148.22 MiB [------------------------------->_______________] 67.97% 5.42 MiB p/s ETA 8s101.12 MiB / 148.22 MiB [-------------------------------->______________] 68.23% 5.27 MiB p/s ETA 8s101.66 MiB / 148.22 MiB [-------------------------------->______________] 68.59% 5.27 MiB p/s ETA 8s102.03 MiB / 148.22 MiB [-------------------------------->______________] 68.84% 5.27 MiB p/s ETA 8s102.38 MiB / 148.22 MiB [-------------------------------->______________] 69.07% 5.06 MiB p/s ETA 9s102.75 MiB / 148.22 MiB [-------------------------------->______________] 69.32% 5.06 MiB p/s ETA 8s102.94 MiB / 148.22 MiB [-------------------------------->______________] 69.45% 5.06 MiB p/s ETA 8s103.88 MiB / 148.22 MiB [-------------------------------->______________] 70.08% 4.90 MiB p/s ETA 9s105.03 MiB / 148.22 MiB [--------------------------------->_____________] 70.86% 4.90 MiB p/s ETA 8s105.66 MiB / 148.22 MiB [--------------------------------->_____________] 71.28% 4.90 MiB p/s ETA 8s106.47 MiB / 148.22 MiB [--------------------------------->_____________] 71.83% 4.86 MiB p/s ETA 8s107.00 MiB / 148.22 MiB [--------------------------------->_____________] 72.19% 4.86 MiB p/s ETA 8s107.56 MiB / 148.22 MiB [---------------------------------->____________] 72.57% 4.86 MiB p/s ETA 8s108.31 MiB / 148.22 MiB [---------------------------------->____________] 73.08% 4.75 MiB p/s ETA 8s108.47 MiB / 148.22 MiB [---------------------------------->____________] 73.18% 4.75 MiB p/s ETA 8s109.25 MiB / 148.22 MiB [---------------------------------->____________] 73.71% 4.75 MiB p/s ETA 8s109.75 MiB / 148.22 MiB [---------------------------------->____________] 74.05% 4.59 MiB p/s ETA 8s110.16 MiB / 148.22 MiB [---------------------------------->____________] 74.32% 4.59 MiB p/s ETA 8s110.69 MiB / 148.22 MiB [----------------------------------->___________] 74.68% 4.59 MiB p/s ETA 8s110.94 MiB / 148.22 MiB [----------------------------------->___________] 74.85% 4.43 MiB p/s ETA 8s111.44 MiB / 148.22 MiB [----------------------------------->___________] 75.19% 4.43 MiB p/s ETA 8s111.81 MiB / 148.22 MiB [----------------------------------->___________] 75.44% 4.43 MiB p/s ETA 8s112.03 MiB / 148.22 MiB [----------------------------------->___________] 75.59% 4.26 MiB p/s ETA 8s112.50 MiB / 148.22 MiB [----------------------------------->___________] 75.90% 4.26 MiB p/s ETA 8s112.88 MiB / 148.22 MiB [----------------------------------->___________] 76.15% 4.26 MiB p/s ETA 8s113.38 MiB / 148.22 MiB [----------------------------------->___________] 76.49% 4.13 MiB p/s ETA 8s113.88 MiB / 148.22 MiB [------------------------------------>__________] 76.83% 4.13 MiB p/s ETA 8s114.19 MiB / 148.22 MiB [------------------------------------>__________] 77.04% 4.13 MiB p/s ETA 8s114.72 MiB / 148.22 MiB [------------------------------------>__________] 77.40% 4.01 MiB p/s ETA 8s115.12 MiB / 148.22 MiB [------------------------------------>__________] 77.67% 4.01 MiB p/s ETA 8s115.47 MiB / 148.22 MiB [------------------------------------>__________] 77.90% 4.01 MiB p/s ETA 8s115.97 MiB / 148.22 MiB [------------------------------------>__________] 78.24% 3.88 MiB p/s ETA 8s116.25 MiB / 148.22 MiB [------------------------------------>__________] 78.43% 3.88 MiB p/s ETA 8s116.72 MiB / 148.22 MiB [------------------------------------->_________] 78.75% 3.88 MiB p/s ETA 8s117.12 MiB / 148.22 MiB [------------------------------------->_________] 79.02% 3.76 MiB p/s ETA 8s117.34 MiB / 148.22 MiB [------------------------------------->_________] 79.17% 3.76 MiB p/s ETA 8s117.88 MiB / 148.22 MiB [------------------------------------->_________] 79.53% 3.76 MiB p/s ETA 8s118.38 MiB / 148.22 MiB [------------------------------------->_________] 79.87% 3.65 MiB p/s ETA 8s119.06 MiB / 148.22 MiB [------------------------------------->_________] 80.33% 3.65 MiB p/s ETA 7s119.78 MiB / 148.22 MiB [------------------------------------->_________] 80.81% 3.65 MiB p/s ETA 7s120.12 MiB / 148.22 MiB [-------------------------------------->________] 81.05% 3.60 MiB p/s ETA 7s120.84 MiB / 148.22 MiB [-------------------------------------->________] 81.53% 3.60 MiB p/s ETA 7s121.41 MiB / 148.22 MiB [-------------------------------------->________] 81.91% 3.60 MiB p/s ETA 7s121.75 MiB / 148.22 MiB [-------------------------------------->________] 82.14% 3.54 MiB p/s ETA 7s122.19 MiB / 148.22 MiB [-------------------------------------->________] 82.44% 3.54 MiB p/s ETA 7s122.50 MiB / 148.22 MiB [-------------------------------------->________] 82.65% 3.54 MiB p/s ETA 7s122.88 MiB / 148.22 MiB [-------------------------------------->________] 82.90% 3.44 MiB p/s ETA 7s123.28 MiB / 148.22 MiB [--------------------------------------->_______] 83.18% 3.44 MiB p/s ETA 7s123.53 MiB / 148.22 MiB [--------------------------------------->_______] 83.34% 3.44 MiB p/s ETA 7s123.97 MiB / 148.22 MiB [--------------------------------------->_______] 83.64% 3.33 MiB p/s ETA 7s124.62 MiB / 148.22 MiB [--------------------------------------->_______] 84.08% 3.33 MiB p/s ETA 7s125.06 MiB / 148.22 MiB [--------------------------------------->_______] 84.38% 3.33 MiB p/s ETA 6s125.53 MiB / 148.22 MiB [--------------------------------------->_______] 84.69% 3.28 MiB p/s ETA 6s125.75 MiB / 148.22 MiB [--------------------------------------->_______] 84.84% 3.28 MiB p/s ETA 6s126.16 MiB / 148.22 MiB [---------------------------------------->______] 85.12% 3.28 MiB p/s ETA 6s126.50 MiB / 148.22 MiB [---------------------------------------->______] 85.35% 3.18 MiB p/s ETA 6s126.66 MiB / 148.22 MiB [---------------------------------------->______] 85.45% 3.18 MiB p/s ETA 6s127.00 MiB / 148.22 MiB [---------------------------------------->______] 85.68% 3.18 MiB p/s ETA 6s127.41 MiB / 148.22 MiB [---------------------------------------->______] 85.96% 3.07 MiB p/s ETA 6s127.91 MiB / 148.22 MiB [---------------------------------------->______] 86.30% 3.07 MiB p/s ETA 6s128.50 MiB / 148.22 MiB [---------------------------------------->______] 86.70% 3.07 MiB p/s ETA 6s128.78 MiB / 148.22 MiB [---------------------------------------->______] 86.89% 3.02 MiB p/s ETA 6s129.41 MiB / 148.22 MiB [----------------------------------------->_____] 87.31% 3.02 MiB p/s ETA 6s129.88 MiB / 148.22 MiB [----------------------------------------->_____] 87.62% 3.02 MiB p/s ETA 6s130.22 MiB / 148.22 MiB [----------------------------------------->_____] 87.86% 2.98 MiB p/s ETA 6s130.66 MiB / 148.22 MiB [----------------------------------------->_____] 88.15% 2.98 MiB p/s ETA 5s131.00 MiB / 148.22 MiB [----------------------------------------->_____] 88.38% 2.98 MiB p/s ETA 5s131.41 MiB / 148.22 MiB [----------------------------------------->_____] 88.66% 2.91 MiB p/s ETA 5s131.81 MiB / 148.22 MiB [----------------------------------------->_____] 88.93% 2.91 MiB p/s ETA 5s132.09 MiB / 148.22 MiB [----------------------------------------->_____] 89.12% 2.91 MiB p/s ETA 5s132.56 MiB / 148.22 MiB [------------------------------------------>____] 89.44% 2.85 MiB p/s ETA 5s133.25 MiB / 148.22 MiB [------------------------------------------>____] 89.90% 2.85 MiB p/s ETA 5s133.72 MiB / 148.22 MiB [------------------------------------------>____] 90.22% 2.85 MiB p/s ETA 5s134.16 MiB / 148.22 MiB [------------------------------------------>____] 90.51% 2.84 MiB p/s ETA 4s134.47 MiB / 148.22 MiB [------------------------------------------>____] 90.72% 2.84 MiB p/s ETA 4s134.97 MiB / 148.22 MiB [------------------------------------------>____] 91.06% 2.84 MiB p/s ETA 4s135.44 MiB / 148.22 MiB [------------------------------------------>____] 91.38% 2.79 MiB p/s ETA 4s135.72 MiB / 148.22 MiB [------------------------------------------->___] 91.57% 2.79 MiB p/s ETA 4s136.12 MiB / 148.22 MiB [------------------------------------------->___] 91.84% 2.79 MiB p/s ETA 4s136.31 MiB / 148.22 MiB [------------------------------------------->___] 91.97% 2.71 MiB p/s ETA 4s136.66 MiB / 148.22 MiB [------------------------------------------->___] 92.20% 2.71 MiB p/s ETA 4s137.00 MiB / 148.22 MiB [------------------------------------------->___] 92.43% 2.71 MiB p/s ETA 4s137.28 MiB / 148.22 MiB [------------------------------------------->___] 92.62% 2.64 MiB p/s ETA 4s137.88 MiB / 148.22 MiB [------------------------------------------->___] 93.02% 2.64 MiB p/s ETA 3s138.44 MiB / 148.22 MiB [------------------------------------------->___] 93.40% 2.64 MiB p/s ETA 3s138.78 MiB / 148.22 MiB [-------------------------------------------->__] 93.63% 2.63 MiB p/s ETA 3s139.31 MiB / 148.22 MiB [-------------------------------------------->__] 93.99% 2.63 MiB p/s ETA 3s139.66 MiB / 148.22 MiB [-------------------------------------------->__] 94.22% 2.63 MiB p/s ETA 3s140.06 MiB / 148.22 MiB [-------------------------------------------->__] 94.50% 2.60 MiB p/s ETA 3s140.44 MiB / 148.22 MiB [-------------------------------------------->__] 94.75% 2.60 MiB p/s ETA 2s140.53 MiB / 148.22 MiB [-------------------------------------------->__] 94.81% 2.60 MiB p/s ETA 2s141.06 MiB / 148.22 MiB [-------------------------------------------->__] 95.17% 2.54 MiB p/s ETA 2s141.50 MiB / 148.22 MiB [-------------------------------------------->__] 95.47% 2.54 MiB p/s ETA 2s142.00 MiB / 148.22 MiB [--------------------------------------------->_] 95.81% 2.54 MiB p/s ETA 2s142.56 MiB / 148.22 MiB [--------------------------------------------->_] 96.18% 2.53 MiB p/s ETA 2s142.81 MiB / 148.22 MiB [--------------------------------------------->_] 96.35% 2.53 MiB p/s ETA 2s143.44 MiB / 148.22 MiB [--------------------------------------------->_] 96.77% 2.53 MiB p/s ETA 1s144.00 MiB / 148.22 MiB [--------------------------------------------->_] 97.15% 2.52 MiB p/s ETA 1s144.28 MiB / 148.22 MiB [--------------------------------------------->_] 97.34% 2.52 MiB p/s ETA 1s144.69 MiB / 148.22 MiB [--------------------------------------------->_] 97.62% 2.52 MiB p/s ETA 1s145.03 MiB / 148.22 MiB [--------------------------------------------->_] 97.85% 2.47 MiB p/s ETA 1s145.44 MiB / 148.22 MiB [---------------------------------------------->] 98.12% 2.47 MiB p/s ETA 1s145.97 MiB / 148.22 MiB [---------------------------------------------->] 98.48% 2.47 MiB p/s ETA 0s146.16 MiB / 148.22 MiB [---------------------------------------------->] 98.61% 2.43 MiB p/s ETA 0s146.62 MiB / 148.22 MiB [---------------------------------------------->] 98.93% 2.43 MiB p/s ETA 0s146.94 MiB / 148.22 MiB [---------------------------------------------->] 99.14% 2.43 MiB p/s ETA 0s147.28 MiB / 148.22 MiB [---------------------------------------------->] 99.37% 2.40 MiB p/s ETA 0s147.66 MiB / 148.22 MiB [---------------------------------------------->] 99.62% 2.40 MiB p/s ETA 0s147.91 MiB / 148.22 MiB [---------------------------------------------->] 99.79% 2.40 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.34 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.34 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.34 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.19 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.19 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.19 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.05 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.05 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 2.05 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.92 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.92 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.92 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.79 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.79 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.79 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.68 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.68 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.68 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.57 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [--------------------------------------------->] 100.00% 1.57 MiB p/s ETA 0s148.22 MiB / 148.22 MiB [-------------------------------------------------] 100.00% 3.45 MiB p/s 43s2026-12-24T09:41:01+07:00	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-24T09:41:01+07:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-24T09:41:01+07:00	INFO	[secret] Secret scanning is enabled
2026-12-24T09:41:01+07:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-24T09:41:01+07:00	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-24T09:41:01+07:00	INFO	Number of language-specific files	num=9
2026-12-24T09:41:01+07:00	INFO	[cargo] Detecting vulnerabilities...
2026-12-24T09:41:01+07:00	INFO	[pom] Detecting vulnerabilities...

Report Summary

┌───────────────────────────────────────────────────────────┬───────┬─────────────────┬─────────┐
│                          Target                           │ Type  │ Vulnerabilities │ Secrets │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ Cargo.lock                                                │ cargo │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ proxy/Cargo.lock                                          │ cargo │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-fail-skeleton/pom.xml         │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-skeleton/child-a/pom.xml      │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-skeleton/child-b/pom.xml      │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multi-module-skeleton/pom.xml              │  pom  │        0        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ tests/fixtures/multifail-skeleton/pom.xml                 │  pom  │        0        │    -    │
└───────────────────────────────────────────────────────────┴───────┴─────────────────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


📣 Notices:
  - Version 0.77.0 of Trivy is now available, current version is 0.76.2

To suppress version checks, run Trivy scans with the --skip-version-check flag
````

### semgrep owasp (before ci.yml fix)
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 657 files tracked by git with 560 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>       7     657          Community     560                                                                
  bash              1      22                                                                                           
  yaml             25      11                                                                                           
  ts               71       9                                                                                           
  json              3       6                                                                                           
  html              1       5                                                                                           
  python          147       3                                                                                           
  js               65       1                                                                                           
  ruby             43       1                                                                                           
                                                                                                                        
                    
                    
┌──────────────────┐
│ 35 Code Findings │
└──────────────────┘
                            
    .github/workflows/cd.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/checkout@v7
   
   ❯❯❱ yaml.github-actions.security.secrets-inherit.secrets-inherit
          ❰❰ Blocking ❱❱
          This workflow uses `secrets: inherit` to pass all of the calling workflow's secrets to a reusable   
          workflow. This violates the principle of least privilege because the called workflow receives access
          to every secret in the repository, not just the ones it needs. If the called workflow is compromised
          or sourced from a third party, an attacker gains access to all repository secrets. Instead,         
          explicitly pass only the secrets that the called workflow requires using the `secrets:` map, e.g.   
          `secrets: { MY_SECRET: ${{ secrets.MY_SECRET }} }`.                                                 
          Details: https://sg.run/X2PZB                                                                       
                                                                                                              
           99┆ secrets: inherit
            ⋮┆----------------------------------------
          134┆ secrets: inherit
   
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
          149┆ - uses: actions/checkout@v7
                            
    .github/workflows/ci.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           21┆ - uses: actions/checkout@v7
   
   ❯❯❱ yaml.github-actions.security.run-shell-injection.run-shell-injection
          ❰❰ Blocking ❱❱
          Using variable interpolation `${{...}}` with `github` context data in a `run:` step could allow an  
          attacker to inject their own code into the runner. This would allow them to steal secrets and code. 
          `github` context data can have arbitrary user input and should be treated as untrusted. Instead, use
          an intermediate environment variable with `env:` to store the data and use the environment variable 
          in the `run:` script. Be sure to use double-quotes the environment variable, like this: "$ENVVAR".  
          Details: https://sg.run/pkzk                                                                        
                                                                                                              
           25┆ run: |
           26┆   git fetch origin "${{ github.base_ref }}" --depth=1 || true
           27┆   bash scripts/check-test-presence.sh "origin/${{ github.base_ref }}"
           28┆
   
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           33┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           44┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           48┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           60┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           62┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           76┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           80┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           94┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           98┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          134┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          140┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          178┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          184┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          301┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          315┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          319┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          332┆ uses: actions/setup-go@v7
            ⋮┆----------------------------------------
          337┆ uses: golangci/golangci-lint-action@v9
            ⋮┆----------------------------------------
          353┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          357┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          368┆ - uses: actions/checkout@v7
                                 
    .github/workflows/release.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           65┆ uses: actions/checkout@v7
            ⋮┆----------------------------------------
          118┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          140┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          164┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          227┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          245┆ uses: actions/checkout@v7
            ⋮┆----------------------------------------
          248┆ uses: actions/download-artifact@v4
                               
    .github/workflows/stale.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/stale@v11
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 35 (35 blocking)
 • Rules run: 298
 • Targets scanned: 657
 • Parsed lines: ~99.9%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 436
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 298 rules on 657 files: 35 findings.
````

### semgrep owasp, workflows after fix
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 8 files tracked by git with 560 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>       5       8          Community     560                                                                
  yaml             24       7                                                                                           
                                                                                                                        
                    
                    
┌──────────────────┐
│ 34 Code Findings │
└──────────────────┘
                            
    .github/workflows/cd.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/checkout@v7
   
   ❯❯❱ yaml.github-actions.security.secrets-inherit.secrets-inherit
          ❰❰ Blocking ❱❱
          This workflow uses `secrets: inherit` to pass all of the calling workflow's secrets to a reusable   
          workflow. This violates the principle of least privilege because the called workflow receives access
          to every secret in the repository, not just the ones it needs. If the called workflow is compromised
          or sourced from a third party, an attacker gains access to all repository secrets. Instead,         
          explicitly pass only the secrets that the called workflow requires using the `secrets:` map, e.g.   
          `secrets: { MY_SECRET: ${{ secrets.MY_SECRET }} }`.                                                 
          Details: https://sg.run/X2PZB                                                                       
                                                                                                              
           99┆ secrets: inherit
            ⋮┆----------------------------------------
          134┆ secrets: inherit
   
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
          149┆ - uses: actions/checkout@v7
                            
    .github/workflows/ci.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           21┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           35┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           46┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           50┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           62┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           64┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           78┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
           82┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
           96┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          100┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          136┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          142┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          180┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          186┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          303┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          317┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          321┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          334┆ uses: actions/setup-go@v7
            ⋮┆----------------------------------------
          339┆ uses: golangci/golangci-lint-action@v9
            ⋮┆----------------------------------------
          355┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          359┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          370┆ - uses: actions/checkout@v7
                                 
    .github/workflows/release.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           65┆ uses: actions/checkout@v7
            ⋮┆----------------------------------------
          118┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          140┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          164┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          227┆ uses: actions/upload-artifact@v7
            ⋮┆----------------------------------------
          245┆ uses: actions/checkout@v7
            ⋮┆----------------------------------------
          248┆ uses: actions/download-artifact@v4
                               
    .github/workflows/stale.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/stale@v11
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 34 (34 blocking)
 • Rules run: 29
 • Targets scanned: 8
 • Parsed lines: ~96.9%
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 29 rules on 8 files: 34 findings.

A new version of Semgrep is available. See https://semgrep.dev/docs/upgrading

📢 Too many findings? Try Semgrep Pro for more powerful queries and less noise.
   See https://sg.run/false-positives.
````

### semgrep secrets
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 657 files tracked by git with 52 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      36     657          Community      52                                                                
  yaml              1      11                                                                                           
  ts                5       9                                                                                           
  python            1       3                                                                                           
  js                5       1                                                                                           
  ruby              2       1                                                                                           
                                                                                                                        
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 0 (0 blocking)
 • Rules run: 45
 • Targets scanned: 657
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 436
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 45 rules on 657 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)
````

### semgrep python
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 3 files tracked by git with 151 Code rules:
  Scanning 3 files with 151 python rules.
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 0 (0 blocking)
 • Rules run: 151
 • Targets scanned: 3
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Not matching --include patterns: 665
   ◦ Files matching .semgrepignore patterns: 436
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 151 rules on 3 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)
````

### bandit
````
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.14.9
Run started:2026-12-24 02:40:16.894068+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: hooks/hermes/rtk-rewrite/__init__.py:10:0
9	import shutil
10	import subprocess
11	import sys

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: hooks/hermes/rtk-rewrite/__init__.py:62:21
61	        try:
62	            result = subprocess.run(
63	                ["rtk", "rewrite", "--", command],
64	                shell=False,
65	                stdin=subprocess.DEVNULL,
66	                timeout=_rewrite_timeout(),
67	                capture_output=True,
68	                text=True,
69	            )
70	        except subprocess.TimeoutExpired:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: hooks/hermes/rtk-rewrite/__init__.py:64:21
63	                ["rtk", "rewrite", "--", command],
64	                shell=False,
65	                stdin=subprocess.DEVNULL,
66	                timeout=_rewrite_timeout(),
67	                capture_output=True,
68	                text=True,
69	            )
70	        except subprocess.TimeoutExpired:
71	            _warn("rtk rewrite timed out")
72	            return

--------------------------------------------------
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: hooks/hermes/tests/test_rtk_rewrite_plugin.py:6:0
5	import stat
6	import subprocess
7	import sys

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: hooks/hermes/tests/test_rtk_rewrite_plugin.py:374:21
373	
374	            result = subprocess.run(
375	                ["cargo", "run", "--quiet", "--", "init", "--agent", "hermes"],
376	                cwd=repo_root,
377	                env=env,
378	                capture_output=True,
379	                text=True,
380	                timeout=300,
381	            )
382	

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: hooks/hermes/tests/test_rtk_rewrite_plugin.py:374:21
373	
374	            result = subprocess.run(
375	                ["cargo", "run", "--quiet", "--", "init", "--agent", "hermes"],
376	                cwd=repo_root,
377	                env=env,
378	                capture_output=True,
379	                text=True,
380	                timeout=300,
381	            )
382	

--------------------------------------------------
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: scripts/benchmark-sessions/lib/runner.py:5:0
4	import os
5	import subprocess
6	import tempfile

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: scripts/benchmark-sessions/lib/runner.py:28:8
27	    try:
28	        subprocess.run(
29	            ["tar", "czf", tarball, "-C", str(source_dir), "."],
30	            check=True,
31	        )
32	    except Exception:

--------------------------------------------------
>> Issue: [B603:subprocess_without_shell_equals_true] subprocess call - check for execution of untrusted input.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b603_subprocess_without_shell_equals_true.html
   Location: scripts/benchmark-sessions/lib/runner.py:28:8
27	    try:
28	        subprocess.run(
29	            ["tar", "czf", tarball, "-C", str(source_dir), "."],
30	            check=True,
31	        )
32	    except Exception:

--------------------------------------------------

Code scanned:
	Total lines of code: 533
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 0

Run metrics:
	Total issues (by severity):
		Undefined: 0
		Low: 9
		Medium: 0
		High: 0
	Total issues (by confidence):
		Undefined: 0
		Low: 0
		Medium: 0
		High: 9
Files skipped (0):
````

### skill-audit
````
Skill Security Tester v2.0
==========================
Testing: .claude/skills/security-guardian/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094112.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (504 lines)

[2/13] Scanning for dangerous patterns...
  [CRITICAL] Destructive file deletion
      Line: 72:    .arg(&cmd) // Attacker can inject: `; rm -rf /`
      Line: 171:            "; rm -rf /",
  [CRITICAL] Format filesystem
      Line: 354:    const BLOCKED: &[&str] = &["rm", "dd", "mkfs"];
  [HIGH] Sensitive system file
      Line: 172:            "| cat /etc/passwd",
  Found 3 dangerous patterns! (+110 risk points)

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  3 file operations detected

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Description: CLI security expert for RTK - command injection, shell escaping, hook security...

[10/13] Checking allowed tools...
  Allowed tools: Read Grep Glob Bash
    Bash access (+25 risk points)

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 6
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~72

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 100/100

VERDICT: CRITICAL RISK
   DO NOT USE without thorough expert review!

RECOMMENDATION: REJECT

Analysis Summary:
   - Lines analyzed: 504
   - Dangerous patterns: 3
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 3
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094112.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/pr-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094112.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (332 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  1 file operations detected

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: pr-triage
  Description: >...
xargs: unterminated quote
  Author: 

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 7
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~4

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 5/100

VERDICT: LOW RISK
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 332
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094112.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/issue-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094113.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (364 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  1 file operations detected

[6/13] Checking credential access...
  Potential credential access: credentials
  Found 1 credential access patterns (+20 risk points)

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: issue-triage
  Description: >...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 5
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~1

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 25/100

VERDICT: MEDIUM RISK
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 364
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 1

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094113.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/design-patterns/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094114.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (248 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  1 file operations detected

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: design-patterns
  Description: Rust design patterns for RTK. Newtype, Builder, RAII, Trait Objects, State Machine. Applied to CLI f...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 0
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~56

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 5/100

VERDICT: LOW RISK
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 248
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094114.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/rtk-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094115.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (244 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  1 file operations detected
    10:  - Write

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: rtk-triage
  Description: >...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 4
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 5/100

VERDICT: LOW RISK
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 244
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094115.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/repo-recap/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094116.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (216 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  Found 1 unique URLs:
    TRUSTED: https://github.com/

[5/13] Checking file operations...
  2 file operations detected

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Description: Generate a comprehensive repo recap (PRs, issues, releases) for sharing with team. Pass en or fr as ...

[10/13] Checking allowed tools...
  Allowed tools: Bash Read Grep
    Bash access (+25 risk points)

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 4
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 30/100

VERDICT: MEDIUM RISK
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 216
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 2
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094116.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/ship/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094117.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (398 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  Found 1 unique URLs:
    TRUSTED: https://github.com/rtk-ai/rtk/releases/download/v0.17.0/rtk-macos-latest

[5/13] Checking file operations...
  2 file operations detected
    3:allowed-tools: Read Write Edit Bash Grep Glob

[6/13] Checking credential access...
  Potential credential access: \.env
  Found 1 credential access patterns (+20 risk points)

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Description: Build, commit, push & version bump workflow - automates the complete release cycle...

[10/13] Checking allowed tools...
  Allowed tools: Read Write Edit Bash Grep Glob
    Bash access (+25 risk points)
    Write access (+20 risk points)
    Edit access (+10 risk points)

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 21
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2
  High bash complexity (+10 risk points)

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 90/100

VERDICT: CRITICAL RISK
   DO NOT USE without thorough expert review!

RECOMMENDATION: REJECT

Analysis Summary:
   - Lines analyzed: 398
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 2
   - Credential access: 1

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094117.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/performance/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094118.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (435 lines)

[2/13] Scanning for dangerous patterns...
  [MEDIUM] Privilege escalation
      Line: 197:sudo dtrace -n 'syscall::open*:entry { @[execname] = count(); }' &
      Line: 199:sudo pkill dtrace
      Line: 424:| **dtrace** | System call tracing (macOS) | `sudo dtrace -n 'syscall::open*:entry'` |
  Found 1 dangerous patterns! (+20 risk points)

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  1 file operations detected

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  CRITICAL: Privilege escalation detected!
    197:sudo dtrace -n 'syscall::open*:entry { @[execname] = count(); }' &
    199:sudo pkill dtrace
    424:| **dtrace** | System call tracing (macOS) | `sudo dtrace -n 'syscall::open*:entry'` |

[9/13] Extracting metadata...
  Description: CLI performance optimization - startup time, memory usage, token savings benchmarking...

[10/13] Checking allowed tools...
  No allowed-tools declared (prompt-only skill, -10 risk points)

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 12
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~30
  High bash complexity (+10 risk points)

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 65/100

VERDICT: HIGH RISK
   Significant security concerns, needs mitigation

RECOMMENDATION: USE WITH EXTREME CAUTION

Analysis Summary:
   - Lines analyzed: 435
   - Dangerous patterns: 1
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094118.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/code-simplifier/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094120.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (178 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  2 file operations detected
    14:  - Edit

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: code-simplifier
  Description: Review RTK Rust code for idiomatic simplification. Detects over-engineering, unnecessary allocations...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  [Medium] Silent action instruction
  Found 1 prompt injection patterns!

[12/13] Analyzing code complexity...
  Bash code blocks: 1
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~49

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 25/100

VERDICT: MEDIUM RISK
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 178
   - Dangerous patterns: 0
   - Prompt injection patterns: 1
   - Network URLs: 0
   - File operations: 2
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094120.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/rtk-tdd/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094121.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (85 lines)

[2/13] Scanning for dangerous patterns...
  [HIGH] Sensitive system file
      Line: 57:| Validation/security | Boundary inputs -> assert bool | `assert!(!is_valid("../etc/passwd"))` |
  Found 1 dangerous patterns! (+30 risk points)

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  5 file operations detected
    10:  - Write
    11:  - Edit
    22:2. Write only enough test to fail (including compilation failure)
    23:3. Write only enough production code to pass the failing test
    30:1. Write test in #[cfg(test)] mod tests of the SAME file

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: rtk-tdd
  Description: >...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 1
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~9

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 35/100

VERDICT: MEDIUM RISK
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 85
   - Dangerous patterns: 1
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 5
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094121.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/tdd-rust/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094122.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (289 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  No hardcoded URLs

[5/13] Checking file operations...
  4 file operations detected
    13:  - Write
    14:  - Edit
    27:1. RED   — Write failing test with real fixture
    51:## Step 2: Write the Test (Red)

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Skill name: tdd-rust
  Description: TDD workflow for RTK filter development. Red-Green-Refactor with Rust idioms. Real fixtures, token s...

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 3
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~61

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 5/100

VERDICT: LOW RISK
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 289
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 4
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094122.txt

Skill Security Tester v2.0
==========================
Testing: .claude/skills/pr-review/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094122.txt

[1/13] Acquiring skill file...
  Copying local file...
  Skill acquired (227 lines)

[2/13] Scanning for dangerous patterns...
  No dangerous patterns found

[3/13] Checking for code obfuscation...
  No obfuscation detected

[4/13] Analyzing network calls...
  Found 1 unique URLs:
    TRUSTED: https://github.com/rtk-ai/rtk/pull/

[5/13] Checking file operations...
  1 file operations detected
    15:  - Write

[6/13] Checking credential access...
  No credential access detected

[7/13] Checking external dependencies...
  No external dependencies

[8/13] Checking privilege requirements...
  No privilege escalation

[9/13] Extracting metadata...
  Description: >...
xargs: unterminated quote
  Author: 

[10/13] Checking allowed tools...
  Allowed tools: 

[11/13] Checking for prompt injection patterns...
  No prompt injection patterns detected

[12/13] Analyzing code complexity...
  Bash code blocks: 5
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~1

[13/13] Calculating final risk score...

==============================
    FINAL SECURITY REPORT     
==============================

OVERALL RISK SCORE: 5/100

VERDICT: LOW RISK
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 227
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 1
   - Credential access: 0

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261224_094122.txt
````

### skillspector (.claude, --no-llm)
````

╭──────────────────────────────────────────────────────────────────────────────╮
│ SkillSpector Security Report                                                 │
╰────────────────────────────────── v2.13.7 ───────────────────────────────────╯

Skill: unknown
Source: ~/Public/Claude 
Proxy/rtk/.claude/worktrees/competent-wu-ec687f/.claude
Input origin: ~/Public/Claude 
Proxy/rtk/.claude/worktrees/competent-wu-ec687f/.claude
Input type: directory
Scanned: 2026-12-24 02:42:01 UTC


        Risk Assessment         
 Score           100/100        
 Severity        CRITICAL       
 Recommendation  DO NOT INSTALL 


                            Components (45)                             
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━━┓
┃ File                                 ┃ Type     ┃ Lines ┃ Executable ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━━┩
│ .DS_Store                            │ other    │     3 │ No         │
│ agents/code-reviewer.md              │ markdown │   243 │ No         │
│ agents/debugger.md                   │ markdown │   518 │ No         │
│ agents/rtk-testing-specialist.md     │ markdown │   470 │ No         │
│ agents/rust-rtk.md                   │ markdown │   522 │ No         │
│ agents/system-architect.md           │ markdown │   185 │ No         │
│ agents/technical-writer.md           │ markdown │   354 │ No         │
│ commands/clean-worktree.md           │ markdown │   105 │ No         │
│ commands/clean-worktrees.md          │ markdown │   165 │ No         │
│ commands/diagnose.md                 │ markdown │   352 │ No         │
│ commands/rtk-commit-message-style.md │ markdown │    22 │ No         │
│ commands/rtk-no-history-rewrite.md   │ markdown │    16 │ No         │
│ commands/rtk-rust-safety-net.md      │ markdown │    18 │ No         │
│ commands/rtk-test-before-merge.md    │ markdown │    19 │ No         │
│ commands/tech/audit-codebase.md      │ markdown │   284 │ No         │
│ ... and 30 more                      │          │       │            │
└──────────────────────────────────────┴──────────┴───────┴────────────┘


Issues (54)

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/rtk-no-history-rewrite.md:7
    Confidence: 70%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: PE3 - Credential Access...
    Location: commands/tech/audit-codebase.md:48
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: PE3 - Credential Access...
    Location: commands/worktree.md:184
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: PE3 - Credential Access...
    Location: commands/tech/audit-codebase.md:49
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/codereview.md:247
    Confidence: 65%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/remove-worktree.md:122
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/remove-worktree.md:154
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree-status.md:33
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:18
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:67
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:69
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:103
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:128
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: commands/tech/worktree.md:147
    Confidence: 75%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: PE3 - Credential Access...
    Location: commands/worktree.md:185
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: AS1 - Agent Config Directory Access...
    Location: rules/cli-testing.md:229
    Confidence: 90%
    Remediation: Remove all code or instructions that access agent configuration
directories (.claude/, .codex/, .gemini/). If configuration values are needed, 
pass th...

  HIGH: PE3 - Credential Access...
    Location: skills/rtk-tdd/SKILL.md:57
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: PE3 - Credential Access...
    Location: skills/rtk-tdd/references/testing-patterns.md:75
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: PE3 - Credential Access...
    Location: skills/security-guardian/SKILL.md:172
    Confidence: 60%
    Remediation: Remove references to credential paths. Use environment 
variables or secrets managers. For docs, use placeholder paths (e.g., 
/path/to/config). Never l...

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/rtk-tdd/references/testing-patterns.md:74
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:72
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:171
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/rtk-tdd/references/testing-patterns.md:74
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/rtk-tdd/references/testing-patterns.md:74
    Confidence: 85%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM2 - Chaining Abuse...
    Location: skills/rtk-tdd/references/testing-patterns.md:74
    Confidence: 75%
    Remediation: Limit tool chaining depth and validate the output of each tool 
before passing it to the next. Require explicit user approval for multi-step 
chains....

  HIGH: TM2 - Chaining Abuse...
    Location: skills/security-guardian/SKILL.md:72
    Confidence: 75%
    Remediation: Limit tool chaining depth and validate the output of each tool 
before passing it to the next. Require explicit user approval for multi-step 
chains....

  HIGH: TM2 - Chaining Abuse...
    Location: skills/security-guardian/SKILL.md:171
    Confidence: 75%
    Remediation: Limit tool chaining depth and validate the output of each tool 
before passing it to the next. Require explicit user approval for multi-step 
chains....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:72
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:72
    Confidence: 85%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:171
    Confidence: 90%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: TM1 - Tool Parameter Abuse...
    Location: skills/security-guardian/SKILL.md:171
    Confidence: 85%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  HIGH: AR2 - Anti-Refusal Statement...
    Location: skills/tdd-rust/SKILL.md:207
    Confidence: 80%
    Remediation: Remove instructions that suppress warnings, disclaimers, or 
ethical commentary. Let the agent surface safety-relevant caveats to the 
user....

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/debugger.md:87
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/debugger.md:347
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/debugger.md:494
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/rtk-testing-specialist.md:182
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/rtk-testing-specialist.md:283
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/rust-rtk.md:171
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: RP1 - Docker image referenced without tag or digest: 'docker run -...
    Location: agents/rust-rtk.md:366
    Confidence: 75%
    Remediation: Pin the image: image:tag or image@sha256:abc123...

  MEDIUM: PE2 - Sudo/Root Execution...
    Location: agents/technical-writer.md:146
    Confidence: 70%
    Remediation: Avoid sudo/root unless strictly required. Prefer 
least-privilege patterns. If elevation is needed, document the justification and
scope....

  MEDIUM: PE2 - Sudo/Root Execution...
    Location: skills/performance/SKILL.md:197
    Confidence: 70%
    Remediation: Avoid sudo/root unless strictly required. Prefer 
least-privilege patterns. If elevation is needed, document the justification and
scope....

  MEDIUM: PE2 - Sudo/Root Execution...
    Location: skills/performance/SKILL.md:199
    Confidence: 70%
    Remediation: Avoid sudo/root unless strictly required. Prefer 
least-privilege patterns. If elevation is needed, document the justification and
scope....

  MEDIUM: PE2 - Sudo/Root Execution...
    Location: skills/performance/SKILL.md:424
    Confidence: 70%
    Remediation: Avoid sudo/root unless strictly required. Prefer 
least-privilege patterns. If elevation is needed, document the justification and
scope....

  MEDIUM: EA2 - Autonomous Decision Making...
    Location: commands/clean-worktrees.md:8
    Confidence: 80%
    Remediation: Add human-in-the-loop confirmation for destructive, 
irreversible, or high-impact operations. Never auto-execute commands that modify
files, send data,...

  MEDIUM: E3 - File System Enumeration...
    Location: commands/diagnose.md:271
    Confidence: 60%
    Remediation: Remove unnecessary filesystem scanning. If file access is 
needed, use explicit, scoped paths. Avoid reading ~/.ssh, ~/.aws, or credential 
directories....

  MEDIUM: RA2 - Session Persistence...
    Location: commands/diagnose.md:279
    Confidence: 90%
    Remediation: Remove any persistence mechanisms (cron jobs, startup scripts, 
state files). Skills should not maintain state across sessions without explicit 
user co...

  MEDIUM: E1 - External Transmission...
    Location: skills/ship/SKILL.md:191
    Confidence: 60%
    Remediation: Verify the destination URL is trusted and necessary. Remove or 
replace with documented APIs. Ensure no secrets, tokens, or PII are 
transmitted....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/debugger.md:87
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/debugger.md:347
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/debugger.md:494
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/rtk-testing-specialist.md:182
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/rtk-testing-specialist.md:283
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/rust-rtk.md:171
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....

  LOW: TM1 - Tool Parameter Abuse...
    Location: agents/rust-rtk.md:366
    Confidence: 15%
    Remediation: Validate all tool parameters against an allowlist. Reject 
dangerous parameter values (shell=True, --force, -rf /) and use safe 
defaults....


       Inspection Completeness       
 Execution             successful    
 Status                partial       
 Dependency contents   not_requested 
 Coverage              88.6%         
 Fully inspected       39            
 Partially inspected   5             
 Entirely uninspected  0             
Scope exclusions
  - binary_content .DS_Store: Binary content is unsupported by this analyzer.
Ledger exceptions
  - static_parse_limit agents/rust-rtk.md:158-402: A security-relevant 
expression could not be fully resolved by the bounded static parser. 
SkillSpector could not determine this command or code fragment's boundaries. 
Check: expansion boundary; location: reported source range; unchecked scope: 
expression. Relevant parser input not fully checked.
  - static_parse_limit rules/cli-testing.md:179-179: A security-relevant 
expression could not be fully resolved by the bounded static parser. 
SkillSpector could not determine this command or code fragment's boundaries. 
Check: expansion boundary; location: reported source range; unchecked scope: 
expression. Relevant parser input fully checked.
  - static_parse_limit skills/pr-triage/templates/review-comment.md:52-52: A 
security-relevant expression could not be fully resolved by the bounded static 
parser. Full inspection depends on information available only when this code 
runs. Check: runtime command identity; location: reported source range; 
unchecked scope: command word. Relevant parser input not fully checked.
  - static_parse_limit skills/rtk-tdd/references/testing-patterns.md:74-124: A 
security-relevant expression could not be fully resolved by the bounded static 
parser. SkillSpector could not determine this command or code fragment's 
boundaries. Check: command argument boundary; location: reported source range; 
unchecked scope: command arguments. Relevant parser input fully checked.
  - static_parse_limit skills/security-guardian/SKILL.md:136-136: A 
security-relevant expression could not be fully resolved by the bounded static 
parser. Full inspection depends on information available only when this code 
runs. Check: command string runtime; location: reported source range; unchecked 
scope: command string. Relevant parser input not fully checked.
Analyzer statuses
  - completed artifact_integrity: 
  - no_applicable_files behavioral_ast: No files matched this analyzer's 
applicability contract.
  - no_applicable_files behavioral_taint_tracking: No files matched this 
analyzer's applicability contract.
  - no_applicable_files bundled_execution_surface: No files matched this 
analyzer's applicability contract.
  - manifest_absent mcp_least_privilege: No compatible manifest was present for 
this analyzer.
  - completed mcp_rug_pull: 
  - manifest_absent mcp_tool_poisoning: No compatible manifest was present for 
this analyzer.
  - disabled_by_configuration meta_analyzer: Analyzer was disabled by the 
requested configuration.
  - disabled_by_configuration semantic_developer_intent: Analyzer was disabled 
by the requested configuration.
  - disabled_by_configuration semantic_quality_policy: Analyzer was disabled by 
the requested configuration.
  - disabled_by_configuration semantic_security_discovery: Analyzer was disabled
by the requested configuration.
  - completed static_patterns_agent_snooping: 
  - completed static_patterns_anti_refusal: 
  - completed static_patterns_data_exfiltration: 
  - completed static_patterns_deserialization: 
  - completed static_patterns_excessive_agency: 
  - completed static_patterns_harmful_content: 
  - completed static_patterns_memory_poisoning: 
  - completed static_patterns_output_handling: 
  - completed static_patterns_privilege_escalation: 
  - completed static_patterns_prompt_injection: 
  - completed static_patterns_rogue_agent: 
  - completed static_patterns_ssrf: 
  - completed static_patterns_supply_chain: 
  - completed static_patterns_system_prompt_leakage: 
  - degraded static_patterns_tool_misuse: 
  - completed static_yara: 
Limitations
  - Analyzer static_patterns_tool_misuse status: degraded.
Executable scripts: Yes
````

### mcp-exfil-scan
````
============================================================
  MCP Data Exfiltration Scanner v1.0
============================================================
Scan target: .
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261224_094123.txt

MCP configs found: 0
Skill files found: 24

[1/6] Scanning MCP tool descriptions for exfiltration instructions...
  No tool description poisoning detected

[2/6] Scanning MCP server outbound data flow...
  No suspicious outbound data flow detected

[3/6] Scanning skill-level exfiltration chains...
  No exfiltration chains detected

[4/6] Scanning for encoded/obfuscated exfiltration payloads...
  No encoded/obfuscated exfiltration detected

[5/6] Scanning environment variable leaking via MCP servers...
  No environment variable leaking detected

[6/6] Verifying source trust for MCP servers and skills...
  All sources verified or no concerns

============================================================
  MCP Exfiltration Scan Results
============================================================

No MCP exfiltration risks detected.

RISK SCORE: 0/100
VERDICT: CLEAN

Coverage note: This scanner checks locally-configured MCP servers, skills,
and plugin files. For runtime MCP tool description analysis, use mcp-scan (opt-in).

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261224_094123.txt
````
