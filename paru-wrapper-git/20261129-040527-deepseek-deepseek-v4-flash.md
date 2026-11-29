---
package: paru-wrapper-git
pkgver: 1.2.4.r1.g06c2ccb
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 12471
completion_tokens: 2085
total_tokens: 14556
cost: 0.00149769
execution_time: 17.73
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T04:05:27Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security concerns.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore with no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no security issues found.
  - file: paru-wrapper.install
    status: safe
    summary: Standard install script, no security issues.
---

Materializing paru-wrapper-git from local mirror...
Materialized paru-wrapper-git
Analyzing paru-wrapper-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and array assignments at the global/top-level scope. No command substitutions, function calls (outside of `pkgver()` and `package()` which are not executed during `--printsrcinfo`), or dangerous operations such as `curl`, `wget`, `eval`, or base64 decoding are present. The `source` array is a string assignment to a git URL; it does not trigger any network activity when sourcing the file. Running `makepkg --printsrcinfo` on this PKGBUILD will not execute any malicious code.</details>
<evidence></evidence>
<summary>No malicious code in top-level scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in top-level scope.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, .gitignore...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file is a standard Arch Linux package metadata declaration. It contains no executable code, no network requests, no obfuscated data, and no file operations beyond declaring the package's name, version, dependencies, and source location. The only source is the project's own upstream GitHub repository, which is expected for a `-git` package. The checksum is set to `SKIP`, which is normal for version-control-sourced packages and does not indicate malice. There is no evidence of any supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security concerns.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, .gitignore, paru-wrapper.install...
[1/4] Reviewing PKGBUILD, .gitignore, paru-wrapper.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security concerns.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` file used by Git to exclude certain files and directories from version control. The listed patterns (`src/`, `pkg/`, `paru-wrapper/`, `*.pkg.tar.*`) are typical for AUR package build artifacts and are not indicative of any malicious activity. There is no code, no network requests, no obfuscation, and no dangerous operations. The file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .gitignore with no malicious content.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, paru-wrapper.install...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore with no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a VCS package. It clones the project's own GitHub repository as its source, uses a SKIP checksum (required for VCS sources), and installs scripts and files into standard system locations. There are no encoded commands, unexpected network requests, or attempts to exfiltrate or modify system data. The dependencies are all standard Arch tools. The `install` script is referenced but not shown here; it would be evaluated separately if present. No malicious supply-chain indicators are present.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no security issues found.</summary>
</security_assessment>

[3/4] Reviewing paru-wrapper.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no security issues found.
LLM auditresponse for paru-wrapper.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR package `.install` script. It creates a symlink from the user&#x27;s `~/.local/bin/paru` to `/usr/bin/paru-wrapper`, handling ownership and directory creation appropriately. There are no network operations, obfuscated code, or suspicious commands. The script only performs local filesystem operations consistent with normal package installation workflows. The displayed plugin recommendations are informational and not executed.
</details>
<evidence></evidence>
<summary>Standard install script, no security issues.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed paru-wrapper.install. Status: SAFE -- Standard install script, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 12,471
  Completion Tokens: 2,085
  Total Tokens: 14,556
  Total Cost: $0.001498
  Execution Time: 17.73 seconds

Final Status: SAFE


No issues found.
