# Security Audit — 2026-12-05

## Summary
- Issues found: 25 (24 dependency-advisory rows + 1 secrets-triage group) | Auto-fixed: 21 | Unresolved: 4 (U1, U2 ×2 lockfile rows, U3) — none HIGH/CRITICAL
- Status: ISSUES FIXED

Breakdown: 24 dependency advisory rows from OSV-Scanner (root `Cargo.lock` + `proxy/Cargo.lock`) — 21 fixed by lockfile bumps, 3 unresolved. Gitleaks reported 42 hits, mostly in test fixtures and historical security report text; TruffleHog verified 0 live secrets, so these are triaged as false positives pending manual review (listed under Unresolved).

## Fixed Issues
| # | Component | Advisory | Change |
|---|-----------|----------|--------|
| 1 | crossbeam-epoch (root) | RUSTSEC-2026-0204 | 0.9.18 → 0.9.21 (`cargo update`) |
| 2 | rustix (root + proxy) | RUSTSEC-2026-0486 | 1.1.4 → 1.1.6 (root), 1.1.5 → 1.1.6 (proxy) |
| 3 | url (root) | RUSTSEC-2026-0592 | 2.5.8 → 2.5.9 |
| 4 | url (proxy) | RUSTSEC-2026-0592 | 2.5.8 → 2.5.9 (`--precise`) |
| 5 | cookie (root) | RUSTSEC-2026-0594 / CVE-2026-140014 | 0.18.2 → 0.18.3 |
| 6 | rustls (proxy) | RUSTSEC-2026-0346/0347/0348/0349, GHSA-c8m5-c952-6cm4 | 0.23.45 → 0.23.48 |
| 7 | rustls-webpki (proxy) | RUSTSEC-2026-0382 | 0.103.15 → 0.103.17 |
| 8 | webpki-roots (proxy) | RUSTSEC-2026-0381 | 1.0.9 → 1.0.12 |
| 9 | tokio (proxy) | RUSTSEC-2026-0386 | 1.53.1 → 1.54.1 |
| 10 | quinn-proto (proxy) | RUSTSEC-2026-0523, RUSTSEC-2026-0524 | 0.11.18 → 0.11.19 |
| 11 | quinn-udp (proxy) | RUSTSEC-2026-0538 | 0.5.15 → 0.5.16 |
| 12 | GHSA-8wcq-xq25-7fhm, GHSA-h2v8-394m-p7vv, GHSA-vp88-798v-h67f, GHSA-w44r-93j7-qv28 | per OSV | cleared by the same lockfile bumps (OSV re-scan after fixes no longer lists them) |

## Unresolved Issues
| # | Component | Advisory | Reason |
|---|-----------|----------|--------|
| U1 | libsqlite3-sys (proxy) | RUSTSEC-2026-0459 / CVE-2026-119375 | Fix requires 0.32.0 → 0.39.0 (semver-major); needs a rusqlite upgrade with API review. Not auto-applied. Advisory has no severity field; CVSS v4 vector is local (AV:L, UI:P, VC:H) — rated MEDIUM by estimate, not HIGH/CRITICAL. Non-blocking. |
| U2 | chrono (root + proxy) | RUSTSEC-2026-0543 | Unmaintained-crate advisory; no patched version exists. Informational. |
| U3 | Gitleaks (42 hits, 21 commits) | generic-api-key, stripe-access-token | Located in test fixtures (`src/cmds/cloud/aws_cmd.rs`, `tests/guard_integration_test.rs`, `proxy/tests/functional.rs`, `examples/`, `scripts/benchmark/cloud-init.yaml`) and in past `Security reports/*.md` text. TruffleHog live verification (filesystem and full git history): 0 verified. Not reviewed line by line in this run — triage recommended. |

## Scanner Coverage
| Tool | Status | Result |
|------|--------|--------|
| Gitleaks | RAN | 42 leaks (see U3) |
| Trivy fs | RAN | MEDIUM/LOW items; rustls/cookie items fixed by bumps; pom/k8s items are test fixtures |
| OSV-Scanner | RAN (before + after bumps) | 24 → 3 rows; remaining = U1, U2 |
| Semgrep (p/owasp-top-ten, p/secrets) | RAN | 0 findings (6 + 45 rules, 259 + 639 files) |
| TruffleHog | RAN (filesystem + full git history, `--only-verified`) | 0 verified; unverified hits not measured in this mode |
| Bandit | NOT RUN in this pass | 5 Python file(s) tracked; coverage gap |
| CodeQL | SKIPPED | no CodeQL workflow run queried in this pass |
| mcps-audit, security-audit (config-audit), skill-audit, mcp-exfil-scan, skillspector | NOT RUN in this pass | Recorded as coverage gap |
| mcp-scan, skillspector LLM mode, Jev triage | OPT-IN, not used | No consent given (scheduled run) |

## Raw Scanner Output

### Gitleaks
```
9:15AM INF 2639 commits scanned.
9:15AM INF scanned ~23325319 bytes (23.33 MB) in 14.4s
9:15AM WRN leaks found: 42
```

