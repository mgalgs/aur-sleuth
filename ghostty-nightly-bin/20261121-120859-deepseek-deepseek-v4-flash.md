---
package: ghostty-nightly-bin
pkgver: 20261121.r18868.g9ad3c42
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11088
completion_tokens: 1650
total_tokens: 12738
cost: 0.00129492
execution_time: 22.79
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:08:58Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata file; no executable or malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned checksums; no malicious code.
---

Materializing ghostty-nightly-bin from local mirror...
Materialized ghostty-nightly-bin
Analyzing ghostty-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable definitions (pkgbase, pkgname, pkgver, source, sha256sums, etc.) and function declarations for packaging. No command substitutions, eval, network requests, or other code execution occurs when the file is sourced for `makepkg --printsrcinfo`. The packaging functions are not executed at this stage. The source URLs point to the maintainer&#x27;s GitHub releases, which is expected for a -bin package. No malicious top-level code is present.
</details>
<evidence></evidence>
<summary>No malicious top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; sourcing is safe.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text. It contains no executable code, no network requests, no obfuscation, and no system modifications. It is a typical open-source license file included in AUR packages and poses no security threat.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is metadata only—it declares package name, version, dependencies, and source URLs. No executable code, no scripts, no commands. The sources point to GitHub releases (jpenilla/ghostty-nightly-bin), which is a plausible third-party nightly build distribution for the Ghostty terminal emulator. Checksums are provided (not SKIP) and pinned, so there is some verification. There is no evidence of exfiltration, backdoors, obfuscation, or unusual behavior. The file conforms to standard AUR packaging metadata.
</details>
<evidence></evidence>
<summary>Declarative metadata file; no executable or malicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata file; no executable or malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch Linux binary package definition for ghostty nightly builds. It downloads precompiled archives from a third-party GitHub repository (jpenilla/ghostty-nightly-bin) with pinned SHA256 checksums, then extracts them into the package directory. No obfuscated code, suspicious network requests (other than the declared sources), or unexpected system modifications are present. The file does not use dangerous commands like eval, base64, curl, or wget outside of standard packaging operations. While the source repository is not the official upstream (ghostty-org/ghostty), this is a trust and packaging choice rather than evidence of malicious intent within the PKGBUILD itself. The checksums are pinned, providing integrity verification of the downloaded archives.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned checksums; no malicious code.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned checksums; no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,088
  Completion Tokens: 1,650
  Total Tokens: 12,738
  Total Cost: $0.001295
  Execution Time: 22.79 seconds

Final Status: SAFE


No issues found.
