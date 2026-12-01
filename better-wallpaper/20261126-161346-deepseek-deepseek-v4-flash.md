---
package: better-wallpaper
pkgbase: niri-better
pkgver: 26.4.0.elite
pkgrel: 5
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 27278
completion_tokens: 2485
total_tokens: 29763
cost: 0.00290232
execution_time: 97.64
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T16:13:46Z
file_verdicts:
  - file: better-desktop.README.md
    status: safe
    summary: Documentation file with no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: better-desktop.install
    status: safe
    summary: Standard post-install message, no malicious code.
  - file: better-settings.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard split PKGBUILD; no malicious behavior found.
---

better-wallpaper is built from niri-better
Materializing better-wallpaper from local mirror...
Materialized better-wallpaper
Analyzing better-wallpaper AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#39;s global scope contains only static variable assignments and function definitions. There are no command substitutions, backticks, `eval`, or any code that would execute during the sourcing step. All assignments (pkgname, source, sha256sums, etc.) are plain strings or arrays composed of static values and variable references (e.g., `${url}`, `${_commit}`) that do not trigger execution. Function bodies (prepare, build, package_*) are defined but never called at top level. Therefore, `makepkg --printsrcinfo` will not run any malicious code.</details>
<evidence></evidence>
<summary>No top-level execution; static definitions only.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level execution; static definitions only.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, PKGBUILD...
[0/5] Reviewing .SRCINFO, PKGBUILD, better-desktop.README.md...
LLM auditresponse for better-desktop.README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a README.md documentation file for the `better-desktop` meta package. It describes the split packages included, installation instructions, and post-install setup steps. There is no executable code, no obfuscation, no network requests, no file system modifications, and no instructions that would constitute malicious behavior. The content is purely informational and follows standard AUR packaging documentation practices. No security issues detected.
</details>
<evidence>
</evidence>
<summary>Documentation file with no security concerns.</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, PKGBUILD, better-desktop.README.md, better-desktop.install...
[1/5] Reviewing .SRCINFO, PKGBUILD, better-desktop.install...
+ Reviewed better-desktop.README.md. Status: SAFE -- Documentation file with no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a .SRCINFO metadata file for an AUR package. It contains no executable code, no network requests, no obfuscation, and no system modifications. All source entries point to a GitHub repository pinned to a specific commit. The `sha256sums = SKIP` values are standard for VCS sources and are not evidence of malice. The dependencies and package descriptions are consistent with a legitimate Wayland compositor and its companion applications. There are no suspicious or unexpected elements.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, PKGBUILD, better-desktop.install, better-settings.desktop...
[2/5] Reviewing PKGBUILD, better-desktop.install, better-settings.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for better-desktop.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard post-install message script for an AUR package. It contains no dangerous commands, no network requests, no file modifications, no obfuscation, and no execution of untrusted code. It simply prints a help message to the user after installation. This is benign and conventional packaging behavior.
</details>
<evidence></evidence>
<summary>Standard post-install message, no malicious code.</summary>
</security_assessment>

[3/5] Reviewing PKGBUILD, better-settings.desktop...
+ Reviewed better-desktop.install. Status: SAFE -- Standard post-install message, no malicious code.
LLM auditresponse for better-settings.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file (.desktop) used to register an application in the system menu. It contains no executable code, no network requests, and no file operations. The `Exec` line simply calls the `better-settings` binary without any arguments. The `Comment` field uses the XML entity `&amp;apos;` to represent an apostrophe, which is normal for desktop files. There is no evidence of malicious or suspicious behavior.</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[4/5] Reviewing PKGBUILD...
+ Reviewed better-settings.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard split-package recipe for the better-niri project. It sources from a pinned GitHub commit, uses `cargo fetch --locked` and `cargo build --frozen` to build Rust components, and installs binaries, systemd units, D-Bus services, and documentation into standard paths. All file operations (`install`, `cp`, `sed`, `chmod`) are normal packaging tasks. The script runs the built `niri` binary only to generate shell completions—an expected upstream functionality. No obfuscated code, suspicious network requests (all downloads go to GitHub and crates.io), or data exfiltration is present. The SKIP checksums on the git source and local auxilliary files are a trust/hygiene choice but not malicious. No evidence of a supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard split PKGBUILD; no malicious behavior found.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard split PKGBUILD; no malicious behavior found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 27,278
  Completion Tokens: 2,485
  Total Tokens: 29,763
  Total Cost: $0.002902
  Execution Time: 97.64 seconds

Final Status: SAFE


No issues found.
