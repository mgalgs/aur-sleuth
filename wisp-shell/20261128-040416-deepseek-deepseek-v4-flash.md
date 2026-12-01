---
package: wisp-shell
pkgver: 3.2.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9492
completion_tokens: 991
total_tokens: 10483
cost: 0.00103266
execution_time: 10.89
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T04:04:15Z
file_verdicts:
  - file: wisp-shell.install
    status: safe
    summary: Standard install script with harmless user guidance.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no suspicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata, no security issues.
---

Materializing wisp-shell from local mirror...
Materialized wisp-shell
Analyzing wisp-shell AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable assignments at the top level: package metadata, dependencies, a source tarball URL with a pinned version tag, and a matching SHA-256 checksum. There are no command substitutions, backticks, `eval`, `curl`, `wget`, or any other code that would execute when the file is sourced by `makepkg --printsrcinfo`. The build, check, and package functions are defined but not invoked during this parsing step. No malicious content is present in the global scope, so running `makepkg --printsrcinfo` is safe.
</details>
<evidence></evidence>
<summary>No top-level code execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution; safe to parse.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, wisp-shell.install...
LLM auditresponse for wisp-shell.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux package install script (`wisp-shell.install`) that simply prints informational messages to the user during post-install and post-upgrade. It contains no network requests, file modifications, obfuscated code, or any other potentially dangerous operations. The messages advise the user on how to set wisp as their login shell (adding to `/etc/shells` and running `chsh`) and point to an example configuration file. This is normal packaging practice and does not indicate any supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard install script with harmless user guidance.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed wisp-shell.install. Status: SAFE -- Standard install script with harmless user guidance.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. It fetches the source tarball from the project's official GitHub repository using a pinned version tag and verifies it with a SHA256 checksum. Build and install steps are straightforward: running `make`, then copying the binary and documentation files into `$pkgdir`. There are no suspicious network requests, obfuscated code, or dangerous commands like `eval`, `curl`, or `wget`. No evidence of supply-chain attack or malicious injection.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no suspicious content.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no suspicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard .SRCINFO metadata file for an AUR package. It contains only package description, version, dependencies, and source information with a fixed SHA256 checksum. There is no executable code, no network requests, no obfuscation, and no deviation from normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard package metadata, no security issues.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,492
  Completion Tokens: 991
  Total Tokens: 10,483
  Total Cost: $0.001033
  Execution Time: 10.89 seconds

Final Status: SAFE


No issues found.
