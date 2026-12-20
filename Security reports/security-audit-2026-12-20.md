# Security Audit — 2026-12-20

## Summary
- Issues found: 9 | Auto-fixed: 8 | Unresolved: 1 (informational, not blocking)
- Status: ISSUES FIXED

## Fixed Issues
| # | Component | Advisory | Change |
|---|-----------|----------|--------|
| 1 | cookie | RUSTSEC-2026-0594 (medium, CVSS 6.5) | 0.18.2 → 0.18.4 |
| 2 | crossbeam-epoch | RUSTSEC-2026-0204 | 0.9.18 → 0.9.21 |
| 3 | rustix | RUSTSEC-2026-0486 | 1.1.4 → 1.1.6 |
| 4 | serde_json | RUSTSEC-2026-0649 | 1.0.154 → 1.0.157 |
| 5 | serde_json | RUSTSEC-2026-0650 | 1.0.154 → 1.0.157 |
| 6 | serde_json | RUSTSEC-2026-0659 | 1.0.154 → 1.0.157 |
| 7 | url | RUSTSEC-2026-0592 | 2.5.8 → 2.5.9 |
| 8 | (GHSA-8wcq-xq25-7fhm) | GHSA-8wcq-xq25-7fhm | Cleared by the bumps above; no longer reported |

## Unresolved Issues
- **chrono 0.4.45 — RUSTSEC-2026-0543 (unmaintained, informational, no CVSS).** No patched version exists; the advisory is an unmaintained notice, not a vulnerability. Not blocking. Track for a replacement.

## Notes
- Gitleaks: 42 hits, all in test fixtures, examples, historical commits, or prior audit reports quoting placeholder strings. TruffleHog --only-verified: 0 verified secrets. Not treated as live credentials; review the fixture lines if desired.
- Trivy fs (HIGH,CRITICAL): no HIGH/CRITICAL findings.
- Merge conflicts in Cargo.toml, Cargo.lock, README.md, dotnet_cmd.rs, dotnet_trx.rs were resolved by taking upstream (per task instructions).

## Raw Scanner Output

### osv-scanner (Cargo.lock, after bumps)
```
Starting filesystem walk for root: /
Scanned /Users/mp3wizard/Public/Claude Proxy/rtk/.claude/worktrees/ecstatic-proskuriakova-a582ef/Cargo.lock file and found 349 packages
End status: 0 dirs visited, 1 inodes visited, 1 Extract calls, 15.27525ms elapsed, 15.277ms wall time

Total 1 package affected by 1 known vulnerability (0 Critical, 0 High, 0 Medium, 0 Low, 1 Unknown) from 1 ecosystem.
0 vulnerabilities can be fixed.

+-----------------------------------+------+-----------+---------+---------+---------------+------------+
| OSV URL                           | CVSS | ECOSYSTEM | PACKAGE | VERSION | FIXED VERSION | SOURCE     |
+-----------------------------------+------+-----------+---------+---------+---------------+------------+
| https://osv.dev/RUSTSEC-2026-0543 |      | crates.io | chrono  | 0.4.45  | --            | Cargo.lock |
+-----------------------------------+------+-----------+---------+---------+---------------+------------+
```

### trivy fs (HIGH,CRITICAL)
```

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

```

### gitleaks (summary; values redacted)
```
total 42 | generic-api-key 21 | stripe-access-token 21 (see gitleaks.json, redacted)
```
