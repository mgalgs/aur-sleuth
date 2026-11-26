---
package: stably-orca-bin
pkgver: 1.4.277
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14201
completion_tokens: 2186
total_tokens: 16387
cost: 0.00167157
execution_time: 12.72
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T08:04:44Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard .desktop file, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Clean wrapper script; no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard binary packaging, no malicious code detected.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions and array assignments at the global/top-level scope. No command substitutions, backtick executions, eval calls, or other code that would execute during sourcing. The source arrays reference the package's own upstream GitHub releases, which is normal. Functions (prepare, package) are defined but not executed during `makepkg --printsrcinfo`. Therefore, running this command is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .desktop file for the Orca application. It defines basic desktop integration fields like Name, Comment, Exec, Icon, Categories, etc. It contains no code execution beyond the &quot;stably-orca %U&quot; command, which is the expected executable for this package. There are no suspicious network requests, obfuscated commands, or system modifications. No security issues present.
</details>
<evidence>
</evidence>
<summary>
Standard .desktop file, no malicious content.
</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard .desktop file, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an AUR binary package. It declares package metadata, dependencies, and two source files (a shell wrapper and a desktop file) plus platform-specific AppImage URLs from the project's official GitHub releases. All checksums are provided and non-SKIP. The file contains no executable code, no obfuscated strings, no unexpected network destinations, and no commands that could perform malicious actions. It is a straightforward packaging description that poses no supply-chain risk.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security issues.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a lightweight wrapper for the Stably AI Orca AppImage application. It sets the `APPDIR` environment variable to `/opt/stably-orca` to work around an upstream auto-detection limitation and then launches the bundled `AppRun` binary with a `--disable-features=Vulkan` flag. The script contains no network activity, no obfuscated or encoded payloads, no dangerous shell commands (`eval`, `curl`, `wget`, `base64`, etc.), and does not perform any unexpected file operations or system modifications. Its behavior is limited to exporting a single environment variable and executing a local binary with static arguments—entirely consistent with normal packaging practices for a pre-extracted AppImage.
</details>
<evidence></evidence>
<summary>Clean wrapper script; no security concerns.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Clean wrapper script; no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary Electron application. All sources are downloaded from the project&#39;s official GitHub releases over HTTPS, with pinned checksums (no `SKIP`). The `prepare()` function extracts the AppImage, and `package()` installs the extracted tree into `/opt/` along with a launcher script and desktop file. There are no obfuscated commands, unexpected network requests, file exfiltration, or backdoors. The behavior is consistent with packaging the upstream software as-is.
</details>
<evidence></evidence>
<summary>Standard binary packaging, no malicious code detected.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary packaging, no malicious code detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,201
  Completion Tokens: 2,186
  Total Tokens: 16,387
  Total Cost: $0.001672
  Execution Time: 12.72 seconds

Final Status: SAFE


No issues found.
