---
package: corsa
pkgver: 2.6.72
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8378
completion_tokens: 1126
total_tokens: 9504
cost: 0.00095670
execution_time: 15.14
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:11:40Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned source and no malicious indicators.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file; pinned source and checksum; no security issues.
---

Materializing corsa from local mirror...
Materialized corsa
Analyzing corsa AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard global variable definitions (pkgname, pkgver, source, checksums, etc.) and function definitions for `build()` and `package()`. No top-level code executes any commands, network requests, or system modifications. The source URL points to the project's own GitHub release archive. The checksum is a fixed SHA-256 hash, not SKIP. There is no obfuscation, base64, eval, or dangerous calls at the global scope. Running `makepkg --printsrcinfo` only sources the file and does not trigger any unsafe operations.
</details>
<evidence></evidence>
<summary>PKGBUILD top-level is safe for printsrcinfo.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- PKGBUILD top-level is safe for printsrcinfo.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. The source is pinned to a specific version tag (`v2.6.72`) from the official upstream GitHub repository, and the `sha256sums` are provided (not SKIP), ensuring integrity verification at build time. The build process uses standard Go tooling with appropriate compiler and linker flags. All file operations in the `package()` function are limited to installing the compiled binaries, a desktop entry, application icons, license, and documentation into their expected system paths. No suspicious commands (curl, wget, eval, base64, obfuscated code) or unexpected network requests are present. The maintainer email format is unconventional but not malicious. There is no evidence of injected malicious code, data exfiltration, backdoors, or deviation from the package's stated purpose.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned source and no malicious indicators.</summary>
</security_assessment>

[1/2] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned source and no malicious indicators.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard .SRCINFO metadata file for the AUR package `corsa`. It declares a single source tarball fetched from the project's own upstream GitHub repository (`https://github.com/piratecash/corsa/archive/refs/tags/v2.6.72.tar.gz`), a pinned version tag, and a valid SHA-256 checksum. The dependencies and build metadata are ordinary for a Go-based GUI application using Wayland/X11/Mesa. There are no scripts, network commands, file operations, obfuscated content, or post-install hooks in this file. The `sha256sums` entry is pinned rather than SKIP, which is even stronger than the minimum expected practice. No evidence of malicious or supply-chain behavior was found.
</details>
<evidence>
</evidence>
<summary>
Standard AUR metadata file; pinned source and checksum; no security issues.
</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file; pinned source and checksum; no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,378
  Completion Tokens: 1,126
  Total Tokens: 9,504
  Total Cost: $0.000957
  Execution Time: 15.14 seconds

Final Status: SAFE


No issues found.
