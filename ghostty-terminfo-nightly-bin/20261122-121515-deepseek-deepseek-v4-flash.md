---
package: ghostty-terminfo-nightly-bin
pkgbase: ghostty-nightly-bin
pkgver: 20261122.r18874.g11ed660
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11114
completion_tokens: 1376
total_tokens: 12490
cost: 0.00124794
execution_time: 21.28
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T12:15:15Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard ISC license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file with no code or suspicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned checksums, no malicious code.
---

ghostty-terminfo-nightly-bin is built from ghostty-nightly-bin
Materializing ghostty-terminfo-nightly-bin from local mirror...
Materialized ghostty-terminfo-nightly-bin
Analyzing ghostty-terminfo-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions and function declarations at the top-level scope. There are no command substitutions, no dangerous string assignments, and no code that executes when the file is sourced. All package functions are defined but not called during `makepkg --printsrcinfo`. The source URLs and checksums are inert data. No malicious or unexpected behavior is present in the global scope.
</details>
<evidence></evidence>
<summary>No top-level dangerous code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level dangerous code found.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file contains only the ISC license text. There is no executable code, no suspicious operations, and no deviation from standard packaging practices. It is a routine license file included with the package.</details>
<evidence></evidence>
<summary>Standard ISC license file, no security issues.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard ISC license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an Arch User Repository package. It declares sources (three tarballs from a GitHub release), explicit SHA-256 checksums (none skipped), dependencies, package splits, and conflict information. No code, scripts, or commands are included—only declarative metadata. There is no evidence of obfuscation, network requests beyond the declared upstream, or any other malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file with no code or suspicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file with no code or suspicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a nightly binary package. It downloads pre-compiled archives from a GitHub releases page (jpenilla/ghostty-nightly-bin) using HTTPS, with pinned SHA256 checksums. The only operations performed during packaging are extracting the archives using `bsdtar` and declaring package metadata. No obfuscated code, dangerous commands (eval, curl, wget, etc.), unexpected network requests, or system modifications outside the package directory are present. While the source originates from a third-party GitHub repository rather than the official upstream, this is common for binary AUR packages and the integrity is verified by the provided checksums. There is no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned checksums, no malicious code.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned checksums, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,114
  Completion Tokens: 1,376
  Total Tokens: 12,490
  Total Cost: $0.001248
  Execution Time: 21.28 seconds

Final Status: SAFE


No issues found.
