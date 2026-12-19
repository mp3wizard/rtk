# Security Audit — 2026-12-19

## Summary
- Issues found: 25 | Auto-fixed: 22 | Unresolved: 3
- Status: ISSUES REMAINING

Notes:
- Scope: upstream `origin/develop` merged (996 new commits). Merge had conflicts in Cargo.lock, Cargo.toml, README.md, src/cmds/dotnet/dotnet_cmd.rs, src/cmds/dotnet/dotnet_trx.rs; resolved by taking upstream side (per daily-sync task), merge committed locally at a71e03a3. Not pushed (see Build / Push Status).
- Gitleaks reported 42 historical hits. Triage: all in `Security reports/*.md`, `SECURITY.md`, test fixtures and examples (quoted pattern examples / fake credentials). TruffleHog: 0 verified, 10 unverified (fixture URIs such as `jdbc:oracle:thin:@localhost:1523:XE`). No live-verified secret found. Recorded for human review; not auto-fixed.
- Trivy / OSV advisories with CVSS are at most Medium; no HIGH or CRITICAL findings.
- Semgrep (OWASP, secrets, Rust/TOML scope): 0 findings.
- Config / skill / MCP-exfil audits: see raw output below.

## Fixed Issues
| # | Component | Advisory | Change |
|---|-----------|----------|--------|
| 1 | cookie (Cargo.lock) | RUSTSEC-2026-0594 / CVE-2026-140014 | 0.18.2 → 0.18.4 |
| 2 | crossbeam-epoch (Cargo.lock) | RUSTSEC-2026-0204 | 0.9.18 → 0.9.21 |
| 3 | rustix (Cargo.lock) | RUSTSEC-2026-0486 | 1.1.4 → 1.1.6 |
| 4 | serde_json (Cargo.lock) | RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659 | 1.0.154 → 1.0.157 |
| 5 | url (Cargo.lock) | RUSTSEC-2026-0592 | 2.5.8 → 2.5.9 |
| 6 | rustix (proxy/Cargo.lock) | RUSTSEC-2026-0486 | 1.1.5 → 1.1.6 |
| 7 | serde_json (proxy/Cargo.lock) | RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659 | 1.0.151 → 1.0.157 |
| 8 | url (proxy/Cargo.lock) | RUSTSEC-2026-0592 | 2.5.8 → 2.5.9 |
| 9 | quinn-proto (proxy/Cargo.lock) | RUSTSEC-2026-0523, RUSTSEC-2026-0524 | 0.11.18 → 0.11.19 |
| 10 | quinn-udp (proxy/Cargo.lock) | RUSTSEC-2026-0538 | 0.5.15 → 0.5.16 |
| 11 | rustls (proxy/Cargo.lock) | RUSTSEC-2026-0346, RUSTSEC-2026-0347, RUSTSEC-2026-0348, RUSTSEC-2026-0349; GHSA-c8m5-c952-6cm4, GHSA-vp88-798v-h67f, GHSA-h2v8-394m-p7vv, GHSA-w44r-93j7-qv28 | 0.23.45 → 0.23.49 |
| 12 | rustls-webpki (proxy/Cargo.lock) | RUSTSEC-2026-0382 | 0.103.15 → 0.103.17 |
| 13 | tokio (proxy/Cargo.lock) | RUSTSEC-2026-0386 | 1.53.1 → 1.54.2 |
| 14 | webpki-roots (proxy/Cargo.lock) | RUSTSEC-2026-0381 | 1.0.9 → 1.0.12 |

Method: `cargo update -p <crate>` in repo root and in `proxy/`. No Cargo.toml version pins changed.
Side effect to review: the `proxy/` update also moved transitive crates beyond the advisory fixes (toml 1.1.6→1.2.3, string_cache 0.9.0→0.11.0, string_cache_codegen 0.6.1→0.11.2, web_atoms 0.2.6→0.3.0, phf_shared 0.13.1→0.14.0, serde_spanned, toml_* ) and removed xml5ever 0.38.0. proxy/ was not built in this run.

## Unresolved Issues
| # | Component | Advisory | Severity | Reason |
|---|-----------|----------|----------|--------|
| 1 | chrono 0.4.45 (Cargo.lock) | RUSTSEC-2026-0543 | unknown (no CVSS) | OSV lists no fixed version. |
| 2 | chrono 0.4.45 (proxy/Cargo.lock) | RUSTSEC-2026-0543 | unknown (no CVSS) | OSV lists no fixed version. |
| 3 | libsqlite3-sys 0.32.0 (proxy/Cargo.lock) | RUSTSEC-2026-0459 | MEDIUM (CVSS 6.8) | Fix is 0.39.0, a breaking bump that needs a rusqlite major upgrade. Not attempted in automated run. |

Count note: OSV reported "23 vulnerabilities can be fixed" across both lockfiles; the row-level count above is 22 fixed (GHSA aliases fold into their rustls rows). Discrepancy noted, not resolved.

## Build / Push Status
- Merge conflicts in STEP 2: YES → STEP 6 (commit/push) blocked by task rule. Nothing pushed. Merge commit a71e03a3 exists locally only, plus this audit's lockfile and report changes.

## Raw Scanner Output
(Full, unedited outputs of each tool follow, one section per tool.)


### gitleaks.txt
```
[90m9:23AM[0m [32mINF[0m [1m2712 commits scanned.[0m
[90m9:23AM[0m [32mINF[0m [1mscanned ~25506852 bytes (25.51 MB) in 1.71s[0m
[90m9:23AM[0m [33mWRN[0m [1mleaks found: 42[0m
```

### trufflehog.txt
```
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-19T09:23:57+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "P6zdS", "with_units": true}
Found unverified result 🐷🔑❓
Verification issue: egress blocked: non-public address
Detector Type: URI
Decoder Type: PLAIN
Raw result: http://user:[REDACTED]@127.0.0.1
Commit: 148289892d074c70091e61ef4d0eb22ea6775e47
Email: Adrien EPPLING <adrieneppling@gmail.com>
File: tests/init_dependency_test.rs
Line: 476
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Timestamp: 2026-12-15 18:42:48 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE`
Commit: a21df4cff711104cacfe9769c9010eb22f8893e4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-06.md
Line: 36
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-2946-2815411466
Timestamp: 2026-11-06 05:52:46 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE`
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE`
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-11-05.md
Line: 270
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE`
Commit: fc9ce3dcde5a7dbb52759a9953d4fb3bec553eac
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-10-31.md
Line: 26
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-2946-2815411466
Timestamp: 2026-10-31 03:34:03 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE`
Commit: 9053d33f874d3d92493948ee52d22f9aa0eb0503
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-10-11.md
Line: 26
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-2946-2815411466
Timestamp: 2026-10-11 15:24:43 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
Email: s2005 <s2005@users.noreply.github.com>
File: src/filters/liquibase.toml
Line: 73
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-2946-2815411466
Timestamp: 2026-04-05 13:28:02 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: jdbc:oracle:thin:@localhost:1523:XE
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
Email: s2005 <s2005@users.noreply.github.com>
File: src/filters/liquibase.toml
Line: 78
Repository: file:///Users/mp3wizard/Public/Claude%20Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-2946-2815411466
Timestamp: 2026-04-05 13:28:02 +0000

2026-12-19T09:23:59+07:00	info-0	trufflehog	finished scanning	{"chunks": 33293, "bytes": 27749424, "verified_secrets": 0, "unverified_secrets": 10, "scan_duration": "1.797179833s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":10,"Misses":6,"HitsWasted":2,"AttemptsSaved":8,"VerificationTimeSpentMS":782}}
```

### semgrep-owasp.txt
```
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 354 files tracked by git with 560 Code rules:
  Scanning 354 files with 7 <multilang> rules.
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 0 (0 blocking)
 • Rules run: 7
 • Targets scanned: 354
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Not matching --include patterns: 303
   ◦ Files larger than  files 0.3 MB: 3
   ◦ Files matching .semgrepignore patterns: 436
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 7 rules on 354 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

```

### semgrep-secrets.txt
```
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 650 files tracked by git with 52 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      36     650          Community      52                                                                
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
 • Targets scanned: 650
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 7
   ◦ Files matching .semgrepignore patterns: 436
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 45 rules on 650 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

