# Security Audit — 2026-12-31

## Summary
- Issues found: 14 (13 carried, 1 new low) | Auto-fixed: 0 | Unresolved: 14; none HIGH or CRITICAL
- Status: ISSUES REMAINING
- Merged: `origin/develop` @ 33b7d8bb on top of `fork/develop` @ 9e9235b2 (22 commits, no conflicts): bounded `read --tail-lines`, dependency bumps (rusqlite 0.44, htmd 0.8, getrandom, which, libc), GitHub Actions bumps.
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
| 14 | `src/cmds/system/read.rs:395` (new upstream) | Codex: `--tail-lines 0` returns before opening the file, so a missing file or directory exits 0 silently | Low | Upstream code; not a vulnerability, not patched unattended. |

Items 1-4 were re-confirmed by today's scanners. Items 5-13 are carried from earlier audits and not re-reviewed; line numbers are as recorded then.

## Reviewed, judged false positive or informational
- semgrep `rust` + `github-actions`: 106 findings, same total as last audit. `p/secrets` 0, `p/python` 0.
- gitleaks and TruffleHog (20 unverified: 19 JDBC in old audit reports and `src/filters/liquibase.toml` sample output, 1 URI in `tests/init_dependency_test.rs`): fixtures, examples and quotes in old audit reports.
- config-audit: hits include this machine's local settings; output omitted because it lists personal settings.
- bandit: 9 Low. mcp-exfil-scan: clean.
- skillspector (score 100/100) HIGH hits in repo `.claude/`: each flagged location opened or matched to its file's content; all are documentation (commands that are forbidden or shown as examples, worktree flags, test assertions). Judged false positive.
- skill-audit: CRITICAL on `security-guardian` (injection examples) and `ship` (release `git push` / `cargo install` steps), HIGH on `performance` (`sudo dtrace` profiling docs). Documentation, judged false positive.
- config-audit: 21 CRITICAL and 11 HIGH, all under installed skills and plugins of this machine, none under this repository.
- semgrep `p/owasp-top-ten`: 34 findings, the same rules as `p/github-actions` (mutable action tag, `secrets-inherit`); covered by items 3 and 4.
- This merge changed no `.claude/` file.
- Codex nits in the new `read.rs` code: stream fallback copies the tail (peak memory can nearly double), in-place rewrite race, CRLF chunk-boundary test does not straddle a boundary, FIFO test can hang.

## Validators
- Codex: no Critical or Major findings in the merge; safe to merge. Three action SHAs and 8 crate checksums matched upstream. Nothing built or tested by Codex.
- Jev, "this diff introduces an exploitable vulnerability, panic, or unsafe behavior change": `unsupported`, confidence 0.22, flagged for review.
- Jev, "no unresolved issue is HIGH/CRITICAL and no live credential was found" (judged on the issue summary): `verified`, confidence 0.98.

## Build
`cargo install --path . --force`: succeeded (rtk 0.49.0).

## Not run
CodeQL, mcp-scan (opt-in), Jev snippet triage (opt-in), mcps-audit, runtime review, `cargo test` (no local Rust edits).

## Raw Scanner Output
ANSI codes stripped, secrets redacted, author and email lines removed, local paths shortened, `config-audit` omitted.

### gitleaks
````
9:14AM INF 2753 commits scanned.
9:14AM INF scanned ~26248182 bytes (26.25 MB) in 1.81s
9:14AM WRN leaks found: 42
````

### semgrep-owasp-top-ten
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 661 files tracked by git with 560 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>       7     661          Community     560                                                                
  bash              1      22                                                                                           
  yaml             25      11                                                                                           
  ts               71       9                                                                                           
  json              3       6                                                                                           
  html              1       5                                                                                           
  python          147       3                                                                                           
  js               65       1                                                                                           
  ruby             43       1                                                                                           
                                                                                                                        
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 34 (34 blocking)
 • Rules run: 298
 • Targets scanned: 661
 • Parsed lines: ~99.9%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 298 rules on 661 files: 34 findings.
                    
                    
┌──────────────────┐
│ 34 Code Findings │
└──────────────────┘
                                                                                                             
    ./.github/workflows/cd.yml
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
                                                                                                             
    ./.github/workflows/ci.yml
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
                                                                                                                  
    ./.github/workflows/release.yml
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
                                                                                                                
    ./.github/workflows/stale.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/stale@v11

