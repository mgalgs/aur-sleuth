---
package: stably-orca-bin
pkgver: 1.4.280
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14278
completion_tokens: 4855
total_tokens: 19133
cost: 0.00215892
execution_time: 25.11
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T20:07:50Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard .desktop file, no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Clean wrapper; no malicious behavior found.
  - file: PKGBUILD
    status: safe
    summary: Standard prebuilt AppImage PKGBUILD, no malicious behavior.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO with pinned sources and checksums.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and array assignments at the global/top-level scope. There are no function calls, command substitutions, or any executable statements that would run when the file is sourced. The `source` array defines URLs using string interpolation, but these are not evaluated during `makepkg --printsrcinfo`; they are merely stored as strings. No dangerous commands (eval, curl, wget, base64, etc.) appear anywhere in the top-level code. The functions `prepare()`, `build()` (absent), and `package()` contain code that would be executed later, but they are not invoked during `--printsrcinfo`. Therefore, sourcing this PKGBUILD is safe for the purpose of parsing metadata.
</details>
<evidence></evidence>
<summary>No top-level code execution; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution; sourcing is safe.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.desktop` file used for application launcher integration. It contains only typical fields such as Name, GenericName, Comment, Exec, Terminal, Type, Icon, Categories, and StartupWMClass. There is no executable code, network requests, file operations, or obfuscation. The `Exec` line runs `stably-orca %U`, which is normal for launching an application with optional URL handling. No security concerns.
</details>
<evidence></evidence>
<summary>Standard .desktop file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard .desktop file, no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a simple wrapper script that sets the `APPDIR` environment variable to the installation path and launches the application&#8217;s AppRun with a GPU compatibility flag. It performs no network requests, no downloads, no code execution from untrusted sources, no obfuscation, and no modification of system files. All operations are confined to the package&#8217;s own installation directory. The commented-out line is merely an alternative launch configuration for Wayland users and poses no risk. The script follows standard AUR packaging practices for launching an extracted AppImage.
</details>
<evidence></evidence>
<summary>Clean wrapper; no malicious behavior found.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Clean wrapper; no malicious behavior found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD packages the Stably AI Orca IDE by downloading its AppImage from the official GitHub releases, verifying integrity with pinned checksums, extracting the contents via the built-in `--appimage-extract` flag, and installing the resulting tree. No obfuscated code, unexpected network requests, data exfiltration, or backdoors are present. Running the AppImage binary at build time to extract it is analogous to running a standard build system and is consistent with packaging a prebuilt AppImage. The source URL and checksums are pinned, and the script follows normal Arch packaging conventions.
</details>
<evidence></evidence>
<summary>Standard prebuilt AppImage PKGBUILD, no malicious behavior.</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard prebuilt AppImage PKGBUILD, no malicious behavior.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for the `stably-orca-bin` package. It defines the package metadata, dependencies, source files, and checksums. The binary source files (AppImages) are fetched from the official upstream GitHub repository (`https://github.com/stablyai/orca`) under a pinned version (`v1.4.280`). All sources have explicit SHA256 checksums, providing a high level of trust and reproducibility. There are no scripts, encoded commands, or unexpected operations. The file contains no network requests, data exfiltration, or any other behavior that deviates from standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO with pinned sources and checksums.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO with pinned sources and checksums.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,278
  Completion Tokens: 4,855
  Total Tokens: 19,133
  Total Cost: $0.002159
  Execution Time: 25.11 seconds

Final Status: SAFE


No issues found.
