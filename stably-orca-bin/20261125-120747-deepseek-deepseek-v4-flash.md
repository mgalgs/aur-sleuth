---
package: stably-orca-bin
pkgver: 1.4.274
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14213
completion_tokens: 6030
total_tokens: 20243
cost: 0.00236457
execution_time: 36.58
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T12:07:47Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry with no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Metadata only, no executable content.
  - file: stably-orca.sh
    status: safe
    summary: Legitimate AppImage wrapper script, no malicious behavior.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only defines variables and arrays at the top level. There are no command substitutions, function calls, or any executable code outside of `prepare()`, `build()`, or `package()`. Running `makepkg --printsrcinfo` will simply source these definitions and print metadata, without executing any potentially malicious operations. No evidence of data exfiltration, remote code execution, or other dangerous behavior exists in the top-level scope.
</details>
<evidence></evidence>
<summary>Top-level scope contains only safe variable definitions.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope contains only safe variable definitions.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file (`.desktop`) that defines basic metadata for the Orca application in the application menu. It follows the [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/). The `Exec` line runs `stably-orca %U` which is the expected way to launch a GUI application with URL handling support. There are no suspicious commands, encoded content, network requests, or unexpected file operations. The file contains only declarative configuration and presents no security concerns.
</details>
<evidence></evidence>
<summary>Standard desktop entry with no security issues.</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry with no security issues.
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary. It downloads the AppImage from the official GitHub releases (`https://github.com/stablyai/orca`) with explicit SHA256 checksums for all sources. No checksums are set to SKIP. The prepare() and package() functions only extract the AppImage and install files into the package directory. There are no network requests, obfuscated code, dangerous commands (eval, base64, curl/wget in unexpected contexts), or operations that exfiltrate data or modify system files outside the package's scope. The icon search loop is a robust fallback mechanism and not malicious.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no security concerns.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata descriptor for the AUR package. It contains no executable code, scripts, or commands. It defines package properties, dependencies, and source URLs pointing to the official GitHub repository (stablyai/orca) with pinned version checksums (SHA256). There are no obfuscated commands, suspicious network requests, or unexpected file operations. The file is purely declarative and follows standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Metadata only, no executable content.</summary>
</security_assessment>

[3/4] Reviewing stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only, no executable content.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard wrapper for a pre-extracted AppImage application. Its sole purpose is to set the `APPDIR` environment variable to the package's installation path (`/opt/stably-orca`) and execute the bundled `AppRun` binary with appropriate Electron/Chromium graphics flags (`--disable-features=Vulkan`). There is no network access, no code downloading or execution from external sources, no obfuscation, and no system modification beyond launching the target application. The behavior strictly aligns with normal AUR packaging practices for bundle-based applications.
</details>
<evidence></evidence>
<summary>Legitimate AppImage wrapper script, no malicious behavior.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed stably-orca.sh. Status: SAFE -- Legitimate AppImage wrapper script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,213
  Completion Tokens: 6,030
  Total Tokens: 20,243
  Total Cost: $0.002365
  Execution Time: 36.58 seconds

Final Status: SAFE


No issues found.
