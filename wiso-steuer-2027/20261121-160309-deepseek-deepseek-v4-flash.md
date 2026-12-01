---
package: wiso-steuer-2027
pkgver: 34.0.1600
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 29254
completion_tokens: 4014
total_tokens: 33268
cost: 0.00335538
execution_time: 28.73
files_reviewed: 11
files_skipped: 0
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-21T16:03:09Z
file_verdicts:
  - file: .editorconfig
    status: safe
    summary: Standard editor config file with no security issues.
  - file: .gitignore
    status: safe
    summary: Standard gitignore file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata; SKIP checksum noted but not malicious.
  - file: LICENSE
    status: safe
    summary: Standard license file with no malicious content.
  - file: LICENSE
    status: safe
    summary: License file contains only legal text, no code or threats.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no malicious content.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config; no malicious content.
  - file: REUSE.toml
    status: safe
    summary: Standard REUSE metadata file, no security issues.
  - file: wiso-steuer-2027.desktop
    status: safe
    summary: Standard desktop entry, no security issues.
  - file: wiso-steuer-2027.bash
    status: safe
    summary: Standard Wine wrapper, no malicious behavior.
  - file: wiso-steuer-2027.install
    status: safe
    summary: No malicious content; purely informational messages.
---

Materializing wiso-steuer-2027 from local mirror...
Materialized wiso-steuer-2027
Analyzing wiso-steuer-2027 AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable assignments, array definitions, and function definitions at the global scope. The sole top-level command substitution is `_installer_name="WISOSteuer2027Update$( awk <<< "${pkgver}" -F . '{ print $1$3 }' )"`, which simply extracts version components using awk – this is benign and does not perform any network requests, file writes, or dangerous operations. No `curl`, `wget`, `eval`, `base64`, or similar constructs appear in the global scope. All potentially risky operations (file extraction, installation) are confined to `prepare()` and `package()` functions, which are not executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD for metadata extraction is safe.
</details>
<evidence>
</evidence>
<summary>No dangerous global code in PKGBUILD.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous global code in PKGBUILD.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://update1.buhl-data.com/ESD/Steuer/2027/WISOSteuer2027.exe
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .editorconfig...
[0/11] Reviewing .SRCINFO, .editorconfig, .gitignore...
LLM auditresponse for .editorconfig:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard EditorConfig configuration file. It only defines coding style preferences such as character encoding, line endings, indentation, and trailing whitespace handling for different file types. There is no executable code, no network requests, no file operations, and no obfuscated content. The file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard editor config file with no security issues.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .editorconfig, .gitignore, .nvchecker.toml...
[1/11] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
+ Reviewed .editorconfig. Status: SAFE -- Standard editor config file with no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file for an Arch Linux package. It contains only patterns to exclude directories and file types commonly produced during builds (`/src/`, `/pkg/`, `*.tar.*`, etc.) and editor artifacts (`/.vscode/`). No executable commands, network requests, obfuscated code, or system modifications are present. There are no security concerns.
</details>
<evidence></evidence>
<summary>Standard gitignore file, no security issues.</summary>
</security_assessment>

[2/11] Reviewing .SRCINFO, .nvchecker.toml...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore file, no security issues.
[2/11] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard metadata file used by the Arch Linux package manager (makepkg/pacman) to describe the package. It declares the package name, version, description, dependencies, and source URLs. The sources point to the official Buhl Data website (update1.buhl-data.com) and local helper files (a bash script and a desktop entry) that are bundled with the AUR package. The only notable item is that the checksum for the main executable download (`WISOSteuer2027.exe`) is set to `SKIP`, which means the integrity of that download is not verified during build. While this is a trust/hygiene concern and departs from best practices, it is not inherently malicious—many AUR packages use `SKIP`, especially when the upstream does not provide stable checksums or for VCS sources. The other two local files have valid SHA-512 checksums, and no obfuscated code, dangerous commands, or exfiltration attempts are present in this file. The .SRCINFO itself contains no executable content.
</details>
<evidence></evidence>
<summary>Standard package metadata; SKIP checksum noted but not malicious.</summary>
</security_assessment>

[3/11] Reviewing .nvchecker.toml, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata; SKIP checksum noted but not malicious.
[3/11] Reviewing .nvchecker.toml, LICENSE, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard open-source license (ISC-style) used by Arch Linux Contributors. It contains no code, no network requests, no file operations, no obfuscation, and no instructions. It is purely a legal text file and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard license file with no malicious content.</summary>
</security_assessment>

[3/11] Reviewing .nvchecker.toml, LICENSE, LICENSE, PKGBUILD...
[4/11] Reviewing .nvchecker.toml, LICENSE, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file with no malicious content.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a plain-text license file (ISC/MIT-style) containing only copyright and permission statements. It contains no code, no instructions, no network operations, no obfuscation, no file manipulation, and no deviation from standard packaging practices. There is no evidence of any supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>License file contains only legal text, no code or threats.</summary>
</security_assessment>

