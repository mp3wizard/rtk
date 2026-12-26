# Security Audit — 2026-12-26

## Summary
- Issues found: 13 (4 scanner, 9 Codex review; 11 carried from 2026-12-24, 2 new) | Auto-fixed: 0 | Unresolved: 13; none HIGH or CRITICAL
- Status: ISSUES REMAINING
- Merged: `origin/develop` @ bfdbcec4 on top of `fork/develop` @ a5ee9929 (11 commits, no conflicts).
- No new dependency advisory. gitleaks over the new commits: no leaks. TruffleHog since a5ee9929: 0 verified.

## Fixed Issues
None.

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
| 12 | `src/core/pipeline_cmd.rs:1283`, `tracking.rs:51` (new) | Codex: unresolvable cwd gives empty project path, so the share card totals all projects (aggregate numbers only) | Low | Upstream code; not patched unattended. |
| 13 | `src/core/tracking.rs:62` | Codex: GLOB metacharacters in a project path also match sibling projects (aggregate numbers only) | Low | Upstream code; helper predates this merge, newly reached by the share card. |

Line numbers for 1-11 are as recorded on 2026-12-24. This merge does not touch `src/hooks/init/`, `telemetry_cmd.rs` or `deps.rs`.

## Reviewed, judged false positive or informational
- semgrep, 106 findings: 72 INFO Rust audit rules (46 `unsafe-usage`, 16 `current-exe`, 7 `temp-dir`, 3 `args`), 32 unpinned action tags (item 3), 2 `secrets-inherit` (item 4). Hits in the changed files are `unsafe`, `current-exe` and `temp-dir` audit notes.
- gitleaks (42 in history) and TruffleHog (17 unverified JDBC): test fixtures, examples and quotes inside old audit reports.
- config-audit (29 CRITICAL, 11 HIGH): local Claude skills and plugins outside this repo, plus the example `curl` in `CLAUDE.md`.
- bandit: 9 Low. mcp-exfil-scan: clean.

## Validators
- Codex: no Critical or Major finding in `a5ee9929..HEAD`; items 12-13 are its own. Windows-only code was read, not compiled or run.
- Jev, "this diff introduces an exploitable vulnerability": `contradicted`, confidence 0.19, flagged for review (inconclusive).
- Jev, "no unresolved issue is HIGH/CRITICAL and no live credential was found" (judged on the issue summary): `verified`, confidence 0.98.

## Build
`cargo install --path . --force` succeeded (rtk 0.49.0).

## Not run
CodeQL, mcp-scan, mcps-audit, skill-audit and skillspector (no `SKILL.md` changed in this merge), runtime review, `cargo test` (no local Rust edits).

## Raw Scanner Output
ANSI codes and download progress stripped, secret values redacted, local paths shortened. `config-audit` output is omitted: it lists this machine's personal Claude settings.

### gitleaks
````
9:14AM INF 2731 commits scanned.
9:14AM INF scanned ~25918453 bytes (25.92 MB) in 1.63s
9:14AM WRN leaks found: 42
````

### trivy
````
2026-12-26T09:14:37+07:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-26T09:14:37+07:00	INFO	[secret] Secret scanning is enabled
2026-12-26T09:14:37+07:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-26T09:14:37+07:00	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-26T09:14:37+07:00	INFO	Number of language-specific files	num=9
2026-12-26T09:14:37+07:00	INFO	[cargo] Detecting vulnerabilities...
2026-12-26T09:14:37+07:00	INFO	[pom] Detecting vulnerabilities...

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

````

### osv
````
Scanning dir .
Starting filesystem walk for root: /
Scanned ./proxy/Cargo.lock file and found 327 packages
Scanned ./tests/fixtures/multi-module-fail-skeleton/pom.xml file and found 1 package
Scanned ./tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml file and found 1 package
Scanned ./tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml file and found 1 package
Scanned ./tests/fixtures/multifail-skeleton/pom.xml file and found 1 package
Scanned ./tests/fixtures/multi-module-skeleton/pom.xml file and found 0 packages
Scanned ./tests/fixtures/multi-module-skeleton/child-b/pom.xml file and found 0 packages
Scanned ./tests/fixtures/multi-module-skeleton/child-a/pom.xml file and found 0 packages
Scanned ./Cargo.lock file and found 349 packages
End status: 160 dirs visited, 1269 inodes visited, 9 Extract calls, 36.950666ms elapsed, 36.951ms wall time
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

