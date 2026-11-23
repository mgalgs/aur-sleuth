---
package: opencode-desktop-bin
pkgver: 2.4.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15724
completion_tokens: 1991
total_tokens: 17715
cost: 0.00177354
execution_time: 43.81
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T12:04:16Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .gitignore
    status: safe
    summary: Standard AUR gitignore; no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard binary package with pinned checksums.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR packaging with no signs of malware.
---

Materializing opencode-desktop-bin from local mirror...
Materialized opencode-desktop-bin
Analyzing opencode-desktop-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD contains only standard variable definitions (pkgname, pkgver, depends, source, sha256sums, etc.) and a function definition (`latestver()`). No command substitutions or dangerous commands are executed at the global level. The `latestver()` function is defined but never called, and none of the functions (`pkgver()`, `prepare()`, `build()`, `package()`) are invoked during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD to print metadata is safe.
</details>
<evidence></evidence>
<summary>No malicious code executes at top-level scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code executes at top-level scope.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .gitignore...
[0/4] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard MIT License text. It contains no executable code, no commands, and no references to any system operations, network requests, or file manipulations. There is no potential for supply-chain attacks or malicious behavior. This is a benign license file commonly found in open-source projects.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, .gitignore, LICENSE, PKGBUILD...
[1/4] Reviewing .SRCINFO, .gitignore, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file used in an AUR Git repository. It ignores all files by default and then whitelists essential packaging files (`.gitignore`, `.SRCINFO`, `PKGBUILD`) and auxiliary files (install scripts, patches, services, icons, etc.). There is no executable code, network requests, file modifications, or any suspicious behavior. This file is purely a version control configuration and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard AUR gitignore; no security concerns.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard AUR gitignore; no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file describes a standard AUR binary package (`opencode-desktop-bin`). It declares sources with SHA-256 checksums for the license and prebuilt `.deb` archives, all fetched from the project's official GitHub and domain (`opencode.ai`) over HTTPS. Dependencies and options are typical for such packages. No obfuscated code, unusual commands, or unexpected network destinations are present. The checksums are pinned, which is good practice for binary packages. There is no evidence of supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard binary package with pinned checksums.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard binary package with pinned checksums.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary Electron application. It downloads the official `.deb` package from the project's own domain (`opencode.ai`), verifies checksums (all provided, non-SKIP), and performs routine operations: extraction with `bsdtar`, moving files, creating a launcher wrapper, and modifying the Electron payload to use the system runtime instead of the bundled one. The inline `main.mjs` shim is a straightforward Node.js module that adjusts `resourcesPath` and creates a symlink for the CLI tool; it contains no obfuscation, no network calls, and no access to sensitive files outside the application's scope. The `latestver()` helper function fetches version info from the project's own API but is not called during the build. There are no suspicious external network requests, no encoded or dangerous commands, and no attempts to collect or exfiltrate data. The packaging is transparent and well-commented.
</details>
<evidence></evidence>
<summary>Standard AUR packaging with no signs of malware.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR packaging with no signs of malware.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,724
  Completion Tokens: 1,991
  Total Tokens: 17,715
  Total Cost: $0.001774
  Execution Time: 43.81 seconds

Final Status: SAFE


No issues found.