### Trivy fs
```

Report Summary

┌───────────────────────────────────────────────────────────┬────────────┬─────────────────┬─────────┬───────────────────┐
│                          Target                           │    Type    │ Vulnerabilities │ Secrets │ Misconfigurations │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ Cargo.lock                                                │   cargo    │        1        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ proxy/Cargo.lock                                          │   cargo    │        4        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-fail-skeleton/pom.xml         │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-skeleton/child-a/pom.xml      │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-skeleton/child-b/pom.xml      │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multi-module-skeleton/pom.xml              │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/multifail-skeleton/pom.xml                 │    pom     │        0        │    -    │         -         │
├───────────────────────────────────────────────────────────┼────────────┼─────────────────┼─────────┼───────────────────┤
│ tests/fixtures/oc_pods.json                               │ kubernetes │        -        │    -    │         0         │
└───────────────────────────────────────────────────────────┴────────────┴─────────────────┴─────────┴───────────────────┘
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
```

### OSV-Scanner (pre-fix)
```
Scanning dir .
Starting filesystem walk for root: /
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/proxy/Cargo.lock file and found 321 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multifail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/child-b/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/child-a/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/Cargo.lock file and found 345 packages
End status: 160 dirs visited, 1239 inodes visited, 9 Extract calls, 197.447833ms elapsed, 197.45ms wall time
Warning: enricher transitivedependency/pomxml may be risky when run on untrusted artifacts. Please ensure you trust the source code and artifacts.

Total 15 packages affected by 19 known vulnerabilities (0 Critical, 0 High, 3 Medium, 3 Low, 13 Unknown) from 1 ecosystem.
17 vulnerabilities can be fixed.

+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
| OSV URL                             | CVSS | ECOSYSTEM | PACKAGE         | VERSION  | FIXED VERSION | SOURCE           |
+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
| https://osv.dev/RUSTSEC-2026-0543   |      | crates.io | chrono          | 0.4.45   | --            | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0594   | 6.5  | crates.io | cookie          | 0.18.2   | 0.18.3        | Cargo.lock       |
| https://osv.dev/GHSA-8wcq-xq25-7fhm |      |           |                 |          |               |                  |
| https://osv.dev/RUSTSEC-2026-0204   |      | crates.io | crossbeam-epoch | 0.9.18   | 0.9.20        | Cargo.lock       |
| https://osv.dev/RUSTSEC-2026-0486   |      | crates.io | rustix          | 1.1.4    | 1.1.6         | Cargo.lock       |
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
| https://osv.dev/RUSTSEC-2026-0386   |      | crates.io | tokio           | 1.53.1   | 1.53.3        | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0592   |      | crates.io | url             | 2.5.8    | 2.5.9         | proxy/Cargo.lock |
| https://osv.dev/RUSTSEC-2026-0381   |      | crates.io | webpki-roots    | 1.0.9    | 1.0.10        | proxy/Cargo.lock |
+-------------------------------------+------+-----------+-----------------+----------+---------------+------------------+
```

### OSV-Scanner (post-fix)
```
Scanning dir .
Starting filesystem walk for root: /
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/proxy/Cargo.lock file and found 321 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/child-b/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-fail-skeleton/child-a/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multifail-skeleton/pom.xml file and found 1 package
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/child-b/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/tests/fixtures/multi-module-skeleton/child-a/pom.xml file and found 0 packages
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/vigilant-jones-611488/Cargo.lock file and found 345 packages
End status: 160 dirs visited, 1239 inodes visited, 9 Extract calls, 135.090375ms elapsed, 135.092ms wall time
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
```

### Semgrep — OWASP Top Ten
```
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 259 files tracked by git with 560 Code rules:
  Scanning 259 files with 6 <multilang> rules.
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 0 (0 blocking)
 • Rules run: 6
 • Targets scanned: 259
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Not matching --include patterns: 387
   ◦ Files larger than  files 0.3 MB: 3
   ◦ Files matching .semgrepignore patterns: 428
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 6 rules on 259 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

```

### Semgrep — Secrets
```
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 639 files tracked by git with 52 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      36     639          Community      52                                                                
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
 • Targets scanned: 639
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 7
   ◦ Files matching .semgrepignore patterns: 428
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 45 rules on 639 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

```

### TruffleHog — git history
```
2026-12-05T11:11:46+07:00	info-0	trufflehog	finished scanning	{"chunks": 32158, "bytes": 25526674, "verified_secrets": 0, "unverified_secrets": 0, "scan_duration": "1.721275958s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":8,"Misses":6,"HitsWasted":4,"AttemptsSaved":4,"VerificationTimeSpentMS":830}}
```

### TruffleHog — filesystem
```
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-05T09:16:05+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - filesystem", "source_type": "[REDACTED]", "source_id": 1, "job_id": 1, "[REDACTED]": "BEuUb", "with_units": true}
2026-12-05T09:16:06+07:00	info-0	trufflehog	finished scanning	{"chunks": 1876, "bytes": 14207805, "verified_secrets": 0, "unverified_secrets": 0, "scan_duration": "1.173520125s", "trufflehog_version": "3.100.1", "[REDACTED]": {"Hits":0,"Misses":5,"HitsWasted":0,"AttemptsSaved":0,"[REDACTED]":2325}}
```