````

### semgrep-secrets
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 661 files tracked by git with 52 Code rules:
                                                                                                                        
  Language      Rules   Files          Origin      Rules                                                                
 ─────────────────────────────        ───────────────────                                                               
  <multilang>      36     661          Community      52                                                                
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
 • Targets scanned: 661
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 45 rules on 661 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

````

### semgrep-rust
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 661 files tracked by git with 11 Code rules:
                                                                                                                        
  Language   Rules   Files          Origin      Rules                                                                   
 ──────────────────────────        ───────────────────                                                                  
  rust          11     270          Community      11                                                                   
  bash           1      22                                                                                              
  yaml           1      11                                                                                              
  ts             1       9                                                                                              
  json           1       6                                                                                              
  python         1       3                                                                                              
  js             1       1                                                                                              
  ruby           1       1                                                                                              
                                                                                                                        
                    
                    
┌──────────────────┐
│ 72 Code Findings │
└──────────────────┘
                                                                                                             
    ./proxy/src/service/mod.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          101┆ let bin = std::env::current_exe().context("resolving rtk-proxy's own binary path")?;
                                                                                                          
    ./src/analytics/gain.rs
     ❱ rust.lang.security.unsafe-usage.unsafe-usage
          ❰❰ Blocking ❱❱
          Detected 'unsafe' usage, please audit for secure usage
          Details: https://sg.run/lqgo                          
                                                                
           36┆ let has_mode = unsafe { GetConsoleMode(stdout.as_raw_handle(), &mut mode) } != 0;
                                                                                                                  
    ./src/cmds/dotnet/dotnet_cmd.rs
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
                                                                                                                
    ./src/cmds/system/find_cmd.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          821┆ let tmp = std::env::temp_dir().to_string_lossy().into_owned();
                                                                                                              
    ./src/cmds/system/search.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          2374┆ let dir = [std::env::temp_dir().to_string_lossy().into_owned()];
                                                                                                           
    ./src/core/args_utils.rs
     ❱ rust.lang.security.args.args
          ❰❰ Blocking ❱❱
          args should not be used for security operations. From the docs: "The first element is traditionally
          the path of the executable, but it can be set to arbitrary text, and might not even exist. This    
          means this property should not be relied upon for security purposes."                              
          Details: https://sg.run/RADN                                                                       
                                                                                                             
           10┆ let raw_args: Vec<String> = std::env::args().collect();
                                                                                                    
    ./src/core/ask.rs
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
                                                                                                            
    ./src/core/file_access.rs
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
                                                                                                             
    ./src/core/pipeline_cmd.rs
     ❱ rust.lang.security.temp-dir.temp-dir
          ❰❰ Blocking ❱❱
          temp_dir should not be used for security operations. From the docs: 'The temporary directory may be
          shared among users, or between processes with different privileges; thus, the creation of any files
          or directories in the temporary directory must use a secure method to create a uniquely named file.
          Creating a file or directory with a fixed or predictable name may result in “insecure temporary    
          file” security vulnerabilities.'                                                                   
          Details: https://sg.run/qzEO                                                                       
                                                                                                             
          518┆ let file = std::env::temp_dir().join(format!("{safe}.md"));
                                                                                                               
    ./src/core/proxy_download.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          624┆ let exe = std::env::current_exe().expect("the test executable");
                                                                                                      
    ./src/core/shell.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          513┆ let current_exe = std::env::current_exe().expect("resolve current test executable");
                                                                                                       
    ./src/core/stream.rs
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
                                                                                                         
    ./src/core/task_cmd.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          877┆ let exe = std::env::current_exe().expect("the test executable");
                                                                                                          
    ./src/core/telemetry.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          1101┆ let exe = match std::env::current_exe() {
                                                                                                                   
    ./src/core/test_isolation/mod.rs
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
                                                                                                                       
    ./src/core/test_isolation/scratch.rs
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
                                                                                                      
    ./src/core/utils.rs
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
                                                                                                             
    ./src/core/windows_path.rs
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
                                                                                                          
    ./src/hooks/hook_cmd.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          978┆ let Ok(exe) = std::env::current_exe().and_then(std::fs::canonicalize) else {
                                                                                                          
    ./src/hooks/init/mod.rs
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
                                                                                                               
    ./src/hooks/session_start.rs
     ❱ rust.lang.security.current-exe.current-exe
          ❰❰ Blocking ❱❱
          current_exe should not be used for security operations. From the docs: "The output of this function
          should not be trusted for anything that might have security implications. Basically, if users can  
          run the executable, they can change the output arbitrarily."                                       
          Details: https://sg.run/AW1B                                                                       
                                                                                                             
          116┆ let exe = std::env::current_exe().context("resolve the rtk binary path")?;
                                                                                               
    ./src/lib.rs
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
                                                                                                     
    ./src/llm_proxy.rs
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
 • Findings: 72 (72 blocking)
 • Rules run: 11
 • Targets scanned: 323
 • Parsed lines: ~100.0%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 11 rules on 323 files: 72 findings.

````

### semgrep-github-actions
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 661 files tracked by git with 12 Code rules:
  Scanning 11 files with 11 yaml rules.
                
                
┌──────────────┐
│ Scan Summary │
└──────────────┘
✅ Scan completed successfully.
 • Findings: 34 (34 blocking)
 • Rules run: 11
 • Targets scanned: 11
 • Parsed lines: ~94.8%
 • Scan skipped: 
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 11 rules on 11 files: 34 findings.
                    
                    
┌──────────────────┐
│ 34 Code Findings │
└──────────────────┘
                                                                                                             
    ./.github/workflows/cd.yml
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
                                                                                                             
    ./.github/workflows/ci.yml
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
                                                                                                                  
    ./.github/workflows/release.yml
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
                                                                                                                
    ./.github/workflows/stale.yml
    ❯❱ yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag
          ❰❰ Blocking ❱❱
          GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently   
          repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-
          github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: 
          actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.                                         
          Details: https://sg.run/2LgAL                                                                       
                                                                                                              
           31┆ - uses: actions/stale@v11

````

### semgrep-python
````
               
               
┌─────────────┐
│ Scan Status │
└─────────────┘
  Scanning 661 files tracked by git with 151 Code rules:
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
   ◦ Files larger than  files 0.3 MB: 8
   ◦ Files matching .semgrepignore patterns: 437
 • Scan was limited to files tracked by git
 • For a detailed list of skipped files and lines, run semgrep with the --verbose flag
Ran 151 rules on 3 files: 0 findings.
(need more rules? `semgrep login` for additional free Semgrep Registry rules)

````

### trivy
````
2026-12-31T09:20:52+07:00	INFO	[vulndb] Need to update DB
2026-12-31T09:20:52+07:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-31T09:20:52+07:00	INFO	[vulndb] Downloading artifact...	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-31T09:26:23+07:00	INFO	[vulndb] Artifact successfully downloaded	repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-31T09:26:23+07:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-31T09:26:23+07:00	INFO	[secret] Secret scanning is enabled
2026-12-31T09:26:23+07:00	INFO	[secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-31T09:26:23+07:00	INFO	[secret] Please see https://trivy.dev/docs/v0.76/guide/scanner/secret#recommendation for faster secret detection
2026-12-31T09:26:23+07:00	INFO	Number of language-specific files	num=9
2026-12-31T09:26:23+07:00	INFO	[cargo] Detecting vulnerabilities...
2026-12-31T09:26:23+07:00	INFO	[pom] Detecting vulnerabilities...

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

### trufflehog
````
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

2026-12-31T09:19:49+07:00	info-0	trufflehog	running source	{"source_name": "trufflehog - git", "source_type": "SOURCE_TYPE_GIT", "source_id": 1, "job_id": 1, "source_manager_worker_id": "WluQg", "with_units": true}
Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 9
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 128
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: HTML
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 79
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 104
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 92
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 06f95bb65b56b83ba5658f772c2bd06a884f2cb4
File: Security reports/security-audit-2026-12-19.md
Line: 141
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-19 12:14:04 +0000

Found unverified result 🐷🔑❓
Verification issue: egress blocked: non-public address
Detector Type: URI
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 148289892d074c70091e61ef4d0eb22ea6775e47
File: tests/init_dependency_test.rs
Line: 476
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-12-15 18:42:48 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: a21df4cff711104cacfe9769c9010eb22f8893e4
File: Security reports/security-audit-2026-11-06.md
Line: 36
Repository: file://~/Public/Claude%20Proxy/rtk
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-8593-1329852764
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
Repository: file://~/Public/Claude%20Proxy/rtk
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
Repository: file://~/Public/Claude%20Proxy/rtk
Timestamp: 2026-11-05 04:26:21 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: d22fb59cbc5dd121ce8d1218104507c66ad67656
File: Security reports/security-audit-2026-11-05.md
Line: 284
Repository: file://~/Public/Claude%20Proxy/rtk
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
Repository: file://~/Public/Claude%20Proxy/rtk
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
Repository: file://~/Public/Claude%20Proxy/rtk
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-8593-1329852764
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
Repository: file://~/Public/Claude%20Proxy/rtk
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-8593-1329852764
Timestamp: 2026-10-11 15:24:43 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
File: src/filters/liquibase.toml
Line: 73
Repository: file://~/Public/Claude%20Proxy/rtk
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-8593-1329852764
Timestamp: 2026-04-05 13:28:02 +0000

Found unverified result 🐷🔑❓
Verification issue: unsupported subprotocol: oracle
(🔍 Using cached verification)
Detector Type: JDBC
Decoder Type: PLAIN
Raw result: [REDACTED]
Commit: 630f0a2800e311d7aee80a9edca22f9f50315f83
File: src/filters/liquibase.toml
Line: 78
Repository: file://~/Public/Claude%20Proxy/rtk
Repository_local_path: /var/folders/l4/ncm6zgrd36n9m26knx1f79rr0000gn/T/trufflehog-8593-1329852764
Timestamp: 2026-04-05 13:28:02 +0000

2026-12-31T09:19:50+07:00	info-0	trufflehog	finished scanning	{"chunks": 34333, "bytes": 28674967, "verified_secrets": 0, "unverified_secrets": 20, "scan_duration": "1.73453525s", "trufflehog_version": "3.100.1", "verification_caching": {"Hits":15,"Misses":6,"HitsWasted":0,"AttemptsSaved":15,"VerificationTimeSpentMS":900}}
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
End status: 160 dirs visited, 1271 inodes visited, 9 Extract calls, 35.686042ms elapsed, 35.688ms wall time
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

### bandit
````
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.14.9
Run started:2026-12-31 02:19:55.082860+00:00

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
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261231_091956.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/mcp-exfil-20261231_091956.txt
````

### skill-audit
````
== ./.claude/skills/security-guardian/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/security-guardian/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

== ./.claude/skills/pr-triage/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/pr-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

== ./.claude/skills/issue-triage/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/issue-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091956.txt

== ./.claude/skills/design-patterns/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/design-patterns/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

== ./.claude/skills/rtk-triage/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/rtk-triage/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

== ./.claude/skills/repo-recap/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/repo-recap/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

== ./.claude/skills/ship/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/ship/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091957.txt

== ./.claude/skills/performance/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/performance/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

== ./.claude/skills/code-simplifier/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/code-simplifier/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

== ./.claude/skills/rtk-tdd/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/rtk-tdd/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

== ./.claude/skills/tdd-rust/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/tdd-rust/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091958.txt

== ./.claude/skills/pr-review/SKILL.md
Skill Security Tester v2.0
==========================
Testing: ./.claude/skills/pr-review/SKILL.md
Report: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091959.txt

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

Full report saved to: ~/.claude/plugins/cache/claude-code-security-plugins/claude-code-security-plugins/1.11.1/.claude/skills/security-scanner/scripts/../reports/test-20261231_091959.txt

````

### skillspector
````

╭──────────────────────────────────────────────────────────────────────────────╮
│ SkillSpector Security Report                                                 │
╰────────────────────────────────── v2.13.7 ───────────────────────────────────╯

Skill: unknown
Source: ~/Public/Claude 
Proxy/rtk/.claude/worktrees/gracious-cohen-b3f24b/.claude
Input origin: ~/Public/Claude 
Proxy/rtk/.claude/worktrees/gracious-cohen-b3f24b/.claude
Input type: directory
Scanned: 2026-12-31 02:20:12 UTC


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

### APTS Audit Log
- **Log:** `/tmp/css-scan-20261231T021446Z.jsonl`
- **Tool runs recorded:** 16 (measured: 16, asserted: 0)
- **Standard:** OWASP APTS § Auditability