### trufflehog
````
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-26T09:14:42+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "iQvtF", "with_units": true}
Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 128
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 141
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 92
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: a21df4cff711104cacfe9769c9010eb22f8893e4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-06.md
Line: 36
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-94565-891435580
Timestamp: 2026-11-06 05:52:46 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: fc9ce3dcde5a7dbb52759a9953d4fb3bec553eac
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-10-31.md
Line: 26
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-94565-891435580
Timestamp: 2026-10-31 03:34:03 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 9053d33f874d3d92493948ee52d22f9aa0eb0503
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-10-11.md
Line: 26
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/keen-wing-a03667
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-94565-891435580
Timestamp: 2026-10-11 15:24:43 +0000

2026-12-26T09:14:42+07:00	info-0	trufflehog	finished scanning	{"chunks": 7941, "bytes": 6793756, "verified_secrets": 0, "unverified_secrets": 17, "scan_duration": "1.058649375s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":22,"Misses":2,"HitsWasted":0,"AttemptsSaved":22,"VerificationTimeSpentMS":0}}
````

### semgrep
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 662 files tracked by git with 606 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      41     662          Community     606                                                                
  rust             11     273                                                                                           
  bash              2      22                                                                                           
  yaml             26      11                                                                                           
  ts               72       9                                                                                           
  json              4       6                                                                                           
  html              1       5                                                                                           
  python          148       3                                                                                           
  js               66       1                                                                                           
  ruby             44       1                                                                                           
                                                                                                                        
                     
                     
