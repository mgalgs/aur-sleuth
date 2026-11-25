---
package: stably-orca-bin
pkgver: 1.4.274
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13464
completion_tokens: 2194
total_tokens: 15658
cost: 0.00160668
execution_time: 26.56
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:15:13Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry file, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Clean prebuilt package with verified checksums and standard build steps.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper, no security issues.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#39;s global scope consists solely of variable definitions (pkgname, pkgver, source, sums, etc.) and comments. No command substitutions, function calls, or inline code execution occurs when the file is sourced. All potentially dangerous operations (chmod, running the AppImage, extracting, file installation) are confined to the `prepare()`, `package()`, and function bodies, which are **not** executed by `makepkg --printsrcinfo`. Therefore, running this command poses no security risk.
</details>
<evidence></evidence>
<summary>No malicious top-level code detected.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code detected.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing PKGBUILD...
[0/4] Reviewing PKGBUILD, stably-orca.desktop...
[0/4] Reviewing PKGBUILD, stably-orca.desktop, .SRCINFO...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Freedesktop.org `.desktop` entry. It declares an application named "Orca", a generic name "Agentic Coding IDE", a comment, and the command line to execute (`stably-orca %U`). It also sets common metadata like icon, categories, and startup class. There are no embedded commands, network requests, obfuscation, or any behavior that deviates from standard desktop file conventions. The file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security concerns.</summary>
</security_assessment>

[1/4] Reviewing PKGBUILD, .SRCINFO...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry file, no security concerns.
[1/4] Reviewing PKGBUILD, .SRCINFO, stably-orca.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a metadata-only file that defines package version, dependencies, and source URLs. It contains no executable code, scripts, or obfuscated content. All source downloads point to the project&#39;s own GitHub releases, and all checksums are explicitly provided (not SKIP), so sources are pinned. No suspicious destinations, commands, or data exfiltration patterns are present. This is a standard, well-formed AUR metadata file.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata, no malicious content.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a straightforward AUR package for a prebuilt Electron IDE. The source is downloaded from the upstream GitHub releases with a valid SHA-256 checksum for integrity. The prepare() function extracts the AppImage, and package() installs the extracted content into `/opt/stably-orca`, sets appropriate permissions, and installs a wrapper script and desktop file. There is no obfuscated code, no suspicious network requests (the only URL points to the project&#39;s own GitHub releases), no use of eval, base64, or other dangerous constructs. The icon-handling logic, while verbose, is purely a lookup and install routine—no hidden behavior. All operations are confined to the expected installation paths and standard packaging workflow. No evidence of supply-chain injection or malicious intent.
</details>
<evidence></evidence>
<summary>Clean prebuilt package with verified checksums and standard build steps.</summary>
</security_assessment>

[3/4] Reviewing stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Clean prebuilt package with verified checksums and standard build steps.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `stably-orca.sh` is a standard shell wrapper for launching the Stably AI Orca application from an extracted AppDir in `/opt/stably-orca`. It sets the `APPDIR` environment variable and executes the bundled `AppRun` binary with a `--disable-features=Vulkan` flag. There are no suspicious commands, no network requests, no obfuscated code, and no attempts to modify system files or exfiltrate data. The commented-out Wayland line is benign and optional. The script performs only routine launch operations consistent with typical AUR packaging for AppImage-based applications.
</details>
<evidence></evidence>
<summary>Standard wrapper, no security issues.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,464
  Completion Tokens: 2,194
  Total Tokens: 15,658
  Total Cost: $0.001607
  Execution Time: 26.56 seconds

Final Status: SAFE


No issues found.
