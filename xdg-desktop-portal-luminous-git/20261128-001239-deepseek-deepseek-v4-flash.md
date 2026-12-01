---
package: xdg-desktop-portal-luminous-git
pkgver: r78.7118cbe
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 7278
completion_tokens: 1423
total_tokens: 8701
cost: 0.00091116
execution_time: 16.36
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T00:12:39Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard AUR -git PKGBUILD, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Safe metadata file, no malicious content.
---

Materializing xdg-desktop-portal-luminous-git from local mirror...
Materialized xdg-desktop-portal-luminous-git
Analyzing xdg-desktop-portal-luminous-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains top-level variable assignments and function definitions (`pkgver()`, `build()`, `package()`). No code executes at global scope beyond setting variables, which is standard and harmless. The `sha256sums` entry is `SKIP`, but that does not affect the safety of sourcing the PKGBUILD. Since `makepkg --printsrcinfo` only sources the file and does not invoke any of the functions, there is no risk of executing malicious code at this step.
</details>
<evidence></evidence>
<summary>No malicious top-level code present; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code present; safe to source.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing PKGBUILD...
[0/2] Reviewing PKGBUILD, .SRCINFO...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR -git packaging practices. The source is pulled from the project's official GitHub repository (waycrate/xdg-desktop-portal-luminous). The build and package functions use standard meson/ninja steps with no suspicious commands. There is no obfuscated code, no unexpected network requests (only the declared git clone), and no dangerous operations like eval, base64, curl, or wget. The SKIP checksum is normal and required for VCS sources. No evidence of malicious behavior or supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard AUR -git PKGBUILD, no security issues.</summary>
</security_assessment>

[1/2] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR -git PKGBUILD, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a .SRCINFO metadata file for the AUR package xdg-desktop-portal-luminous-git. It contains only standard package metadata (name, version, dependencies, source URL). The source points to the official upstream GitHub repository (waycrate/xdg-desktop-portal-luminous). The checksums are set to SKIP, which is standard for VCS (git) packages. There is no executable code, no suspicious network requests, no obfuscation, and no system modification commands. The file is consistent with normal AUR packaging practices and contains no evidence of a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>Safe metadata file, no malicious content.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Safe metadata file, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 7,278
  Completion Tokens: 1,423
  Total Tokens: 8,701
  Total Cost: $0.000911
  Execution Time: 16.36 seconds

Final Status: SAFE


No issues found.
