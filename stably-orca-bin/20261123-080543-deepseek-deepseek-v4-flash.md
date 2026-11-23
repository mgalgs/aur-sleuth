---
package: stably-orca-bin
pkgver: 1.4.271
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13448
completion_tokens: 1908
total_tokens: 15356
cost: 0.00155376
execution_time: 15.85
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T08:05:43Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Safe desktop entry for an IDE.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper script with no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no suspicious activity.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD consists only of standard variable assignments (pkgname, pkgver, source, sha256sums, etc.). No command substitutions, function calls, or immediate code execution is present. The functions `prepare()` and `package()` are not executed during `makepkg --printsrcinfo` and are therefore out of scope for this gate. There is no code in the global scope that would download, execute, or exfiltrate data while the PKGBUILD is sourced.
</details>
<evidence></evidence>
<summary>No dangerous top-level code present.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code present.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file (`.desktop`) for the Orca IDE. It contains only metadata (name, description, icon, categories) and an `Exec` line that runs the `stably-orca` command with the `%U` file argument, which is normal behavior for a desktop application launcher. There is no encoded content, no network calls, no system modifications, and no obfuscation. The file serves its stated purpose of providing a launcher for an Electron-based coding IDE. No security concerns are present.
</details>
<evidence></evidence>
<summary>Safe desktop entry for an IDE.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Safe desktop entry for an IDE.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward wrapper that sets the `APPDIR` environment variable to `/opt/stably-orca` and launches the application's `AppRun` with `--disable-features=Vulkan` and any user-supplied arguments. There is no network activity, no obfuscation, no dangerous command substitution, and no file operations outside of executing the packaged binary. This is standard and expected behavior for an AUR package that provides a runtime wrapper for an AppImage-style application.
</details>
<evidence></evidence>
<summary>Standard wrapper script with no malicious content.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper script with no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard Arch Linux package metadata file for the `stably-orca-bin` package. It declares the package name, version, description, dependencies, and three source files: an AppImage from the project&#x27;s own GitHub releases page, a shell script, and a desktop file. All source entries include explicit SHA-256 checksums, which are not skipped. There is no code to execute, no obfuscated content, no unexpected network destinations, and no instructions that deviate from standard packaging practices. The file is entirely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard metadata file, no security concerns.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary AppImage. It downloads the official upstream release via the declared GitHub URL, checksums are pinned for all sources, and the extraction is done using the AppImage's built-in `--appimage-extract` flag (the normal method for repackaging AppImages). There is no obfuscated code, unexpected network requests, or dangerous commands (eval, base64, curl|bash, etc.). The post-installation operations (chmod, icon installation, desktop file setup) are all routine and expected for an Electron-based application. No evidence of injected malicious code or supply-chain attack exists.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no suspicious activity.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no suspicious activity.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,448
  Completion Tokens: 1,908
  Total Tokens: 15,356
  Total Cost: $0.001554
  Execution Time: 15.85 seconds

Final Status: SAFE


No issues found.
