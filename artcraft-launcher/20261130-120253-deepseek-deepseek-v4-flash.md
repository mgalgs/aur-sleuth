---
package: artcraft-launcher
pkgver: 0.20.5
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9758
completion_tokens: 1393
total_tokens: 11151
cost: 0.00112896
execution_time: 20.83
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-30T12:02:53Z
file_verdicts:
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for version checking.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust PKGBUILD with pinned checksum; no suspicious activity.
---

Materializing artcraft-launcher from local mirror...
Cloning https://aur.archlinux.org/artcraft-launcher.git...
Cloned artcraft-launcher
Analyzing artcraft-launcher AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable assignments (pkgname, pkgver, source, sha256sums, etc.) and function definitions (prepare, build, package, _srcenv). There are no command substitutions, backticks, $(...), or other executable constructs at the global scope that would execute during `makepkg --printsrcinfo`. The source array points to the upstream GitHub release archive with a pinned checksum. No suspicious network requests, obfuscated code, or data exfiltration is present at top level. The functions that do actual work (prepare, build, package) are only called later and are out of scope for this gate. Therefore, sourcing this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code executed.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code executed.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, .nvchecker.toml...
[0/3] Reviewing .SRCINFO, .nvchecker.toml, PKGBUILD...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard configuration file for `nvchecker`, a tool that checks for new upstream versions. It specifies a git source (`https://github.com/storytold/craft-launcher.git`) and a version prefix (`v`). There is no executable code, no obfuscation, no unexpected network destinations, and no instructions that deviate from standard AUR packaging practices. The file is benign and serves its intended purpose without any security concerns.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for version checking.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for version checking.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.SRCINFO` metadata file for an AUR package. It defines the package `artcraft-launcher`, declares its dependencies (glibc, hicolor-icon-theme, libgcc), and sources a specific tagged release tarball from the project's GitHub repository with a pinned SHA256 checksum. There are no executable commands, network requests, obfuscated code, or any other suspicious elements. The content conforms to normal AUR packaging practices and presents no security concerns.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security concerns.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices. It downloads a tarball of the upstream release with a pinned SHA-256 checksum, fetches dependencies via `cargo fetch --locked`, builds with `cargo build --frozen`, and installs binaries, icons, and licenses into the package directory. There are no obfuscated commands, unexpected network requests (only `cargo fetch` from its own `Cargo.lock`), or file operations outside the package scope. All operations are consistent with building a Rust application from source. No evidence of malicious code injection or supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard Rust PKGBUILD with pinned checksum; no suspicious activity.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust PKGBUILD with pinned checksum; no suspicious activity.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,758
  Completion Tokens: 1,393
  Total Tokens: 11,151
  Total Cost: $0.001129
  Execution Time: 20.83 seconds

Final Status: SAFE


No issues found.
