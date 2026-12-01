---
package: astralparty-toys-linux
pkgver: 0.1.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8776
completion_tokens: 1312
total_tokens: 10088
cost: 0.00102600
execution_time: 15.77
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T04:07:32Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with pinned checksums and standard practices.
---

Materializing astralparty-toys-linux from local mirror...
Materialized astralparty-toys-linux
Analyzing astralparty-toys-linux AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains variable assignments and function definitions at the top level. No command substitutions, function calls, or any executable statements exist outside of the `build()` and `package()` functions. Sourcing this file to run `makepkg --printsrcinfo` will not trigger any downloads, network requests, or arbitrary code execution. The `source` array definitions are simple string assignments and are not executed during sourcing. All potentially dangerous operations (building, downloading, installing) are confined to functions that are not invoked during this parsing step.
</details>
<evidence></evidence>
<summary>No top-level executable code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level executable code; safe to source.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.SRCINFO` metadata file for an AUR package. It declares the package name, description, dependencies, sources, and checksums. No executable code is present. Both source archives are fetched via HTTPS from GitHub (the package's own upstream and a related mod loader project). SHA256 checksums are provided for both sources, not skipped. There are no suspicious network requests, obfuscated code, file operations, or system modifications. The content is consistent with legitimate packaging practices.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO, no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. Sources are fetched from the project's own GitHub repository and a related dependency (CesiumLoader) from its official GitHub releases. Both source archives have pinned SHA256 checksums, ensuring integrity. The build process invokes the upstream build script (`linux/build-linux.sh`) from the extracted source, which is expected. The package installation is routine, using standard commands like `install`, `bsdtar`, `mv`, and `ln`. There are no obfuscated commands, no unexpected network requests, no attempts to exfiltrate data, and no modifications to system files outside the application's own directories. All dependencies and optional dependencies are legitimate for a .NET/Rust gaming utility. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Clean PKGBUILD with pinned checksums and standard practices.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with pinned checksums and standard practices.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,776
  Completion Tokens: 1,312
  Total Tokens: 10,088
  Total Cost: $0.001026
  Execution Time: 15.77 seconds

Final Status: SAFE


No issues found.
