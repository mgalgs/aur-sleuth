---
package: ffxiv-teamcraft
pkgver: 11.4.34
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15647
completion_tokens: 2353
total_tokens: 18000
cost: 0.00183177
execution_time: 30.31
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T04:05:44Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file, no security concerns.
  - file: FFXIV-Teamcraft.desktop
    status: safe
    summary: Standard desktop entry file, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no threats.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious content.
  - file: ffxiv-teamcraft
    status: safe
    summary: Standard launcher script, no malicious behavior.
  - file: ffxiv-teamcraft.install
    status: safe
    summary: Standard post-install, no malicious content.
---

Materializing ffxiv-teamcraft from local mirror...
Materialized ffxiv-teamcraft
Analyzing ffxiv-teamcraft AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable definitions (pkgname, pkgver, source, sha1sums, install, options) and a function definition for package(). No commands are executed at top-level scope. Sourcing this file for `makepkg --printsrcinfo` will not run any code that could exfiltrate data, download payloads, or modify the system. The source array points to the project's own GitHub releases, and checksums are provided (not SKIP). No obfuscation or suspicious patterns are present at global scope.</details>
<evidence></evidence>
<summary>No dangerous top-level code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; safe to source.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, FFXIV-Teamcraft.desktop...
[0/6] Reviewing .SRCINFO, FFXIV-Teamcraft.desktop, .gitignore...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` file that ignores AppImage files matching the pattern `FFXIV-Teamcraft*.AppImage`. This is a normal practice for repositories that may contain or generate such files. There is no malicious content, no commands, no obfuscation, and no deviation from expected behavior.
</details>
<evidence>
</evidence>
<summary>Standard .gitignore file, no security concerns.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, FFXIV-Teamcraft.desktop...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file, no security concerns.
[1/6] Reviewing .SRCINFO, FFXIV-Teamcraft.desktop, PKGBUILD...
LLM auditresponse for FFXIV-Teamcraft.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Linux desktop entry file (`.desktop`). It defines an application launcher for FFXIV Teamcraft. The `Exec` line points to `/usr/bin/ffxiv-teamcraft`, which is the expected installed binary path. There are no network requests, obfuscated code, file operations, or any commands that deviate from normal packaging practices. The file is purely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security concerns.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, FFXIV-Teamcraft.desktop, PKGBUILD, ffxiv-teamcraft...
[2/6] Reviewing .SRCINFO, PKGBUILD, ffxiv-teamcraft...
+ Reviewed FFXIV-Teamcraft.desktop. Status: SAFE -- Standard desktop entry file, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file defines metadata for the `ffxiv-teamcraft` AUR package. All sources are downloaded from the official GitHub releases of the project, with pinned version `v11.4.34` and SHA1 checksums provided (not skipped). There are no encoded commands, unexpected network requests, or system modifications. The file contains only package metadata and does not execute any code. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no threats.</summary>
</security_assessment>

[2/6] Reviewing .SRCINFO, PKGBUILD, ffxiv-teamcraft, ffxiv-teamcraft.install...
[3/6] Reviewing PKGBUILD, ffxiv-teamcraft, ffxiv-teamcraft.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no threats.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for distributing an AppImage-based application. The source is fetched directly from the official GitHub releases page of the project (ffxiv-teamcraft/ffxiv-teamcraft). The checksums are pinned (SHA1), providing integrity verification for the downloaded files. The package() function only installs files into the package directory without any unusual operations. There is no obfuscated code, no unexpected network requests, no execution of untrusted scripts, and no exfiltration of data. The install script (`ffxiv-teamcraft.install`) is referenced but not provided; however, even if it contained post-install operations, those would be standard for the application. The file is safe.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious content.</summary>
</security_assessment>

[4/6] Reviewing ffxiv-teamcraft, ffxiv-teamcraft.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious content.
LLM auditresponse for ffxiv-teamcraft:
<security_assessment>
<decision>SAFE</decision>
<details>
This launcher script is benign and follows standard packaging practices. It checks whether the FFXIV-Teamcraft AppImage exists under `/opt/ffxiv-teamcraft/` and lacks the executable flag, then sets it with `chmod +x` if the user has permission (via group ACLs). Finally, it launches the AppImage with `exec`. There are no network requests, obfuscation, data exfiltration, or unexpected system modifications. The file serves only to ensure the AppImage is runnable and then execute it.
</details>
<evidence></evidence>
<summary>Standard launcher script, no malicious behavior.</summary>
</security_assessment>

[5/6] Reviewing ffxiv-teamcraft.install...
+ Reviewed ffxiv-teamcraft. Status: SAFE -- Standard launcher script, no malicious behavior.
LLM auditresponse for ffxiv-teamcraft.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard AUR package install script that creates a dedicated system user and group for the application, sets ownership and permissions on the installation directory (`/opt/ffxiv-teamcraft`), and prints post-install instructions to the user. The commands used (`groupadd`, `useradd`, `chown`, `setfacl`) are normal system administration operations and are appropriate for setting up an application that needs a service account. There are no external network requests, obfuscated code, data exfiltration, backdoors, or any other indicators of malicious supply-chain injection. The script only operates on the package's own installation path and does not touch unrelated system files or user data.
</details>
<evidence>
</evidence>
<summary>Standard post-install, no malicious content.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed ffxiv-teamcraft.install. Status: SAFE -- Standard post-install, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,647
  Completion Tokens: 2,353
  Total Tokens: 18,000
  Total Cost: $0.001832
  Execution Time: 30.31 seconds

Final Status: SAFE


No issues found.
