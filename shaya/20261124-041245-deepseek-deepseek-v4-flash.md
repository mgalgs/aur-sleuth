---
package: shaya
pkgver: 0.1.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8461
completion_tokens: 1039
total_tokens: 9500
cost: 0.00094851
execution_time: 27.27
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T04:12:45Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned source, no malicious behavior.
---

Materializing shaya from local mirror...
Materialized shaya
Analyzing shaya AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions (pkgname, pkgver, depends, source, etc.) and function definitions (prepare, build, check, package). There is no top-level code that executes commands, makes network requests, or performs any operations. All potentially dangerous actions (cd, cargo, install) are confined within functions that are not executed during `makepkg --printsrcinfo` (which only sources the global scope). Therefore sourcing this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing PKGBUILD...
[0/2] Reviewing PKGBUILD, .SRCINFO...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an AUR package. It declares the package `shaya` as a native AI assistant built with Rust and GTK4. The source is a pinned tarball from the project's own GitHub releases with a valid SHA256 checksum. Dependencies are standard system libraries and optional audio/screenshot tools. There are no embedded scripts, no network requests beyond the declared source, and no obfuscation. The file contains only declarative metadata; no code is present to evaluate for malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard .SRCINFO metadata, no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard, well-structured Arch package recipe for the Shaya AI assistant. The source is fetched from the official GitHub repository with a pinned tarball and a SHA-256 checksum. Build and package steps are conventional: `cargo fetch --locked` then `cargo build --frozen` ensures dependency integrity and reproducibility. No network requests, obfuscated code, or suspicious file operations are present. All installations are confined to standard system paths. The file exhibits no signs of malicious supply-chain injection.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned source, no malicious behavior.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned source, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,461
  Completion Tokens: 1,039
  Total Tokens: 9,500
  Total Cost: $0.000949
  Execution Time: 27.27 seconds

Final Status: SAFE


No issues found.
