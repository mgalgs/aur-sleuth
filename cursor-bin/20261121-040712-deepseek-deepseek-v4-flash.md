---
package: cursor-bin
pkgver: 3.31.15
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13314
completion_tokens: 6480
total_tokens: 19794
cost: 0.00236466
execution_time: 34.28
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:07:11Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard AUR binary package, no malicious activity.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore listing build artifacts; no security concerns.
  - file: rg.sh
    status: safe
    summary: Benign ripgrep argument wrapper; no malicious behavior detected.
  - file: .SRCINFO
    status: safe
    summary: Metadata-only manifest with pinned checksums. No anomalies found.
---

Materializing cursor-bin from local mirror...
Materialized cursor-bin
Analyzing cursor-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
Running `makepkg --printsrcinfo` only executes the global/top-level scope of the PKGBUILD. The PKGBUILD in question exclusively contains standard variable definitions, array assignments (such as `source`, `depends`, `sha512sums`), and a function definition (`package()`). There are no command substitutions, backticks, `eval` calls, or any other dangerous shell constructions at the top level that would execute a network request, exfiltrate data, or run untrusted code during the sourcing step. The contents of the `package()` function are safely deferred and will be audited separately; they do not execute during this parsing phase.
</details>
<evidence></evidence>
<summary>No malicious code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in global scope.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .gitignore...
[0/4] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch User Repository package for Cursor, an AI-first coding environment. It downloads the official upstream `.deb` binary from `downloads.cursor.com`, fetches helper scripts from the official Arch Linux packaging repository for VS Code, and includes a local `rg.sh` script. The `package()` function extracts the binary, creates necessary symlinks to system dependencies (node, ripgrep, xdg-open), and adapts the VS Code launcher scripts for Cursor by replacing paths and executable names. No network requests are made beyond fetching the declared sources. No obfuscated code, dangerous commands, or exfiltration of data is present. The `SKIP` checksum on the `.deb` is common for prebuilt binary packages where upstream does not publish a checksum and is not inherently malicious. All operations serve the legitimate purpose of installing and configuring the application.
</details>
<evidence></evidence>
<summary>Standard AUR binary package, no malicious activity.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, .gitignore, PKGBUILD, rg.sh...
[1/4] Reviewing .SRCINFO, .gitignore, rg.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR binary package, no malicious activity.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file for an AUR package repository. It lists build artifacts and generated files such as the downloaded AppImage, the packaged `.pkg.tar.zst` archive, and intermediate files under `pkg/` and `src/`. These entries are typical for keeping generated files out of version control. There is no executable code, no network activity, no obfuscation, and no suspicious file operations. The content is purely declarative and poses no security risk.
</details>
<evidence>
</evidence>
<summary>
Standard .gitignore listing build artifacts; no security concerns.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, rg.sh...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore listing build artifacts; no security concerns.
LLM auditresponse for rg.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a simple wrapper script that replaces the argument `--cursor-ignore` with `--ignore-file` before invoking `/usr/bin/rg`. It performs no network operations, no downloads, no file writes, no obfuscation, and no execution of untrusted content. The only operation is an argument substitution and an `exec` of the standard ripgrep binary, which is consistent with the package's expected functionality. No security issues found.
</details>
<evidence>
</evidence>
<summary>
Benign ripgrep argument wrapper; no malicious behavior detected.
</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed rg.sh. Status: SAFE -- Benign ripgrep argument wrapper; no malicious behavior detected.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a `.SRCINFO` metadata manifest for the AUR. It contains only declarative key-value pairs (dependencies, version, source URLs, and checksums). No executable code, scripts, or obfuscated commands are present. All source URLs point to the official Cursor upstream (`downloads.cursor.com`) and the official Arch Linux packaging repository (`gitlab.archlinux.org`), consistent with standard packaging practices for a fork. Crucially, every source entry is pinned with a valid SHA-512 checksum, which exceeds typical AUR integrity practices. There is no evidence of exfiltration, backdoors, injected code, or deviation from standard packaging metadata.
</details>
<evidence></evidence>
<summary>Metadata-only manifest with pinned checksums. No anomalies found.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata-only manifest with pinned checksums. No anomalies found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,314
  Completion Tokens: 6,480
  Total Tokens: 19,794
  Total Cost: $0.002365
  Execution Time: 34.28 seconds

Final Status: SAFE


No issues found.
