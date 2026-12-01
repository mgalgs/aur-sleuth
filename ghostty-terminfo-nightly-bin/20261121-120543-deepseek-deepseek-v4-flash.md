---
package: ghostty-terminfo-nightly-bin
pkgbase: ghostty-nightly-bin
pkgver: 20261121.r18868.g9ad3c42
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11175
completion_tokens: 1988
total_tokens: 13163
cost: 0.00136359
execution_time: 35.57
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:05:41Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: License file with no executable code or malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious content detected.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for prebuilt binaries. No malicious content.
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
The PKGBUILD only defines standard variables (pkgname, pkgver, source, sha256sums, etc.) and three package functions. There is no top-level executable code — no command substitutions, backticks, eval, or any dynamic execution that would run while sourcing the file. The `source` array contains string URLs, which are not fetched or executed at this stage. All checksums are hardcoded SHA-256 values (not SKIP or empty). Therefore, running `makepkg --printsrcinfo` is safe; no malicious code executes during this step.
</details>
<evidence></evidence>
<summary>No top-level execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level execution; safe to parse.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard permissive license file (similar to MIT/ISC style) for the ghostty-nightly-bin package. It contains only legal text disclaiming warranties and granting permission to use, copy, modify, and distribute the software. There is no executable code, no network requests, no obfuscated content, and no system operations of any kind. The file is purely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>License file with no executable code or malicious content.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- License file with no executable code or malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard AUR package metadata file. It defines package names, dependencies, sources, and checksums. The sources point to pre-built binary tarballs hosted on a third-party GitHub repository (jpenilla/ghostty-nightly-bin). While using a personal fork instead of the official Ghostty upstream is a trust consideration, it is not unusual for AUR binary packages, and the provided SHA256 checksums enable verification of the downloaded artifacts. The file contains no obfuscated code, no dangerous commands (eval, curl, wget, etc.), and no attempts to exfiltrate data or modify system files. It is purely declarative and follows standard packaging practices.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious content detected.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious content detected.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard Arch packaging file for a prebuilt binary (nightly) release. It downloads three tarballs from a GitHub releases page (jpenilla/ghostty-nightly-bin) with pinned sha256sums, then extracts them into the package directory. No dangerous commands (curl, wget, eval, base64, obfuscation), no unexpected network requests, no modifications to system files outside the package scope, and no exfiltration or backdoor mechanisms are present. The use of a third-party builder (jpenilla) is typical for nightly-bin packages; the checksums verify the integrity of the downloaded files. This file follows normal AUR packaging practices and shows no signs of malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD for prebuilt binaries. No malicious content.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for prebuilt binaries. No malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,175
  Completion Tokens: 1,988
  Total Tokens: 13,163
  Total Cost: $0.001364
  Execution Time: 35.57 seconds

Final Status: SAFE


No issues found.
