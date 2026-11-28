---
package: organicmaps
pkgver: 2026.11.11_39
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15023
completion_tokens: 2595
total_tokens: 17618
cost: 0.00181917
execution_time: 14.85
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T04:08:04Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard AUR .gitignore file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: README.md
    status: safe
    summary: Documentation with no executable or malicious content.
  - file: PKGBUILD
    status: safe
    summary: No malicious code; standard VCS PKGBUILD with minor permission issue.
  - file: organicmaps.desktop
    status: safe
    summary: Standard .desktop file, no security issues.
---

Materializing organicmaps from local mirror...
Materialized organicmaps
Analyzing organicmaps AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only static variable definitions (strings, arrays, parameter expansions) and function declarations. No command substitutions, backtick executions, or other runtime code that would execute during `makepkg --printsrcinfo` is present. The functions `prepare()`, `build()`, and `package()` are not called by this command, so their content is out of scope for this gate. There is no risk of executing malicious code during the sourcing step.
</details>
<evidence></evidence>
<summary>No dangerous global scope code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous global scope code; safe to parse.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, .gitignore...
[0/5] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file contains only standard patterns for ignoring compiled package archives (`*.zst`, `*.lz4`) and build directories (`pkg/`, `src/`). These are normal entries for an AUR package repository and do not exhibit any malicious behavior.</details>
<evidence></evidence>
<summary>Standard AUR .gitignore file, no security issues.</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, .gitignore, PKGBUILD, README.md...
[1/5] Reviewing .SRCINFO, PKGBUILD, README.md...
+ Reviewed .gitignore. Status: SAFE -- Standard AUR .gitignore file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is purely declarative metadata for an AUR package. It defines the package name, version, dependencies, and a single source file (`organicmaps.desktop`) with a valid SHA-256 checksum. There are no executable commands, scripts, or network requests embedded in this file. All listed dependencies are standard system libraries for a Qt6-based application. No obfuscation, suspicious operations, or indications of supply chain compromise are present.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, PKGBUILD, README.md, organicmaps.desktop...
[2/5] Reviewing PKGBUILD, README.md, organicmaps.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a README.md containing documentation for users on how to set up local mirrors to speed up package updates. It provides instructions for cloning repository mirrors and creating a small shell script for URL rewriting. All commands are intended to be run manually by the user in their own environment. There is no embedded executable code, no obfuscation, no unexpected network requests, and no operations that would execute automatically. The content is standard packaging advice and poses no security risk.
</details>
<evidence></evidence>
<summary>Documentation with no executable or malicious content.</summary>
</security_assessment>

[3/5] Reviewing PKGBUILD, organicmaps.desktop...
+ Reviewed README.md. Status: SAFE -- Documentation with no executable or malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a VCS-based package. It clones the upstream repository from the official GitHub source, checks out a specific tag, initializes submodules, and builds the desktop target. No obfuscated code, suspicious network requests, data exfiltration, or execution of untrusted content is present.  

One potential hygiene concern is the use of `install -dm777` to create a directory based on a JSON value inside the package data directory. While world-writable permissions (777) are excessive, this affects only the application's own data directory (`/usr/share/organicmaps/data/...`) and is not a supply-chain attack. It is a packaging quality issue, not malicious behavior.  

The optional `SOURCE_URL_REWRITER` environment variable allows local mirroring, which could theoretically be abused if set externally, but the PKGBUILD itself does not enable it by default or fetch from unexpected origins. This feature is consistent with developer convenience scripts and does not constitute an attack.
</details>
<evidence></evidence>
<summary>No malicious code; standard VCS PKGBUILD with minor permission issue.</summary>
</security_assessment>

[4/5] Reviewing organicmaps.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- No malicious code; standard VCS PKGBUILD with minor permission issue.
LLM auditresponse for organicmaps.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `organicmaps.desktop` is a standard Linux desktop entry file. It defines metadata such as name, comments, icon, executable path, categories, and keywords. The `Exec` line runs `OrganicMaps` with a `-data_path` argument pointing to `/usr/share/organicmaps/data`, which is normal for specifying the application's data directory. A commented-out icon line is present. There are no network requests, obfuscated code, file operations, or any behavior that deviates from legitimate packaging practices. No security concerns.
</details>
<evidence></evidence>
<summary>Standard .desktop file, no security issues.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed organicmaps.desktop. Status: SAFE -- Standard .desktop file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,023
  Completion Tokens: 2,595
  Total Tokens: 17,618
  Total Cost: $0.001819
  Execution Time: 14.85 seconds

Final Status: SAFE


No issues found.
