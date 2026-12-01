---
package: stably-orca-bin
pkgver: 1.4.282
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14127
completion_tokens: 2488
total_tokens: 16615
cost: 0.00171927
execution_time: 15.83
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T12:04:40Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Metadata only; no executable or suspicious content.
  - file: stably-orca.sh
    status: safe
    summary: Safe wrapper script, no malicious behavior.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for legitimate prebuilt Electron IDE.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and function declarations at the global scope. No command substitutions, network requests, code execution, or file operations are present outside of function bodies. Running `makepkg --printsrcinfo` sources only the top-level assignments, which are standard variable definitions. No dangerous code can execute during this step.</details>
<evidence></evidence>
<summary>No top-level dangerous code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level dangerous code; safe to source.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .desktop file for the "Orca" IDE application. It defines desktop entry metadata such as the executable command, icon, categories, and window class. All fields are conventional for an Electron-based application. There is no obfuscation, network requests, or suspicious operations. The `Exec` line specifies the application binary with the `%U` placeholder for URLs, which is normal for applications that handle links. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a metadata file (`.SRCINFO`) for the AUR package `stably-orca-bin`. It contains no executable code, no network requests, and no obfuscated constructs. All source entries point to the official upstream GitHub repository and include pinned SHA256 checksums, which is standard packaging practice. No signs of supply chain tampering are present.
</details>
<evidence></evidence>
<summary>Metadata only; no executable or suspicious content.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only; no executable or suspicious content.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward wrapper for the Stably Orca application. It sets the `APPDIR` environment variable to a hardcoded path (`/opt/stably-orca`) and launches the AppRun binary with `--disable-features=Vulkan` and any user-provided arguments (`"$@"`). There are no network requests, no downloads, no obfuscated code, and no file operations outside the application's own directory. The commented Wayland line is harmless. Everything is consistent with standard AUR packaging practices for a prebuilt binary.
</details>
<evidence></evidence>
<summary>Safe wrapper script, no malicious behavior.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Safe wrapper script, no malicious behavior.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging conventions for a prebuilt binary Electron application. The source tarballs are downloaded from the project's official GitHub releases (`https://github.com/stablyai/orca/releases`), which is the expected upstream. Both the wrapper script and the desktop file have pinned SHA-256 checksums, and the architecture-specific AppImages also have their own checksum arrays. There is no obfuscated code, no unexpected network requests, no data exfiltration, and no execution of attacker-controlled code outside the extraction and installation routine. The `prepare()` function uses `--appimage-extract` to unpack the AppImage without needing FUSE—this is a standard technique. The `package()` function installs files into `/opt/stably-orca`, `/usr/bin`, and standard XDG directories; permission fixes (world-readable, executable) are appropriate for a multi-user system. The icon-discovery loop is verbose but harmless.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for legitimate prebuilt Electron IDE.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for legitimate prebuilt Electron IDE.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,127
  Completion Tokens: 2,488
  Total Tokens: 16,615
  Total Cost: $0.001719
  Execution Time: 15.83 seconds

Final Status: SAFE


No issues found.
