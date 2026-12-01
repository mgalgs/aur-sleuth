---
package: t3code-nightly-bin
pkgver: 0.1.14_nightly.20261128.5372
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 10356
completion_tokens: 1505
total_tokens: 11861
cost: 0.00120294
execution_time: 15.2
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T04:08:09Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Metadata only, legitimate sources with checksums, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard AppImage packaging, no malicious behavior found.
---

Materializing t3code-nightly-bin from local mirror...
Materialized t3code-nightly-bin
Analyzing t3code-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only defines variables and arrays in its global scope. No command substitutions, backtick executions, or other code that runs during sourcing is present. All dangerous operations (AppImage extraction, file operations) are confined within `prepare()` and `package()` functions, which are not executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No global code execution; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global code execution; safe to source.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a purely declarative metadata file for the AUR package `t3code-nightly-bin`. It contains no executable code, scripts, or instructions. All source downloads point to the official GitHub repository of the project (`https://github.com/pingdotgg/t3code`) and use pinned release URLs with valid SHA-256 checksums. There are no suspicious URLs, obfuscated strings, dangerous commands, or any deviation from standard packaging practices. The file simply defines package metadata, dependencies, and source references. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Metadata only, legitimate sources with checksums, no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only, legitimate sources with checksums, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard practices for packaging a prebuilt Electron AppImage. All source URLs point to the project's own GitHub releases and license file, with pinned SHA-256 checksums for all artifacts. The `prepare()` function extracts the AppImage and verifies the presence of expected files (AppRun and chrome-sandbox), which is a typical integrity check. The `package()` function installs the extracted contents into `/opt/t3code-nightly-bin`, sets the setuid bit on `chrome-sandbox` (required for Chromium's sandbox to work), and creates a launcher wrapper and desktop entry. There is no obfuscation, no unexpected network requests, no execution of unverified external code, and no exfiltration of local data. The operations are transparent and match the stated purpose of providing a nightly desktop control surface for coding agents. No supply-chain attack indicators are present.
</details>
<evidence>
</evidence>
<summary>Standard AppImage packaging, no malicious behavior found.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AppImage packaging, no malicious behavior found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 10,356
  Completion Tokens: 1,505
  Total Tokens: 11,861
  Total Cost: $0.001203
  Execution Time: 15.20 seconds

Final Status: SAFE


No issues found.
