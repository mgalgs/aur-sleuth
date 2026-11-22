---
package: ghostty-nightly-bin
pkgver: 20261122.r18874.g11ed660
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11106
completion_tokens: 1650
total_tokens: 12756
cost: 0.00129654
execution_time: 25.05
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T12:16:13Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no security issues found.
  - file: PKGBUILD
    status: safe
    summary: Standard binary package with pinned checksums, no malicious code.
---

Materializing ghostty-nightly-bin from local mirror...
Materialized ghostty-nightly-bin
Analyzing ghostty-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only standard variable definitions (pkgbase, pkgname, pkgver, pkgrel, etc.), array assignments for source and sha256sums, and function definitions for the packaging steps. There are no command substitutions, eval calls, network requests, or any other code that would execute during sourcing. All executable code is inside `package_*()` functions, which are not invoked by `makepkg --printsrcinfo`. The source URLs and checksum arrays are static strings. Nothing in the top-level scope performs any dangerous operations.
</details>
<evidence></evidence>
<summary>Top-level scope has no executable code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope has no executable code; sourcing is safe.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard ISC-style license file. It contains only a copyright notice and permission/warranty disclaimer text. There are no executable instructions, network requests, obfuscated content, or any other security-relevant operations. No analysis of malice or supply-chain risk is warranted.
</details>
<evidence>
</evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR metadata file describing three binary packages: `ghostty-nightly-bin`, `ghostty-shell-integration-nightly-bin`, and `ghostty-terminfo-nightly-bin`. It declares dependencies, conflicts, and provides fields typical for a terminal emulator. The source URLs point to the upstream author's GitHub release page over HTTPS, and each source has a valid SHA256 checksum. There is no executable code, no obfuscation, no unexpected network destinations, and no commands that could exfiltrate data or compromise the system. The content is purely declarative and follows normal AUR packaging practices. No genuine malicious indicators are present.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no security issues found.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no security issues found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard binary package that downloads pre-built tarballs from a third-party GitHub releases page (jpenilla/ghostty-nightly-bin) and extracts them into the package directory. All checksums are pinned, and there are no dangerous commands (`eval`, `curl`/`wget` with pipe execution, `base64` decoding, etc.) or unexpected file operations. The package functions only use `bsdtar` to extract the archives into `$pkgdir`. No network requests occur beyond the declared `source` URLs. While using a third-party distribution channel rather than the official upstream is a trust consideration, it is not malicious behavior. The PKGBUILD itself contains no obfuscated code, backdoors, or exfiltration attempts.
</details>
<evidence></evidence>
<summary>Standard binary package with pinned checksums, no malicious code.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary package with pinned checksums, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,106
  Completion Tokens: 1,650
  Total Tokens: 12,756
  Total Cost: $0.001297
  Execution Time: 25.05 seconds

Final Status: SAFE


No issues found.