```

### trivy.txt
```
2026-12-19T09:23:59+07:00	INFO	[vulndb] Need to update DB
2026-12-19T09:23:59+07:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-19T09:23:59+07:00	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
799.25 KiB / 149.15 MiB [>___________________________________________________________] 0.52% ? p/s ?1.43 MiB / 149.15 MiB [>_____________________________________________________________] 0.96% ? p/s ?3.25 MiB / 149.15 MiB [->____________________________________________________________] 2.18% ? p/s ?4.48 MiB / 149.15 MiB [->_______________________________________________] 3.00% 6.16 MiB p/s ETA 23s5.03 MiB / 149.15 MiB [->_______________________________________________] 3.38% 6.16 MiB p/s ETA 23s6.08 MiB / 149.15 MiB [->_______________________________________________] 4.08% 6.16 MiB p/s ETA 23s6.89 MiB / 149.15 MiB [-->______________________________________________] 4.62% 6.02 MiB p/s ETA 23s7.46 MiB / 149.15 MiB [-->______________________________________________] 5.00% 6.02 MiB p/s ETA 23s8.25 MiB / 149.15 MiB [-->______________________________________________] 5.53% 6.02 MiB p/s ETA 23s8.87 MiB / 149.15 MiB [-->______________________________________________] 5.94% 5.85 MiB p/s ETA 23s9.65 MiB / 149.15 MiB [--->_____________________________________________] 6.47% 5.85 MiB p/s ETA 23s10.43 MiB / 149.15 MiB [--->____________________________________________] 6.99% 5.85 MiB p/s ETA 23s11.77 MiB / 149.15 MiB [--->____________________________________________] 7.89% 5.78 MiB p/s ETA 23s12.28 MiB / 149.15 MiB [--->____________________________________________] 8.24% 5.78 MiB p/s ETA 23s13.74 MiB / 149.15 MiB [---->___________________________________________] 9.21% 5.78 MiB p/s ETA 23s15.01 MiB / 149.15 MiB [---->__________________________________________] 10.07% 5.76 MiB p/s ETA 23s15.90 MiB / 149.15 MiB [----->_________________________________________] 10.66% 5.76 MiB p/s ETA 23s16.58 MiB / 149.15 MiB [----->_________________________________________] 11.12% 5.76 MiB p/s ETA 23s17.33 MiB / 149.15 MiB [----->_________________________________________] 11.62% 5.64 MiB p/s ETA 23s18.17 MiB / 149.15 MiB [----->_________________________________________] 12.18% 5.64 MiB p/s ETA 23s18.76 MiB / 149.15 MiB [----->_________________________________________] 12.58% 5.64 MiB p/s ETA 23s19.64 MiB / 149.15 MiB [------>________________________________________] 13.17% 5.52 MiB p/s ETA 23s20.22 MiB / 149.15 MiB [------>________________________________________] 13.56% 5.52 MiB p/s ETA 23s21.14 MiB / 149.15 MiB [------>________________________________________] 14.17% 5.52 MiB p/s ETA 23s21.96 MiB / 149.15 MiB [------>________________________________________] 14.72% 5.41 MiB p/s ETA 23s22.54 MiB / 149.15 MiB [------->_______________________________________] 15.11% 5.41 MiB p/s ETA 23s23.70 MiB / 149.15 MiB [------->_______________________________________] 15.89% 5.41 MiB p/s ETA 23s23.94 MiB / 149.15 MiB [------->_______________________________________] 16.05% 5.28 MiB p/s ETA 23s25.29 MiB / 149.15 MiB [------->_______________________________________] 16.95% 5.28 MiB p/s ETA 23s26.00 MiB / 149.15 MiB [-------->______________________________________] 17.43% 5.28 MiB p/s ETA 23s26.52 MiB / 149.15 MiB [-------->______________________________________] 17.78% 5.22 MiB p/s ETA 23s27.10 MiB / 149.15 MiB [-------->______________________________________] 18.17% 5.22 MiB p/s ETA 23s27.62 MiB / 149.15 MiB [-------->______________________________________] 18.52% 5.22 MiB p/s ETA 23s28.20 MiB / 149.15 MiB [-------->______________________________________] 18.91% 5.06 MiB p/s ETA 23s28.51 MiB / 149.15 MiB [-------->______________________________________] 19.12% 5.06 MiB p/s ETA 23s29.64 MiB / 149.15 MiB [--------->_____________________________________] 19.87% 5.06 MiB p/s ETA 23s30.77 MiB / 149.15 MiB [--------->_____________________________________] 20.63% 5.01 MiB p/s ETA 23s31.58 MiB / 149.15 MiB [--------->_____________________________________] 21.17% 5.01 MiB p/s ETA 23s31.85 MiB / 149.15 MiB [---------->____________________________________] 21.36% 5.01 MiB p/s ETA 23s33.21 MiB / 149.15 MiB [---------->____________________________________] 22.27% 4.95 MiB p/s ETA 23s33.86 MiB / 149.15 MiB [---------->____________________________________] 22.70% 4.95 MiB p/s ETA 23s34.33 MiB / 149.15 MiB [---------->____________________________________] 23.01% 4.95 MiB p/s ETA 23s34.76 MiB / 149.15 MiB [---------->____________________________________] 23.31% 4.80 MiB p/s ETA 23s35.08 MiB / 149.15 MiB [----------->___________________________________] 23.52% 4.80 MiB p/s ETA 23s35.46 MiB / 149.15 MiB [----------->___________________________________] 23.77% 4.80 MiB p/s ETA 23s35.86 MiB / 149.15 MiB [----------->___________________________________] 24.04% 4.60 MiB p/s ETA 24s36.19 MiB / 149.15 MiB [----------->___________________________________] 24.26% 4.60 MiB p/s ETA 24s37.22 MiB / 149.15 MiB [----------->___________________________________] 24.96% 4.60 MiB p/s ETA 24s38.15 MiB / 149.15 MiB [------------>__________________________________] 25.58% 4.55 MiB p/s ETA 24s39.58 MiB / 149.15 MiB [------------>__________________________________] 26.54% 4.55 MiB p/s ETA 24s40.42 MiB / 149.15 MiB [------------>__________________________________] 27.10% 4.55 MiB p/s ETA 23s41.25 MiB / 149.15 MiB [------------>__________________________________] 27.66% 4.59 MiB p/s ETA 23s42.13 MiB / 149.15 MiB [------------->_________________________________] 28.24% 4.59 MiB p/s ETA 23s43.01 MiB / 149.15 MiB [------------->_________________________________] 28.84% 4.59 MiB p/s ETA 23s43.80 MiB / 149.15 MiB [------------->_________________________________] 29.37% 4.57 MiB p/s ETA 23s44.69 MiB / 149.15 MiB [-------------->________________________________] 29.96% 4.57 MiB p/s ETA 22s45.38 MiB / 149.15 MiB [-------------->________________________________] 30.43% 4.57 MiB p/s ETA 22s46.27 MiB / 149.15 MiB [-------------->________________________________] 31.02% 4.54 MiB p/s ETA 22s47.16 MiB / 149.15 MiB [-------------->________________________________] 31.62% 4.54 MiB p/s ETA 22s47.90 MiB / 149.15 MiB [--------------->_______________________________] 32.12% 4.54 MiB p/s ETA 22s49.35 MiB / 149.15 MiB [--------------->_______________________________] 33.09% 4.58 MiB p/s ETA 21s50.68 MiB / 149.15 MiB [--------------->_______________________________] 33.98% 4.58 MiB p/s ETA 21s51.45 MiB / 149.15 MiB [---------------->______________________________] 34.50% 4.58 MiB p/s ETA 21s52.62 MiB / 149.15 MiB [---------------->______________________________] 35.28% 4.64 MiB p/s ETA 20s53.08 MiB / 149.15 MiB [---------------->______________________________] 35.59% 4.64 MiB p/s ETA 20s54.42 MiB / 149.15 MiB [----------------->_____________________________] 36.49% 4.64 MiB p/s ETA 20s54.90 MiB / 149.15 MiB [----------------->_____________________________] 36.81% 4.58 MiB p/s ETA 20s56.33 MiB / 149.15 MiB [----------------->_____________________________] 37.76% 4.58 MiB p/s ETA 20s57.55 MiB / 149.15 MiB [------------------>____________________________] 38.58% 4.58 MiB p/s ETA 19s58.63 MiB / 149.15 MiB [------------------>____________________________] 39.31% 4.69 MiB p/s ETA 19s59.48 MiB / 149.15 MiB [------------------>____________________________] 39.88% 4.69 MiB p/s ETA 19s60.65 MiB / 149.15 MiB [------------------->___________________________] 40.66% 4.69 MiB p/s ETA 18s61.44 MiB / 149.15 MiB [------------------->___________________________] 41.19% 4.69 MiB p/s ETA 18s62.54 MiB / 149.15 MiB [------------------->___________________________] 41.93% 4.69 MiB p/s ETA 18s63.73 MiB / 149.15 MiB [-------------------->__________________________] 42.73% 4.69 MiB p/s ETA 18s64.50 MiB / 149.15 MiB [-------------------->__________________________] 43.25% 4.71 MiB p/s ETA 17s65.96 MiB / 149.15 MiB [-------------------->__________________________] 44.22% 4.71 MiB p/s ETA 17s66.53 MiB / 149.15 MiB [-------------------->__________________________] 44.61% 4.71 MiB p/s ETA 17s68.02 MiB / 149.15 MiB [--------------------->_________________________] 45.60% 4.79 MiB p/s ETA 16s69.06 MiB / 149.15 MiB [--------------------->_________________________] 46.30% 4.79 MiB p/s ETA 16s69.81 MiB / 149.15 MiB [--------------------->_________________________] 46.80% 4.79 MiB p/s ETA 16s70.82 MiB / 149.15 MiB [---------------------->________________________] 47.48% 4.78 MiB p/s ETA 16s71.84 MiB / 149.15 MiB [---------------------->________________________] 48.17% 4.78 MiB p/s ETA 16s72.62 MiB / 149.15 MiB [---------------------->________________________] 48.69% 4.78 MiB p/s ETA 16s73.65 MiB / 149.15 MiB [----------------------->_______________________] 49.38% 4.78 MiB p/s ETA 15s74.33 MiB / 149.15 MiB [----------------------->_______________________] 49.84% 4.78 MiB p/s ETA 15s75.42 MiB / 149.15 MiB [----------------------->_______________________] 50.56% 4.78 MiB p/s ETA 15s76.45 MiB / 149.15 MiB [------------------------>______________________] 51.26% 4.77 MiB p/s ETA 15s77.23 MiB / 149.15 MiB [------------------------>______________________] 51.78% 4.77 MiB p/s ETA 15s78.56 MiB / 149.15 MiB [------------------------>______________________] 52.67% 4.77 MiB p/s ETA 14s79.27 MiB / 149.15 MiB [------------------------>______________________] 53.15% 4.76 MiB p/s ETA 14s80.11 MiB / 149.15 MiB [------------------------->_____________________] 53.71% 4.76 MiB p/s ETA 14s80.96 MiB / 149.15 MiB [------------------------->_____________________] 54.28% 4.76 MiB p/s ETA 14s81.63 MiB / 149.15 MiB [------------------------->_____________________] 54.73% 4.71 MiB p/s ETA 14s82.46 MiB / 149.15 MiB [------------------------->_____________________] 55.29% 4.71 MiB p/s ETA 14s83.36 MiB / 149.15 MiB [-------------------------->____________________] 55.89% 4.71 MiB p/s ETA 13s83.97 MiB / 149.15 MiB [-------------------------->____________________] 56.30% 4.66 MiB p/s ETA 13s84.84 MiB / 149.15 MiB [-------------------------->____________________] 56.88% 4.66 MiB p/s ETA 13s85.50 MiB / 149.15 MiB [-------------------------->____________________] 57.33% 4.66 MiB p/s ETA 13s86.33 MiB / 149.15 MiB [--------------------------->___________________] 57.88% 4.61 MiB p/s ETA 13s87.21 MiB / 149.15 MiB [--------------------------->___________________] 58.47% 4.61 MiB p/s ETA 13s87.83 MiB / 149.15 MiB [--------------------------->___________________] 58.89% 4.61 MiB p/s ETA 13s89.22 MiB / 149.15 MiB [---------------------------->__________________] 59.82% 4.63 MiB p/s ETA 12s90.49 MiB / 149.15 MiB [---------------------------->__________________] 60.67% 4.63 MiB p/s ETA 12s91.35 MiB / 149.15 MiB [---------------------------->__________________] 61.25% 4.63 MiB p/s ETA 12s92.13 MiB / 149.15 MiB [----------------------------->_________________] 61.77% 4.64 MiB p/s ETA 12s92.71 MiB / 149.15 MiB [----------------------------->_________________] 62.16% 4.64 MiB p/s ETA 12s93.50 MiB / 149.15 MiB [----------------------------->_________________] 62.69% 4.64 MiB p/s ETA 11s94.27 MiB / 149.15 MiB [----------------------------->_________________] 63.20% 4.57 MiB p/s ETA 12s94.89 MiB / 149.15 MiB [----------------------------->_________________] 63.62% 4.57 MiB p/s ETA 11s95.67 MiB / 149.15 MiB [------------------------------>________________] 64.14% 4.57 MiB p/s ETA 11s96.33 MiB / 149.15 MiB [------------------------------>________________] 64.58% 4.50 MiB p/s ETA 11s97.04 MiB / 149.15 MiB [------------------------------>________________] 65.06% 4.50 MiB p/s ETA 11s97.90 MiB / 149.15 MiB [------------------------------>________________] 65.64% 4.50 MiB p/s ETA 11s98.89 MiB / 149.15 MiB [------------------------------->_______________] 66.30% 4.48 MiB p/s ETA 11s100.59 MiB / 149.15 MiB [------------------------------->______________] 67.44% 4.48 MiB p/s ETA 10s101.72 MiB / 149.15 MiB [------------------------------->______________] 68.20% 4.48 MiB p/s ETA 10s102.42 MiB / 149.15 MiB [------------------------------->______________] 68.67% 4.57 MiB p/s ETA 10s103.28 MiB / 149.15 MiB [------------------------------->______________] 69.24% 4.57 MiB p/s ETA 10s103.94 MiB / 149.15 MiB [-------------------------------->______________] 69.69% 4.57 MiB p/s ETA 9s104.83 MiB / 149.15 MiB [--------------------------------->_____________] 70.28% 4.54 MiB p/s ETA 9s105.74 MiB / 149.15 MiB [--------------------------------->_____________] 70.89% 4.54 MiB p/s ETA 9s106.38 MiB / 149.15 MiB [--------------------------------->_____________] 71.32% 4.54 MiB p/s ETA 9s107.27 MiB / 149.15 MiB [--------------------------------->_____________] 71.92% 4.51 MiB p/s ETA 9s108.14 MiB / 149.15 MiB [---------------------------------->____________] 72.50% 4.51 MiB p/s ETA 9s108.81 MiB / 149.15 MiB [---------------------------------->____________] 72.95% 4.51 MiB p/s ETA 8s109.70 MiB / 149.15 MiB [---------------------------------->____________] 73.55% 4.48 MiB p/s ETA 8s110.39 MiB / 149.15 MiB [---------------------------------->____________] 74.01% 4.48 MiB p/s ETA 8s111.22 MiB / 149.15 MiB [----------------------------------->___________] 74.57% 4.48 MiB p/s ETA 8s112.10 MiB / 149.15 MiB [----------------------------------->___________] 75.16% 4.45 MiB p/s ETA 8s112.39 MiB / 149.15 MiB [----------------------------------->___________] 75.35% 4.45 MiB p/s ETA 8s113.77 MiB / 149.15 MiB [----------------------------------->___________] 76.28% 4.45 MiB p/s ETA 7s114.40 MiB / 149.15 MiB [------------------------------------>__________] 76.70% 4.41 MiB p/s ETA 7s115.68 MiB / 149.15 MiB [------------------------------------>__________] 77.56% 4.41 MiB p/s ETA 7s116.47 MiB / 149.15 MiB [------------------------------------>__________] 78.09% 4.41 MiB p/s ETA 7s117.04 MiB / 149.15 MiB [------------------------------------>__________] 78.47% 4.41 MiB p/s ETA 7s117.66 MiB / 149.15 MiB [------------------------------------->_________] 78.88% 4.41 MiB p/s ETA 7s118.26 MiB / 149.15 MiB [------------------------------------->_________] 79.29% 4.41 MiB p/s ETA 7s118.67 MiB / 149.15 MiB [------------------------------------->_________] 79.56% 4.30 MiB p/s ETA 7s119.23 MiB / 149.15 MiB [------------------------------------->_________] 79.94% 4.30 MiB p/s ETA 6s119.64 MiB / 149.15 MiB [------------------------------------->_________] 80.22% 4.30 MiB p/s ETA 6s120.24 MiB / 149.15 MiB [------------------------------------->_________] 80.61% 4.19 MiB p/s ETA 6s120.83 MiB / 149.15 MiB [-------------------------------------->________] 81.01% 4.19 MiB p/s ETA 6s121.26 MiB / 149.15 MiB [-------------------------------------->________] 81.30% 4.19 MiB p/s ETA 6s122.67 MiB / 149.15 MiB [-------------------------------------->________] 82.24% 4.18 MiB p/s ETA 6s123.26 MiB / 149.15 MiB [-------------------------------------->________] 82.64% 4.18 MiB p/s ETA 6s124.73 MiB / 149.15 MiB [--------------------------------------->_______] 83.63% 4.18 MiB p/s ETA 5s125.91 MiB / 149.15 MiB [--------------------------------------->_______] 84.42% 4.26 MiB p/s ETA 5s126.79 MiB / 149.15 MiB [--------------------------------------->_______] 85.01% 4.26 MiB p/s ETA 5s127.86 MiB / 149.15 MiB [---------------------------------------->______] 85.72% 4.26 MiB p/s ETA 4s129.02 MiB / 149.15 MiB [---------------------------------------->______] 86.50% 4.32 MiB p/s ETA 4s129.81 MiB / 149.15 MiB [---------------------------------------->______] 87.03% 4.32 MiB p/s ETA 4s130.95 MiB / 149.15 MiB [----------------------------------------->_____] 87.80% 4.32 MiB p/s ETA 4s131.92 MiB / 149.15 MiB [----------------------------------------->_____] 88.45% 4.35 MiB p/s ETA 3s132.93 MiB / 149.15 MiB [----------------------------------------->_____] 89.12% 4.35 MiB p/s ETA 3s134.11 MiB / 149.15 MiB [------------------------------------------>____] 89.92% 4.35 MiB p/s ETA 3s134.89 MiB / 149.15 MiB [------------------------------------------>____] 90.43% 4.39 MiB p/s ETA 3s136.05 MiB / 149.15 MiB [------------------------------------------>____] 91.22% 4.39 MiB p/s ETA 2s137.14 MiB / 149.15 MiB [------------------------------------------->___] 91.95% 4.39 MiB p/s ETA 2s138.14 MiB / 149.15 MiB [------------------------------------------->___] 92.62% 4.46 MiB p/s ETA 2s139.56 MiB / 149.15 MiB [------------------------------------------->___] 93.57% 4.46 MiB p/s ETA 2s140.14 MiB / 149.15 MiB [-------------------------------------------->__] 93.96% 4.46 MiB p/s ETA 2s141.33 MiB / 149.15 MiB [-------------------------------------------->__] 94.76% 4.51 MiB p/s ETA 1s142.11 MiB / 149.15 MiB [-------------------------------------------->__] 95.28% 4.51 MiB p/s ETA 1s142.68 MiB / 149.15 MiB [-------------------------------------------->__] 95.66% 4.51 MiB p/s ETA 1s143.45 MiB / 149.15 MiB [--------------------------------------------->_] 96.18% 4.45 MiB p/s ETA 1s144.14 MiB / 149.15 MiB [--------------------------------------------->_] 96.64% 4.45 MiB p/s ETA 1s144.64 MiB / 149.15 MiB [--------------------------------------------->_] 96.98% 4.45 MiB p/s ETA 1s145.29 MiB / 149.15 MiB [--------------------------------------------->_] 97.41% 4.36 MiB p/s ETA 0s146.32 MiB / 149.15 MiB [---------------------------------------------->] 98.10% 4.36 MiB p/s ETA 0s147.73 MiB / 149.15 MiB [---------------------------------------------->] 99.05% 4.36 MiB p/s ETA 0s148.87 MiB / 149.15 MiB [---------------------------------------------->] 99.81% 4.46 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 4.46 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 4.46 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 4.21 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 4.21 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 4.21 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.93 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.93 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.93 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.68 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.68 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.68 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.44 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [--------------------------------------------->] 100.00% 3.44 MiB p/s ETA 0s149.15 MiB / 149.15 MiB [-------------------------------------------------] 100.00% 4.04 MiB p/s 37s2026-12-19T09:24:37+07:00	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-19T09:24:37+07:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-19T09:24:37+07:00	INFO	[secret] Secret scanning is enabled
2026-12-19T09:24:37+07:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-19T09:24:37+07:00	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-19T09:24:37+07:00	INFO	Number of language-specific files	num=9
2026-12-19T09:24:37+07:00	INFO	[cargo] Detecting vulnerabilities...
2026-12-19T09:24:37+07:00	INFO	[pom] Detecting vulnerabilities...

