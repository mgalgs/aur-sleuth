---
package: ghostty-shell-integration-nightly-bin
pkgbase: ghostty-nightly-bin
pkgver: 20261120.r18867.gd69f9ed
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11457
completion_tokens: 5424
total_tokens: 16881
cost: 0.00200745
execution_time: 31.07
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T12:12:29Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: License file only; no code or threats.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious indicators.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with pinned checksums.
---

ghostty-shell-integration-nightly-bin is built from ghostty-nightly-bin
Materializing ghostty-shell-integration-nightly-bin from local mirror...
Cloning https://aur.archlinux.org/ghostty-nightly-bin.git...
Cloned ghostty-shell-integration-nightly-bin
Analyzing ghostty-shell-integration-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
Sourcing this PKGBUILD for `makepkg --printsrcinfo` involves evaluating only the global/top-level scope. The file consists entirely of static variable assignments (`pkgbase`, `pkgname`, `pkgver`, etc.), array definitions (`depends`, `source`, `sha256sums`), and function definitions (`package_*`). There are no top-level command substitutions, backticks, `eval` statements, or external program invocations (such as `curl`, `wget`, `base64`) that could execute during this step.

While the `source` array contains URLs pointing to a third-party GitHub releases page (`jpenilla/ghostty-nightly-bin`) rather than the official upstream repository, these are inert strings during metadata parsing and are only evaluated when downloading sources later. The `package_*` functions contain `bsdtar` commands, but these functions are defined but not called by `makepkg --printsrcinfo`. No dangerous top-level execution is possible.
</details>
<evidence></evidence>
<summary>Top-level scope is purely declarative.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope is purely declarative.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard permissive license (MIT-like) included in the package. It contains no executable code, no network requests, no obfuscated content, and no system modification instructions. It is purely a legal statement and poses no security risk.
</details>
<evidence></evidence>
<summary>License file only; no code or threats.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- License file only; no code or threats.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an AUR binary package. It declares three prebuilt tarballs sourced from GitHub releases under the `jpenilla/ghostty-nightly-bin` repository. Each tarball is pinned with a SHA‑256 checksum, ensuring integrity at download time. No executable code, obfuscation, unexpected network requests, or system modifications are present in this file. The use of a third‑party maintainer repository for binary redistribution is common for `-bin` packages and does not itself indicate malice. The risk here is the trustworthiness of the prebuilt binaries, but the checksums mitigate supply‑chain tampering after the maintainer’s release. No evidence of malicious or dangerous behavior was found.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious indicators.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious indicators.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a binary (pre-built) package. The source URLs point to a GitHub releases page under the maintainer&#x27;s account (jpenilla/ghostty-nightly-bin), which is the expected origin for this nighty-bin variant. Integrity is enforced by pinned sha256sums, so any alteration of the archives would cause a checksum mismatch. The package functions contain only `bsdtar` extractions into the package directory, with no network operations, obfuscation, dangerous commands (eval, base64, curl, wget, etc.), or modifications to sensitive system files. There is no evidence of exfiltration, backdoors, or execution of untrusted code.
</details>
<evidence>
</evidence>
<summary>Standard AUR PKGBUILD with pinned checksums.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with pinned checksums.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,457
  Completion Tokens: 5,424
  Total Tokens: 16,881
  Total Cost: $0.002007
  Execution Time: 31.07 seconds

Final Status: SAFE


No issues found.
