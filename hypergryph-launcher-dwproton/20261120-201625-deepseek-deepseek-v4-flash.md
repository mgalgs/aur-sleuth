---
package: hypergryph-launcher-dwproton
pkgver: 1.6.0.1601
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 21258
completion_tokens: 4816
total_tokens: 26074
cost: 0.00278010
execution_time: 43.5
files_reviewed: 7
files_skipped: 0
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T20:16:25Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: License file with no executable or dangerous content.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore for AUR packaging; no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata; no security issues.
  - file: README.md
    status: safe
    summary: Documentation only; no security issues found.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious content.
  - file: hypergryph-launcher-dwproton.desktop
    status: safe
    summary: Standard desktop entry file with no security concerns.
  - file: hypergryph-launcher-dwproton
    status: safe
    summary: Legitimate wrapper for official launcher download and Proton execution.
---

Materializing hypergryph-launcher-dwproton from local mirror...
Materialized hypergryph-launcher-dwproton
Analyzing hypergryph-launcher-dwproton AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>The global scope of this PKGBUILD consists solely of standard variable assignments (`pkgname`, `pkgver`, `depends`, `source`, `sha256sums`, etc.) and a function definition (`package()`). No command substitutions, arithmetic evaluations, or dangerous commands (such as `curl`, `wget`, `eval`, or `bash`) exist in the top-level scope that would execute during `makepkg --printsrcinfo`. The `package()` function body is not executed during this metadata parsing phase. Therefore, sourcing this file to print its metadata poses no immediate security risk.</details>
<evidence></evidence>
<summary>No malicious code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in global scope.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .gitignore...
[0/7] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard license file (Zero-Clause BSD). It contains only legal text and no executable code, network requests, or any operations that could be harmful. There is nothing suspicious or malicious in this content.
</details>
<evidence></evidence>
<summary>License file with no executable or dangerous content.</summary>
</security_assessment>

[0/7] Reviewing .SRCINFO, .gitignore, LICENSE, PKGBUILD...
[1/7] Reviewing .SRCINFO, .gitignore, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- License file with no executable or dangerous content.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` used in AUR packaging to exclude build artifacts (`/src/`, `/pkg/`, compiled packages, and `__pycache__`). It contains no executable code, network requests, or obfuscation. There is no evidence of malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard .gitignore for AUR packaging; no security issues.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, .gitignore, PKGBUILD, README.md...
[2/7] Reviewing .SRCINFO, PKGBUILD, README.md...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore for AUR packaging; no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a .SRCINFO metadata file for an AUR package. It contains only declarative fields: package name, description, version, architecture, license, dependencies, source file names, and SHA-256 checksums. There is no executable code, no network requests (the sources are local files referenced by name), no obfuscated or encoded commands, and no operations that could modify the system or exfiltrate data. The file is typical for AUR packaging and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata; no security issues.</summary>
</security_assessment>

[2/7] Reviewing .SRCINFO, PKGBUILD, README.md, hypergryph-launcher-dwproton...
[3/7] Reviewing PKGBUILD, README.md, hypergryph-launcher-dwproton...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata; no security issues.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a Markdown README describing the package, its installation, usage, and legal notes. It contains no executable code, no network requests, no file operations, and no system modifications. The content is purely informational and follows standard AUR documentation practices. No evidence of malicious behavior, obfuscation, or supply-chain attack was found.
</details>
<evidence>
</evidence>
<summary>Documentation only; no security issues found.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, README.md, hypergryph-launcher-dwproton, hypergryph-launcher-dwproton.desktop...
[4/7] Reviewing PKGBUILD, hypergryph-launcher-dwproton, hypergryph-launcher-dwproton.desktop...
+ Reviewed README.md. Status: SAFE -- Documentation only; no security issues found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard, minimal packaging script. It installs a helper script (`hypergryph-launcher-dwproton`), a desktop file, and a license into the package directory. No network requests are made during build or package phases. All source files are local with pinned checksums. There are no obfuscated commands, eval, base64, or any dangerous operations. The dependencies (`bash`, `coreutils`, `curl`, `dwproton-bin`) are expected for the stated purpose of integrating DWProton with the Hypergryph launcher. No evidence of malicious or supply-chain attack behavior is present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious content.</summary>
</security_assessment>

[5/7] Reviewing hypergryph-launcher-dwproton, hypergryph-launcher-dwproton.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious content.
LLM auditresponse for hypergryph-launcher-dwproton.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file for a Linux application launcher. It contains only metadata (name, comment, icon, categories) and points to the executable `hypergryph-launcher-dwproton` via the `Exec` key. There are no commands, network requests, file operations, or any form of code execution. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard desktop entry file with no security concerns.</summary>
</security_assessment>

[6/7] Reviewing hypergryph-launcher-dwproton...
+ Reviewed hypergryph-launcher-dwproton.desktop. Status: SAFE -- Standard desktop entry file with no security concerns.
LLM auditresponse for hypergryph-launcher-dwproton:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a wrapper to download and run the official Hypergryph Launcher (for Arknights) using DWProton. It performs a single HTTPS download from the project's own domain (launcher.hypergryph.com) with a pinned SHA256 checksum, verifying integrity before execution. All file operations are confined to user-level directories (XDG_DATA_HOME, XDG_CACHE_HOME). The script refuses to run as root, uses temporary files with cleanup, and sets standard Proton environment variables. There is no obfuscated code, no unexpected network destinations, no exfiltration, no backdoor, and no tampering with system files. The behavior is consistent with a legitimate AUR package for running a Windows game launcher in an isolated Proton prefix.
</details>
<evidence></evidence>
<summary>Legitimate wrapper for official launcher download and Proton execution.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed hypergryph-launcher-dwproton. Status: SAFE -- Legitimate wrapper for official launcher download and Proton execution.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 21,258
  Completion Tokens: 4,816
  Total Tokens: 26,074
  Total Cost: $0.002780
  Execution Time: 43.50 seconds

Final Status: SAFE


No issues found.