[4/11] Reviewing .nvchecker.toml, LICENSE, PKGBUILD, REUSE.toml...
[5/11] Reviewing .nvchecker.toml, PKGBUILD, REUSE.toml...
+ Reviewed LICENSE. Status: SAFE -- License file contains only legal text, no code or threats.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. It downloads the installer from an official upstream HTTPS URL (`update1.buhl-data.com`), extracts it using `7z` and `msiextract`, and installs the resulting files. The only checksum set to `SKIP` is for the main executable, which is acceptable per packaging guidelines (the instruction set explicitly states SKIP is not evidence of malice). There are no obfuscated commands, no unexpected network requests, no exfiltration, and no execution of untrusted code beyond the declared build steps. All operations (file copying, symlink creation, icon conversion) are routine. No security issues found.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no malicious content.</summary>
</security_assessment>

[6/11] Reviewing .nvchecker.toml, REUSE.toml...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no malicious content.
[6/11] Reviewing .nvchecker.toml, REUSE.toml, wiso-steuer-2027.bash...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a configuration file for `nvchecker`, a tool that checks for new upstream versions of software. The file contains a commented-out section that defines a regex-based version check against the vendor&#x27;s official update endpoint (`drm.buhl.de`). The `post_data` contains an escaped XML payload typical of the vendor&#x27;s API. No commands are executed, no data is exfiltrated, and the configuration does not deviate from standard version-checking practices. The file is purely declarative and does not contain any code or instructions that would cause a supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard nvchecker config; no malicious content.</summary>
</security_assessment>

[6/11] Reviewing .nvchecker.toml, REUSE.toml, wiso-steuer-2027.bash, wiso-steuer-2027.desktop...
[7/11] Reviewing REUSE.toml, wiso-steuer-2027.bash, wiso-steuer-2027.desktop...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config; no malicious content.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `REUSE.toml` is a metadata configuration file for the REUSE specification, which standardizes copyright and licensing annotations. It lists file patterns and assigns them a common copyright holder (&quot;Arch Linux contributors&quot;) and an SPDX license identifier (`0BSD`). There is no executable code, no network requests, no obfuscation, and no system operations. The content is purely declarative and follows standard packaging practices. No security concerns are present.
</details>
<evidence></evidence>
<summary>Standard REUSE metadata file, no security issues.</summary>
</security_assessment>

[7/11] Reviewing REUSE.toml, wiso-steuer-2027.bash, wiso-steuer-2027.desktop, wiso-steuer-2027.install...
[8/11] Reviewing wiso-steuer-2027.bash, wiso-steuer-2027.desktop, wiso-steuer-2027.install...
+ Reviewed REUSE.toml. Status: SAFE -- Standard REUSE metadata file, no security issues.
LLM auditresponse for wiso-steuer-2027.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file for a Linux application. It contains only expected fields such as Type, Name, Comment, Exec, Icon, Terminal, StartupWMClass, Categories, and SingleMainWindow. There are no executable commands, no network requests, no obfuscation, no file operations beyond defining metadata. The file does not deviate from normal packaging practices and contains no indicators of malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry, no security issues.</summary>
</security_assessment>

[9/11] Reviewing wiso-steuer-2027.bash, wiso-steuer-2027.install...
+ Reviewed wiso-steuer-2027.desktop. Status: SAFE -- Standard desktop entry, no security issues.
LLM auditresponse for wiso-steuer-2027.bash:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard Wine wrapper for launching the WISO Steuer 2027 Windows application on Linux. It performs expected initialization steps: bootstrapping a Wine prefix, installing corefonts via winetricks (from the official winetricks infrastructure), creating symlinks to the application installation directory, and launching the executable. There is no obfuscated code, no suspicious network requests, no exfiltration of data, and no execution of untrusted content beyond what is standard for Wine/winetricks operation. All file operations are confined to the Wine prefix and the package’s own installed files. No evidence of supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard Wine wrapper, no malicious behavior.</summary>
</security_assessment>

[10/11] Reviewing wiso-steuer-2027.install...
+ Reviewed wiso-steuer-2027.bash. Status: SAFE -- Standard Wine wrapper, no malicious behavior.
LLM auditresponse for wiso-steuer-2027.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.install` file contains only two simple functions (`post_install` and `post_remove`) that print informational messages to stderr via `cat` and a heredoc. There is no code execution, no network activity, no file manipulation, and no obfuscation. The messages are user-facing warnings about running a Windows application under Wine. This is standard packaging practice and does not present any supply-chain risk.
</details>
<evidence></evidence>
<summary>No malicious content; purely informational messages.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed wiso-steuer-2027.install. Status: SAFE -- No malicious content; purely informational messages.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 29,254
  Completion Tokens: 4,014
  Total Tokens: 33,268
  Total Cost: $0.003355
  Execution Time: 28.73 seconds

Final Status: SAFE


No issues found.
