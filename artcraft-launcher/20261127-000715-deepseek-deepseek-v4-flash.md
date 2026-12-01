---
package: artcraft-launcher
pkgver: 0.20.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9801
completion_tokens: 1807
total_tokens: 11608
cost: 0.00120735
execution_time: 10.46
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T00:07:14Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Metadata only, no code, pinned source, checksum present.
  - file: .nvchecker.toml
    status: safe
    summary: Configuration file for version checking, no issues.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust package with pinned source; no threats found.
---

Materializing artcraft-launcher from local mirror...
Materialized artcraft-launcher
Analyzing artcraft-launcher AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions and function declarations at the top level. No dangerous commands (eval, curl, wget, base64 decode, etc.) appear in the global scope that would execute during `makepkg --printsrcinfo`. The functions `prepare()`, `build()`, `package()`, and `_srcenv()` are defined but not invoked during sourcing. The source array and sha256sums are normal. There is no code that would exfiltrate data or download/execute untrusted payloads from the top level. Therefore, running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No global code execution risk</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global code execution risk
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, .nvchecker.toml...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file contains only metadata about the `artcraft-launcher` package: its name, version, descriptions, dependencies, and a single source tarball URL from the project's own GitHub repository (`https://github.com/storytold/craft-launcher`). The source is pinned to a specific tag (`v0.20.3`) and has a valid SHA-256 checksum (not `SKIP`). There is no executable code, no shell commands, no network requests, no encoding, and no obfuscation. The content is entirely declarative and standard for AUR packaging. No malicious or suspicious behavior is present.
</details>
<evidence />
<summary>Metadata only, no code, pinned source, checksum present.</summary>
</security_assessment>

[1/3] Reviewing PKGBUILD, .nvchecker.toml...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only, no code, pinned source, checksum present.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration file for `nvchecker`, a tool used to check for new versions of software. It defines the source for version checking as a git repository at `https://github.com/storytold/craft-launcher.git` and specifies a version prefix of `v`. There is no executable code, no network requests initiated by this file itself, and no indication of malicious intent. The URL points to an expected upstream repository. This is a standard packaging practice.
</details>
<evidence></evidence>
<summary>Configuration file for version checking, no issues.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Configuration file for version checking, no issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD fetches the upstream source from the official GitHub repository with a pinned SHA256 checksum. Build steps use standard Rust tooling (`cargo fetch --locked`, `cargo build --frozen`) with no external network calls beyond the declared source. The `package()` function only installs the compiled binary, desktop file, icons, and license files into the package directory. There is no obfuscation, no unexpected network requests, and no operations outside normal packaging routines. No malicious or supply-chain attack indicators are present.</details>
<evidence></evidence>
<summary>Standard Rust package with pinned source; no threats found.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust package with pinned source; no threats found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,801
  Completion Tokens: 1,807
  Total Tokens: 11,608
  Total Cost: $0.001207
  Execution Time: 10.46 seconds

Final Status: SAFE


No issues found.
