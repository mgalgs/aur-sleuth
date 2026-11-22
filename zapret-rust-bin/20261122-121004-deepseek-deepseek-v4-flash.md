---
package: zapret-rust-bin
pkgver: 2.1.0
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9559
completion_tokens: 1758
total_tokens: 11317
cost: 0.00117675
execution_time: 18.89
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T12:10:04Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with pinned checksum; no malicious behavior found.
  - file: zapret-rust.install
    status: safe
    summary: "Safe: only prints a removal reminder."
  - file: .SRCINFO
    status: safe
    summary: Safe metadata file with pinned source hash.
---

Materializing zapret-rust-bin from local mirror...
Materialized zapret-rust-bin
Analyzing zapret-rust-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD contains only static variable and array definitions (pkgname, pkgver, arch, source, etc.) and a reference to an install script. There are no command substitutions, function calls, or any code that would execute when the file is sourced. Therefore, running `makepkg --printsrcinfo` on this PKGBUILD will not trigger any malicious behavior. The `package()` function is not executed during metadata parsing.
</details>
<evidence></evidence>
<summary>No top-level code execution, safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution, safe to parse.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, zapret-rust.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary package. It downloads the upstream binary from the official GitHub release with a valid SHA-256 checksum, installs it to a dedicated directory under `/usr/lib`, creates a persistent data directory under `/var/lib`, and provides a simple wrapper script that invokes the binary with the `--cache-dir` flag. There are no suspicious network requests, no obfuscated code, no dangerous commands (no eval, base64, curl in unexpected contexts), and no operations that deviate from the package's stated purpose of providing a prebuilt TUI for DPI bypass. The checksum is pinned in the PKGBUILD, ensuring integrity of the downloaded binary. No evidence of supply-chain attack or malicious injection.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with pinned checksum; no malicious behavior found.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, zapret-rust.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with pinned checksum; no malicious behavior found.
LLM auditresponse for zapret-rust.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux `.install` script that only prints a post-removal notification message. It performs no network requests, no file modifications, no execution of external code, and contains no obfuscated or encoded commands. The message simply informs the user that persistent data remains in `/var/lib/zapret-rust` and advises manual cleanup if needed. This is benign and consistent with normal packaging practices.
</details>
<evidence></evidence>
<summary>Safe: only prints a removal reminder.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed zapret-rust.install. Status: SAFE -- Safe: only prints a removal reminder.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard AUR metadata file. It declares package metadata, dependencies, and a source URL pointing to a prebuilt binary hosted on the project's own GitHub releases. The source checksum (sha256sums_x86_64) is pinned, ensuring integrity. No executable code, network requests, obfuscation, or unusual operations are present. The dependencies (nftables, polkit) align with the package's stated purpose of DPI bypass. While the package name "Sergeydigl3" is an individual, this is not inherently malicious—many AUR packages are maintained by individuals. The file itself poses no supply chain risk.
</details>
<evidence></evidence>
<summary>Safe metadata file with pinned source hash.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Safe metadata file with pinned source hash.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,559
  Completion Tokens: 1,758
  Total Tokens: 11,317
  Total Cost: $0.001177
  Execution Time: 18.89 seconds

Final Status: SAFE


No issues found.
