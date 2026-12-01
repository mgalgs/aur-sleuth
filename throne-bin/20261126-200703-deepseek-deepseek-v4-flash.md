---
package: throne-bin
pkgver: 1.4.5
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 16500
completion_tokens: 5340
total_tokens: 21840
cost: 0.00244620
execution_time: 24.41
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T20:07:03Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: Throne.desktop
    status: safe
    summary: Standard desktop entry file, no issues.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: Throne.sh
    status: safe
    summary: Legitimate config migration and app launch script.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned sources and checksums.
---

Materializing throne-bin from local mirror...
Materialized throne-bin
Analyzing throne-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable assignments and array definitions at the top level. There are no command substitutions, backticks, `eval`, or other dynamic code execution that could run during `makepkg --printsrcinfo`. All values are literal strings, and no top-level shell commands are present. The function `package()` is not executed during this step.
</details>
<evidence></evidence>
<summary>No malicious top-level code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code found.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file used in AUR package repositories. It lists common build artifacts (`pkg/`, `src/`, `.png` files, `.zip`, `.tar.zst`) to exclude from version control. No executable code, network requests, obfuscation, or system modifications are present. The file is benign and follows normal packaging practices.</details>
<evidence></evidence>
<summary>Standard .gitignore with no security issues.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, LICENSE...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore with no security issues.
[1/6] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR metadata file for the `throne-bin` package. It declares the package name, version, description, URL, supported architectures (x86_64, aarch64), license, optional dependencies, conflicts, build options, and source files with explicit SHA-256 checksums. All sources point to the official GitHub releases of the Throne project (`https://github.com/throneproj/Throne/releases`). There are no executable instructions, obfuscated code, or any attempt to download untrusted content or exfiltrate data. The file simply describes the package structure and expected upstream artifacts. No security issues are present.</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, LICENSE, PKGBUILD, Throne.desktop...
[2/6] Reviewing LICENSE, PKGBUILD, Throne.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
LLM auditresponse for Throne.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .desktop file for the Throne application. It contains only metadata fields (Name, Comment, Exec, Icon, Categories, etc.) and no executable scripts, network requests, or obfuscated content. There are no security concerns.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no issues.</summary>
</security_assessment>

[2/6] Reviewing LICENSE, PKGBUILD, Throne.desktop, Throne.sh...
[3/6] Reviewing LICENSE, PKGBUILD, Throne.sh...
+ Reviewed Throne.desktop. Status: SAFE -- Standard desktop entry file, no issues.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard permissive software license (similar to ISC). It contains no executable code, no instructions, no network requests, and no system modifications. It is purely a legal text file with no security implications.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[4/6] Reviewing PKGBUILD, Throne.sh...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for Throne.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard launch wrapper for the Throne application. It performs routine maintenance on the user's own configuration directory: removing broken symlinks to geo assets and migrating old JSON configs to a SQLite database. All file operations are confined to the application's own data directories under `$XDG_CONFIG_HOME` (or `$HOME/.config`). The final line executes the application binary from the system path `/opt/Throne/Throne` with properly quoted arguments. There are no network requests, obfuscated commands, or modifications to system files outside the application's scope. The behavior is consistent with legitimate upstream packaging practices and poses no supply-chain risk.
</details>
<evidence></evidence>
<summary>Legitimate config migration and app launch script.</summary>
</security_assessment>

[5/6] Reviewing PKGBUILD...
+ Reviewed Throne.sh. Status: SAFE -- Legitimate config migration and app launch script.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a binary application. All sources are downloaded from the project's official GitHub releases with pinned version numbers (1.4.5) and validated by SHA-256 checksums. The package function simply extracts and installs the prebuilt binaries and assets, performing no network requests, code execution, or system modifications beyond placing files in `/opt/Throne` and `/usr/`. The variable substitution `_appver=${pkgver/[a-z]/-&amp;}` is unusual but harmless (it produces the expected version string and does not execute anything). There is no evidence of obfuscation, backdoors, exfiltration, or injection of malicious code. The checksums are all present and non-SKIP, providing verification integrity. No red flags for supply-chain attack are present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned sources and checksums.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned sources and checksums.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 16,500
  Completion Tokens: 5,340
  Total Tokens: 21,840
  Total Cost: $0.002446
  Execution Time: 24.41 seconds

Final Status: SAFE


No issues found.