┌───────────────────┐
│ 106 Code Findings │
└───────────────────┘
                            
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
          186┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          192┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          309┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          323┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          327┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          340┆ uses: actions/setup-go@v7
            ⋮┆----------------------------------------
          345┆ uses: golangci/golangci-lint-action@v9
            ⋮┆----------------------------------------
          361┆ - uses: actions/checkout@v7
            ⋮┆----------------------------------------
          365┆ - uses: Swatinem/rust-cache@v2
            ⋮┆----------------------------------------
          376┆ - uses: actions/checkout@v7
                                 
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
                            
    proxy/src/service/mod.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          101┆ let bin = std::env::current_exe().context("resolving rtk-proxy's own binary path")?;
                         
    src/analytics/gain.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
           36┆ let has_mode = unsafe { GetConsoleMode(stdout.as_raw_handle(), &mut mode) } != 0;
                                 
    src/cmds/dotnet/dotnet_cmd.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          288┆ std::env::temp_dir().join(format!(
            ⋮┆----------------------------------------
          296┆ std::env::temp_dir().join(format!("rtk_dotnet_testresults_{}", unique_temp_suffix()))
            ⋮┆----------------------------------------
          332┆ std::env::temp_dir().join(format!("rtk_dotnet_format_{}.json", unique_temp_suffix()))
                               
    src/cmds/system/find_cmd.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          821┆ let tmp = std::env::temp_dir().to_string_lossy().into_owned();
                             
    src/cmds/system/search.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          2374┆ let dir = [std::env::temp_dir().to_string_lossy().into_owned()];
                          
    src/core/args_utils.rs
     ❱ rust.lang.security.args.args
          ❰❰ Blocking ❱❱
          args should not be used for security operations. From the docs: "The first element is traditionally
          the path of the executable, but it can be set to arbitrary text, and might not even exist. This    
          means this property should not be relied upon for security purposes."                              
          Details: https://sg.run/RADN                                                                       
                                                                                                             
           10┆ let raw_args: Vec<String> = std::env::args().collect();
                   
    src/core/ask.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
           71┆ unsafe {
           72┆     libc::tcsetattr(libc::STDIN_FILENO, libc::TCSANOW, cooked);
           73┆ }
            ⋮┆----------------------------------------
           76┆ unsafe {
           77┆     libc::signal(sig, libc::SIG_DFL);
           78┆     libc::raise(sig);
           79┆ }
            ⋮┆----------------------------------------
           89┆ if unsafe { libc::tcgetattr(libc::STDIN_FILENO, cooked.as_mut_ptr()) } == 0 {
            ⋮┆----------------------------------------
           91┆ let _ = COOKED.set(unsafe { cooked.assume_init() });
            ⋮┆----------------------------------------
           95┆ unsafe { libc::signal(sig, restore_and_reraise as *const () as libc::sighandler_t) }
            ⋮┆----------------------------------------
          104┆ unsafe {
          105┆     libc::signal(*sig, previous);
          106┆ }
            ⋮┆----------------------------------------
          113┆ unsafe {
          114┆     libc::signal(libc::SIGINT, libc::SIG_DFL);
          115┆     libc::kill(0, libc::SIGINT);
          116┆     libc::raise(libc::SIGINT);
          117┆ }
                           
    src/core/file_access.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          204┆ unsafe {
          205┆     libc::access(path.as_ptr(), libc::R_OK) == 0
          206┆ }
            ⋮┆----------------------------------------
          249┆ let size = unsafe {
          250┆     libc::getxattr(path.as_ptr(), ACCESS_ACL.as_ptr(), std::ptr::null_mut(), 0)
          251┆ };
            ⋮┆----------------------------------------
          262┆ let read = unsafe {
          263┆     libc::getxattr(
          264┆         path.as_ptr(),
          265┆         ACCESS_ACL.as_ptr(),
          266┆         acl.as_mut_ptr().cast(),
          267┆         acl.len(),
          268┆     )
          269┆ };
            ⋮┆----------------------------------------
          303┆ let size = unsafe {
          304┆     libc::fgetxattr(
          305┆         file.as_raw_fd(),
          306┆         ACCESS_ACL.as_ptr(),
          307┆         std::ptr::null_mut(),
          308┆         0,
          309┆     )
          310┆ };
            ⋮┆----------------------------------------
          326┆ let result = unsafe {
          327┆     match acl {
          328┆         Some(acl) => {
          329┆             libc::fsetxattr(fd, ACCESS_ACL.as_ptr(), acl.as_ptr().cast(), acl.len(), 0)
          330┆         }
          331┆         None => libc::fremovexattr(fd, ACCESS_ACL.as_ptr()),
          332┆     }
          333┆ };
            ⋮┆----------------------------------------
          372┆ unsafe {
          373┆     acl_free(self.0);
          374┆ }
            ⋮┆----------------------------------------
          382┆ let acl = unsafe { acl_get_fd_np(file.as_raw_fd(), ACL_TYPE_EXTENDED) };
            ⋮┆----------------------------------------
          400┆ let acl = unsafe { acl_get_file(path.as_ptr(), ACL_TYPE_EXTENDED) };
            ⋮┆----------------------------------------
          424┆ let raw = unsafe { acl_init(0) };
            ⋮┆----------------------------------------
          434┆ let result = unsafe { acl_set_fd_np(file.as_raw_fd(), acl.0, ACL_TYPE_EXTENDED) };
            ⋮┆----------------------------------------
          495┆ unsafe {
          496┆     LocalFree(self.descriptor);
          497┆ }
            ⋮┆----------------------------------------
          514┆ unsafe {
          515┆     if !self.context.is_null() {
          516┆         AuthzFreeContext(self.context);
          517┆     }
          518┆     if !self.manager.is_null() {
          519┆         AuthzFreeResourceManager(self.manager);
          520┆     }
          521┆ }
            ⋮┆----------------------------------------
          535┆ unsafe {
          536┆     if NetUserGetInfo(std::ptr::null(), name.as_ptr(), 23, &mut info) != ERROR_SUCCESS {
          537┆         return None;
          538┆     }
          539┆     let initialized = AuthzInitializeResourceManager(
          540┆         AUTHZ_RM_FLAG_NO_AUDIT,
          541┆         None,
          542┆         None,
          543┆         None,
          544┆         std::ptr::null(),
             [hid 14 additional lines, adjust with --max-lines-per-finding] 
          576┆ let checked = unsafe {
          577┆     AuthzAccessCheck(
          578┆         0,
          579┆         self.context,
          580┆         &request,
          581┆         std::ptr::null_mut(),
          582┆         security.descriptor,
          583┆         std::ptr::null(),
          584┆         0,
          585┆         &mut reply,
             [hid 3 additional lines, adjust with --max-lines-per-finding] 
          624┆ let status = unsafe {
          625┆     GetNamedSecurityInfoW(
          626┆         path.as_ptr(),
          627┆         SE_FILE_OBJECT,
          628┆         OWNER_SECURITY_INFORMATION | DACL_SECURITY_INFORMATION,
          629┆         std::ptr::null_mut(),
          630┆         std::ptr::null_mut(),
          631┆         &mut security.dacl,
          632┆         std::ptr::null_mut(),
          633┆         &mut security.descriptor,
             [hid 2 additional lines, adjust with --max-lines-per-finding] 
          646┆ let read = unsafe {
          647┆     GetSecurityDescriptorControl(security.descriptor, &mut control, &mut revision)
          648┆ };
            ⋮┆----------------------------------------
          707┆ let done = unsafe { SetKernelObjectSecurity(file.as_raw_handle(), info, descriptor) };
            ⋮┆----------------------------------------
          723┆ let done = unsafe {
          724┆     // SE_DACL_AUTO_INHERIT_REQ alone is set or cleared.
          725┆     SetSecurityDescriptorControl(descriptor, SE_DACL_AUTO_INHERIT_REQ, bits)
          726┆ };
            ⋮┆----------------------------------------
          757┆ let (count, bytes) = unsafe {
          758┆     let size = usize::from((*acl).AclSize);
          759┆     (
          760┆         (*acl).AceCount,
          761┆         std::slice::from_raw_parts(acl.cast::<u8>(), size),
          762┆     )
          763┆ };
                            
    src/core/pipeline_cmd.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          518┆ let file = std::env::temp_dir().join(format!("{safe}.md"));
                              
    src/core/proxy_download.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          624┆ let exe = std::env::current_exe().expect("the test executable");
                     
    src/core/shell.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          513┆ let current_exe = std::env::current_exe().expect("resolve current test executable");
                      
    src/core/stream.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          291┆ unsafe {
          292┆     libc::signal(sig, libc::SIG_DFL);
          293┆     libc::raise(sig);
          294┆ }
            ⋮┆----------------------------------------
          298┆ unsafe {
          299┆     libc::kill(pid as libc::pid_t, sig);
          300┆ }
            ⋮┆----------------------------------------
          310┆ unsafe {
          311┆     libc::kill(pid as libc::pid_t, libc::SIGKILL);
          312┆ }
            ⋮┆----------------------------------------
          320┆ unsafe {
          321┆     libc::signal(sig, libc::SIG_DFL);
          322┆     libc::raise(sig);
          323┆ }
            ⋮┆----------------------------------------
          342┆ unsafe {
          343┆     for sig in [libc::SIGINT, libc::SIGTERM] {
          344┆         let previous = libc::signal(sig, relay as *const () as libc::sighandler_t);
          345┆         if previous == libc::SIG_IGN {
          346┆             libc::signal(sig, libc::SIG_IGN);
          347┆         }
          348┆     }
          349┆ }
            ⋮┆----------------------------------------
          369┆ unsafe {
          370┆     for sig in [libc::SIGINT, libc::SIGTERM] {
          371┆         if libc::signal(sig, libc::SIG_DFL) == libc::SIG_IGN {
          372┆             libc::signal(sig, libc::SIG_IGN);
          373┆         }
          374┆     }
          375┆ }
            ⋮┆----------------------------------------
          399┆ unsafe {
          400┆     libc::signal(sig, libc::SIG_DFL);
          401┆     libc::raise(sig);
          402┆ }
                        
    src/core/task_cmd.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          877┆ let exe = std::env::current_exe().expect("the test executable");
                         
    src/core/telemetry.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          1101┆ let exe = match std::env::current_exe() {
                                  
    src/core/test_isolation/mod.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
           31┆ unsafe { libc::umask(self.0) };
            ⋮┆----------------------------------------
           38┆ let _restore = Restore(unsafe { libc::umask(mask as libc::mode_t) });
   
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          177┆ std::env::current_exe()
   
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          815┆ let seen = unsafe { libc::umask(0) };
            ⋮┆----------------------------------------
          817┆ unsafe { libc::umask(seen) };
                                      
    src/core/test_isolation/scratch.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          179┆ unsafe {
          180┆     libc::atexit(remove);
          181┆ }
   
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          349┆ .env("GIT_CEILING_DIRECTORIES", std::env::temp_dir());
                     
    src/core/utils.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          932┆ let cp = unsafe {
          933┆     let console = windows_sys::Win32::System::Console::GetConsoleOutputCP();
          934┆     if console != 0 {
          935┆         console
          936┆     } else {
          937┆         windows_sys::Win32::Globalization::GetACP()
          938┆     }
          939┆ };
                            
    src/core/windows_path.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          121┆ std::fs::copy(std::env::current_exe().unwrap(), &denied).unwrap();
            ⋮┆----------------------------------------
          122┆ std::fs::copy(std::env::current_exe().unwrap(), &usable).unwrap();
            ⋮┆----------------------------------------
          196┆ std::env::current_exe().unwrap(),
                         
    src/hooks/hook_cmd.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          978┆ let Ok(exe) = std::env::current_exe().and_then(std::fs::canonicalize) else {
                         
    src/hooks/init/mod.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          1657┆ let exe = std::env::current_exe().context("resolve the rtk binary path")?;
            ⋮┆----------------------------------------
          2745┆ let exe = std::env::current_exe().ok();
   
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          4077┆ let result = unsafe {
          4078┆     libc::setxattr(
          4079┆         path.as_ptr(),
          4080┆         name.as_ptr(),
          4081┆         acl.as_ptr().cast(),
          4082┆         acl.len(),
          4083┆         0,
          4084┆     )
          4085┆ };
            ⋮┆----------------------------------------
          4098┆ unsafe {
          4099┆     libc::removexattr(path.as_ptr(), ACCESS.as_ptr());
          4100┆ }
                              
    src/hooks/session_start.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          116┆ let exe = std::env::current_exe().context("resolve the rtk binary path")?;
              
    src/lib.rs
     ❱ rust.lang.security.args.args
          ❰❰ Blocking ❱❱
          args should not be used for security operations. From the docs: "The first element is traditionally
          the path of the executable, but it can be set to arbitrary text, and might not even exist. This    
          means this property should not be relied upon for security purposes."                              
          Details: https://sg.run/RADN                                                                       
                                                                                                             
          1902┆ let raw_args: Vec<String> = std::env::args().skip(1).collect();
   
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          2341┆ unsafe {
          2342┆     libc::signal(libc::SIGPIPE, libc::SIG_DFL);
          2343┆ }
   
     ❱ rust.lang.security.args-os.args-os
          ❰❰ Blocking ❱❱
          args_os should not be used for security operations. From the docs: "The first element is         
          traditionally the path of the executable, but it can be set to arbitrary text, and might not even
          exist. This means this property should not be relied upon for security purposes."                
          Details: https://sg.run/G6k6                                                                     
                                                                                                           
          2550┆ let parsed = try_parse_cli_from(std::env::args_os());
   
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
          3946┆ unsafe {
          3947┆     libc::kill(pid as libc::pid_t, libc::SIGTERM);
          3948┆     libc::waitpid(pid as libc::pid_t, std::ptr::null_mut(), 0);
          3949┆ }
            ⋮┆----------------------------------------
          3952┆ unsafe {
          3953┆     libc::signal(sig, libc::SIG_DFL);
          3954┆     libc::raise(sig);
          3955┆ }
            ⋮┆----------------------------------------
          3958┆ unsafe {
          3959┆     libc::signal(
          3960┆         libc::SIGINT,
          3961┆         handle_signal as *const () as libc::sighandler_t,
          3962┆     );
          3963┆     libc::signal(
          3964┆         libc::SIGTERM,
          3965┆         handle_signal as *const () as libc::sighandler_t,
          3966┆     );
          3967┆ }
                    
    src/llm_proxy.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          641┆ if let Ok(exe) = std::env::current_exe()
            ⋮┆----------------------------------------
          786┆ std::env::current_exe()
            ⋮┆----------------------------------------
          1349┆ let expected = std::env::current_exe()
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 106 (106 blocking)
 • Rules run: 343
 • Targets scanned: 662
 • Parsed lines: ~99.9%
 • Scan skipped: 
   ◦ Files larger than  files 1.0 MB: 1
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 343 rules on 662 files: 106 findings.

````

### bandit
````
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.14.9
Run started:2026-12-26 02:15:03.572654+00:00

Test results:
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: ./hooks/hermes/rtk-rewrite/__init__.py:10:0
9	import shutil
10	import subprocess
11	import sys

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./hooks/hermes/rtk-rewrite/__init__.py:62:21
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
   Location: ./hooks/hermes/rtk-rewrite/__init__.py:64:21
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
   Location: ./hooks/hermes/tests/test_rtk_rewrite_plugin.py:6:0
5	import stat
6	import subprocess
7	import sys

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./hooks/hermes/tests/test_rtk_rewrite_plugin.py:374:21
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
   Location: ./hooks/hermes/tests/test_rtk_rewrite_plugin.py:374:21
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
   Location: ./scripts/benchmark-sessions/lib/runner.py:5:0
4	import os
5	import subprocess
6	import tempfile

--------------------------------------------------
>> Issue: [B607:start_process_with_partial_path] Starting a process with a partial executable path
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b607_start_process_with_partial_path.html
   Location: ./scripts/benchmark-sessions/lib/runner.py:28:8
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
   Location: ./scripts/benchmark-sessions/lib/runner.py:28:8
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

### exfil
````
============================================================
  MCP Data Exfiltration Scanner v1.0
============================================================
Scan target: .
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261226_091443.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261226_091443.txt
````

### final
````

### APTS Audit Log
- **Log:** `/tmp/css-scan-20261226T021422Z.jsonl`
- **Tool runs recorded:** 10 (measured: 10, asserted: 0)
- **Standard:** OWASP APTS § Auditability
````
