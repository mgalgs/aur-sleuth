---
package: stably-orca-bin
pkgver: 1.4.269
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13475
completion_tokens: 2287
total_tokens: 15762
cost: 0.00162441
execution_time: 21.65
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T20:03:31Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned checksum, no malicious behavior.
  - file: stably-orca.sh
    status: safe
    summary: Clean wrapper script with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious indicators.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global scope of this PKGBUILD contains only standard variable assignments and array definitions (pkgname, pkgver, source, checksums, etc.). There are no command substitutions, backtick executions, or any code that would run at the top level during sourcing. The `prepare()` and `package()` functions are defined but are not executed by `makepkg --printsrcinfo`. No malicious or suspicious actions occur at parse time.
</details>
<evidence></evidence>
<summary>No malicious code executes at parse time.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code executes at parse time.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org .desktop file for launching the Orca IDE. It contains no executable code, network references, or obfuscation. The `Exec` line runs the `stably-orca` binary with the `%U` argument (passing URLs/files), which is normal for an application launcher. No security concerns.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a prebuilt binary (AppImage) Electron application. It downloads the AppImage from the project's official GitHub releases, verifies it with a pinned SHA256 checksum, and extracts it for installation. There are no obfuscated commands, unexpected network requests, data exfiltration, backdoors, or execution of untrusted code. The prepare() stage uses `--appimage-extract` which is the normal method for extracting AppImages without running the embedded application. The package() function installs files under `/opt/stably-orca` and creates launcher scripts and desktop entries. The icon discovery logic, while verbose, is a benign upstream compatibility workaround and not malicious. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned checksum, no malicious behavior.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned checksum, no malicious behavior.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a minimal wrapper script that sets an environment variable to its own application directory under /opt/stably-orca and then executes the upstream AppRun binary with a Vulkan-disable flag. No network requests, no file exfiltration, no obfuscation, no downloads, and no modifications to system files outside of its own application scope. This is standard packaging practice for distributing an AppImage-based application via the AUR.
</details>
<evidence></evidence>
<summary>Clean wrapper script with no security issues.</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed stably-orca.sh. Status: SAFE -- Clean wrapper script with no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is standard AUR metadata for a prebuilt binary package. It declares the package name, version, dependencies (all common libraries for an Electron app), and sources with explicit SHA-256 checksums. The source URLs point to the official GitHub releases of the upstream project (stablyai/orca) at a pinned version (v1.4.269). There are no obfuscated commands, no network requests to unexpected hosts, no exfiltration, and no execution of untrusted code. The file follows normal packaging practices. No evidence of malicious content.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious indicators.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious indicators.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,475
  Completion Tokens: 2,287
  Total Tokens: 15,762
  Total Cost: $0.001624
  Execution Time: 21.65 seconds

Final Status: SAFE


No issues found.
