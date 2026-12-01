---
package: microsoft-edge-stable-bin
pkgver: 158.0.4370.33
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 17511
completion_tokens: 2692
total_tokens: 20203
cost: 0.00206055
execution_time: 18.9
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T08:04:18Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard gitignore file, no security issues.
  - file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
    status: skipped
    summary: "Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf"
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no executable or malicious content.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for upstream version detection.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious behavior.
  - file: microsoft-edge-stable.sh
    status: safe
    summary: Standard browser launch wrapper; no security issues.
  - file: microsoft-edge-stable.install
    status: safe
    summary: No malicious code; prints notes only.
---

Materializing microsoft-edge-stable-bin from local mirror...
Materialized microsoft-edge-stable-bin
Analyzing microsoft-edge-stable-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope consists only of comments, variable definitions, and array assignments. No command substitutions (`$()` or backticks), function calls, or other executable statements are present. The `package()` function is defined but will not be executed by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD presents no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No dangerous global-scope code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous global-scope code found.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .gitignore...
[0/7] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
Standard `.gitignore` file listing common build artifacts (logs, compressed archives, and other package format outputs). No executable code, network requests, or system modifications present. Poses no security risk.
</details>
<evidence></evidence>
<summary>Standard gitignore file, no security issues.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, .nvchecker.toml...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore file, no security issues.
[1/7] Reviewing .SRCINFO, .nvchecker.toml, Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf...
[2/7] Reviewing .SRCINFO, .nvchecker.toml...
! Reviewed Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf. Status: SKIPPED -- Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
[2/7] Reviewing .SRCINFO, .nvchecker.toml, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata descriptor for an AUR package. It declares the package name, version, dependencies, sources, and checksums. All sources point to the official Microsoft package repository (packages.microsoft.com) and local auxiliary files (a shell script and a license PDF). The checksums are explicitly provided (none are SKIP). There is no executable code, no obfuscation, no suspicious network requests, and no deviation from standard packaging practices. The file is purely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard metadata file, no executable or malicious content.</summary>
</security_assessment>

[3/7] Reviewing .nvchecker.toml, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no executable or malicious content.
[3/7] Reviewing .nvchecker.toml, PKGBUILD, microsoft-edge-stable.install...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration for nvchecker, a tool that checks for new upstream versions of software. It defines a regex-based version check against the official Microsoft Edge repository (`packages.microsoft.com`). No commands, obfuscation, or unexpected network destinations are present. The URL points to the legitimate upstream source, and the regex pattern is standard for extracting version numbers from Debian package metadata. There is no evidence of malicious code or supply chain attack.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for upstream version detection.</summary>
</security_assessment>

[3/7] Reviewing .nvchecker.toml, PKGBUILD, microsoft-edge-stable.install, microsoft-edge-stable.sh...
[4/7] Reviewing PKGBUILD, microsoft-edge-stable.install, microsoft-edge-stable.sh...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for upstream version detection.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for `microsoft-edge-stable-bin` follows standard Arch Linux packaging practices. The source is fetched from Microsoft&#39;s official repository (`packages.microsoft.com`) with pinned SHA256 checksums. The `package()` function extracts a trusted `.deb` archive, sets the suid bit on the sandbox binary (expected for Chromium-based browsers), generates icons using ImageMagick, and installs a launcher script and license file. There are no suspicious network requests, obfuscated code, or unexpected system modifications. All operations serve the stated purpose of packaging Microsoft Edge. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious behavior.</summary>
</security_assessment>

[5/7] Reviewing microsoft-edge-stable.install, microsoft-edge-stable.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious behavior.
LLM auditresponse for microsoft-edge-stable.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard wrapper script for launching Microsoft Edge Stable on Linux. It reads optional user flags from a configuration file in `$XDG_CONFIG_HOME` and passes them to the browser binary at `/opt/microsoft/msedge/microsoft-edge`. There are no suspicious network requests, obfuscated commands, file exfiltration, or backdoors. The use of `cat` to read a config file and `exec` to launch the browser is normal packaging practice. No evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard browser launch wrapper; no security issues.</summary>
</security_assessment>

[6/7] Reviewing microsoft-edge-stable.install...
+ Reviewed microsoft-edge-stable.sh. Status: SAFE -- Standard browser launch wrapper; no security issues.
LLM auditresponse for microsoft-edge-stable.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Arch Linux package install script (`.install` file) that only defines colored output helpers and post-install/upgrade hooks. The `post_install` and `post_upgrade` functions merely print informational messages to the terminal suggesting where to place custom flags and noting the launcher name. There are no network requests, no file modifications, no obfuscated code, and no execution of external commands beyond `printf` and `tput`. The behavior is consistent with legitimate packaging practices and poses no security threat.
</details>
<evidence></evidence>
<summary>No malicious code; prints notes only.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed microsoft-edge-stable.install. Status: SAFE -- No malicious code; prints notes only.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 17,511
  Completion Tokens: 2,692
  Total Tokens: 20,203
  Total Cost: $0.002061
  Execution Time: 18.90 seconds

Final Status: SAFE


No issues found.


Audit Skips:

Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf: [SKIPPED] Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