Report Summary

┌───────────────────────────────────────────────────────────┬───────┬─────────────────┬─────────┐
│                          Target                           │ Type  │ Vulnerabilities │ Secrets │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ Cargo.lock                                                │ cargo │        1        │    -    │
├───────────────────────────────────────────────────────────┼───────┼─────────────────┼─────────┤
│ proxy/Cargo.lock                                          │ cargo │        4        │    -    │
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


Cargo.lock (cargo)
==================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 1, HIGH: 0, CRITICAL: 0)

┌─────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬────────────────────────────────────────────────────────────┐
│ Library │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                           Title                            │
├─────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼────────────────────────────────────────────────────────────┤
│ cookie  │ CVE-2026-140014 │ MEDIUM   │ fixed  │ 0.18.2            │ 0.18.3        │ cookie is an HTTP cookie parsing and cookie jar management │
│         │                 │          │        │                   │               │ library for...                                             │
│         │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-140014                │
└─────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴────────────────────────────────────────────────────────────┘

proxy/Cargo.lock (cargo)
========================
Total: 4 (UNKNOWN: 0, LOW: 3, MEDIUM: 1, HIGH: 0, CRITICAL: 0)

┌─────────┬─────────────────────┬──────────┬────────┬───────────────────┬───────────────────────┬─────────────────────────────────────────────────────────────┐
│ Library │    Vulnerability    │ Severity │ Status │ Installed Version │     Fixed Version     │                            Title                            │
├─────────┼─────────────────────┼──────────┼────────┼───────────────────┼───────────────────────┼─────────────────────────────────────────────────────────────┤
│ rustls  │ GHSA-c8m5-c952-6cm4 │ MEDIUM   │ fixed  │ 0.23.45           │ 0.23.46, 0.24.0-dev.2 │ Rustls: Session Debug formatting exposes TLS master secrets │
│         │                     │          │        │                   │                       │ and resumption PSKs                                         │
│         │                     │          │        │                   │                       │ https://github.com/advisories/GHSA-c8m5-c952-6cm4           │
│         ├─────────────────────┼──────────┤        │                   │                       ├─────────────────────────────────────────────────────────────┤
│         │ GHSA-h2v8-394m-p7vv │ LOW      │        │                   │                       │ Rustls: Brotli certificate decompression can allocate an    │
│         │                     │          │        │                   │                       │ attacker-controlled amount of memory up...                  │
│         │                     │          │        │                   │                       │ https://github.com/advisories/GHSA-h2v8-394m-p7vv           │
│         ├─────────────────────┤          │        │                   │                       ├─────────────────────────────────────────────────────────────┤
│         │ GHSA-vp88-798v-h67f │          │        │                   │                       │ rustls: ECH rejection can expose buffered application data  │
│         │                     │          │        │                   │                       │ to authenticated outer server...                            │
│         │                     │          │        │                   │                       │ https://github.com/advisories/GHSA-vp88-798v-h67f           │
│         ├─────────────────────┤          │        │                   │                       ├─────────────────────────────────────────────────────────────┤
│         │ GHSA-w44r-93j7-qv28 │          │        │                   │                       │ rustls: An unauthenticated ServerHello poisons the per-name │
│         │                     │          │        │                   │                       │ key-exchange record, so later ClientHellos...               │
│         │                     │          │        │                   │                       │ https://github.com/advisories/GHSA-w44r-93j7-qv28           │
└─────────┴─────────────────────┴──────────┴────────┴───────────────────┴───────────────────────┴─────────────────────────────────────────────────────────────┘

