---
package: omarchy-broadcast-onnx-bin
pkgbase: omarchy-broadcast-bin
pkgver: 0.57.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 20086
completion_tokens: 2199
total_tokens: 22285
cost: 0.00220356
execution_time: 35.6
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:02:46Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: omarchy-broadcast.install
    status: safe
    summary: Safe install scriptlet with only informational output.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious indicators.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO for a prebuilt AUR package, no malice.
---

omarchy-broadcast-onnx-bin is built from omarchy-broadcast-bin
Materializing omarchy-broadcast-onnx-bin from local mirror...
Materialized omarchy-broadcast-onnx-bin
Analyzing omarchy-broadcast-onnx-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD consists solely of variable definitions (`pkgbase`, `pkgname`, `pkgver`, etc.) and function declarations (`package_*()`). There are no command substitutions, backtick expansions, `eval` calls, or any other executable statements that would run when the PKGBUILD is sourced by `makepkg --printsrcinfo`. The `source` array references are simple string assignments, and the `sha256sums` are fully pinned with concrete hex values. No top‑level code could trigger network access, file operations, or arbitrary command execution. Sourcing this file is therefore completely safe for metadata extraction.
</details>
<evidence></evidence>
<summary>Only variable assignments and function definitions at top level.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Only variable assignments and function definitions at top level.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, LICENSE...
[0/4] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text, with no executable code, network requests, obfuscation, or any potentially malicious operations. It poses no security threat.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
[1/4] Reviewing .SRCINFO, PKGBUILD, omarchy-broadcast.install...
LLM auditresponse for omarchy-broadcast.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard pacman install scriptlet that prints informational messages to the user during package installation and upgrade. It does not execute any commands, modify system files, fetch remote content, or perform any operations beyond displaying text. All actions described are purely advisory instructions for the user to follow manually. No evidence of malicious or suspicious behavior.
</details>
<evidence></evidence>
<summary>Safe install scriptlet with only informational output.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed omarchy-broadcast.install. Status: SAFE -- Safe install scriptlet with only informational output.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard, well-structured binary package for the omarchy-broadcast application. All sources are fetched from the project's official GitHub releases using HTTPS with explicit SHA256 checksums for verification. The package functions (package_*_bin()) simply extract prebuilt tarballs into `$pkgdir/usr` using `bsdtar`, which is normal packaging practice. There are no `eval`, `curl`, `wget`, `base64`, obfuscated commands, network requests during build, or any operations outside the package directory. The only unusual element is the reference to an `.install` file (`install=omarchy-broadcast.install`) for the main package, which is standard for post-install scripts in Arch packages. Without that file content, no malice can be inferred from its presence. No evidence of supply-chain injection, data exfiltration, or backdoor behavior is present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious indicators.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is typical for an AUR prebuilt binary package. All source tarballs are fetched via HTTPS from the project's official GitHub releases, each with pinned SHA-256 checksums. There is no obfuscated code, no unexpected network requests, no system tampering, and no deviation from standard packaging metadata. The listed dependencies (e.g., cuda, onnxruntime, maxine-*‑sdk-local) are consistent with the application's stated functionality (GPU virtual camera with NVIDIA video/audio effects and ONNX‑based background cut‑out). No supply‑chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO for a prebuilt AUR package, no malice.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO for a prebuilt AUR package, no malice.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 20,086
  Completion Tokens: 2,199
  Total Tokens: 22,285
  Total Cost: $0.002204
  Execution Time: 35.60 seconds

Final Status: SAFE


No issues found.
