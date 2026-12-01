---
package: voxtype-git
pkgver: 1.3.1.r6.g92ee126d
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 18709
completion_tokens: 2026
total_tokens: 20735
cost: 0.00204849
execution_time: 32.86
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T04:03:31Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR VCS Rust PKGBUILD; no malicious behavior.
  - file: voxtype-git.install
    status: safe
    summary: Standard install script, no malicious content.
---

Materializing voxtype-git from local mirror...
Materialized voxtype-git
Analyzing voxtype-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable definitions, an `_cargo_in()` helper function definition, and function definitions for `pkgver()`, `prepare()`, `build()`, `check()`, and `package()`. No top-level command substitutions, backtick expressions, `eval`, `source`, `curl`, `wget`, or any other code that executes during the sourcing phase of `makepkg --printsrcinfo` is present. The `pkgver` variable is a hard-coded string, and the `source` array is a plain git URL — neither triggers execution. Therefore, running this command is safe.
</details>
<evidence></evidence>
<summary>No malicious top-level code; printsrcinfo is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; printsrcinfo is safe.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, voxtype-git.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR package metadata file. It declares the package `voxtype-git` with its dependencies, sources, and build options. The source points to the legitimate upstream GitHub repository (`https://github.com/peteonrails/voxtype.git`), which is expected for a git-based AUR package. The `sha256sums = SKIP` entry is standard for VCS sources. No obfuscated code, suspicious network requests, or unusual commands are present. All dependencies and optdepends are typical for a voice-to-text application. There is no evidence of malicious behavior or supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security concerns.</summary>
</security_assessment>

[1/3] Reviewing PKGBUILD, voxtype-git.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for a VCS (git) Rust package. It clones the official upstream repository from GitHub, uses `cargo fetch --locked`, `cargo build --frozen`, and installs binaries and data files into the expected directories. There are no unexpected network requests, no obfuscated code, no attempts to exfiltrate data, and no execution of untrusted content outside the normal build toolchain. The `SKIP` checksum is standard for VCS sources. All operations serve the package's stated purpose: building the `voxtype` voice-to-text application and its auxiliary components.
</details>
<evidence></evidence>
<summary>Standard AUR VCS Rust PKGBUILD; no malicious behavior.</summary>
</security_assessment>

[2/3] Reviewing voxtype-git.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR VCS Rust PKGBUILD; no malicious behavior.
LLM auditresponse for voxtype-git.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Arch Linux package install script for the voxtype-git AUR package. It manages a symlink at `/usr/bin/voxtype` pointing to a backend binary under `/usr/lib/voxtype`, preserving state across upgrades via a tmpfs file in `/run/`. It also provides post-install messages (GPU detection via `lspci`, ONNX hints, and instructions for user setup) and cleans up the symlink on removal.  

All file operations are limited to the package&#39;s own paths. There are no network requests, no code download/execution, no obfuscated commands, no data exfiltration, and no backdoors. The GPU detection reads only hardware info from `/dev/dri` and `lspci` and prints a suggestion; it does not send data anywhere. The script follows typical AUR packaging conventions and contains no supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Standard install script, no malicious content.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed voxtype-git.install. Status: SAFE -- Standard install script, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 18,709
  Completion Tokens: 2,026
  Total Tokens: 20,735
  Total Cost: $0.002048
  Execution Time: 32.86 seconds

Final Status: SAFE


No issues found.