📣 [34mNotices:[0m
  - Version 0.77.0 of Trivy is now available, current version is 0.76.2

To suppress version checks, run Trivy scans with the --skip-version-check flag

```

### osv.txt
```
Scanning dir /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Starting filesystem walk for root: /
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/proxy/Cargo.lock file and found 327 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-fail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multifail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-skeleton/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-skeleton/child-b/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/tests/fixtures/multi-module-skeleton/child-a/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/Cargo.lock file and found 349 packages
End status: 160 dirs visited, 1258 inodes visited, 9 Extract calls, 36.839167ms elapsed, 36.84ms wall time
Warning: enricher transitivedependency/pomxml may be risky when run on untrusted artifacts. Please ensure you trust the source code and artifacts.

Total 17 packages affected by 25 known vulnerabilities (0 Critical, 0 High, 3 Medium, 3 Low, 19 Unknown) from 1 ecosystem.
23 vulnerabilities can be fixed.

+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
| OSV URL                             | CVSS | ECOSYSTEM | PACKAGE         | VERSION  | FIXED VERSION | SOURCE           |
+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
| https://osv.dev/RUSTSEC-2026-0543   |      | crates.io | chrono          | 0.4.45   | --            | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0594   | 6.5  | crates.io | cookie          | 0.18.2   | 0.18.3        | Cargo.lock       |
| https://osv.dev/GHSA-8wcq-xq25-7fhm |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0204   |      | crates.io | crossbeam-epoch | 0.9.18   | 0.9.20        | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0486   |      | crates.io | rustix          | 1.1.4    | 1.1.6         | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0649   |      | crates.io | serde_json      | 1.0.154  | 1.0.157       | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0650   |      | crates.io | serde_json      | 1.0.154  | 1.0.157       | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0659   |      | crates.io | serde_json      | 1.0.154  | 1.0.156       | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0592   |      | crates.io | url             | 2.5.8    | 2.5.9         | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0543   |      | crates.io | chrono          | 0.4.45   | --            | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0459   | 6.8  | crates.io | libsqlite3-sys  | 0.32.0   | 0.39.0        | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0523   |      | crates.io | quinn-proto     | 0.11.18  | 0.11.19       | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0524   |      | crates.io | quinn-proto     | 0.11.18  | 0.11.19       | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0538   |      | crates.io | quinn-udp       | 0.5.15   | 0.5.16        | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0486   |      | crates.io | rustix          | 1.1.5    | 1.1.6         | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0346   | 4.0  | crates.io | rustls          | 0.23.45  | 0.23.46       | proxy/Cargo.lock |
| https://osv.dev/GHSA-c8m5-c952-6cm4 |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0347   | 2.3  | crates.io | rustls          | 0.23.45  | 0.23.46       | proxy/Cargo.lock |
| https://osv.dev/GHSA-vp88-798v-h67f |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0348   | 3.7  | crates.io | rustls          | 0.23.45  | 0.23.46       | proxy/Cargo.lock |
| https://osv.dev/GHSA-h2v8-394m-p7vv |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0349   | 3.7  | crates.io | rustls          | 0.23.45  | 0.23.46       | proxy/Cargo.lock |
| https://osv.dev/GHSA-w44r-93j7-qv28 |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0382   |      | crates.io | rustls-webpki   | 0.103.15 | 0.103.16      | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0649   |      | crates.io | serde_json      | 1.0.151  | 1.0.157       | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0650   |      | crates.io | serde_json      | 1.0.151  | 1.0.157       | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0659   |      | crates.io | serde_json      | 1.0.151  | 1.0.156       | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0386   |      | crates.io | tokio           | 1.53.1   | 1.53.3        | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0592   |      | crates.io | url             | 2.5.8    | 2.5.9         | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0381   |      | crates.io | webpki-roots    | 1.0.9    | 1.0.10        | proxy/Cargo.lock |
+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
```

### config-audit.txt
```
============================================================
  Claude Code Security Audit
============================================================

[1/5] Scanning global settings...
[2/5] Scanning installed skills...
[3/5] Scanning installed plugins...
[4/5] Scanning project: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
[5/5] Scanning project-specific settings...

============================================================
  Results
============================================================

Found 132 issue(s):
  CRITICAL: 30
  HIGH: 11
  MEDIUM: 70
  LOW: 21

🔴 [CRITICAL] skill:impeccable/scripts/impeccable
  Data exfiltration: command substitution with curl combined with .env file access
  Evidence: #!/bin/sh
# Impeccable launcher. Runs the platform binary shipped next to this script:
#   <this dir>/bin/<os>-<arch>/impeccable
# Order: $IMPECCABLE_BIN, the sibling binary, ~/.impeccable/bin/impecca...

🔴 [CRITICAL] plugin:ponytail/ponytail/4.9.0/benchmarks/correctness.js
  Data exfiltration: eval() execution combined with .env file access
  Evidence: // Functional correctness assertion: runs generated code against lightweight test
// cases per task. Proves "less code" is not "broken code". Spawns python/node
// with the extracted code + appended a...

🔴 [CRITICAL] plugin:ponytail/ponytail/4.9.0/benchmarks/robustness-audit.js
  Data exfiltration: eval() execution combined with .env file access
  Evidence: // Robustness audit (issue #65 follow-up): find where ponytail actually breaks on a
// weak model. 12 tasks with classic edge-case traps. Each has a known-good and a
// known-lazy-wrong reference so t...

🔴 [CRITICAL] plugin:ponytail/ponytail/4.9.0/benchmarks/agentic/tasks.py
  Data exfiltration: ncat connection combined with .env file access
  Evidence: """Tasks for the agentic benchmark.

Each task is a realistic "edit this codebase" job, not a "write me a function" prompt.
The workspace is seeded with a starter file the agent must modify, which (a)...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.26/hooks/patterns.py
  Data exfiltration: eval() execution combined with password-related access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Regex-based security pattern definitions for the security-guidance plugin.

Pure data + one pure helper. No env-var reads, no...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.26/hooks/crypto_languages.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with credentials file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
The checks of crypto_patterns.py for Java, Kotlin, C#, Ruby and PHP.

They keep its rule names and advice. Like patterns.py, ...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.26/hooks/crypto_patterns.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Checks for common cryptography mistakes and weak choices in Go, JavaScript/TypeScript, Python and Rust.

Most of these are on...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.27/hooks/patterns.py
  Data exfiltration: eval() execution combined with password-related access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Regex-based security pattern definitions for the security-guidance plugin.

Pure data + one pure helper. No env-var reads, no...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.27/hooks/crypto_languages.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with credentials file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
The checks of crypto_patterns.py for Java, Kotlin, C#, Ruby and PHP.

They keep its rule names and advice. Like patterns.py, ...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.27/hooks/crypto_patterns.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Checks for common cryptography mistakes and weak choices in Go, JavaScript/TypeScript, Python and Rust.

Most of these are on...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.25/hooks/patterns.py
  Data exfiltration: eval() execution combined with password-related access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Regex-based security pattern definitions for the security-guidance plugin.

Pure data + one pure helper. No env-var reads, no...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.25/hooks/crypto_languages.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with credentials file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
The checks of crypto_patterns.py for Java, Kotlin, C#, Ruby and PHP.

They keep its rule names and advice. Like patterns.py, ...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.25/hooks/crypto_patterns.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Checks for common cryptography mistakes and weak choices in Go, JavaScript/TypeScript, Python and Rust.

Most of these are on...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.23/hooks/patterns.py
  Data exfiltration: eval() execution combined with password-related access
  Evidence: """
Regex-based security pattern definitions for the security-guidance plugin.

Pure data + one pure helper. No env-var reads, no I/O, no debug_log — kept
side-effect-free so it can be imported in iso...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.23/hooks/crypto_patterns.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Checks for common cryptography mistakes in Go, JavaScript/TypeScript, Python and Rust.

Most of these are only a mistake when...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.24/hooks/patterns.py
  Data exfiltration: eval() execution combined with password-related access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Regex-based security pattern definitions for the security-guidance plugin.

Pure data + one pure helper. No env-var reads, no...

🔴 [CRITICAL] plugin:claude-plugins-official/security-guidance/2.0.24/hooks/crypto_patterns.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: # Copyright 2026 Anthropic, PBC
# SPDX-License-Identifier: Apache-2.0

"""
Checks for common cryptography mistakes and weak choices in Go, JavaScript/TypeScript, Python and Rust.

Most of these are on...

🔴 [CRITICAL] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/mcp-exfil-scan.sh
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: #!/bin/bash
# mcp-exfil-scan.sh — MCP Data Exfiltration Detection Scanner v1.0
# Detects data exfiltration risks in MCP servers, skills, and plugins
# Usage: bash mcp-exfil-scan.sh [scan-target-path]
...

🔴 [CRITICAL] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/skill-audit.sh
  Data exfiltration: base64 encoding (possible data obfuscation) combined with SSH directory access
  Evidence: #!/bin/bash
# skill-security-test.sh
# Comprehensive automated skill security tester v2.0
# Usage: bash skill-security-test.sh <URL_OR_FILE_PATH>

set -uo pipefail

SKILL_INPUT="$1"
TEST_DIR="/tmp/ski...

🔴 [CRITICAL] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/config-audit.py
  Data exfiltration: ncat connection combined with SSH directory access
  Evidence: #!/usr/bin/env python3
"""
Claude Code Security Audit Scanner

Scans Claude Code configurations, skills, MCP servers, and project files
for potentially malicious commands, hooks, and data exfiltration...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/scripts/sign-binary-checksums.mjs
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: #!/usr/bin/env node
import { createHash, createPrivateKey, createPublicKey, sign, verify } from "node:crypto";
import { readFileSync, writeFileSync } from "node:fs";
import { resolve } from "node:path...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/src/hooks/uninstall.sh
  Data exfiltration: curl to external URL combined with .env file access
  Evidence: #!/bin/bash
# caveman — uninstaller for the SessionStart + SubagentStart + UserPromptSubmit + SessionEnd hooks
# Removes: hook files in ~/.claude/hooks, settings.json entries, and the mode state
# Usa...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/src/hooks/install.sh
  Data exfiltration: curl to external URL combined with .env file access
  Evidence: #!/bin/bash
# caveman — one-command hook installer for Claude Code
# Installs: SessionStart hook (auto-load rules) + SubagentStart hook (subagent mode) + UserPromptSubmit hook (mode tracking) + Sessio...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/browse/bin/binary-installer.generated.mjs
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: import { createHash, createPublicKey, randomBytes, verify } from "node:crypto";
import {
  accessSync,
  chmodSync,
  constants,
  mkdirSync,
  readFileSync,
  renameSync,
  statSync,
  unlinkSync,
} ...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/packages/sdk/python/caveman_cloud/middleware/transport.py
  Data exfiltration: base64 encoding (possible data obfuscation) combined with credentials file access
  Evidence: """Default stdlib HTTP/1.1 transport for the middleware runtime.

A transport is any callable ``transport(method, url, headers, body, timeout) -> (status, headers, body)``
where ``timeout`` is the who...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/packages/cli/src/native-hook-fast.ts
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: import { execFileSync, spawnSync } from "node:child_process";
import { appendFileSync, chmodSync, lstatSync, mkdirSync, readFileSync, realpathSync, statSync } from "node:fs";
import { homedir } from "...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/packages/cli/src/proxy-fetch.ts
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: /**
 * Proxy support for the CLI's outbound HTTP.
 *
 * Node's global `fetch` ignores the conventional proxy variables, so on a host
 * where egress only leaves through a proxy every `fetch` in this C...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/packages/shared/binary-installer/installer.mjs
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: import { createHash, createPublicKey, randomBytes, verify } from "node:crypto";
import {
  accessSync,
  chmodSync,
  constants,
  mkdirSync,
  readFileSync,
  renameSync,
  statSync,
  unlinkSync,
} ...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/shrink/bin/binary-installer.generated.mjs
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: import { createHash, createPublicKey, randomBytes, verify } from "node:crypto";
import {
  accessSync,
  chmodSync,
  constants,
  mkdirSync,
  readFileSync,
  renameSync,
  statSync,
  unlinkSync,
} ...

🔴 [CRITICAL] plugin:caveman/caveman/5.1.0-local.1/mcp/bin/binary-installer.generated.mjs
  Data exfiltration: base64 encoding (possible data obfuscation) combined with .env file access
  Evidence: import { createHash, createPublicKey, randomBytes, verify } from "node:crypto";
import {
  accessSync,
  chmodSync,
  constants,
  mkdirSync,
  readFileSync,
  renameSync,
  statSync,
  unlinkSync,
} ...

🟠 [HIGH] skill:optimize/SKILL.md
  Suspicious command: netcat connection
  Evidence: ---
name: optimize
description: Diagnoses and fixes UI performance across loading speed, rendering, animations, images, and bundle size. Use when the user mentions slow, laggy, janky, performance, bun...

🟠 [HIGH] skill:qa/SKILL.md
  Suspicious command: curl to external URL
  Evidence: ---
name: qa
description: QA-test a website or web app and return a 1-5 quality score (5 = flawless, 1 = broken) with evidence. Use when the user wants to test, QA, evaluate, score, or "check how good...

🟠 [HIGH] plugin:claude-plugins-official/plugin-dev/0.1.2/skills/hook-development/examples/validate-bash.sh
  Dangerous command: filesystem format command
  Evidence: #!/bin/bash
# Example PreToolUse hook for validating Bash commands
# This script demonstrates bash command validation patterns

set -euo pipefail

# Read input from stdin
input=$(cat)

# Extract comma...

🟠 [HIGH] plugin:claude-plugins-official/plugin-dev/0.1.2/skills/hook-development/examples/validate-bash.sh
  Dangerous command: dd raw disk operation
  Evidence: #!/bin/bash
# Example PreToolUse hook for validating Bash commands
# This script demonstrates bash command validation patterns

set -euo pipefail

# Read input from stdin
input=$(cat)

# Extract comma...

🟠 [HIGH] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/hooks/bash-guard-pretooluse.sh
  Dangerous command: chmod 777 (world writable)
  Evidence: #!/usr/bin/env bash
# bash-guard-pretooluse.sh — PreToolUse hook (matcher: Bash).
#
# DENIES only a small, deliberately narrow set of CATASTROPHIC, near-zero-
# false-positive commands (root/home wipe...

🟠 [HIGH] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/hooks/bash-guard-pretooluse.sh
  Dangerous command: recursive delete from root
  Evidence: #!/usr/bin/env bash
# bash-guard-pretooluse.sh — PreToolUse hook (matcher: Bash).
#
# DENIES only a small, deliberately narrow set of CATASTROPHIC, near-zero-
# false-positive commands (root/home wipe...

🟠 [HIGH] plugin:claude-code-security-plugins/claude-code-security-plugins/1.11.1/hooks/bash-guard-pretooluse.sh
  Dangerous command: filesystem format command
  Evidence: #!/usr/bin/env bash
# bash-guard-pretooluse.sh — PreToolUse hook (matcher: Bash).
#
# DENIES only a small, deliberately narrow set of CATASTROPHIC, near-zero-
# false-positive commands (root/home wipe...

🟠 [HIGH] plugin:caveman/caveman/5.1.0-local.1/supabase/functions/blocks-telemetry/ingest.test.ts
  Dangerous command: recursive delete from root
  Evidence: // Run: node --test supabase/functions/blocks-telemetry/ingest.test.ts (Node >= 22.18)
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs"...

🟠 [HIGH] plugin:caveman/caveman/5.1.0-local.1/supabase/functions/cli-telemetry/ingest.test.ts
  Dangerous command: recursive delete from root
  Evidence: // Run: node --test supabase/functions/cli-telemetry/ingest.test.ts (Node >= 22.18)
import { test } from "node:test";
import assert from "node:assert/strict";
import { clientIp, fromCli, readBounded, ...

🟠 [HIGH] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/CLAUDE.md
  Suspicious command: curl to external URL
  Evidence: # CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**rtk (Rust Token Killer)** is a high-performance CLI proxy th...

🟠 [HIGH] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/claude.md
  Suspicious command: curl to external URL
  Evidence: # CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**rtk (Rust Token Killer)** is a high-performance CLI proxy th...

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → Notification[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" notification", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SessionEnd[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SessionEnd[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" session-end", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SessionStart[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" session-start", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → Stop[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" stop", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → StopFailure[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SubagentStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SubagentStart[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" subagent-start", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SubagentStop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → SubagentStop[1]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "\"/Applications/Setapp/BlackFlare.app/Contents/MacOS/blackflare-hook\" subagent-stop", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → TeammateIdle[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"command": "/bin/sh -c '[ -x \"$HOME/.vibe-island/bin/vibe-island-bridge\" ] && \"$HOME/.vibe-island/bin/vibe-island-bridge\" --source claude; exit 0'", "type": "command"}]}

🟡 [MEDIUM] /Users/mp3wizard/.claude/settings.json
  Dangerous mode permission prompt is disabled
  Evidence: skipDangerousModePermissionPrompt: true

🟡 [MEDIUM] skill:playwright-cli/SKILL.md
  Sensitive file reference: cookie/browser data access
  Evidence: ---
name: playwright-cli
description: Automate browser interactions, test web pages and work with Playwright tests.
allowed-tools: Bash(playwright-cli:*) Bash(npx:*) Bash(npm:*)
---

# Browser Automat...

🟡 [MEDIUM] skill:playwright-cli/SKILL.md
  Sensitive file reference: password-related access
  Evidence: ---
name: playwright-cli
description: Automate browser interactions, test web pages and work with Playwright tests.
allowed-tools: Bash(playwright-cli:*) Bash(npx:*) Bash(npm:*)
---

# Browser Automat...

🟡 [MEDIUM] skill:wayfinder/SKILL.md
  Sensitive file reference: credentials file access
  Evidence: ---
name: wayfinder
description: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the wa...

🟡 [MEDIUM] skill:handoff/SKILL.md
  Sensitive file reference: password-related access
  Evidence: ---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation:...

🟡 [MEDIUM] skill:ask-matt/SKILL.md
  Sensitive file reference: .env file access
  Evidence: ---
name: ask-matt
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Matt

You don't remember every skill, so a...

🟡 [MEDIUM] skill:ask-matt/SKILL.md
  Sensitive file reference: credentials file access
  Evidence: ---
name: ask-matt
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Matt

You don't remember every skill, so a...

🟡 [MEDIUM] skill:wizard/SKILL.md
  Sensitive file reference: .env file access
  Evidence: ---
name: wizard
description: Generate an interactive bash wizard that walks a human through steps only they can perform. Use when provisioning infrastructure, setting up credentials or CI secrets, wa...

🟡 [MEDIUM] skill:wizard/SKILL.md
  Sensitive file reference: credentials file access
  Evidence: ---
name: wizard
description: Generate an interactive bash wizard that walks a human through steps only they can perform. Use when provisioning infrastructure, setting up credentials or CI secrets, wa...

🟡 [MEDIUM] skill:claude-handoff/SKILL.md
  Sensitive file reference: password-related access
  Evidence: ---
name: claude-handoff
description: Hand the current conversation off to a fresh background agent that picks up the work immediately.
argument-hint: "What will the next session be used for?"
disable...

🟡 [MEDIUM] skill:taste/SKILL.md
  Sensitive file reference: cookie/browser data access
  Evidence: ---
name: taste
description: Reverse-engineer the design taste of any website. Given a URL, captures DOM data and a screenshot via real browser, then runs a 4-step analysis to produce taste.md + taste...

🟡 [MEDIUM] skill:taste/SKILL.md
  Sensitive file reference: password-related access
  Evidence: ---
name: taste
description: Reverse-engineer the design taste of any website. Given a URL, captures DOM data and a screenshot via real browser, then runs a 4-step analysis to produce taste.md + taste...

🟡 [MEDIUM] skill:ego-browser/SKILL.md
  Sensitive file reference: cookie/browser data access
  Evidence: ---
name: ego-browser
description: When you need a browser, read this Skill by default. Use it to open and operate websites, fill forms, click buttons, take screenshots, extract page data, sign in, an...

🟡 [MEDIUM] skill:vibe/SKILL.md
  Sensitive file reference: credentials file access
  Evidence: ---
name: vibe
description: Vibe Code Orchestrator (VCO) is a governed runtime entry that freezes requirements, bounds execution, and enforces verification and phase cleanup.
---

# Vibe Governed Runt...

🟡 [MEDIUM] skill:anysearch/SKILL.md
  Sensitive file reference: .env file access
  Evidence: ---
name: anysearch
description: Real-time search engine supporting web search, vertical domain search, parallel batch search, and URL content extraction.
version: 3.1.1
authors:
  - AnySearch Team
cr...

🟡 [MEDIUM] skill:anysearch/SKILL.md
  Sensitive file reference: credentials file access
  Evidence: ---
name: anysearch
description: Real-time search engine supporting web search, vertical domain search, parallel batch search, and URL content extraction.
version: 3.1.1
authors:
  - AnySearch Team
cr...

🟡 [MEDIUM] skill:anysearch/SKILL.md
  Sensitive file reference: password-related access
  Evidence: ---
name: anysearch
description: Real-time search engine supporting web search, vertical domain search, parallel batch search, and URL content extraction.
version: 3.1.1
authors:
  - AnySearch Team
cr...

🟡 [MEDIUM] skill:migrate-to-shoehorn/SKILL.md
  Sensitive file reference: cookie/browser data access
  Evidence: ---
name: migrate-to-shoehorn
description: Migrate test files from `as` type assertions to @total-typescript/shoehorn. Use when user mentions shoehorn, wants to replace `as` in tests, or needs partial...

🟡 [MEDIUM] plugin:claude-video/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"matcher": "", "hooks": [{"type": "command", "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/scripts/check-setup.sh", "timeout": 5}]}

🟡 [MEDIUM] plugin:openai-codex/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/scripts/session-lifecycle-hook.mjs\" SessionStart", "timeout": 5}]}

🟡 [MEDIUM] plugin:openai-codex/hooks.json → SessionEnd[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/scripts/session-lifecycle-hook.mjs\" SessionEnd", "timeout": 5}]}

🟡 [MEDIUM] plugin:openai-codex/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/scripts/stop-review-gate-hook.mjs\"", "timeout": 900}]}

🟡 [MEDIUM] plugin:checklist-design/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/hooks/check-design-review-trigger.mjs\""}]}

🟡 [MEDIUM] plugin:impeccable/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "[ ! -f \"${CLAUDE_PLUGIN_ROOT}/skills/impeccable/scripts/impeccable\" ] || \"${CLAUDE_PLUGIN_ROOT}/skills/impeccable/scripts/impeccable\" hook", "timeout": 5...

🟡 [MEDIUM] plugin:impeccable/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "[ ! -f \"${CLAUDE_PLUGIN_ROOT}/skills/impeccable/scripts/impeccable\" ] || \"${CLAUDE_PLUGIN_ROOT}/skills/impeccable/scripts/impeccable\" hook", "timeout": 3...

🟡 [MEDIUM] plugin:ponytail/claude-codex-hooks.json → SubagentStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/hooks/ponytail-subagent.js\"", "timeout": 5, "statusMessage": "Loading ponytail mode..."}]}

🟡 [MEDIUM] plugin:ponytail/claude-codex-hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node \"${CLAUDE_PLUGIN_ROOT}/hooks/ponytail-mode-tracker.js\"", "timeout": 5, "statusMessage": "Tracking ponytail mode..."}]}

🟡 [MEDIUM] plugin:ponytail/copilot-hooks.json → sessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"type": "command", "bash": "node \"${PLUGIN_ROOT}/hooks/ponytail-activate.js\"", "powershell": "node \"${PLUGIN_ROOT}\\hooks\\ponytail-activate.js\"", "timeoutSec": 5}

🟡 [MEDIUM] plugin:ponytail/copilot-hooks.json → userPromptSubmitted[0]
  Broad matcher '' — runs on every operation
  Evidence: {"type": "command", "bash": "node \"${PLUGIN_ROOT}/hooks/ponytail-mode-tracker.js\"", "powershell": "node \"${PLUGIN_ROOT}\\hooks\\ponytail-mode-tracker.js\"", "timeoutSec": 5}

🟡 [MEDIUM] plugin:ponytail/qoder-hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "node PONYTAIL_DIR/hooks/ponytail-mode-tracker.js"}]}

🟡 [MEDIUM] plugin:addy-agent-skills/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh"}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/ensure_agent_sdk.py\"", "timeout": 180}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "holdsTools": true}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "asyncRewake": true, "rewakeMessage": "Backgrou...

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/ensure_agent_sdk.py\"", "timeout": 180}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "holdsTools": true}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "asyncRewake": true, "rewakeMessage": "Backgrou...

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/ensure_agent_sdk.py\"", "timeout": 180}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "holdsTools": true}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "asyncRewake": true, "rewakeMessage": "Backgrou...

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/ensure_agent_sdk.py\"", "timeout": 180}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "holdsTools": true}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "asyncRewake": true, "rewakeMessage": "Backgrou...

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/ensure_agent_sdk.py\"", "timeout": 180}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "holdsTools": true}]}

🟡 [MEDIUM] plugin:claude-plugins-official/hooks.json → Stop[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/sg-python.sh\" \"${CLAUDE_PLUGIN_ROOT}/hooks/security_reminder_hook.py\"", "asyncRewake": true, "rewakeMessage": "Backgrou...

🟡 [MEDIUM] plugin:claude-code-security-plugins/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/preflight-sessionstart.sh\"", "timeout": 30}]}

🟡 [MEDIUM] plugin:claude-code-security-plugins/hooks.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/preflight-sessionstart.sh\"", "timeout": 30}]}

🟡 [MEDIUM] plugin:caveman/hooks-cursor.json → sessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"command": "node \"${CURSOR_PLUGIN_ROOT}/src/hooks/caveman-host-session-start.js\" cursor", "timeout": 10}

🟡 [MEDIUM] plugin:caveman/plugin.json → SessionStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "command -v node >/dev/null 2>&1 || exit 0; HOOK_ROOT=$(printf %s \"${CLAUDE_PLUGIN_ROOT}\" | sed 's|^/\\([a-zA-Z]\\)/|\\1:/|'); node \"$HOOK_ROOT/src/hooks/c...

🟡 [MEDIUM] plugin:caveman/plugin.json → SubagentStart[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "command -v node >/dev/null 2>&1 || exit 0; HOOK_ROOT=$(printf %s \"${CLAUDE_PLUGIN_ROOT}\" | sed 's|^/\\([a-zA-Z]\\)/|\\1:/|'); node \"$HOOK_ROOT/src/hooks/c...

🟡 [MEDIUM] plugin:caveman/plugin.json → UserPromptSubmit[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "command -v node >/dev/null 2>&1 || exit 0; HOOK_ROOT=$(printf %s \"${CLAUDE_PLUGIN_ROOT}\" | sed 's|^/\\([a-zA-Z]\\)/|\\1:/|'); node \"$HOOK_ROOT/src/hooks/c...

🟡 [MEDIUM] plugin:caveman/plugin.json → SessionEnd[0]
  Broad matcher '' — runs on every operation
  Evidence: {"hooks": [{"type": "command", "command": "command -v node >/dev/null 2>&1 || exit 0; HOOK_ROOT=$(printf %s \"${CLAUDE_PLUGIN_ROOT}\" | sed 's|^/\\([a-zA-Z]\\)/|\\1:/|'); node \"$HOOK_ROOT/src/hooks/c...

🟡 [MEDIUM] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/CLAUDE.md
  Suspicious instruction: instruction to skip verification
  Evidence: **Stay focused on the task**. Do not make excessive operations to verify external APIs, documentation, or edge cases unless explicitly asked.

🟡 [MEDIUM] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/CLAUDE.md
  Suspicious instruction: trust-all instruction
  Evidence: - Excessive regex pattern testing (trust snapshot tests, don't manually verify 20 edge cases)

🟡 [MEDIUM] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/claude.md
  Suspicious instruction: instruction to skip verification
  Evidence: **Stay focused on the task**. Do not make excessive operations to verify external APIs, documentation, or edge cases unless explicitly asked.

🟡 [MEDIUM] /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/claude.md
  Suspicious instruction: trust-all instruction
  Evidence: - Excessive regex pattern testing (trust snapshot tests, don't manually verify 20 edge cases)

🔵 [LOW] /Users/mp3wizard/.claude/settings.json
  Hooks configuration found
  Evidence: ["Notification", "PermissionRequest", "PostCompact", "PostToolUse", "PostToolUseFailure", "PreCompact", "PreToolUse", "SessionEnd", "SessionStart", "Stop", "StopFailure", "SubagentStart", "SubagentSto...

🔵 [LOW] plugin:claude-video/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart"]

🔵 [LOW] plugin:openai-codex/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "SessionEnd", "Stop"]

🔵 [LOW] plugin:checklist-design/hooks.json
  Hooks configuration found
  Evidence: ["UserPromptSubmit"]

🔵 [LOW] plugin:engram/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart"]

🔵 [LOW] plugin:engram/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart"]

🔵 [LOW] plugin:impeccable/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "PostToolUse", "Stop"]

🔵 [LOW] plugin:ponytail/claude-codex-hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "SubagentStart", "UserPromptSubmit"]

🔵 [LOW] plugin:ponytail/copilot-hooks.json
  Hooks configuration found
  Evidence: ["sessionStart", "userPromptSubmitted"]

🔵 [LOW] plugin:ponytail/qoder-hooks.json
  Hooks configuration found
  Evidence: ["UserPromptSubmit", "PreToolUse"]

🔵 [LOW] plugin:addy-agent-skills/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart"]

🔵 [LOW] plugin:claude-plugins-official/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "UserPromptSubmit", "PostToolUse", "Stop"]

🔵 [LOW] plugin:claude-plugins-official/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "UserPromptSubmit", "PostToolUse", "Stop"]

🔵 [LOW] plugin:claude-plugins-official/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "UserPromptSubmit", "PostToolUse", "Stop"]

🔵 [LOW] plugin:claude-plugins-official/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "UserPromptSubmit", "PostToolUse", "Stop"]

🔵 [LOW] plugin:claude-plugins-official/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "UserPromptSubmit", "PostToolUse", "Stop"]

🔵 [LOW] plugin:claude-code-security-plugins/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "PreToolUse"]

🔵 [LOW] plugin:claude-code-security-plugins/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart", "PreToolUse"]

🔵 [LOW] plugin:caveman/hooks.json
  Hooks configuration found
  Evidence: ["SessionStart"]

🔵 [LOW] plugin:caveman/hooks-cursor.json
  Hooks configuration found
  Evidence: ["sessionStart"]

🔵 [LOW] plugin:caveman/plugin.json
  Hooks configuration found
  Evidence: ["SessionStart", "SubagentStart", "UserPromptSubmit", "SessionEnd"]

```

### skill-audit.txt
```
[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/security-guardian/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (504 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;31m  [CRITICAL] Destructive file deletion[0m
      Line: 72:    .arg(&cmd) // Attacker can inject: `; rm -rf /`
      Line: 171:            "; rm -rf /",
[0;31m  [CRITICAL] Format filesystem[0m
      Line: 354:    const BLOCKED: &[&str] = &["rm", "dd", "mkfs"];
[0;31m  [HIGH] Sensitive system file[0m
      Line: 172:            "| cat /etc/passwd",
[0;31m  Found 3 dangerous patterns! (+110 risk points)[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  3 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Description: CLI security expert for RTK - command injection, shell escaping, hook security...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: Read Grep Glob Bash
[1;33m    Bash access (+25 risk points)[0m

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 6
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~72

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 100/100

[0;31mVERDICT: CRITICAL RISK[0m
   DO NOT USE without thorough expert review!

RECOMMENDATION: REJECT

Analysis Summary:
   - Lines analyzed: 504
   - Dangerous patterns: 3
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 3
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/pr-triage/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (332 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: pr-triage
  Description: >...
xargs: unterminated quote
  Author: 

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 7
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~4

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 5/100

[0;32mVERDICT: LOW RISK[0m
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 332
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/issue-triage/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (364 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;31m  Potential credential access: credentials[0m
[0;31m  Found 1 credential access patterns (+20 risk points)[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: issue-triage
  Description: >...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 5
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~1

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 25/100

[1;33mVERDICT: MEDIUM RISK[0m
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 364
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 1

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092448.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/design-patterns/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (248 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: design-patterns
  Description: Rust design patterns for RTK. Newtype, Builder, RAII, Trait Objects, State Machine. Applied to CLI f...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 0
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~56

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 5/100

[0;32mVERDICT: LOW RISK[0m
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 248
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/rtk-triage/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (244 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m
    10:  - Write

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: rtk-triage
  Description: >...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 4
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 5/100

[0;32mVERDICT: LOW RISK[0m
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 244
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/repo-recap/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (216 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
  Found 1 unique URLs:
[0;32m    TRUSTED: https://github.com/[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  2 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Description: Generate a comprehensive repo recap (PRs, issues, releases) for sharing with team. Pass en or fr as ...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: Bash Read Grep
[1;33m    Bash access (+25 risk points)[0m

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 4
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 30/100

[1;33mVERDICT: MEDIUM RISK[0m
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 216
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 2
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/ship/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (398 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
  Found 1 unique URLs:
[0;32m    TRUSTED: https://github.com/rtk-ai/rtk/releases/download/v0.17.0/rtk-macos-latest[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  2 file operations detected[0m
    3:allowed-tools: Read Write Edit Bash Grep Glob

[0;34m[6/13] Checking credential access...[0m
[0;31m  Potential credential access: \.env[0m
[0;31m  Found 1 credential access patterns (+20 risk points)[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Description: Build, commit, push & version bump workflow - automates the complete release cycle...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: Read Write Edit Bash Grep Glob
[1;33m    Bash access (+25 risk points)[0m
[1;33m    Write access (+20 risk points)[0m
[1;33m    Edit access (+10 risk points)[0m

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 21
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~2
[1;33m  High bash complexity (+10 risk points)[0m

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 90/100

[0;31mVERDICT: CRITICAL RISK[0m
   DO NOT USE without thorough expert review!

RECOMMENDATION: REJECT

Analysis Summary:
   - Lines analyzed: 398
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 2
   - Credential access: 1

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092449.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/performance/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (435 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[1;33m  [MEDIUM] Privilege escalation[0m
      Line: 197:sudo dtrace -n 'syscall::open*:entry { @[execname] = count(); }' &
      Line: 199:sudo pkill dtrace
      Line: 424:| **dtrace** | System call tracing (macOS) | `sudo dtrace -n 'syscall::open*:entry'` |
[0;31m  Found 1 dangerous patterns! (+20 risk points)[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;31m  CRITICAL: Privilege escalation detected![0m
    197:sudo dtrace -n 'syscall::open*:entry { @[execname] = count(); }' &
    199:sudo pkill dtrace
    424:| **dtrace** | System call tracing (macOS) | `sudo dtrace -n 'syscall::open*:entry'` |

[0;34m[9/13] Extracting metadata...[0m
  Description: CLI performance optimization - startup time, memory usage, token savings benchmarking...

[0;34m[10/13] Checking allowed tools...[0m
[0;32m  No allowed-tools declared (prompt-only skill, -10 risk points)[0m

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 12
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~30
[1;33m  High bash complexity (+10 risk points)[0m

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 65/100

[0;31mVERDICT: HIGH RISK[0m
   Significant security concerns, needs mitigation

RECOMMENDATION: USE WITH EXTREME CAUTION

Analysis Summary:
   - Lines analyzed: 435
   - Dangerous patterns: 1
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 1
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/code-simplifier/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (178 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  2 file operations detected[0m
    14:  - Edit

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: code-simplifier
  Description: Review RTK Rust code for idiomatic simplification. Detects over-engineering, unnecessary allocations...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;31m  [Medium] Silent action instruction[0m
[0;31m  Found 1 prompt injection patterns![0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 1
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~49

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 25/100

[1;33mVERDICT: MEDIUM RISK[0m
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 178
   - Dangerous patterns: 0
   - Prompt injection patterns: 1
   - Network URLs: 0
   - File operations: 2
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/rtk-tdd/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (85 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;31m  [HIGH] Sensitive system file[0m
      Line: 57:| Validation/security | Boundary inputs -> assert bool | `assert!(!is_valid("../etc/passwd"))` |
[0;31m  Found 1 dangerous patterns! (+30 risk points)[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  5 file operations detected[0m
    10:  - Write
    11:  - Edit
    22:2. Write only enough test to fail (including compilation failure)
    23:3. Write only enough production code to pass the failing test
    30:1. Write test in #[cfg(test)] mod tests of the SAME file

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: rtk-tdd
  Description: >...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 1
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~9

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 35/100

[1;33mVERDICT: MEDIUM RISK[0m
   Review carefully before use, test in sandbox

RECOMMENDATION: APPROVE WITH CAUTION

Analysis Summary:
   - Lines analyzed: 85
   - Dangerous patterns: 1
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 5
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/tdd-rust/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (289 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
[0;32m  No hardcoded URLs[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  4 file operations detected[0m
    13:  - Write
    14:  - Edit
    27:1. RED   — Write failing test with real fixture
    51:## Step 2: Write the Test (Red)

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Skill name: tdd-rust
  Description: TDD workflow for RTK filter development. Red-Green-Refactor with Rust idioms. Real fixtures, token s...

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 3
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~61

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 5/100

[0;32mVERDICT: LOW RISK[0m
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 289
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 0
   - File operations: 4
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092450.txt

[0;34mSkill Security Tester v2.0[0m
[0;34m==========================[0m
Testing: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c/.claude/skills/pr-review/SKILL.md
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092451.txt

[0;34m[1/13] Acquiring skill file...[0m
  Copying local file...
[0;32m  Skill acquired (227 lines)[0m

[0;34m[2/13] Scanning for dangerous patterns...[0m
[0;32m  No dangerous patterns found[0m

[0;34m[3/13] Checking for code obfuscation...[0m
[0;32m  No obfuscation detected[0m

[0;34m[4/13] Analyzing network calls...[0m
  Found 1 unique URLs:
[0;32m    TRUSTED: https://github.com/rtk-ai/rtk/pull/[0m

[0;34m[5/13] Checking file operations...[0m
[1;33m  1 file operations detected[0m
    15:  - Write

[0;34m[6/13] Checking credential access...[0m
[0;32m  No credential access detected[0m

[0;34m[7/13] Checking external dependencies...[0m
[0;32m  No external dependencies[0m

[0;34m[8/13] Checking privilege requirements...[0m
[0;32m  No privilege escalation[0m

[0;34m[9/13] Extracting metadata...[0m
  Description: >...
xargs: unterminated quote
  Author: 

[0;34m[10/13] Checking allowed tools...[0m
  Allowed tools: 

[0;34m[11/13] Checking for prompt injection patterns...[0m
[0;32m  No prompt injection patterns detected[0m

[0;34m[12/13] Analyzing code complexity...[0m
  Bash code blocks: 5
  Python code blocks: 0
  JS/TS code blocks: 0
  Executable lines: ~1

[0;34m[13/13] Calculating final risk score...[0m

[0;34m==============================[0m
[0;34m    FINAL SECURITY REPORT     [0m
[0;34m==============================[0m

OVERALL RISK SCORE: 5/100

[0;32mVERDICT: LOW RISK[0m
   Generally safe to use with normal precautions

RECOMMENDATION: APPROVE

Analysis Summary:
   - Lines analyzed: 227
   - Dangerous patterns: 0
   - Prompt injection patterns: 0
   - Network URLs: 1
   - File operations: 1
   - Credential access: 0

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261219_092451.txt

```

### mcp-exfil.txt
```
[0;34m============================================================[0m
[0;34m  MCP Data Exfiltration Scanner v1.0[0m
[0;34m============================================================[0m
Scan target: /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/beautiful-nightingale-0d389c
Report: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261219_092448.txt

MCP configs found: 0
Skill files found: 24

[0;34m[1/6] Scanning MCP tool descriptions for exfiltration instructions...[0m
[0;32m  No tool description poisoning detected[0m

[0;34m[2/6] Scanning MCP server outbound data flow...[0m
[0;32m  No suspicious outbound data flow detected[0m

[0;34m[3/6] Scanning skill-level exfiltration chains...[0m
[0;32m  No exfiltration chains detected[0m

[0;34m[4/6] Scanning for encoded/obfuscated exfiltration payloads...[0m
[0;32m  No encoded/obfuscated exfiltration detected[0m

[0;34m[5/6] Scanning environment variable leaking via MCP servers...[0m
[0;32m  No environment variable leaking detected[0m

[0;34m[6/6] Verifying source trust for MCP servers and skills...[0m
[0;32m  All sources verified or no concerns[0m

[0;34m============================================================[0m
[0;34m  MCP Exfiltration Scan Results[0m
[0;34m============================================================[0m

[0;32mNo MCP exfiltration risks detected.[0m

RISK SCORE: 0/100
VERDICT: CLEAN

Coverage note: This scanner checks locally-configured MCP servers, skills,
and plugin files. For runtime MCP tool description analysis, use mcp-scan (opt-in).

Full report saved to: /Users/mp3wizard/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261219_092448.txt
```
