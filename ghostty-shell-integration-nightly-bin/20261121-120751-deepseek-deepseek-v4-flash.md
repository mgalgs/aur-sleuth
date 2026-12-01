---
package: ghostty-shell-integration-nightly-bin
pkgbase: ghostty-nightly-bin
pkgver: 20261121.r18868.g9ad3c42
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11179
completion_tokens: 4294
total_tokens: 15473
cost: 0.00177903
execution_time: 44.13
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:07:51Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file; no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard binary package PKGBUILD with no malicious code.
---

ghostty-shell-integration-nightly-bin is built from ghostty-nightly-bin
Materializing ghostty-shell-integration-nightly-bin from local mirror...
Materialized ghostty-shell-integration-nightly-bin
Analyzing ghostty-shell-integration-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD contains only variable assignments and function definitions. No command substitutions, backticks, eval, or any other executable code that would run when the file is sourced. All source URLs point to the maintainer's GitHub releases using HTTPS. There is no mechanism for malicious execution during `makepkg --printsrcinfo`.
</details>
<evidence></evidence>
<summary>No dangerous top-level code in PKGBUILD.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code in PKGBUILD.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard ISC-style license file from the package maintainers. It contains only plain text stating the terms of use and disclaimers. There is no executable code, no network requests, no file operations, and no obfuscated or suspicious content. It poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard license file, no malicious content.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` file for the `ghostty-nightly-bin` package and its subpackages. The source tarballs are fetched from the official GitHub releases of the `jpenilla/ghostty-nightly-bin` repository, and all three tarballs have pinned SHA-256 checksums. No dangerous commands, obfuscated code, network exfiltration, or unexpected file operations are present. The file only declares package metadata, dependencies, and checksummed sources — exactly what is expected for a binary AUR package. There is no malicious behavior.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file; no security issues.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file; no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for `ghostty-nightly-bin` and its split subpackages is a standard Arch binary package (`-bin`) definition. Its structure is entirely routine for distributing pre-built nightly releases.

The `source()` array points to tarballs hosted on a personal GitHub releases page (`github.com/jpenilla/ghostty-nightly-bin`), which is the typical model for AUR `-bin` packages that repackage upstream binaries. The inclusion of hardcoded SHA256 checksums for each tarball provides a cryptographic lock against remote tampering, which is a security *positive* commonly seen in well-maintained `-bin` PKGBUILDs.

The `package_*()` functions do nothing except extract the archives into the package directory using `bsdtar`. There are no dynamic code execution constructs (`eval`, `curl | bash`), no obfuscated strings, no hidden network requests, and no file operations that reach outside the package's own installation scope. The behavior is fully consistent with the expected workflow of an AUR binary package, and while the trust model inherits risk from the maintainer of the binary source, the packaging script itself contains no malicious logic.
</details>
<evidence></evidence>
<summary>Standard binary package PKGBUILD with no malicious code.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary package PKGBUILD with no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,179
  Completion Tokens: 4,294
  Total Tokens: 15,473
  Total Cost: $0.001779
  Execution Time: 44.13 seconds

Final Status: SAFE


No issues found.
