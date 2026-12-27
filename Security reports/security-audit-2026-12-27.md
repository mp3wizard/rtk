# Security Audit — 2026-12-27

## Summary
- Issues found: 13 (all carried from 2026-12-26, 0 new) | Auto-fixed: 0 | Unresolved: 13; none HIGH or CRITICAL
- Status: ISSUES REMAINING
- Merged: `origin/develop` @ 71ee8894 on top of `fork/develop` @ 15c92b62 (2 commits, no conflicts). The only file change is one line in `src/llm_proxy.rs` (`cache_hit_ratio` now uses `then_some`); it is float division, so eager evaluation cannot panic.
- No new dependency advisory. gitleaks: 42 history hits, same count as last audit. TruffleHog: 0 verified.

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

Items 1-4 were re-confirmed by today's scanners; 5-13 are in files this merge does not touch. Line numbers are as recorded on earlier audits.

## Reviewed, judged false positive or informational
- semgrep `rust` + `github-actions` rules: 106 findings, same total as last audit (audit notes, unpinned action tags, `secrets-inherit`).
- gitleaks and TruffleHog (17 unverified JDBC): test fixtures, examples and quotes inside old audit reports.
- config-audit: CRITICAL/HIGH hits are on this machine's local Claude settings, outside this repo. Its output is omitted because it lists personal settings.
- bandit: 9 Low. mcp-exfil-scan: clean.

## Validators
- Codex: no findings in `15c92b62..HEAD`. Tests and clippy not run.
- Jev, "this diff introduces an exploitable vulnerability, panic, or behavior change": `unsupported`, confidence 0.55, flagged for review (the diff text says nothing either way).
- Jev, "no unresolved issue is HIGH/CRITICAL and no live credential was found" (judged on the issue summary): `verified`, confidence 0.76, flagged for review.

## Build
`cargo install --path . --force` succeeded (rtk 0.49.0).

## Not run
CodeQL, mcp-scan (opt-in), mcps-audit, skill-audit and skillspector (no `SKILL.md` changed), runtime review, `cargo test` (no local Rust edits).

## Raw Scanner Output
ANSI codes stripped, secret values redacted, local paths shortened, `config-audit` omitted.

### gitleaks
````
Finding:     "tokenizer/tokenizer.json": "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.837443
File:        examples/pipelines/laya-route.toml
Line:        346
Commit:      29a90b10b9066924935a69671ed8164372621efb
Author:      Adrien EPPLING
Email:       adrieneppling@gmail.com
Date:        2026-12-02T16:35:48Z
Fingerprint: 29a90b10b9066924935a69671ed8164372621efb:examples/pipelines/laya-route.toml:generic-api-key:346
Link:        https://github.com/rtk-ai/rtk/blob/29a90b10b9066924935a69671ed8164372621efb/examples/pipelines/laya-route.toml#L346

Finding:     "tokenizer/tokenizer_config.json": "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.651253
File:        examples/pipelines/laya-route.toml
Line:        347
Commit:      29a90b10b9066924935a69671ed8164372621efb
Author:      Adrien EPPLING
Email:       adrieneppling@gmail.com
Date:        2026-12-02T16:35:48Z
Fingerprint: 29a90b10b9066924935a69671ed8164372621efb:examples/pipelines/laya-route.toml:generic-api-key:347
Link:        https://github.com/rtk-ai/rtk/blob/29a90b10b9066924935a69671ed8164372621efb/examples/pipelines/laya-route.toml#L347

