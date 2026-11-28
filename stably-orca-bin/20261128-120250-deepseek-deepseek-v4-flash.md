---
package: stably-orca-bin
pkgver: 1.4.281
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14044
completion_tokens: 1970
total_tokens: 16014
cost: 0.00161856
execution_time: 19.21
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T12:02:49Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard .desktop file; no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Benign wrapper script for Stably Orca.
  - file: .SRCINFO
    status: safe
    summary: Static metadata file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious indicators.
---

Materializing stably-orca-bin from local mirror...
Cloning https://aur.archlinux.org/stably-orca-bin.git...
Cloned stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only global variable assignments and function definitions (prepare, package). No command substitutions, backtick expansions, or any other code execution occurs in the global scope. All operations like downloading, extracting, and installing are confined within functions that are not called during `makepkg --printsrcinfo`. The source URLs use variable interpolation (e.g., `${pkgname}`) but these are merely string constructions and do not trigger network activity or command execution at parse time. There is no obfuscated code, no dangerous commands like `curl|bash`, `eval`, or `wget` at the top level. Running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No top-level code execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution risk.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing PKGBUILD...
[0/4] Reviewing PKGBUILD, stably-orca.desktop...
[0/4] Reviewing PKGBUILD, stably-orca.desktop, .SRCINFO...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Linux desktop entry (`.desktop` file) that defines a launcher for the application. It contains no executable code, no network requests, no obfuscation, and no unusual file operations. The `Exec` line runs the `stably-orca` binary with the `%U` argument (which passes URLs to the application), which is typical for such launchers. There is no evidence of supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard .desktop file; no security issues.</summary>
</security_assessment>

[0/4] Reviewing PKGBUILD, stably-orca.desktop, .SRCINFO, stably-orca.sh...
[1/4] Reviewing PKGBUILD, .SRCINFO, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard .desktop file; no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a simple wrapper that sets the `APPDIR` environment variable to `/opt/stably-orca` and then executes the upstream `AppRun` binary with a `--disable-features=Vulkan` flag. There is no obfuscation, no network access, no dangerous command substitution, and no file operations beyond running the intended application binary. The script follows standard packaging conventions for AppImage-based packages that need to set environment variables before launching the application. A commented-out line shows an alternative `--ozone-platform=wayland` invocation for Wayland compositors, which is a normal configuration option. No security issues are present.
</details>
<evidence></evidence>
<summary>Benign wrapper script for Stably Orca.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, .SRCINFO...
+ Reviewed stably-orca.sh. Status: SAFE -- Benign wrapper script for Stably Orca.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file is standard Arch User Repository metadata for the `stably-orca-bin` package. It defines package version, dependencies, source URLs (all pointing to the project's own GitHub releases), and SHA-256 checksums. There is no executable code, no obfuscation, no unexpected network destinations, and no suspicious operations. The file follows normal AUR packaging conventions.
</details>
<evidence></evidence>
<summary>Static metadata file, no security issues.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Static metadata file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a prebuilt binary Electron application. All sources are fetched from the official GitHub releases URL over HTTPS, and sha256sums are provided for every source file, including the architecture-specific AppImages. The `prepare()` function extracts the AppImage using the standard `--appimage-extract` method, which is normal for bundling AppImage contents into a package directory. The `package()` function copies the extracted tree into `/opt` and installs a wrapper script, desktop file, and icons — all expected operations. There are no suspicious network requests, obfuscated commands, eval statements, base64 decoding, or attempts to exfiltrate or modify system files outside the application's scope. The script does not execute any untrusted code or pull content from unexpected sources at build time. All operations are consistent with a safe, well-maintained AUR binary package.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious indicators.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,044
  Completion Tokens: 1,970
  Total Tokens: 16,014
  Total Cost: $0.001619
  Execution Time: 19.21 seconds

Final Status: SAFE


No issues found.
