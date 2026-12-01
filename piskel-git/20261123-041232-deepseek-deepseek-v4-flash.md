---
package: piskel-git
pkgver: 0.15.0.r239.8b31df02
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14081
completion_tokens: 1891
total_tokens: 15972
cost: 0.00160767
execution_time: 14.17
files_reviewed: 5
files_skipped: 1
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T04:12:32Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard AUR gitignore; no malicious or suspicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO; no malicious content found.
  - file: icons.tar.gz
    status: skipped
    summary: "Skipping binary file: icons.tar.gz"
  - file: Piskel.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious activity.
  - file: piskel.sh
    status: safe
    summary: Simple launcher script, no security issues.
---

Materializing piskel-git from local mirror...
Materialized piskel-git
Analyzing piskel-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable assignments and function definitions. No command substitutions, backticks, or other executable code exists in the global (top-level) scope. All potentially dangerous operations (e.g., `npm install`, `npm run build`, `rsync`, `git describe`) are confined to the `prepare()`, `build()`, `package()`, and `pkgver()` functions, which are **not executed** during `makepkg --printsrcinfo`. Therefore, sourcing this file for metadata extraction is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; only variable definitions and function bodies.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; only variable definitions and function bodies.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.gitignore` file is a standard AUR package repository gitignore. It ignores all files except the packaging-related files: `PKGBUILD`, `.SRCINFO`, a launcher script, a desktop entry, and an icons archive. There are no commands, network operations, obfuscated content, or references to external hosts. It simply controls which files are tracked by git in the package repository. This is consistent with ordinary AUR packaging practice and contains no malicious behavior.
</details>
<evidence>
</evidence>
<summary>
Standard AUR gitignore; no malicious or suspicious content.
</summary>
</security_assessment>

[0/6] Reviewing .SRCINFO, .gitignore, PKGBUILD, Piskel.desktop...
[1/6] Reviewing .SRCINFO, PKGBUILD, Piskel.desktop...
+ Reviewed .gitignore. Status: SAFE -- Standard AUR gitignore; no malicious or suspicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard AUR .SRCINFO metadata file. It declares the package source from the official piskelapp/piskel GitHub repository, along with supplementary files (icons, launcher script, desktop entry). All checksums are provided (SHA-256) except for the VCS source (git), where `SKIP` is normal. There is no obfuscated code, no dangerous commands, and no unexpected network destinations or file operations. The content is purely declarative and follows standard AUR packaging practices.
</details>
<evidence>
</evidence>
<summary>Standard .SRCINFO; no malicious content found.</summary>
</security_assessment>

[2/6] Reviewing PKGBUILD, Piskel.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO; no malicious content found.
[2/6] Reviewing PKGBUILD, Piskel.desktop, icons.tar.gz...
[2/6] Reviewing PKGBUILD, Piskel.desktop, icons.tar.gz, piskel.sh...
[3/6] Reviewing PKGBUILD, Piskel.desktop, piskel.sh...
! Reviewed icons.tar.gz. Status: SKIPPED -- Skipping binary file: icons.tar.gz
LLM auditresponse for Piskel.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard .desktop entry file used to register the Piskel application in the system menu. It contains only metadata such as name, comment, icon, and execution command (`Exec=piskel`). No malicious instructions, network requests, obfuscated code, or dangerous commands are present. The `&amp;` in the Comment field is properly escaped HTML entity for an ampersand, which is correct for desktop entry files. This file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[4/6] Reviewing PKGBUILD, piskel.sh...
+ Reviewed Piskel.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a VCS (git) package. The source array clones the upstream repository from the project's official GitHub URL (branch=master is normal for -git packages) and includes a pre-packaged icons tarball, a launcher script, and a desktop file — all with sha256sums (except the VCS source, which is SKIP as required). The prepare() function runs `npm install` with a local cache directory, and build() runs `npm run build`, both typical for JavaScript projects. The package() function installs files using rsync and install commands to standard system paths. There is no evidence of malicious behavior such as obfuscated code, network requests to unexpected hosts, exfiltration of data, or execution of untrusted content. The file is consistent with the stated purpose of packaging a bleeding-edge version of the Piskel sprite editor.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no malicious activity.</summary>
</security_assessment>

[5/6] Reviewing piskel.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious activity.
LLM auditresponse for piskel.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script simply launches the Piskel application using the `nw` (Node-WebKit/NW.js) runtime. It contains no obfuscation, network requests, file manipulation, or any dangerous commands. This is a standard packaging launcher script with no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Simple launcher script, no security issues.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed piskel.sh. Status: SAFE -- Simple launcher script, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: icons.tar.gz)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,081
  Completion Tokens: 1,891
  Total Tokens: 15,972
  Total Cost: $0.001608
  Execution Time: 14.17 seconds

Final Status: SAFE


No issues found.


Audit Skips:

icons.tar.gz: [SKIPPED] Skipping binary file: icons.tar.gz
