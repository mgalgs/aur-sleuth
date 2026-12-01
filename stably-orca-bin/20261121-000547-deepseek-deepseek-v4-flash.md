---
package: stably-orca-bin
pkgver: 1.4.266
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13765
completion_tokens: 5967
total_tokens: 19732
cost: 0.00231291
execution_time: 23.51
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T00:05:47Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard .desktop file; no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Benign wrapper script launching installed AppRun with a Vulkan disable flag.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for a prebuilt Electron AppImage.
  - file: .SRCINFO
    status: safe
    summary: Standard packaging metadata, no malicious indicators.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level global scope of this PKGBUILD contains only variable and array assignments (e.g., pkgname, pkgver, source, sha256sums, etc.) and function definitions (prepare, package). No command substitutions (`$()`, backticks), function calls, evals, or network-invoking commands are present at the top level. The `source` array includes variable expansions (like `${pkgname}`) and a URL string, but these are simple string assignments that do not trigger downloads or execution.  

The potentially risky operations (AppImage extraction, file installation) are confined to the `prepare()` and `package()` functions, which are **not** executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD to parse its metadata poses no immediate danger.
</details>
<evidence>
</evidence>
<summary>No malicious code executes at top level.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code executes at top level.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .desktop entry file that defines how the application appears in the desktop environment. It specifies the executable name (<code>stably-orca</code>), icon, categories, and WM class. There is no embedded code, network activity, obfuscation, or any operation beyond metadata. The file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .desktop file; no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard .desktop file; no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a simple shell wrapper for the Stably AI Orca application. It sets the `APPDIR` environment variable to the package's install location under `/opt/stably-orca` and then executes the upstream `AppRun` binary with `--disable-features=Vulkan`. The comments explain the rationale for these choices and include an optional commented-out Wayland invocation.

There is no suspicious network activity, no obfuscated code, no encoded commands, no file tampering, and no execution of content fetched from external sources. The script only launches the installed application with a Chromium/Electron feature flag, which is consistent with normal packaging and wrapper behavior. Nothing here deviates from standard AUR practices or indicates a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>
Benign wrapper script launching installed AppRun with a Vulkan disable flag.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Benign wrapper script launching installed AppRun with a Vulkan disable flag.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a prebuilt AppImage-based application. It downloads the AppImage from the project's official GitHub releases, verifies it with pinned SHA-256 checksums, extracts it using `--appimage-extract`, and installs the extracted tree and wrapper files into standard system paths. There is no obfuscated code, no unexpected network requests, no exfiltration of data, and no modification of system files outside the package's own installation directories. The script performs only routine file operations (install, cp, chmod) and includes a benign quality check for icon presence. No evidence of supply-chain attack or malicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for a prebuilt Electron AppImage.</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for a prebuilt Electron AppImage.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file generated by `makepkg --printsrcinfo`. It is purely declarative, describing the package name, version, dependencies, and source locations for the `stably-orca-bin` AUR package. The primary source is a prebuilt AppImage downloaded via HTTPS from the project&#39;s official GitHub releases page (`https://github.com/stablyai/orca/releases/download/v1.4.266/orca-linux.AppImage`), which is entirely expected and follows standard prebuilt binary packaging practices. No obfuscation, dangerous commands (eval, curl, base64), suspicious network destinations, or instructions to execute unchecked code are present.
</details>
<evidence>
</evidence>
<summary>Standard packaging metadata, no malicious indicators.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard packaging metadata, no malicious indicators.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,765
  Completion Tokens: 5,967
  Total Tokens: 19,732
  Total Cost: $0.002313
  Execution Time: 23.51 seconds

Final Status: SAFE


No issues found.
