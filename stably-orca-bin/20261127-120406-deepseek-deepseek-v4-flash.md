---
package: stably-orca-bin
pkgver: 1.4.279
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14207
completion_tokens: 4414
total_tokens: 18621
cost: 0.00207315
execution_time: 24.89
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T12:04:06Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry; no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper; no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard packaging, no malicious code.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable definitions and array assignments at the top level. There are no command substitutions, function invocations, or dangerous builtins (eval, curl, wget, etc.) in the global scope. The `source` array references the upstream GitHub release URL, which is standard for AUR packages. No code that could execute during `makepkg --printsrcinfo` performs network requests, exfiltration, or file modifications. The functions `prepare()` and `package()` are defined but not invoked at this stage, so their content is out of scope.
</details>
<evidence>
</evidence>
<summary>No malicious top-level code detected. Safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code detected. Safe to parse.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for the `stably-orca-bin` package. It declares package metadata, dependencies, and source files (a shell wrapper, a desktop file, and prebuilt AppImages) all downloaded from the project&#39;s official GitHub releases via HTTPS. Every source has an explicit SHA-256 checksum. There are no executable commands, no obfuscated content, no unexpected network destinations, and no code that deviates from normal packaging practices. The file poses no supply-chain risk.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[1/4] Reviewing PKGBUILD, stably-orca.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
[1/4] Reviewing PKGBUILD, stably-orca.desktop, stably-orca.sh...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Linux desktop entry (`.desktop` file) for the Orca IDE application. It contains only metadata fields (Name, GenericName, Comment, Exec, Terminal, Type, Icon, Categories, StartupWMClass) that define how the application appears in the system menu and is launched. The `Exec` line runs the application binary `stably-orca` with the `%U` argument (a standard substitution for URLs). There is no embedded code, no network requests, no obfuscated strings, and no unexpected operations. The file follows the expected format for a desktop entry and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard desktop entry; no security issues.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry; no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a straightforward wrapper script for the Stably AI Orca application installed in /opt/stably-orca. It exports an environment variable (`APPDIR`) to work around an upstream detection issue and passes `--disable-features=Vulkan` to the Electron-based AppRun to avoid rendering problems on Wayland/NVIDIA. There is no obfuscation, no network activity, no unexpected file operations, and no deviation from standard packaging practices. The script is benign and serves only to launch the application correctly.
</details>
<evidence></evidence>
<summary>Standard wrapper; no security issues.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper; no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a prebuilt AppImage-based application. All source downloads come from the project&apos;s official GitHub releases and are verified by provided SHA-256 checksums. The prepare() function extracts the AppImage contents using its built-in `--appimage-extract` flag, which is expected behavior for this type of package. The package() function installs the extracted application tree, a wrapper script, a desktop entry, and icons into well-defined locations under `/opt/stably-orca` and `/usr/share`. There are no suspicious network requests, obfuscated commands, dangerous uses of eval/base64, or unexpected file modifications outside the package&apos;s own install scope. The code is transparent, well-commented, and performs only operations necessary to install the upstream application without injecting any additional behavior.
</details>
<evidence></evidence>
<summary>Standard packaging, no malicious code.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard packaging, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,207
  Completion Tokens: 4,414
  Total Tokens: 18,621
  Total Cost: $0.002073
  Execution Time: 24.89 seconds

Final Status: SAFE


No issues found.