Finding:     .header("sec-websocket-key", "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.168296
File:        proxy/tests/functional.rs
Line:        1520
Commit:      29cf99c569cd9052b5211660af19064135c5d4b3
Author:      Adrien EPPLING
Email:       43991222+aeppling@users.noreply.github.com
Date:        2026-11-29T16:56:21Z
Fingerprint: 29cf99c569cd9052b5211660af19064135c5d4b3:proxy/tests/functional.rs:generic-api-key:1520
Link:        https://github.com/rtk-ai/rtk/blob/29cf99c569cd9052b5211660af19064135c5d4b3/proxy/tests/functional.rs#L1520

Finding:     .header("sec-websocket-key", "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.168296
File:        proxy/tests/functional.rs
Line:        1333
Commit:      a2bcee7a4bb7022e09d967aff0d6af60a7073988
Author:      Adrien EPPLING
Email:       adrieneppling@gmail.com
Date:        2026-10-23T11:07:31Z
Fingerprint: a2bcee7a4bb7022e09d967aff0d6af60a7073988:proxy/tests/functional.rs:generic-api-key:1333
Link:        https://github.com/rtk-ai/rtk/blob/a2bcee7a4bb7022e09d967aff0d6af60a7073988/proxy/tests/functional.rs#L1333

Finding:     "STRIPE_KEY=REDACTED\n",
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.368523
File:        tests/guard_integration_test.rs
Line:        166
Commit:      0baf07e2ae3b6937afdb48420ea98b10119fef8c
Author:      kingpy-bot
Email:       298750572+kingpy-bot@users.noreply.github.com
Date:        2026-07-11T14:35:01Z
Fingerprint: 0baf07e2ae3b6937afdb48420ea98b10119fef8c:tests/guard_integration_test.rs:stripe-access-token:166
Link:        https://github.com/rtk-ai/rtk/blob/0baf07e2ae3b6937afdb48420ea98b10119fef8c/tests/guard_integration_test.rs#L166

Finding:     ...ontains("STRIPE_KEY=REDACTED"));
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.368523
File:        tests/guard_integration_test.rs
Line:        184
Commit:      0baf07e2ae3b6937afdb48420ea98b10119fef8c
Author:      kingpy-bot
Email:       298750572+kingpy-bot@users.noreply.github.com
Date:        2026-07-11T14:35:01Z
Fingerprint: 0baf07e2ae3b6937afdb48420ea98b10119fef8c:tests/guard_integration_test.rs:stripe-access-token:184
Link:        https://github.com/rtk-ai/rtk/blob/0baf07e2ae3b6937afdb48420ea98b10119fef8c/tests/guard_integration_test.rs#L184

Finding:     ...1234567890abcdef`, `REDACTED`, AWS CloudWatch exa...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-07-07.md
Line:        20
Commit:      9329f3dd1712b076d1ec5e06b13ae3f12027c254
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-07-08T02:13:14Z
Fingerprint: 9329f3dd1712b076d1ec5e06b13ae3f12027c254:Security reports/security-audit-2026-07-07.md:stripe-access-token:20
Link:        https://github.com/rtk-ai/rtk/blob/9329f3dd1712b076d1ec5e06b13ae3f12027c254/Security%20reports/security-audit-2026-07-07.md?plain=1#L20

Finding:     ...licitly synthetic: `API_KEY=REDACTED`, `SECRET_TOKEN=ghp_...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-07-01.md
Line:        31
Commit:      be0c645072ab76eac31fb3ac0663810de64efb02
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-07-01T03:45:44Z
Fingerprint: be0c645072ab76eac31fb3ac0663810de64efb02:Security reports/security-audit-2026-07-01.md:generic-api-key:31
Link:        https://github.com/rtk-ai/rtk/blob/be0c645072ab76eac31fb3ac0663810de64efb02/Security%20reports/security-audit-2026-07-01.md?plain=1#L31

Finding:     ...st API_KEY: &str = "REDACTED"
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-07-01.md
Line:        32
Commit:      be0c645072ab76eac31fb3ac0663810de64efb02
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-07-01T03:45:44Z
Fingerprint: be0c645072ab76eac31fb3ac0663810de64efb02:Security reports/security-audit-2026-07-01.md:stripe-access-token:32
Link:        https://github.com/rtk-ai/rtk/blob/be0c645072ab76eac31fb3ac0663810de64efb02/Security%20reports/security-audit-2026-07-01.md?plain=1#L32

Finding:     ...tional placeholder `API_KEY=REDACTED` and `SECRET_TOKEN=g...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-06-29.md
Line:        43
Commit:      a2d57e9af91dfe07c78792a4be360fecc07d043a
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-30T12:02:06Z
Fingerprint: a2d57e9af91dfe07c78792a4be360fecc07d043a:Security reports/security-audit-2026-06-29.md:generic-api-key:43
Link:        https://github.com/rtk-ai/rtk/blob/a2d57e9af91dfe07c78792a4be360fecc07d043a/Security%20reports/security-audit-2026-06-29.md?plain=1#L43

Finding:     - `REDACTED` — Stripe test key...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-22.md
Line:        40
Commit:      5aef44dff3fc1a3dc46ab41514e98579c3807c0b
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-26T01:58:25Z
Fingerprint: 5aef44dff3fc1a3dc46ab41514e98579c3807c0b:Security reports/security-audit-2026-06-22.md:stripe-access-token:40
Link:        https://github.com/rtk-ai/rtk/blob/5aef44dff3fc1a3dc46ab41514e98579c3807c0b/Security%20reports/security-audit-2026-06-22.md?plain=1#L40

Finding:     ...e of BAD practice (`REDACTED`
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-19.md
Line:        53
Commit:      5d334bf4b6e5b8416363767deb95c4e4298884f4
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-19T02:30:02Z
Fingerprint: 5d334bf4b6e5b8416363767deb95c4e4298884f4:Security reports/security-audit-2026-06-19.md:stripe-access-token:53
Link:        https://github.com/rtk-ai/rtk/blob/5d334bf4b6e5b8416363767deb95c4e4298884f4/Security%20reports/security-audit-2026-06-19.md?plain=1#L53

Finding:     - `REDACTED` — example Stripe ...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-09.md
Line:        48
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-09.md:stripe-access-token:48
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-09.md?plain=1#L48

Finding:     ...st fixtures (e.g. `"API_KEY": "REDACTED"`)
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.846439
File:        Security reports/security-audit-2026-06-08.md
Line:        18
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-08.md:generic-api-key:18
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-08.md?plain=1#L18

Finding:     ...mentation example: `REDACTED`
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-08.md
Line:        20
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-08.md:stripe-access-token:20
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-08.md?plain=1#L20

Finding:     ... showing bad code: `REDACTED` |
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-17.md
Line:        21
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-17.md:stripe-access-token:21
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-17.md?plain=1#L21

Finding:     ...loud/aws_cmd.rs | `"API_KEY": "REDACTED"` — test fixture i...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.846439
File:        Security reports/security-audit-2026-06-10.md
Line:        59
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-10.md:generic-api-key:59
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-10.md?plain=1#L59

Finding:     keys (`API_KEY=REDACTED`, `SECRET_TOKEN=ghp_...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-06-15.md
Line:        83
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-15.md:generic-api-key:83
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-15.md?plain=1#L83

Finding:     ...st API_KEY: &str = "REDACTED"` — intentional ba...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-15.md
Line:        86
Commit:      c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-17T02:27:35Z
Fingerprint: c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e:Security reports/security-audit-2026-06-15.md:stripe-access-token:86
Link:        https://github.com/rtk-ai/rtk/blob/c90e2a4ec04bf07dcbda46f59f43b905e1d15b5e/Security%20reports/security-audit-2026-06-15.md?plain=1#L86

Finding:     ...1234567890abcdef`, `REDACTED`
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-06.md
Line:        22
Commit:      5bf77c4d15f9e20e98d10f096cfa150c3dc395d7
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-06T04:38:40Z
Fingerprint: 5bf77c4d15f9e20e98d10f096cfa150c3dc395d7:Security reports/security-audit-2026-06-06.md:stripe-access-token:22
Link:        https://github.com/rtk-ai/rtk/blob/5bf77c4d15f9e20e98d10f096cfa150c3dc395d7/Security%20reports/security-audit-2026-06-06.md?plain=1#L22

Finding:     ...e of bad practice (`REDACTED`) |
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-06-04.md
Line:        21
Commit:      5bf77c4d15f9e20e98d10f096cfa150c3dc395d7
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-06-06T04:38:40Z
Fingerprint: 5bf77c4d15f9e20e98d10f096cfa150c3dc395d7:Security reports/security-audit-2026-06-04.md:stripe-access-token:21
Link:        https://github.com/rtk-ai/rtk/blob/5bf77c4d15f9e20e98d10f096cfa150c3dc395d7/Security%20reports/security-audit-2026-06-04.md?plain=1#L21

Finding:     - `API_KEY=REDACTED` — example API key...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-05-29.md
Line:        50
Commit:      4080adc80dff5bd68895cdca7acdd9f9280e4873
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-31T15:45:48Z
Fingerprint: 4080adc80dff5bd68895cdca7acdd9f9280e4873:Security reports/security-audit-2026-05-29.md:generic-api-key:50
Link:        https://github.com/rtk-ai/rtk/blob/4080adc80dff5bd68895cdca7acdd9f9280e4873/Security%20reports/security-audit-2026-05-29.md?plain=1#L50

Finding:     - `API_KEY": "REDACTED"` — explicit place...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.846439
File:        Security reports/security-audit-2026-05-29.md
Line:        52
Commit:      4080adc80dff5bd68895cdca7acdd9f9280e4873
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-31T15:45:48Z
Fingerprint: 4080adc80dff5bd68895cdca7acdd9f9280e4873:Security reports/security-audit-2026-05-29.md:generic-api-key:52
Link:        https://github.com/rtk-ai/rtk/blob/4080adc80dff5bd68895cdca7acdd9f9280e4873/Security%20reports/security-audit-2026-05-29.md?plain=1#L52

Finding:     - `REDACTED` — example Stripe ...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-05-29.md
Line:        49
Commit:      4080adc80dff5bd68895cdca7acdd9f9280e4873
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-31T15:45:48Z
Fingerprint: 4080adc80dff5bd68895cdca7acdd9f9280e4873:Security reports/security-audit-2026-05-29.md:stripe-access-token:49
Link:        https://github.com/rtk-ai/rtk/blob/4080adc80dff5bd68895cdca7acdd9f9280e4873/Security%20reports/security-audit-2026-05-29.md?plain=1#L49

Finding:     ...chmark placeholder `API_KEY=REDACTED`
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.321928
File:        Security reports/security-audit-2026-05-31.md
Line:        44
Commit:      4080adc80dff5bd68895cdca7acdd9f9280e4873
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-31T15:45:48Z
Fingerprint: 4080adc80dff5bd68895cdca7acdd9f9280e4873:Security reports/security-audit-2026-05-31.md:generic-api-key:44
Link:        https://github.com/rtk-ai/rtk/blob/4080adc80dff5bd68895cdca7acdd9f9280e4873/Security%20reports/security-audit-2026-05-31.md?plain=1#L44

Finding:     .../cloud-init.yaml`: `API_KEY=REDACTED` benchmark placehold...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-05-24.md
Line:        51
Commit:      be9edfe85958808b5c78d9dd55c60bbd222c4484
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-27T04:39:03Z
Fingerprint: be9edfe85958808b5c78d9dd55c60bbd222c4484:Security reports/security-audit-2026-05-24.md:generic-api-key:51
Link:        https://github.com/rtk-ai/rtk/blob/be9edfe85958808b5c78d9dd55c60bbd222c4484/Security%20reports/security-audit-2026-05-24.md?plain=1#L51

Finding:     ...URITY.md`: example `REDACTED` in security documen...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-05-24.md
Line:        53
Commit:      be9edfe85958808b5c78d9dd55c60bbd222c4484
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-27T04:39:03Z
Fingerprint: be9edfe85958808b5c78d9dd55c60bbd222c4484:Security reports/security-audit-2026-05-24.md:stripe-access-token:53
Link:        https://github.com/rtk-ai/rtk/blob/be9edfe85958808b5c78d9dd55c60bbd222c4484/Security%20reports/security-audit-2026-05-24.md?plain=1#L53

Finding:     ...ess-token | FP — `REDACTED` in SECURITY.md as e...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-05-27.md
Line:        47
Commit:      be9edfe85958808b5c78d9dd55c60bbd222c4484
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-27T04:39:03Z
Fingerprint: be9edfe85958808b5c78d9dd55c60bbd222c4484:Security reports/security-audit-2026-05-27.md:stripe-access-token:47
Link:        https://github.com/rtk-ai/rtk/blob/be9edfe85958808b5c78d9dd55c60bbd222c4484/Security%20reports/security-audit-2026-05-27.md?plain=1#L47

Finding:     ...st API_KEY: &str = "REDACTED"` as an example of h...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-05-27.md
Line:        49
Commit:      be9edfe85958808b5c78d9dd55c60bbd222c4484
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-27T04:39:03Z
Fingerprint: be9edfe85958808b5c78d9dd55c60bbd222c4484:Security reports/security-audit-2026-05-27.md:stripe-access-token:49
Link:        https://github.com/rtk-ai/rtk/blob/be9edfe85958808b5c78d9dd55c60bbd222c4484/Security%20reports/security-audit-2026-05-27.md?plain=1#L49

Finding:     ...init.yaml` | Dummy `API_KEY=REDACTED` placeholder |
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        Security reports/security-audit-2026-05-22.md
Line:        36
Commit:      060a63ec760593abf650ccca92de8162c2167070
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-05-22T02:12:48Z
Fingerprint: 060a63ec760593abf650ccca92de8162c2167070:Security reports/security-audit-2026-05-22.md:generic-api-key:36
Link:        https://github.com/rtk-ai/rtk/blob/060a63ec760593abf650ccca92de8162c2167070/Security%20reports/security-audit-2026-05-22.md?plain=1#L36

Finding:     ...ess-token | FP — `REDACTED` is a documentation ...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-04-19.md
Line:        17
Commit:      bebc9d61097af6365ec767af42fbc5f2346f906d
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-04-19T02:51:05Z
Fingerprint: bebc9d61097af6365ec767af42fbc5f2346f906d:Security reports/security-audit-2026-04-19.md:stripe-access-token:17
Link:        https://github.com/rtk-ai/rtk/blob/bebc9d61097af6365ec767af42fbc5f2346f906d/Security%20reports/security-audit-2026-04-19.md?plain=1#L17

Finding:     ...ess-token | FP — `REDACTED` is a documentation ...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-04-18.md
Line:        36
Commit:      434f367e7903710d2ed6f666caca207f19b0bf23
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-04-18T04:31:36Z
Fingerprint: 434f367e7903710d2ed6f666caca207f19b0bf23:Security reports/security-audit-2026-04-18.md:stripe-access-token:36
Link:        https://github.com/rtk-ai/rtk/blob/434f367e7903710d2ed6f666caca207f19b0bf23/Security%20reports/security-audit-2026-04-18.md?plain=1#L36

Finding:     ...ess-token | FP — `REDACTED` is a documentation ...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/security-audit-2026-04-18.md
Line:        39
Commit:      434f367e7903710d2ed6f666caca207f19b0bf23
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-04-18T04:31:36Z
Fingerprint: 434f367e7903710d2ed6f666caca207f19b0bf23:Security reports/security-audit-2026-04-18.md:stripe-access-token:39
Link:        https://github.com/rtk-ai/rtk/blob/434f367e7903710d2ed6f666caca207f19b0bf23/Security%20reports/security-audit-2026-04-18.md?plain=1#L39

Finding:     ...SECURITY.md:151` | `REDACTED` | Documentation exa...
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        Security reports/2026-04-16-security-report.md
Line:        64
Commit:      20dca8a4d5230762634aef56239d37f88d614b52
Author:      mp3wizard
Email:       mp3wizard@gmail.com
Date:        2026-04-16T06:30:15Z
Fingerprint: 20dca8a4d5230762634aef56239d37f88d614b52:Security reports/2026-04-16-security-report.md:stripe-access-token:64
Link:        https://github.com/rtk-ai/rtk/blob/20dca8a4d5230762634aef56239d37f88d614b52/Security%20reports/2026-04-16-security-report.md?plain=1#L64

Finding:     ...s@localhost:5432/db\nAPI_KEY=REDACTED\nSECRET_TOKEN=ghp_xxx...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        scripts/benchmark/cloud-init.yaml
Line:        613
Commit:      cc15ea7a8cf2158ed3295c8f1b9e8b122571e250
Author:      Patrick szymkowiak
Email:       patrick.szymkowiak@innovtech.eu
Date:        2026-04-16T09:27:07Z
Fingerprint: cc15ea7a8cf2158ed3295c8f1b9e8b122571e250:scripts/benchmark/cloud-init.yaml:generic-api-key:613
Link:        https://github.com/rtk-ai/rtk/blob/cc15ea7a8cf2158ed3295c8f1b9e8b122571e250/scripts/benchmark/cloud-init.yaml#L613

Finding:     ...s@localhost:5432/db\nAPI_KEY=REDACTED\nSECRET_TOKEN=ghp_xxx...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.247928
File:        scripts/benchmark/cloud-init.yaml
Line:        282
Commit:      d22759b8c5254ad9c4a455f10cb7de75e92df581
Author:      Patrick szymkowiak
Email:       patrick.szymkowiak@innovtech.eu
Date:        2026-03-25T19:47:13Z
Fingerprint: d22759b8c5254ad9c4a455f10cb7de75e92df581:scripts/benchmark/cloud-init.yaml:generic-api-key:282
Link:        https://github.com/rtk-ai/rtk/blob/d22759b8c5254ad9c4a455f10cb7de75e92df581/scripts/benchmark/cloud-init.yaml#L282

Finding:     "nextForwardToken": "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.065260
File:        src/cmds/cloud/aws_cmd.rs
Line:        1878
Commit:      d1b37ced0154ad2d78409191bf5be3215a93a18a
Author:      Jb
Email:       jb@Jbs-MacBook-Pro.localdomain
Date:        2026-03-30T17:08:08Z
Fingerprint: d1b37ced0154ad2d78409191bf5be3215a93a18a:src/cmds/cloud/aws_cmd.rs:generic-api-key:1878
Link:        https://github.com/rtk-ai/rtk/blob/d1b37ced0154ad2d78409191bf5be3215a93a18a/src/cmds/cloud/aws_cmd.rs#L1878

Finding:     "nextBackwardToken": "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.065260
File:        src/cmds/cloud/aws_cmd.rs
Line:        1879
Commit:      d1b37ced0154ad2d78409191bf5be3215a93a18a
Author:      Jb
Email:       jb@Jbs-MacBook-Pro.localdomain
Date:        2026-03-30T17:08:08Z
Fingerprint: d1b37ced0154ad2d78409191bf5be3215a93a18a:src/cmds/cloud/aws_cmd.rs:generic-api-key:1879
Link:        https://github.com/rtk-ai/rtk/blob/d1b37ced0154ad2d78409191bf5be3215a93a18a/src/cmds/cloud/aws_cmd.rs#L1879

Finding:     ..."{{"events": [{}], "nextForwardToken": "REDACTED", "nextBackwardToken...
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.057390
File:        src/cmds/cloud/aws_cmd.rs
Line:        1923
Commit:      d1b37ced0154ad2d78409191bf5be3215a93a18a
Author:      Jb
Email:       jb@Jbs-MacBook-Pro.localdomain
Date:        2026-03-30T17:08:08Z
Fingerprint: d1b37ced0154ad2d78409191bf5be3215a93a18a:src/cmds/cloud/aws_cmd.rs:generic-api-key:1923
Link:        https://github.com/rtk-ai/rtk/blob/d1b37ced0154ad2d78409191bf5be3215a93a18a/src/cmds/cloud/aws_cmd.rs#L1923

Finding:     ...abcdef1234567890", "nextBackwardToken": "REDACTED"}}"#,
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.057390
File:        src/cmds/cloud/aws_cmd.rs
Line:        1923
Commit:      d1b37ced0154ad2d78409191bf5be3215a93a18a
Author:      Jb
Email:       jb@Jbs-MacBook-Pro.localdomain
Date:        2026-03-30T17:08:08Z
Fingerprint: d1b37ced0154ad2d78409191bf5be3215a93a18a:src/cmds/cloud/aws_cmd.rs:generic-api-key:1923
Link:        https://github.com/rtk-ai/rtk/blob/d1b37ced0154ad2d78409191bf5be3215a93a18a/src/cmds/cloud/aws_cmd.rs#L1923

Finding:     ...NAME": "my-table", "API_KEY": "REDACTED"}}}
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.846439
File:        src/cmds/cloud/aws_cmd.rs
Line:        2035
Commit:      d1b37ced0154ad2d78409191bf5be3215a93a18a
Author:      Jb
Email:       jb@Jbs-MacBook-Pro.localdomain
Date:        2026-03-30T17:08:08Z
Fingerprint: d1b37ced0154ad2d78409191bf5be3215a93a18a:src/cmds/cloud/aws_cmd.rs:generic-api-key:2035
Link:        https://github.com/rtk-ai/rtk/blob/d1b37ced0154ad2d78409191bf5be3215a93a18a/src/cmds/cloud/aws_cmd.rs#L2035

Finding:     ...st API_KEY: &str = "REDACTED"
Secret:      REDACTED
RuleID:      stripe-access-token
Entropy:     4.418296
File:        SECURITY.md
Line:        151
Commit:      66101ebb65076359a1530d8f19e11a17c268bce2
Author:      Florian BRUNIAUX
Email:       florian@bruniaux.com
Date:        2026-02-02T12:57:51Z
Fingerprint: 66101ebb65076359a1530d8f19e11a17c268bce2:SECURITY.md:stripe-access-token:151
Link:        https://github.com/rtk-ai/rtk/blob/66101ebb65076359a1530d8f19e11a17c268bce2/SECURITY.md?plain=1#L151

9:51AM INF 2734 commits scanned.
9:51AM INF scanned ~26023392 bytes (26.02 MB) in 2.22s
9:51AM WRN leaks found: 42
````

### trivy
````
2026-12-27T09:51:04+07:00	INFO	[vulndb] Need to update DB
2026-12-27T09:51:04+07:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-27T09:51:04+07:00	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
447.25 KiB / 149.36 MiB [>___________________________________________________________] 0.29% ? p/s ?687.25 KiB / 149.36 MiB [>___________________________________________________________] 0.45% ? p/s ?1.36 MiB / 149.36 MiB [>_____________________________________________________________] 0.91% ? p/s ?1.92 MiB / 149.36 MiB [>________________________________________________] 1.29% 2.47 MiB p/s ETA 59s2.26 MiB / 149.36 MiB [>________________________________________________] 1.52% 2.47 MiB p/s ETA 59s2.95 MiB / 149.36 MiB [>________________________________________________] 1.98% 2.47 MiB p/s ETA 59s3.33 MiB / 149.36 MiB [->_______________________________________________] 2.23% 2.47 MiB p/s ETA 59s3.48 MiB / 149.36 MiB [->_______________________________________________] 2.33% 2.47 MiB p/s ETA 59s4.08 MiB / 149.36 MiB [->_______________________________________________] 2.73% 2.47 MiB p/s ETA 58s4.30 MiB / 149.36 MiB [->______________________________________________] 2.88% 2.41 MiB p/s ETA 1m0s4.73 MiB / 149.36 MiB [->_______________________________________________] 3.17% 2.41 MiB p/s ETA 59s5.08 MiB / 149.36 MiB [->_______________________________________________] 3.40% 2.41 MiB p/s ETA 59s5.17 MiB / 149.36 MiB [->______________________________________________] 3.46% 2.35 MiB p/s ETA 1m1s5.95 MiB / 149.36 MiB [->______________________________________________] 3.99% 2.35 MiB p/s ETA 1m1s6.51 MiB / 149.36 MiB [-->_____________________________________________] 4.36% 2.35 MiB p/s ETA 1m0s7.08 MiB / 149.36 MiB [-->______________________________________________] 4.74% 2.40 MiB p/s ETA 59s7.83 MiB / 149.36 MiB [-->______________________________________________] 5.24% 2.40 MiB p/s ETA 58s8.11 MiB / 149.36 MiB [-->______________________________________________] 5.43% 2.40 MiB p/s ETA 58s8.73 MiB / 149.36 MiB [-->______________________________________________] 5.85% 2.43 MiB p/s ETA 57s9.08 MiB / 149.36 MiB [-->______________________________________________] 6.08% 2.43 MiB p/s ETA 57s9.48 MiB / 149.36 MiB [--->_____________________________________________] 6.35% 2.43 MiB p/s ETA 57s9.92 MiB / 149.36 MiB [--->_____________________________________________] 6.64% 2.40 MiB p/s ETA 58s10.20 MiB / 149.36 MiB [--->____________________________________________] 6.83% 2.40 MiB p/s ETA 58s10.55 MiB / 149.36 MiB [--->____________________________________________] 7.06% 2.40 MiB p/s ETA 57s10.70 MiB / 149.36 MiB [--->____________________________________________] 7.17% 2.33 MiB p/s ETA 59s10.95 MiB / 149.36 MiB [--->____________________________________________] 7.33% 2.33 MiB p/s ETA 59s11.33 MiB / 149.36 MiB [--->____________________________________________] 7.58% 2.33 MiB p/s ETA 59s11.70 MiB / 149.36 MiB [--->___________________________________________] 7.84% 2.28 MiB p/s ETA 1m0s12.05 MiB / 149.36 MiB [--->___________________________________________] 8.07% 2.28 MiB p/s ETA 1m0s12.48 MiB / 149.36 MiB [---->___________________________________________] 8.36% 2.28 MiB p/s ETA 59s12.70 MiB / 149.36 MiB [--->___________________________________________] 8.50% 2.24 MiB p/s ETA 1m0s13.17 MiB / 149.36 MiB [---->__________________________________________] 8.82% 2.24 MiB p/s ETA 1m0s13.33 MiB / 149.36 MiB [---->__________________________________________] 8.92% 2.24 MiB p/s ETA 1m0s13.45 MiB / 149.36 MiB [---->__________________________________________] 9.01% 2.18 MiB p/s ETA 1m2s13.80 MiB / 149.36 MiB [---->__________________________________________] 9.24% 2.18 MiB p/s ETA 1m2s13.92 MiB / 149.36 MiB [---->__________________________________________] 9.32% 2.18 MiB p/s ETA 1m2s14.08 MiB / 149.36 MiB [---->__________________________________________] 9.43% 2.11 MiB p/s ETA 1m4s14.30 MiB / 149.36 MiB [---->__________________________________________] 9.57% 2.11 MiB p/s ETA 1m4s14.39 MiB / 149.36 MiB [---->__________________________________________] 9.63% 2.11 MiB p/s ETA 1m4s14.89 MiB / 149.36 MiB [---->__________________________________________] 9.97% 2.06 MiB p/s ETA 1m5s15.20 MiB / 149.36 MiB [---->_________________________________________] 10.18% 2.06 MiB p/s ETA 1m5s15.48 MiB / 149.36 MiB [---->_________________________________________] 10.37% 2.06 MiB p/s ETA 1m5s15.80 MiB / 149.36 MiB [---->_________________________________________] 10.58% 2.02 MiB p/s ETA 1m6s16.01 MiB / 149.36 MiB [---->_________________________________________] 10.72% 2.02 MiB p/s ETA 1m5s16.30 MiB / 149.36 MiB [----->________________________________________] 10.91% 2.02 MiB p/s ETA 1m5s16.55 MiB / 149.36 MiB [----->________________________________________] 11.08% 1.97 MiB p/s ETA 1m7s16.67 MiB / 149.36 MiB [----->________________________________________] 11.16% 1.97 MiB p/s ETA 1m7s17.08 MiB / 149.36 MiB [----->________________________________________] 11.43% 1.97 MiB p/s ETA 1m7s17.48 MiB / 149.36 MiB [----->________________________________________] 11.71% 1.95 MiB p/s ETA 1m7s17.86 MiB / 149.36 MiB [----->________________________________________] 11.96% 1.95 MiB p/s ETA 1m7s18.14 MiB / 149.36 MiB [----->________________________________________] 12.15% 1.95 MiB p/s ETA 1m7s18.23 MiB / 149.36 MiB [----->________________________________________] 12.21% 1.90 MiB p/s ETA 1m8s18.55 MiB / 149.36 MiB [----->________________________________________] 12.42% 1.90 MiB p/s ETA 1m8s18.86 MiB / 149.36 MiB [----->________________________________________] 12.63% 1.90 MiB p/s ETA 1m8s19.11 MiB / 149.36 MiB [----->________________________________________] 12.79% 1.87 MiB p/s ETA 1m9s19.36 MiB / 149.36 MiB [----->________________________________________] 12.96% 1.87 MiB p/s ETA 1m9s19.61 MiB / 149.36 MiB [------>_______________________________________] 13.13% 1.87 MiB p/s ETA 1m9s19.80 MiB / 149.36 MiB [----->_______________________________________] 13.25% 1.83 MiB p/s ETA 1m10s20.14 MiB / 149.36 MiB [------>______________________________________] 13.48% 1.83 MiB p/s ETA 1m10s20.33 MiB / 149.36 MiB [------>______________________________________] 13.61% 1.83 MiB p/s ETA 1m10s20.67 MiB / 149.36 MiB [------>______________________________________] 13.84% 1.80 MiB p/s ETA 1m11s20.92 MiB / 149.36 MiB [------>______________________________________] 14.01% 1.80 MiB p/s ETA 1m11s21.14 MiB / 149.36 MiB [------>______________________________________] 14.15% 1.80 MiB p/s ETA 1m11s21.42 MiB / 149.36 MiB [------>______________________________________] 14.34% 1.77 MiB p/s ETA 1m12s21.61 MiB / 149.36 MiB [------>______________________________________] 14.47% 1.77 MiB p/s ETA 1m12s21.67 MiB / 149.36 MiB [------>______________________________________] 14.51% 1.77 MiB p/s ETA 1m12s21.89 MiB / 149.36 MiB [------>______________________________________] 14.66% 1.70 MiB p/s ETA 1m14s22.11 MiB / 149.36 MiB [------>______________________________________] 14.80% 1.70 MiB p/s ETA 1m14s22.36 MiB / 149.36 MiB [------>______________________________________] 14.97% 1.70 MiB p/s ETA 1m14s22.36 MiB / 149.36 MiB [------>______________________________________] 14.97% 1.64 MiB p/s ETA 1m17s22.64 MiB / 149.36 MiB [------>______________________________________] 15.16% 1.64 MiB p/s ETA 1m17s22.89 MiB / 149.36 MiB [------>______________________________________] 15.33% 1.64 MiB p/s ETA 1m16s23.11 MiB / 149.36 MiB [------>______________________________________] 15.47% 1.62 MiB p/s ETA 1m18s23.39 MiB / 149.36 MiB [------->_____________________________________] 15.66% 1.62 MiB p/s ETA 1m17s23.78 MiB / 149.36 MiB [------->_____________________________________] 15.92% 1.62 MiB p/s ETA 1m17s24.08 MiB / 149.36 MiB [------->_____________________________________] 16.12% 1.62 MiB p/s ETA 1m17s24.39 MiB / 149.36 MiB [------->_____________________________________] 16.33% 1.62 MiB p/s ETA 1m17s24.70 MiB / 149.36 MiB [------->_____________________________________] 16.54% 1.62 MiB p/s ETA 1m17s24.98 MiB / 149.36 MiB [------->_____________________________________] 16.73% 1.61 MiB p/s ETA 1m17s25.23 MiB / 149.36 MiB [------->_____________________________________] 16.89% 1.61 MiB p/s ETA 1m17s25.33 MiB / 149.36 MiB [------->_____________________________________] 16.96% 1.61 MiB p/s ETA 1m16s25.61 MiB / 149.36 MiB [------->_____________________________________] 17.15% 1.57 MiB p/s ETA 1m18s25.67 MiB / 149.36 MiB [------->_____________________________________] 17.19% 1.57 MiB p/s ETA 1m18s25.80 MiB / 149.36 MiB [------->_____________________________________] 17.27% 1.57 MiB p/s ETA 1m18s25.98 MiB / 149.36 MiB [------->_____________________________________] 17.40% 1.51 MiB p/s ETA 1m21s26.20 MiB / 149.36 MiB [------->_____________________________________] 17.54% 1.51 MiB p/s ETA 1m21s26.39 MiB / 149.36 MiB [------->_____________________________________] 17.67% 1.51 MiB p/s ETA 1m21s26.64 MiB / 149.36 MiB [-------->____________________________________] 17.84% 1.49 MiB p/s ETA 1m22s26.89 MiB / 149.36 MiB [-------->____________________________________] 18.00% 1.49 MiB p/s ETA 1m22s27.23 MiB / 149.36 MiB [-------->____________________________________] 18.23% 1.49 MiB p/s ETA 1m22s27.36 MiB / 149.36 MiB [-------->____________________________________] 18.32% 1.47 MiB p/s ETA 1m23s27.62 MiB / 149.36 MiB [-------->____________________________________] 18.50% 1.47 MiB p/s ETA 1m22s27.80 MiB / 149.36 MiB [-------->____________________________________] 18.61% 1.47 MiB p/s ETA 1m22s27.89 MiB / 149.36 MiB [-------->____________________________________] 18.67% 1.43 MiB p/s ETA 1m24s28.20 MiB / 149.36 MiB [-------->____________________________________] 18.88% 1.43 MiB p/s ETA 1m24s28.42 MiB / 149.36 MiB [-------->____________________________________] 19.03% 1.43 MiB p/s ETA 1m24s28.61 MiB / 149.36 MiB [-------->____________________________________] 19.15% 1.41 MiB p/s ETA 1m25s28.83 MiB / 149.36 MiB [-------->____________________________________] 19.30% 1.41 MiB p/s ETA 1m25s29.05 MiB / 149.36 MiB [-------->____________________________________] 19.45% 1.41 MiB p/s ETA 1m25s29.26 MiB / 149.36 MiB [-------->____________________________________] 19.59% 1.39 MiB p/s ETA 1m26s29.55 MiB / 149.36 MiB [-------->____________________________________] 19.78% 1.39 MiB p/s ETA 1m25s29.73 MiB / 149.36 MiB [-------->____________________________________] 19.91% 1.39 MiB p/s ETA 1m25s29.94 MiB / 149.36 MiB [--------->___________________________________] 20.04% 1.38 MiB p/s ETA 1m26s30.09 MiB / 149.36 MiB [--------->___________________________________] 20.15% 1.38 MiB p/s ETA 1m26s30.34 MiB / 149.36 MiB [--------->___________________________________] 20.32% 1.38 MiB p/s ETA 1m26s30.58 MiB / 149.36 MiB [--------->___________________________________] 20.47% 1.36 MiB p/s ETA 1m27s30.73 MiB / 149.36 MiB [--------->___________________________________] 20.58% 1.36 MiB p/s ETA 1m27s30.98 MiB / 149.36 MiB [--------->___________________________________] 20.74% 1.36 MiB p/s ETA 1m27s31.20 MiB / 149.36 MiB [--------->___________________________________] 20.89% 1.34 MiB p/s ETA 1m28s31.39 MiB / 149.36 MiB [--------->___________________________________] 21.02% 1.34 MiB p/s ETA 1m28s31.61 MiB / 149.36 MiB [--------->___________________________________] 21.16% 1.34 MiB p/s ETA 1m28s31.75 MiB / 149.36 MiB [--------->___________________________________] 21.26% 1.31 MiB p/s ETA 1m29s32.06 MiB / 149.36 MiB [--------->___________________________________] 21.47% 1.31 MiB p/s ETA 1m29s32.34 MiB / 149.36 MiB [--------->___________________________________] 21.65% 1.31 MiB p/s ETA 1m29s32.48 MiB / 149.36 MiB [--------->___________________________________] 21.75% 1.30 MiB p/s ETA 1m29s32.70 MiB / 149.36 MiB [--------->___________________________________] 21.90% 1.30 MiB p/s ETA 1m29s32.92 MiB / 149.36 MiB [--------->___________________________________] 22.04% 1.30 MiB p/s ETA 1m29s33.14 MiB / 149.36 MiB [--------->___________________________________] 22.19% 1.29 MiB p/s ETA 1m30s33.36 MiB / 149.36 MiB [---------->__________________________________] 22.33% 1.29 MiB p/s ETA 1m29s33.42 MiB / 149.36 MiB [---------->__________________________________] 22.38% 1.29 MiB p/s ETA 1m29s33.67 MiB / 149.36 MiB [---------->__________________________________] 22.54% 1.26 MiB p/s ETA 1m31s33.86 MiB / 149.36 MiB [---------->__________________________________] 22.67% 1.26 MiB p/s ETA 1m31s34.01 MiB / 149.36 MiB [---------->__________________________________] 22.77% 1.26 MiB p/s ETA 1m31s34.26 MiB / 149.36 MiB [---------->__________________________________] 22.94% 1.25 MiB p/s ETA 1m32s34.45 MiB / 149.36 MiB [---------->__________________________________] 23.07% 1.25 MiB p/s ETA 1m32s34.70 MiB / 149.36 MiB [---------->__________________________________] 23.23% 1.25 MiB p/s ETA 1m32s34.95 MiB / 149.36 MiB [---------->__________________________________] 23.40% 1.24 MiB p/s ETA 1m32s35.17 MiB / 149.36 MiB [---------->__________________________________] 23.55% 1.24 MiB p/s ETA 1m32s35.42 MiB / 149.36 MiB [---------->__________________________________] 23.72% 1.24 MiB p/s ETA 1m31s35.67 MiB / 149.36 MiB [---------->__________________________________] 23.88% 1.24 MiB p/s ETA 1m31s35.83 MiB / 149.36 MiB [---------->__________________________________] 23.99% 1.24 MiB p/s ETA 1m31s35.98 MiB / 149.36 MiB [---------->__________________________________] 24.09% 1.24 MiB p/s ETA 1m31s36.01 MiB / 149.36 MiB [---------->__________________________________] 24.11% 1.19 MiB p/s ETA 1m34s36.17 MiB / 149.36 MiB [---------->__________________________________] 24.22% 1.19 MiB p/s ETA 1m34s36.36 MiB / 149.36 MiB [---------->__________________________________] 24.34% 1.19 MiB p/s ETA 1m34s36.55 MiB / 149.36 MiB [----------->_________________________________] 24.47% 1.17 MiB p/s ETA 1m36s36.86 MiB / 149.36 MiB [----------->_________________________________] 24.68% 1.17 MiB p/s ETA 1m35s37.08 MiB / 149.36 MiB [----------->_________________________________] 24.82% 1.17 MiB p/s ETA 1m35s37.39 MiB / 149.36 MiB [----------->_________________________________] 25.03% 1.19 MiB p/s ETA 1m34s37.64 MiB / 149.36 MiB [----------->_________________________________] 25.20% 1.19 MiB p/s ETA 1m33s37.84 MiB / 149.36 MiB [----------->_________________________________] 25.34% 1.19 MiB p/s ETA 1m33s38.12 MiB / 149.36 MiB [----------->_________________________________] 25.53% 1.19 MiB p/s ETA 1m33s38.39 MiB / 149.36 MiB [----------->_________________________________] 25.70% 1.19 MiB p/s ETA 1m33s38.56 MiB / 149.36 MiB [----------->_________________________________] 25.82% 1.19 MiB p/s ETA 1m33s38.80 MiB / 149.36 MiB [----------->_________________________________] 25.98% 1.19 MiB p/s ETA 1m33s38.95 MiB / 149.36 MiB [----------->_________________________________] 26.08% 1.19 MiB p/s ETA 1m33s39.20 MiB / 149.36 MiB [----------->_________________________________] 26.25% 1.19 MiB p/s ETA 1m32s39.33 MiB / 149.36 MiB [----------->_________________________________] 26.33% 1.17 MiB p/s ETA 1m34s39.42 MiB / 149.36 MiB [----------->_________________________________] 26.39% 1.17 MiB p/s ETA 1m34s39.64 MiB / 149.36 MiB [----------->_________________________________] 26.54% 1.17 MiB p/s ETA 1m33s39.80 MiB / 149.36 MiB [----------->_________________________________] 26.64% 1.14 MiB p/s ETA 1m35s39.92 MiB / 149.36 MiB [------------>________________________________] 26.73% 1.14 MiB p/s ETA 1m35s40.11 MiB / 149.36 MiB [------------>________________________________] 26.85% 1.14 MiB p/s ETA 1m35s40.36 MiB / 149.36 MiB [------------>________________________________] 27.02% 1.13 MiB p/s ETA 1m36s40.61 MiB / 149.36 MiB [------------>________________________________] 27.19% 1.13 MiB p/s ETA 1m36s40.80 MiB / 149.36 MiB [------------>________________________________] 27.31% 1.13 MiB p/s ETA 1m36s41.05 MiB / 149.36 MiB [------------>________________________________] 27.48% 1.13 MiB p/s ETA 1m35s41.31 MiB / 149.36 MiB [------------>________________________________] 27.66% 1.13 MiB p/s ETA 1m35s41.50 MiB / 149.36 MiB [------------>________________________________] 27.78% 1.13 MiB p/s ETA 1m35s41.78 MiB / 149.36 MiB [------------>________________________________] 27.97% 1.14 MiB p/s ETA 1m34s42.01 MiB / 149.36 MiB [------------>________________________________] 28.13% 1.14 MiB p/s ETA 1m34s42.17 MiB / 149.36 MiB [------------>________________________________] 28.23% 1.14 MiB p/s ETA 1m34s42.41 MiB / 149.36 MiB [------------>________________________________] 28.39% 1.13 MiB p/s ETA 1m34s42.61 MiB / 149.36 MiB [------------>________________________________] 28.53% 1.13 MiB p/s ETA 1m34s42.81 MiB / 149.36 MiB [------------>________________________________] 28.66% 1.13 MiB p/s ETA 1m34s43.17 MiB / 149.36 MiB [------------->_______________________________] 28.90% 1.14 MiB p/s ETA 1m33s43.55 MiB / 149.36 MiB [------------->_______________________________] 29.16% 1.14 MiB p/s ETA 1m32s43.89 MiB / 149.36 MiB [------------->_______________________________] 29.39% 1.14 MiB p/s ETA 1m32s44.20 MiB / 149.36 MiB [------------->_______________________________] 29.59% 1.18 MiB p/s ETA 1m29s44.39 MiB / 149.36 MiB [------------->_______________________________] 29.72% 1.18 MiB p/s ETA 1m29s44.73 MiB / 149.36 MiB [------------->_______________________________] 29.95% 1.18 MiB p/s ETA 1m28s44.98 MiB / 149.36 MiB [------------->_______________________________] 30.12% 1.18 MiB p/s ETA 1m28s45.20 MiB / 149.36 MiB [------------->_______________________________] 30.26% 1.18 MiB p/s ETA 1m27s45.42 MiB / 149.36 MiB [------------->_______________________________] 30.41% 1.18 MiB p/s ETA 1m27s45.61 MiB / 149.36 MiB [------------->_______________________________] 30.54% 1.18 MiB p/s ETA 1m28s45.80 MiB / 149.36 MiB [------------->_______________________________] 30.66% 1.18 MiB p/s ETA 1m28s46.20 MiB / 149.36 MiB [------------->_______________________________] 30.93% 1.18 MiB p/s ETA 1m27s46.48 MiB / 149.36 MiB [-------------->______________________________] 31.12% 1.19 MiB p/s ETA 1m26s46.73 MiB / 149.36 MiB [-------------->______________________________] 31.29% 1.19 MiB p/s ETA 1m25s46.95 MiB / 149.36 MiB [-------------->______________________________] 31.44% 1.19 MiB p/s ETA 1m25s47.23 MiB / 149.36 MiB [-------------->______________________________] 31.62% 1.20 MiB p/s ETA 1m25s47.51 MiB / 149.36 MiB [-------------->______________________________] 31.81% 1.20 MiB p/s ETA 1m25s47.70 MiB / 149.36 MiB [-------------->______________________________] 31.94% 1.20 MiB p/s ETA 1m24s47.89 MiB / 149.36 MiB [-------------->______________________________] 32.06% 1.19 MiB p/s ETA 1m25s48.17 MiB / 149.36 MiB [-------------->______________________________] 32.25% 1.19 MiB p/s ETA 1m24s48.33 MiB / 149.36 MiB [-------------->______________________________] 32.36% 1.19 MiB p/s ETA 1m24s48.61 MiB / 149.36 MiB [-------------->______________________________] 32.54% 1.19 MiB p/s ETA 1m24s48.76 MiB / 149.36 MiB [-------------->______________________________] 32.65% 1.19 MiB p/s ETA 1m24s48.95 MiB / 149.36 MiB [-------------->______________________________] 32.77% 1.19 MiB p/s ETA 1m24s49.30 MiB / 149.36 MiB [-------------->______________________________] 33.01% 1.19 MiB p/s ETA 1m24s49.45 MiB / 149.36 MiB [-------------->______________________________] 33.11% 1.19 MiB p/s ETA 1m24s49.73 MiB / 149.36 MiB [-------------->______________________________] 33.30% 1.19 MiB p/s ETA 1m23s49.98 MiB / 149.36 MiB [--------------->_____________________________] 33.47% 1.19 MiB p/s ETA 1m23s50.23 MiB / 149.36 MiB [--------------->_____________________________] 33.63% 1.19 MiB p/s ETA 1m23s50.48 MiB / 149.36 MiB [--------------->_____________________________] 33.80% 1.19 MiB p/s ETA 1m23s50.70 MiB / 149.36 MiB [--------------->_____________________________] 33.95% 1.19 MiB p/s ETA 1m23s50.89 MiB / 149.36 MiB [--------------->_____________________________] 34.07% 1.19 MiB p/s ETA 1m22s51.17 MiB / 149.36 MiB [--------------->_____________________________] 34.26% 1.19 MiB p/s ETA 1m22s51.39 MiB / 149.36 MiB [--------------->_____________________________] 34.41% 1.18 MiB p/s ETA 1m22s51.67 MiB / 149.36 MiB [--------------->_____________________________] 34.60% 1.18 MiB p/s ETA 1m22s51.89 MiB / 149.36 MiB [--------------->_____________________________] 34.74% 1.18 MiB p/s ETA 1m22s52.17 MiB / 149.36 MiB [--------------->_____________________________] 34.93% 1.19 MiB p/s ETA 1m21s52.39 MiB / 149.36 MiB [--------------->_____________________________] 35.08% 1.19 MiB p/s ETA 1m21s52.55 MiB / 149.36 MiB [--------------->_____________________________] 35.18% 1.19 MiB p/s ETA 1m21s52.80 MiB / 149.36 MiB [--------------->_____________________________] 35.35% 1.18 MiB p/s ETA 1m21s53.01 MiB / 149.36 MiB [--------------->_____________________________] 35.49% 1.18 MiB p/s ETA 1m21s53.23 MiB / 149.36 MiB [---------------->____________________________] 35.64% 1.18 MiB p/s ETA 1m21s53.45 MiB / 149.36 MiB [---------------->____________________________] 35.79% 1.18 MiB p/s ETA 1m21s53.61 MiB / 149.36 MiB [---------------->____________________________] 35.89% 1.18 MiB p/s ETA 1m21s53.92 MiB / 149.36 MiB [---------------->____________________________] 36.10% 1.18 MiB p/s ETA 1m21s54.11 MiB / 149.36 MiB [---------------->____________________________] 36.23% 1.17 MiB p/s ETA 1m21s54.23 MiB / 149.36 MiB [---------------->____________________________] 36.31% 1.17 MiB p/s ETA 1m21s54.58 MiB / 149.36 MiB [---------------->____________________________] 36.54% 1.17 MiB p/s ETA 1m20s54.83 MiB / 149.36 MiB [---------------->____________________________] 36.71% 1.17 MiB p/s ETA 1m20s54.89 MiB / 149.36 MiB [---------------->____________________________] 36.75% 1.17 MiB p/s ETA 1m20s55.01 MiB / 149.36 MiB [---------------->____________________________] 36.83% 1.17 MiB p/s ETA 1m20s55.26 MiB / 149.36 MiB [---------------->____________________________] 37.00% 1.14 MiB p/s ETA 1m22s55.45 MiB / 149.36 MiB [---------------->____________________________] 37.13% 1.14 MiB p/s ETA 1m22s55.61 MiB / 149.36 MiB [---------------->____________________________] 37.23% 1.14 MiB p/s ETA 1m21s55.95 MiB / 149.36 MiB [---------------->____________________________] 37.46% 1.14 MiB p/s ETA 1m21s56.17 MiB / 149.36 MiB [---------------->____________________________] 37.61% 1.14 MiB p/s ETA 1m21s56.33 MiB / 149.36 MiB [---------------->____________________________] 37.71% 1.14 MiB p/s ETA 1m21s56.55 MiB / 149.36 MiB [----------------->___________________________] 37.86% 1.13 MiB p/s ETA 1m21s56.81 MiB / 149.36 MiB [----------------->___________________________] 38.04% 1.13 MiB p/s ETA 1m21s56.95 MiB / 149.36 MiB [----------------->___________________________] 38.13% 1.13 MiB p/s ETA 1m21s56.95 MiB / 149.36 MiB [----------------->___________________________] 38.13% 1.10 MiB p/s ETA 1m23s57.20 MiB / 149.36 MiB [----------------->___________________________] 38.30% 1.10 MiB p/s ETA 1m23s57.39 MiB / 149.36 MiB [----------------->___________________________] 38.42% 1.10 MiB p/s ETA 1m23s57.67 MiB / 149.36 MiB [----------------->___________________________] 38.61% 1.11 MiB p/s ETA 1m22s57.86 MiB / 149.36 MiB [----------------->___________________________] 38.74% 1.11 MiB p/s ETA 1m22s58.01 MiB / 149.36 MiB [----------------->___________________________] 38.84% 1.11 MiB p/s ETA 1m22s58.17 MiB / 149.36 MiB [----------------->___________________________] 38.95% 1.09 MiB p/s ETA 1m23s58.28 MiB / 149.36 MiB [----------------->___________________________] 39.02% 1.09 MiB p/s ETA 1m23s58.42 MiB / 149.36 MiB [----------------->___________________________] 39.11% 1.09 MiB p/s ETA 1m23s58.53 MiB / 149.36 MiB [----------------->___________________________] 39.19% 1.06 MiB p/s ETA 1m25s58.70 MiB / 149.36 MiB [----------------->___________________________] 39.30% 1.06 MiB p/s ETA 1m25s58.91 MiB / 149.36 MiB [----------------->___________________________] 39.44% 1.06 MiB p/s ETA 1m25s59.01 MiB / 149.36 MiB [----------------->___________________________] 39.51% 1.04 MiB p/s ETA 1m26s59.28 MiB / 149.36 MiB [----------------->___________________________] 39.69% 1.04 MiB p/s ETA 1m26s59.62 MiB / 149.36 MiB [----------------->___________________________] 39.92% 1.04 MiB p/s ETA 1m25s59.75 MiB / 149.36 MiB [------------------>__________________________] 40.00% 1.06 MiB p/s ETA 1m24s60.06 MiB / 149.36 MiB [------------------>__________________________] 40.21% 1.06 MiB p/s ETA 1m24s60.23 MiB / 149.36 MiB [------------------>__________________________] 40.33% 1.06 MiB p/s ETA 1m24s60.44 MiB / 149.36 MiB [------------------>__________________________] 40.46% 1.06 MiB p/s ETA 1m23s60.67 MiB / 149.36 MiB [------------------>__________________________] 40.62% 1.06 MiB p/s ETA 1m23s60.81 MiB / 149.36 MiB [------------------>__________________________] 40.72% 1.06 MiB p/s ETA 1m23s61.03 MiB / 149.36 MiB [------------------>__________________________] 40.86% 1.06 MiB p/s ETA 1m23s61.19 MiB / 149.36 MiB [------------------>__________________________] 40.97% 1.06 MiB p/s ETA 1m23s61.33 MiB / 149.36 MiB [------------------>__________________________] 41.06% 1.06 MiB p/s ETA 1m23s61.61 MiB / 149.36 MiB [------------------>__________________________] 41.25% 1.05 MiB p/s ETA 1m23s61.89 MiB / 149.36 MiB [------------------>__________________________] 41.44% 1.05 MiB p/s ETA 1m23s62.14 MiB / 149.36 MiB [------------------>__________________________] 41.60% 1.05 MiB p/s ETA 1m22s62.34 MiB / 149.36 MiB [------------------>__________________________] 41.74% 1.06 MiB p/s ETA 1m21s62.41 MiB / 149.36 MiB [------------------>__________________________] 41.78% 1.06 MiB p/s ETA 1m21s62.67 MiB / 149.36 MiB [------------------>__________________________] 41.96% 1.06 MiB p/s ETA 1m21s62.92 MiB / 149.36 MiB [------------------>__________________________] 42.13% 1.06 MiB p/s ETA 1m21s63.20 MiB / 149.36 MiB [------------------->_________________________] 42.32% 1.06 MiB p/s ETA 1m21s63.48 MiB / 149.36 MiB [------------------->_________________________] 42.50% 1.06 MiB p/s ETA 1m21s63.67 MiB / 149.36 MiB [------------------->_________________________] 42.63% 1.07 MiB p/s ETA 1m20s63.92 MiB / 149.36 MiB [------------------->_________________________] 42.80% 1.07 MiB p/s ETA 1m19s64.14 MiB / 149.36 MiB [------------------->_________________________] 42.94% 1.07 MiB p/s ETA 1m19s64.30 MiB / 149.36 MiB [------------------->_________________________] 43.05% 1.07 MiB p/s ETA 1m19s64.61 MiB / 149.36 MiB [------------------->_________________________] 43.26% 1.07 MiB p/s ETA 1m19s64.86 MiB / 149.36 MiB [------------------->_________________________] 43.42% 1.07 MiB p/s ETA 1m19s65.23 MiB / 149.36 MiB [------------------->_________________________] 43.68% 1.10 MiB p/s ETA 1m16s65.80 MiB / 149.36 MiB [------------------->_________________________] 44.05% 1.10 MiB p/s ETA 1m16s66.17 MiB / 149.36 MiB [------------------->_________________________] 44.30% 1.10 MiB p/s ETA 1m15s66.80 MiB / 149.36 MiB [-------------------->_________________________] 44.72% 1.20 MiB p/s ETA 1m9s67.20 MiB / 149.36 MiB [-------------------->_________________________] 44.99% 1.20 MiB p/s ETA 1m8s67.45 MiB / 149.36 MiB [-------------------->_________________________] 45.16% 1.20 MiB p/s ETA 1m8s67.83 MiB / 149.36 MiB [-------------------->_________________________] 45.41% 1.23 MiB p/s ETA 1m6s68.08 MiB / 149.36 MiB [-------------------->_________________________] 45.58% 1.23 MiB p/s ETA 1m6s68.33 MiB / 149.36 MiB [--------------------->________________________] 45.75% 1.23 MiB p/s ETA 1m5s68.61 MiB / 149.36 MiB [--------------------->________________________] 45.94% 1.23 MiB p/s ETA 1m5s68.80 MiB / 149.36 MiB [--------------------->________________________] 46.06% 1.23 MiB p/s ETA 1m5s69.08 MiB / 149.36 MiB [--------------------->________________________] 46.25% 1.23 MiB p/s ETA 1m5s69.26 MiB / 149.36 MiB [--------------------->________________________] 46.37% 1.23 MiB p/s ETA 1m5s69.61 MiB / 149.36 MiB [--------------------->________________________] 46.60% 1.23 MiB p/s ETA 1m5s69.95 MiB / 149.36 MiB [--------------------->________________________] 46.83% 1.23 MiB p/s ETA 1m4s70.26 MiB / 149.36 MiB [--------------------->________________________] 47.04% 1.25 MiB p/s ETA 1m3s70.76 MiB / 149.36 MiB [--------------------->________________________] 47.38% 1.25 MiB p/s ETA 1m2s71.51 MiB / 149.36 MiB [---------------------->_______________________] 47.88% 1.25 MiB p/s ETA 1m2s71.80 MiB / 149.36 MiB [---------------------->________________________] 48.07% 1.34 MiB p/s ETA 57s72.48 MiB / 149.36 MiB [---------------------->________________________] 48.53% 1.34 MiB p/s ETA 57s72.80 MiB / 149.36 MiB [---------------------->________________________] 48.74% 1.34 MiB p/s ETA 57s73.30 MiB / 149.36 MiB [----------------------->_______________________] 49.07% 1.41 MiB p/s ETA 53s73.86 MiB / 149.36 MiB [----------------------->_______________________] 49.45% 1.41 MiB p/s ETA 53s74.08 MiB / 149.36 MiB [----------------------->_______________________] 49.60% 1.41 MiB p/s ETA 53s74.64 MiB / 149.36 MiB [----------------------->_______________________] 49.97% 1.47 MiB p/s ETA 50s74.98 MiB / 149.36 MiB [----------------------->_______________________] 50.20% 1.47 MiB p/s ETA 50s75.23 MiB / 149.36 MiB [----------------------->_______________________] 50.37% 1.47 MiB p/s ETA 50s75.45 MiB / 149.36 MiB [----------------------->_______________________] 50.52% 1.46 MiB p/s ETA 50s75.83 MiB / 149.36 MiB [----------------------->_______________________] 50.77% 1.46 MiB p/s ETA 50s76.20 MiB / 149.36 MiB [----------------------->_______________________] 51.02% 1.46 MiB p/s ETA 50s76.76 MiB / 149.36 MiB [------------------------>______________________] 51.40% 1.51 MiB p/s ETA 48s76.89 MiB / 149.36 MiB [------------------------>______________________] 51.48% 1.51 MiB p/s ETA 48s77.48 MiB / 149.36 MiB [------------------------>______________________] 51.88% 1.51 MiB p/s ETA 47s77.73 MiB / 149.36 MiB [------------------------>______________________] 52.04% 1.51 MiB p/s ETA 47s78.11 MiB / 149.36 MiB [------------------------>______________________] 52.30% 1.51 MiB p/s ETA 47s78.48 MiB / 149.36 MiB [------------------------>______________________] 52.55% 1.51 MiB p/s ETA 46s78.73 MiB / 149.36 MiB [------------------------>______________________] 52.71% 1.52 MiB p/s ETA 46s79.08 MiB / 149.36 MiB [------------------------>______________________] 52.94% 1.52 MiB p/s ETA 46s79.36 MiB / 149.36 MiB [------------------------>______________________] 53.13% 1.52 MiB p/s ETA 45s79.58 MiB / 149.36 MiB [------------------------->_____________________] 53.28% 1.52 MiB p/s ETA 46s79.98 MiB / 149.36 MiB [------------------------->_____________________] 53.55% 1.52 MiB p/s ETA 45s80.33 MiB / 149.36 MiB [------------------------->_____________________] 53.78% 1.52 MiB p/s ETA 45s80.67 MiB / 149.36 MiB [------------------------->_____________________] 54.01% 1.54 MiB p/s ETA 44s81.08 MiB / 149.36 MiB [------------------------->_____________________] 54.28% 1.54 MiB p/s ETA 44s81.26 MiB / 149.36 MiB [------------------------->_____________________] 54.41% 1.54 MiB p/s ETA 44s81.61 MiB / 149.36 MiB [------------------------->_____________________] 54.64% 1.54 MiB p/s ETA 44s81.86 MiB / 149.36 MiB [------------------------->_____________________] 54.81% 1.54 MiB p/s ETA 43s82.11 MiB / 149.36 MiB [------------------------->_____________________] 54.97% 1.54 MiB p/s ETA 43s82.39 MiB / 149.36 MiB [------------------------->_____________________] 55.16% 1.52 MiB p/s ETA 44s82.55 MiB / 149.36 MiB [------------------------->_____________________] 55.27% 1.52 MiB p/s ETA 43s82.80 MiB / 149.36 MiB [-------------------------->____________________] 55.43% 1.52 MiB p/s ETA 43s83.30 MiB / 149.36 MiB [-------------------------->____________________] 55.77% 1.52 MiB p/s ETA 43s83.42 MiB / 149.36 MiB [-------------------------->____________________] 55.85% 1.52 MiB p/s ETA 43s83.73 MiB / 149.36 MiB [-------------------------->____________________] 56.06% 1.52 MiB p/s ETA 43s83.92 MiB / 149.36 MiB [-------------------------->____________________] 56.19% 1.49 MiB p/s ETA 43s84.20 MiB / 149.36 MiB [-------------------------->____________________] 56.38% 1.49 MiB p/s ETA 43s84.36 MiB / 149.36 MiB [-------------------------->____________________] 56.48% 1.49 MiB p/s ETA 43s84.67 MiB / 149.36 MiB [-------------------------->____________________] 56.69% 1.47 MiB p/s ETA 43s84.86 MiB / 149.36 MiB [-------------------------->____________________] 56.82% 1.47 MiB p/s ETA 43s84.98 MiB / 149.36 MiB [-------------------------->____________________] 56.90% 1.47 MiB p/s ETA 43s85.30 MiB / 149.36 MiB [-------------------------->____________________] 57.11% 1.45 MiB p/s ETA 44s85.64 MiB / 149.36 MiB [-------------------------->____________________] 57.34% 1.45 MiB p/s ETA 44s85.92 MiB / 149.36 MiB [--------------------------->___________________] 57.53% 1.45 MiB p/s ETA 43s86.23 MiB / 149.36 MiB [--------------------------->___________________] 57.74% 1.45 MiB p/s ETA 43s86.48 MiB / 149.36 MiB [--------------------------->___________________] 57.90% 1.45 MiB p/s ETA 43s86.67 MiB / 149.36 MiB [--------------------------->___________________] 58.03% 1.45 MiB p/s ETA 43s86.98 MiB / 149.36 MiB [--------------------------->___________________] 58.24% 1.44 MiB p/s ETA 43s87.11 MiB / 149.36 MiB [--------------------------->___________________] 58.32% 1.44 MiB p/s ETA 43s87.26 MiB / 149.36 MiB [--------------------------->___________________] 58.43% 1.44 MiB p/s ETA 43s87.55 MiB / 149.36 MiB [--------------------------->___________________] 58.61% 1.41 MiB p/s ETA 43s87.76 MiB / 149.36 MiB [--------------------------->___________________] 58.76% 1.41 MiB p/s ETA 43s88.05 MiB / 149.36 MiB [--------------------------->___________________] 58.95% 1.41 MiB p/s ETA 43s88.36 MiB / 149.36 MiB [--------------------------->___________________] 59.16% 1.40 MiB p/s ETA 43s88.55 MiB / 149.36 MiB [--------------------------->___________________] 59.28% 1.40 MiB p/s ETA 43s88.89 MiB / 149.36 MiB [--------------------------->___________________] 59.51% 1.40 MiB p/s ETA 43s89.14 MiB / 149.36 MiB [---------------------------->__________________] 59.68% 1.40 MiB p/s ETA 43s89.45 MiB / 149.36 MiB [---------------------------->__________________] 59.89% 1.40 MiB p/s ETA 42s89.70 MiB / 149.36 MiB [---------------------------->__________________] 60.06% 1.40 MiB p/s ETA 42s89.92 MiB / 149.36 MiB [---------------------------->__________________] 60.20% 1.39 MiB p/s ETA 42s90.20 MiB / 149.36 MiB [---------------------------->__________________] 60.39% 1.39 MiB p/s ETA 42s90.42 MiB / 149.36 MiB [---------------------------->__________________] 60.54% 1.39 MiB p/s ETA 42s90.64 MiB / 149.36 MiB [---------------------------->__________________] 60.69% 1.38 MiB p/s ETA 42s90.95 MiB / 149.36 MiB [---------------------------->__________________] 60.89% 1.38 MiB p/s ETA 42s91.26 MiB / 149.36 MiB [---------------------------->__________________] 61.10% 1.38 MiB p/s ETA 42s91.61 MiB / 149.36 MiB [---------------------------->__________________] 61.33% 1.39 MiB p/s ETA 41s92.11 MiB / 149.36 MiB [---------------------------->__________________] 61.67% 1.39 MiB p/s ETA 41s92.33 MiB / 149.36 MiB [----------------------------->_________________] 61.82% 1.39 MiB p/s ETA 40s93.01 MiB / 149.36 MiB [----------------------------->_________________] 62.28% 1.46 MiB p/s ETA 38s93.51 MiB / 149.36 MiB [----------------------------->_________________] 62.61% 1.46 MiB p/s ETA 38s93.67 MiB / 149.36 MiB [----------------------------->_________________] 62.72% 1.46 MiB p/s ETA 38s94.33 MiB / 149.36 MiB [----------------------------->_________________] 63.15% 1.50 MiB p/s ETA 36s94.58 MiB / 149.36 MiB [----------------------------->_________________] 63.32% 1.50 MiB p/s ETA 36s94.76 MiB / 149.36 MiB [----------------------------->_________________] 63.45% 1.50 MiB p/s ETA 36s95.11 MiB / 149.36 MiB [----------------------------->_________________] 63.68% 1.49 MiB p/s ETA 36s95.20 MiB / 149.36 MiB [----------------------------->_________________] 63.74% 1.49 MiB p/s ETA 36s95.51 MiB / 149.36 MiB [------------------------------>________________] 63.95% 1.49 MiB p/s ETA 36s95.64 MiB / 149.36 MiB [------------------------------>________________] 64.03% 1.45 MiB p/s ETA 37s95.98 MiB / 149.36 MiB [------------------------------>________________] 64.26% 1.45 MiB p/s ETA 36s96.61 MiB / 149.36 MiB [------------------------------>________________] 64.68% 1.45 MiB p/s ETA 36s96.83 MiB / 149.36 MiB [------------------------------>________________] 64.83% 1.49 MiB p/s ETA 35s97.20 MiB / 149.36 MiB [------------------------------>________________] 65.08% 1.49 MiB p/s ETA 35s97.95 MiB / 149.36 MiB [------------------------------>________________] 65.58% 1.49 MiB p/s ETA 34s98.11 MiB / 149.36 MiB [------------------------------>________________] 65.69% 1.53 MiB p/s ETA 33s98.89 MiB / 149.36 MiB [------------------------------->_______________] 66.21% 1.53 MiB p/s ETA 33s99.20 MiB / 149.36 MiB [------------------------------->_______________] 66.42% 1.53 MiB p/s ETA 32s99.61 MiB / 149.36 MiB [------------------------------->_______________] 66.69% 1.59 MiB p/s ETA 31s100.05 MiB / 149.36 MiB [------------------------------>_______________] 66.98% 1.59 MiB p/s ETA 31s100.17 MiB / 149.36 MiB [------------------------------>_______________] 67.07% 1.59 MiB p/s ETA 30s100.55 MiB / 149.36 MiB [------------------------------>_______________] 67.32% 1.59 MiB p/s ETA 30s100.73 MiB / 149.36 MiB [------------------------------->______________] 67.44% 1.59 MiB p/s ETA 30s101.05 MiB / 149.36 MiB [------------------------------->______________] 67.65% 1.59 MiB p/s ETA 30s101.64 MiB / 149.36 MiB [------------------------------->______________] 68.05% 1.60 MiB p/s ETA 29s101.89 MiB / 149.36 MiB [------------------------------->______________] 68.22% 1.60 MiB p/s ETA 29s102.11 MiB / 149.36 MiB [------------------------------->______________] 68.36% 1.60 MiB p/s ETA 29s102.64 MiB / 149.36 MiB [------------------------------->______________] 68.72% 1.61 MiB p/s ETA 29s102.73 MiB / 149.36 MiB [------------------------------->______________] 68.78% 1.61 MiB p/s ETA 29s103.17 MiB / 149.36 MiB [------------------------------->______________] 69.08% 1.61 MiB p/s ETA 28s103.39 MiB / 149.36 MiB [------------------------------->______________] 69.22% 1.58 MiB p/s ETA 29s103.48 MiB / 149.36 MiB [------------------------------->______________] 69.28% 1.58 MiB p/s ETA 28s103.80 MiB / 149.36 MiB [------------------------------->______________] 69.49% 1.58 MiB p/s ETA 28s103.92 MiB / 149.36 MiB [-------------------------------->_____________] 69.58% 1.54 MiB p/s ETA 29s104.20 MiB / 149.36 MiB [-------------------------------->_____________] 69.77% 1.54 MiB p/s ETA 29s104.30 MiB / 149.36 MiB [-------------------------------->_____________] 69.83% 1.54 MiB p/s ETA 29s104.51 MiB / 149.36 MiB [-------------------------------->_____________] 69.98% 1.50 MiB p/s ETA 29s104.73 MiB / 149.36 MiB [-------------------------------->_____________] 70.12% 1.50 MiB p/s ETA 29s104.95 MiB / 149.36 MiB [-------------------------------->_____________] 70.27% 1.50 MiB p/s ETA 29s105.64 MiB / 149.36 MiB [-------------------------------->_____________] 70.73% 1.53 MiB p/s ETA 28s105.86 MiB / 149.36 MiB [-------------------------------->_____________] 70.88% 1.53 MiB p/s ETA 28s106.00 MiB / 149.36 MiB [-------------------------------->_____________] 70.97% 1.53 MiB p/s ETA 28s106.00 MiB / 149.36 MiB [-------------------------------->_____________] 70.97% 1.47 MiB p/s ETA 29s106.06 MiB / 149.36 MiB [-------------------------------->_____________] 71.01% 1.47 MiB p/s ETA 29s106.41 MiB / 149.36 MiB [-------------------------------->_____________] 71.24% 1.47 MiB p/s ETA 29s106.89 MiB / 149.36 MiB [-------------------------------->_____________] 71.57% 1.47 MiB p/s ETA 28s107.23 MiB / 149.36 MiB [--------------------------------->____________] 71.80% 1.47 MiB p/s ETA 28s107.58 MiB / 149.36 MiB [--------------------------------->____________] 72.03% 1.47 MiB p/s ETA 28s107.92 MiB / 149.36 MiB [--------------------------------->____________] 72.26% 1.48 MiB p/s ETA 27s108.19 MiB / 149.36 MiB [--------------------------------->____________] 72.43% 1.48 MiB p/s ETA 27s108.55 MiB / 149.36 MiB [--------------------------------->____________] 72.67% 1.48 MiB p/s ETA 27s108.76 MiB / 149.36 MiB [--------------------------------->____________] 72.82% 1.48 MiB p/s ETA 27s108.92 MiB / 149.36 MiB [--------------------------------->____________] 72.93% 1.48 MiB p/s ETA 27s109.30 MiB / 149.36 MiB [--------------------------------->____________] 73.18% 1.48 MiB p/s ETA 27s109.39 MiB / 149.36 MiB [--------------------------------->____________] 73.24% 1.45 MiB p/s ETA 27s109.95 MiB / 149.36 MiB [--------------------------------->____________] 73.62% 1.45 MiB p/s ETA 27s110.30 MiB / 149.36 MiB [--------------------------------->____________] 73.85% 1.45 MiB p/s ETA 26s110.58 MiB / 149.36 MiB [---------------------------------->___________] 74.03% 1.49 MiB p/s ETA 26s110.86 MiB / 149.36 MiB [---------------------------------->___________] 74.22% 1.49 MiB p/s ETA 25s111.05 MiB / 149.36 MiB [---------------------------------->___________] 74.35% 1.49 MiB p/s ETA 25s111.36 MiB / 149.36 MiB [---------------------------------->___________] 74.56% 1.47 MiB p/s ETA 25s111.64 MiB / 149.36 MiB [---------------------------------->___________] 74.75% 1.47 MiB p/s ETA 25s111.83 MiB / 149.36 MiB [---------------------------------->___________] 74.87% 1.47 MiB p/s ETA 25s112.08 MiB / 149.36 MiB [---------------------------------->___________] 75.04% 1.46 MiB p/s ETA 25s112.26 MiB / 149.36 MiB [---------------------------------->___________] 75.16% 1.46 MiB p/s ETA 25s112.55 MiB / 149.36 MiB [---------------------------------->___________] 75.35% 1.46 MiB p/s ETA 25s112.83 MiB / 149.36 MiB [---------------------------------->___________] 75.54% 1.44 MiB p/s ETA 25s112.98 MiB / 149.36 MiB [---------------------------------->___________] 75.65% 1.44 MiB p/s ETA 25s113.36 MiB / 149.36 MiB [---------------------------------->___________] 75.90% 1.44 MiB p/s ETA 24s113.89 MiB / 149.36 MiB [----------------------------------->__________] 76.25% 1.46 MiB p/s ETA 24s114.08 MiB / 149.36 MiB [----------------------------------->__________] 76.38% 1.46 MiB p/s ETA 24s114.61 MiB / 149.36 MiB [----------------------------------->__________] 76.73% 1.46 MiB p/s ETA 23s114.83 MiB / 149.36 MiB [----------------------------------->__________] 76.88% 1.47 MiB p/s ETA 23s115.14 MiB / 149.36 MiB [----------------------------------->__________] 77.09% 1.47 MiB p/s ETA 23s115.45 MiB / 149.36 MiB [----------------------------------->__________] 77.30% 1.47 MiB p/s ETA 23s115.61 MiB / 149.36 MiB [----------------------------------->__________] 77.40% 1.46 MiB p/s ETA 23s115.92 MiB / 149.36 MiB [----------------------------------->__________] 77.61% 1.46 MiB p/s ETA 22s116.14 MiB / 149.36 MiB [----------------------------------->__________] 77.76% 1.46 MiB p/s ETA 22s116.39 MiB / 149.36 MiB [----------------------------------->__________] 77.93% 1.45 MiB p/s ETA 22s116.70 MiB / 149.36 MiB [----------------------------------->__________] 78.14% 1.45 MiB p/s ETA 22s116.92 MiB / 149.36 MiB [------------------------------------>_________] 78.28% 1.45 MiB p/s ETA 22s117.20 MiB / 149.36 MiB [------------------------------------>_________] 78.47% 1.44 MiB p/s ETA 22s117.51 MiB / 149.36 MiB [------------------------------------>_________] 78.68% 1.44 MiB p/s ETA 22s117.70 MiB / 149.36 MiB [------------------------------------>_________] 78.80% 1.44 MiB p/s ETA 21s118.11 MiB / 149.36 MiB [------------------------------------>_________] 79.08% 1.45 MiB p/s ETA 21s118.42 MiB / 149.36 MiB [------------------------------------>_________] 79.29% 1.45 MiB p/s ETA 21s118.73 MiB / 149.36 MiB [------------------------------------>_________] 79.50% 1.45 MiB p/s ETA 21s119.05 MiB / 149.36 MiB [------------------------------------>_________] 79.70% 1.45 MiB p/s ETA 20s119.23 MiB / 149.36 MiB [------------------------------------>_________] 79.83% 1.45 MiB p/s ETA 20s119.48 MiB / 149.36 MiB [------------------------------------>_________] 80.00% 1.45 MiB p/s ETA 20s119.76 MiB / 149.36 MiB [------------------------------------>_________] 80.19% 1.44 MiB p/s ETA 20s119.98 MiB / 149.36 MiB [------------------------------------>_________] 80.33% 1.44 MiB p/s ETA 20s120.23 MiB / 149.36 MiB [------------------------------------->________] 80.50% 1.44 MiB p/s ETA 20s120.45 MiB / 149.36 MiB [------------------------------------->________] 80.65% 1.42 MiB p/s ETA 20s120.67 MiB / 149.36 MiB [------------------------------------->________] 80.79% 1.42 MiB p/s ETA 20s120.89 MiB / 149.36 MiB [------------------------------------->________] 80.94% 1.42 MiB p/s ETA 20s121.08 MiB / 149.36 MiB [------------------------------------->________] 81.06% 1.40 MiB p/s ETA 20s121.30 MiB / 149.36 MiB [------------------------------------->________] 81.21% 1.40 MiB p/s ETA 20s121.51 MiB / 149.36 MiB [------------------------------------->________] 81.36% 1.40 MiB p/s ETA 19s121.58 MiB / 149.36 MiB [------------------------------------->________] 81.40% 1.36 MiB p/s ETA 20s121.76 MiB / 149.36 MiB [------------------------------------->________] 81.52% 1.36 MiB p/s ETA 20s122.01 MiB / 149.36 MiB [------------------------------------->________] 81.69% 1.36 MiB p/s ETA 20s122.23 MiB / 149.36 MiB [------------------------------------->________] 81.84% 1.34 MiB p/s ETA 20s122.45 MiB / 149.36 MiB [------------------------------------->________] 81.98% 1.34 MiB p/s ETA 20s122.61 MiB / 149.36 MiB [------------------------------------->________] 82.09% 1.34 MiB p/s ETA 19s122.83 MiB / 149.36 MiB [------------------------------------->________] 82.24% 1.32 MiB p/s ETA 20s122.98 MiB / 149.36 MiB [------------------------------------->________] 82.34% 1.32 MiB p/s ETA 19s123.22 MiB / 149.36 MiB [------------------------------------->________] 82.50% 1.32 MiB p/s ETA 19s123.41 MiB / 149.36 MiB [-------------------------------------->_______] 82.62% 1.30 MiB p/s ETA 20s123.53 MiB / 149.36 MiB [-------------------------------------->_______] 82.71% 1.30 MiB p/s ETA 19s123.76 MiB / 149.36 MiB [-------------------------------------->_______] 82.86% 1.30 MiB p/s ETA 19s124.03 MiB / 149.36 MiB [-------------------------------------->_______] 83.04% 1.28 MiB p/s ETA 19s124.25 MiB / 149.36 MiB [-------------------------------------->_______] 83.19% 1.28 MiB p/s ETA 19s124.33 MiB / 149.36 MiB [-------------------------------------->_______] 83.24% 1.28 MiB p/s ETA 19s124.44 MiB / 149.36 MiB [-------------------------------------->_______] 83.31% 1.24 MiB p/s ETA 20s124.56 MiB / 149.36 MiB [-------------------------------------->_______] 83.40% 1.24 MiB p/s ETA 19s124.69 MiB / 149.36 MiB [-------------------------------------->_______] 83.48% 1.24 MiB p/s ETA 19s124.75 MiB / 149.36 MiB [-------------------------------------->_______] 83.52% 1.19 MiB p/s ETA 20s124.81 MiB / 149.36 MiB [-------------------------------------->_______] 83.56% 1.19 MiB p/s ETA 20s124.81 MiB / 149.36 MiB [-------------------------------------->_______] 83.56% 1.19 MiB p/s ETA 20s125.11 MiB / 149.36 MiB [-------------------------------------->_______] 83.76% 1.16 MiB p/s ETA 20s125.31 MiB / 149.36 MiB [-------------------------------------->_______] 83.90% 1.16 MiB p/s ETA 20s125.48 MiB / 149.36 MiB [-------------------------------------->_______] 84.01% 1.16 MiB p/s ETA 20s125.64 MiB / 149.36 MiB [-------------------------------------->_______] 84.12% 1.14 MiB p/s ETA 20s125.73 MiB / 149.36 MiB [-------------------------------------->_______] 84.18% 1.14 MiB p/s ETA 20s125.91 MiB / 149.36 MiB [-------------------------------------->_______] 84.30% 1.14 MiB p/s ETA 20s126.17 MiB / 149.36 MiB [-------------------------------------->_______] 84.47% 1.12 MiB p/s ETA 20s126.36 MiB / 149.36 MiB [-------------------------------------->_______] 84.60% 1.12 MiB p/s ETA 20s126.62 MiB / 149.36 MiB [-------------------------------------->_______] 84.78% 1.12 MiB p/s ETA 20s126.75 MiB / 149.36 MiB [--------------------------------------->______] 84.86% 1.11 MiB p/s ETA 20s126.83 MiB / 149.36 MiB [--------------------------------------->______] 84.91% 1.11 MiB p/s ETA 20s127.05 MiB / 149.36 MiB [--------------------------------------->______] 85.06% 1.11 MiB p/s ETA 20s127.28 MiB / 149.36 MiB [--------------------------------------->______] 85.22% 1.10 MiB p/s ETA 20s127.50 MiB / 149.36 MiB [--------------------------------------->______] 85.36% 1.10 MiB p/s ETA 19s127.75 MiB / 149.36 MiB [--------------------------------------->______] 85.53% 1.10 MiB p/s ETA 19s127.92 MiB / 149.36 MiB [--------------------------------------->______] 85.65% 1.10 MiB p/s ETA 19s128.20 MiB / 149.36 MiB [--------------------------------------->______] 85.83% 1.10 MiB p/s ETA 19s128.48 MiB / 149.36 MiB [--------------------------------------->______] 86.02% 1.10 MiB p/s ETA 19s128.67 MiB / 149.36 MiB [--------------------------------------->______] 86.15% 1.11 MiB p/s ETA 18s128.98 MiB / 149.36 MiB [--------------------------------------->______] 86.36% 1.11 MiB p/s ETA 18s129.42 MiB / 149.36 MiB [--------------------------------------->______] 86.65% 1.11 MiB p/s ETA 18s129.51 MiB / 149.36 MiB [--------------------------------------->______] 86.71% 1.12 MiB p/s ETA 17s130.05 MiB / 149.36 MiB [---------------------------------------->_____] 87.07% 1.12 MiB p/s ETA 17s130.23 MiB / 149.36 MiB [---------------------------------------->_____] 87.19% 1.12 MiB p/s ETA 17s130.51 MiB / 149.36 MiB [---------------------------------------->_____] 87.38% 1.16 MiB p/s ETA 16s130.76 MiB / 149.36 MiB [---------------------------------------->_____] 87.55% 1.16 MiB p/s ETA 16s130.95 MiB / 149.36 MiB [---------------------------------------->_____] 87.68% 1.16 MiB p/s ETA 15s131.23 MiB / 149.36 MiB [---------------------------------------->_____] 87.86% 1.16 MiB p/s ETA 15s131.42 MiB / 149.36 MiB [---------------------------------------->_____] 87.99% 1.16 MiB p/s ETA 15s131.70 MiB / 149.36 MiB [---------------------------------------->_____] 88.18% 1.16 MiB p/s ETA 15s131.95 MiB / 149.36 MiB [---------------------------------------->_____] 88.35% 1.16 MiB p/s ETA 14s132.14 MiB / 149.36 MiB [---------------------------------------->_____] 88.47% 1.16 MiB p/s ETA 14s132.36 MiB / 149.36 MiB [---------------------------------------->_____] 88.62% 1.16 MiB p/s ETA 14s132.58 MiB / 149.36 MiB [---------------------------------------->_____] 88.76% 1.16 MiB p/s ETA 14s132.80 MiB / 149.36 MiB [---------------------------------------->_____] 88.91% 1.16 MiB p/s ETA 14s133.05 MiB / 149.36 MiB [---------------------------------------->_____] 89.08% 1.16 MiB p/s ETA 14s133.23 MiB / 149.36 MiB [----------------------------------------->____] 89.20% 1.15 MiB p/s ETA 13s133.55 MiB / 149.36 MiB [----------------------------------------->____] 89.41% 1.15 MiB p/s ETA 13s133.76 MiB / 149.36 MiB [----------------------------------------->____] 89.56% 1.15 MiB p/s ETA 13s133.89 MiB / 149.36 MiB [----------------------------------------->____] 89.64% 1.15 MiB p/s ETA 13s134.11 MiB / 149.36 MiB [----------------------------------------->____] 89.79% 1.15 MiB p/s ETA 13s134.42 MiB / 149.36 MiB [----------------------------------------->____] 90.00% 1.15 MiB p/s ETA 13s134.70 MiB / 149.36 MiB [----------------------------------------->____] 90.19% 1.16 MiB p/s ETA 12s134.95 MiB / 149.36 MiB [----------------------------------------->____] 90.35% 1.16 MiB p/s ETA 12s135.17 MiB / 149.36 MiB [----------------------------------------->____] 90.50% 1.16 MiB p/s ETA 12s135.48 MiB / 149.36 MiB [----------------------------------------->____] 90.71% 1.17 MiB p/s ETA 11s135.80 MiB / 149.36 MiB [----------------------------------------->____] 90.92% 1.17 MiB p/s ETA 11s135.98 MiB / 149.36 MiB [----------------------------------------->____] 91.04% 1.17 MiB p/s ETA 11s136.11 MiB / 149.36 MiB [----------------------------------------->____] 91.13% 1.16 MiB p/s ETA 11s136.26 MiB / 149.36 MiB [----------------------------------------->____] 91.23% 1.16 MiB p/s ETA 11s136.58 MiB / 149.36 MiB [------------------------------------------>___] 91.44% 1.16 MiB p/s ETA 10s136.89 MiB / 149.36 MiB [------------------------------------------>___] 91.65% 1.17 MiB p/s ETA 10s137.08 MiB / 149.36 MiB [------------------------------------------>___] 91.78% 1.17 MiB p/s ETA 10s137.42 MiB / 149.36 MiB [------------------------------------------>___] 92.01% 1.17 MiB p/s ETA 10s137.61 MiB / 149.36 MiB [------------------------------------------>___] 92.13% 1.17 MiB p/s ETA 10s137.76 MiB / 149.36 MiB [------------------------------------------->___] 92.24% 1.17 MiB p/s ETA 9s138.01 MiB / 149.36 MiB [------------------------------------------->___] 92.40% 1.17 MiB p/s ETA 9s138.23 MiB / 149.36 MiB [------------------------------------------->___] 92.55% 1.16 MiB p/s ETA 9s138.45 MiB / 149.36 MiB [------------------------------------------->___] 92.70% 1.16 MiB p/s ETA 9s138.83 MiB / 149.36 MiB [------------------------------------------->___] 92.95% 1.16 MiB p/s ETA 9s138.98 MiB / 149.36 MiB [------------------------------------------->___] 93.05% 1.17 MiB p/s ETA 8s139.17 MiB / 149.36 MiB [------------------------------------------->___] 93.18% 1.17 MiB p/s ETA 8s139.30 MiB / 149.36 MiB [------------------------------------------->___] 93.26% 1.17 MiB p/s ETA 8s139.30 MiB / 149.36 MiB [------------------------------------------->___] 93.26% 1.13 MiB p/s ETA 8s139.48 MiB / 149.36 MiB [------------------------------------------->___] 93.39% 1.13 MiB p/s ETA 8s139.64 MiB / 149.36 MiB [------------------------------------------->___] 93.49% 1.13 MiB p/s ETA 8s139.83 MiB / 149.36 MiB [-------------------------------------------->__] 93.62% 1.11 MiB p/s ETA 8s140.05 MiB / 149.36 MiB [-------------------------------------------->__] 93.76% 1.11 MiB p/s ETA 8s140.17 MiB / 149.36 MiB [-------------------------------------------->__] 93.85% 1.11 MiB p/s ETA 8s140.39 MiB / 149.36 MiB [-------------------------------------------->__] 93.99% 1.10 MiB p/s ETA 8s140.42 MiB / 149.36 MiB [-------------------------------------------->__] 94.02% 1.10 MiB p/s ETA 8s140.64 MiB / 149.36 MiB [-------------------------------------------->__] 94.16% 1.10 MiB p/s ETA 7s140.95 MiB / 149.36 MiB [-------------------------------------------->__] 94.37% 1.09 MiB p/s ETA 7s141.11 MiB / 149.36 MiB [-------------------------------------------->__] 94.48% 1.09 MiB p/s ETA 7s141.61 MiB / 149.36 MiB [-------------------------------------------->__] 94.81% 1.09 MiB p/s ETA 7s141.73 MiB / 149.36 MiB [-------------------------------------------->__] 94.89% 1.10 MiB p/s ETA 6s141.83 MiB / 149.36 MiB [-------------------------------------------->__] 94.96% 1.10 MiB p/s ETA 6s142.05 MiB / 149.36 MiB [-------------------------------------------->__] 95.10% 1.10 MiB p/s ETA 6s142.23 MiB / 149.36 MiB [-------------------------------------------->__] 95.23% 1.09 MiB p/s ETA 6s142.45 MiB / 149.36 MiB [-------------------------------------------->__] 95.38% 1.09 MiB p/s ETA 6s142.70 MiB / 149.36 MiB [-------------------------------------------->__] 95.54% 1.09 MiB p/s ETA 6s142.86 MiB / 149.36 MiB [-------------------------------------------->__] 95.65% 1.08 MiB p/s ETA 5s143.05 MiB / 149.36 MiB [--------------------------------------------->_] 95.77% 1.08 MiB p/s ETA 5s143.26 MiB / 149.36 MiB [--------------------------------------------->_] 95.92% 1.08 MiB p/s ETA 5s143.55 MiB / 149.36 MiB [--------------------------------------------->_] 96.11% 1.09 MiB p/s ETA 5s143.84 MiB / 149.36 MiB [--------------------------------------------->_] 96.31% 1.09 MiB p/s ETA 5s144.01 MiB / 149.36 MiB [--------------------------------------------->_] 96.42% 1.09 MiB p/s ETA 4s144.26 MiB / 149.36 MiB [--------------------------------------------->_] 96.59% 1.10 MiB p/s ETA 4s144.45 MiB / 149.36 MiB [--------------------------------------------->_] 96.71% 1.10 MiB p/s ETA 4s144.55 MiB / 149.36 MiB [--------------------------------------------->_] 96.78% 1.10 MiB p/s ETA 4s144.76 MiB / 149.36 MiB [--------------------------------------------->_] 96.92% 1.08 MiB p/s ETA 4s144.83 MiB / 149.36 MiB [--------------------------------------------->_] 96.97% 1.08 MiB p/s ETA 4s145.01 MiB / 149.36 MiB [--------------------------------------------->_] 97.09% 1.08 MiB p/s ETA 4s145.20 MiB / 149.36 MiB [--------------------------------------------->_] 97.22% 1.06 MiB p/s ETA 3s145.36 MiB / 149.36 MiB [--------------------------------------------->_] 97.32% 1.06 MiB p/s ETA 3s145.58 MiB / 149.36 MiB [--------------------------------------------->_] 97.47% 1.06 MiB p/s ETA 3s145.73 MiB / 149.36 MiB [--------------------------------------------->_] 97.57% 1.04 MiB p/s ETA 3s145.95 MiB / 149.36 MiB [--------------------------------------------->_] 97.72% 1.04 MiB p/s ETA 3s146.14 MiB / 149.36 MiB [--------------------------------------------->_] 97.84% 1.04 MiB p/s ETA 3s146.23 MiB / 149.36 MiB [---------------------------------------------->] 97.91% 1.03 MiB p/s ETA 3s146.50 MiB / 149.36 MiB [---------------------------------------------->] 98.08% 1.03 MiB p/s ETA 2s146.73 MiB / 149.36 MiB [---------------------------------------------->] 98.24% 1.03 MiB p/s ETA 2s146.92 MiB / 149.36 MiB [---------------------------------------------->] 98.37% 1.04 MiB p/s ETA 2s147.08 MiB / 149.36 MiB [---------------------------------------------->] 98.47% 1.04 MiB p/s ETA 2s147.23 MiB / 149.36 MiB [---------------------------------------------->] 98.58% 1.04 MiB p/s ETA 2s147.47 MiB / 149.36 MiB [---------------------------------------------->] 98.73% 1.03 MiB p/s ETA 1s147.72 MiB / 149.36 MiB [---------------------------------------------->] 98.90% 1.03 MiB p/s ETA 1s147.91 MiB / 149.36 MiB [---------------------------------------------->] 99.03% 1.03 MiB p/s ETA 1s148.16 MiB / 149.36 MiB [---------------------------------------------->] 99.19% 1.04 MiB p/s ETA 1s148.34 MiB / 149.36 MiB [---------------------------------------------->] 99.32% 1.04 MiB p/s ETA 0s148.58 MiB / 149.36 MiB [---------------------------------------------->] 99.48% 1.04 MiB p/s ETA 0s148.78 MiB / 149.36 MiB [---------------------------------------------->] 99.61% 1.04 MiB p/s ETA 0s148.98 MiB / 149.36 MiB [---------------------------------------------->] 99.75% 1.04 MiB p/s ETA 0s149.23 MiB / 149.36 MiB [---------------------------------------------->] 99.92% 1.04 MiB p/s ETA 0s149.36 MiB / 149.36 MiB [--------------------------------------------->] 100.00% 1.03 MiB p/s ETA 0s149.36 MiB / 149.36 MiB [--------------------------------------------->] 100.00% 1.03 MiB p/s ETA 0s149.36 MiB / 149.36 MiB [--------------------------------------------->] 100.00% 1.03 MiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 989.81 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 989.81 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 989.81 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 925.96 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 925.96 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 925.96 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 866.22 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 866.22 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 866.22 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------->] 100.00% 810.33 KiB p/s ETA 0s149.36 MiB / 149.36 MiB [------------------------------------------------] 100.00% 1.25 MiB p/s 2m0s2026-12-27T09:53:06+07:00	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-27T09:53:06+07:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-27T09:53:06+07:00	INFO	[secret] Secret scanning is enabled
2026-12-27T09:53:06+07:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-27T09:53:06+07:00	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-27T09:53:06+07:00	INFO	Number of language-specific files	num=9
2026-12-27T09:53:06+07:00	INFO	[cargo] Detecting vulnerabilities...
2026-12-27T09:53:06+07:00	INFO	[pom] Detecting vulnerabilities...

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
End status: 160 dirs visited, 1270 inodes visited, 9 Extract calls, 45.008083ms elapsed, 45.008ms wall time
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

2026-12-27T09:53:42+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "XHSBu", "with_units": true}
Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 128
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 141
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 92
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
Email: mp3wizard <mp3wizard@gmail.com>
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-5533-3333656744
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-5533-3333656744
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
Repository: file://~/Public/Claude%20Proxy/rtk/.claude/worktrees/laughing-faraday-f61169
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-5533-3333656744
Timestamp: 2026-10-11 15:24:43 +0000

2026-12-27T09:53:43+07:00	info-0	trufflehog	finished scanning	{"chunks": 7999, "bytes": 6802523, "verified_secrets": 0, "unverified_secrets": 17, "scan_duration": "1.378844625s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":13,"Misses":3,"HitsWasted":0,"AttemptsSaved":13,"VerificationTimeSpentMS":0}}
````

### trufflehog-full
````
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-27T09:53:44+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "WImMw", "with_units": true}
2026-12-27T09:53:46+07:00	info-0	trufflehog	finished scanning	{"chunks": 33633, "bytes": 28277989, "verified_secrets": 0, "unverified_secrets": 0, "scan_duration": "2.193302667s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":15,"Misses":6,"HitsWasted":0,"AttemptsSaved":15,"VerificationTimeSpentMS":775}}
````

### bandit
````
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.14.9
Run started:2026-12-27 02:53:12.072226+00:00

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

### semgrep-owasp
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 12 files tracked by git with 560 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>       5      12          Community     560                                                                
  ts               71       9                                                                                           
  python          147       3                                                                                           
                                                                                                                        
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 0 (0 blocking)
 • Rules run: 223
 • Targets scanned: 12
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Not matching --include patterns: 659
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 223 rules on 12 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)
````

### semgrep-python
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
   ◦ Not matching --include patterns: 668
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 151 rules on 3 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)
````

### semgrep-secrets
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 660 files tracked by git with 52 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      36     660          Community      52                                                                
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
 • Targets scanned: 660
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 45 rules on 660 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)
````

### semgrep-default
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 660 files tracked by git with 23 Code rules:
                                                                                                                        
  Language   Rules   Files          Origin      Rules                                                                   
 ──────────────────────────        ───────────────────                                                                  
  rust          11     270          Community      23                                                                   
  bash           1      22                                                                                              
  yaml          12      11                                                                                              
  ts             1       9                                                                                              
  json           1       6                                                                                              
  python         1       3                                                                                              
  js             1       1                                                                                              
  ruby           1       1                                                                                              
                                                                                                                        
                     
                     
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
 • Rules run: 22
 • Targets scanned: 323
 • Parsed lines: ~99.9%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 22 rules on 323 files: 106 findings.
````

### mcp-exfil
````
============================================================
  MCP Data Exfiltration Scanner v1.0
============================================================
Scan target: .
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261227_095325.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261227_095325.txt
````

### apts
````

### APTS Audit Log
- **Log:** `/tmp/css-scan-20261227T025101Z.jsonl`
- **Tool runs recorded:** 14 (measured: 14, asserted: 0)
- **Standard:** OWASP APTS § Auditability
````
