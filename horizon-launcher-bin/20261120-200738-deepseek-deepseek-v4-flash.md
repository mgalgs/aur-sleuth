---
package: horizon-launcher-bin
pkgver: 0.2.91
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24710
completion_tokens: 5790
total_tokens: 30500
cost: 0.00326610
execution_time: 31.36
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T20:07:38Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard MIT license file, no issues.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard font license file, no security issues.
  - file: LICENSE.upstream
    status: safe
    summary: Standard LGPL-3.0 license text, no security risk.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no malicious behavior found.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no executable code.
  - file: horizon.desktop
    status: safe
    summary: Standard desktop entry file with no security issues.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon-launcher.sh
    status: safe
    summary: Standard wrapper script, no security issues.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains standard variable and array definitions at the top level. No command substitutions, backtick executions, `eval`, `curl`, `wget`, or any other potentially dangerous shell constructs appear in the global scope. The `package()` function is present but will not be executed during `makepkg --printsrcinfo`. Therefore sourcing this PKGBUILD poses no immediate risk.
</details>
<evidence></evidence>
<summary>No malicious global code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious global code; safe to source.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE.upstream...
[0/9] Reviewing .SRCINFO, LICENSE.upstream, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file contains only the text of the MIT License, a standard open-source license. No code, commands, or other executable content is present. There is no evidence of any suspicious, obfuscated, or malicious behavior. This is a conventional packaging file with no security implications.</details>
<evidence></evidence>
<summary>Standard MIT license file, no issues.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, LICENSE.upstream, LICENSE, OFL-Geist.txt...
[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt...
+ Reviewed LICENSE. Status: SAFE -- Standard MIT license file, no issues.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard SIL Open Font License (OFL) text for the Geist font project. It contains no executable code, network requests, obfuscation, or any form of malicious content. It is a purely informational license file distributed with the font package. No security concerns are present.
</details>
<evidence></evidence>
<summary>Standard font license file, no security issues.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing .SRCINFO, LICENSE.upstream, PKGBUILD...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard font license file, no security issues.
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a verbatim copy of the GNU Lesser General Public License (LGPL) version 3. It is a standard legal document that accompanies LGPL-licensed software packages. The file contains no executable code, no obfuscated data, no network requests, and no instructions for system modification. It is exactly what it purports to be: a license file distributed with the upstream source. There are no security concerns.
</details>
<evidence></evidence>
<summary>Standard LGPL-3.0 license text, no security risk.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, LICENSE.upstream, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing .SRCINFO, PKGBUILD, horizon-launcher.desktop...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard LGPL-3.0 license text, no security risk.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard AUR packaging file for a prebuilt binary release of Horizon (a Rust-based Minecraft launcher). It downloads the official upstream tarball from the project's GitHub Releases page using a pinned version tag, verifies it with explicit SHA-256 checksums, and installs the binary, wrapper script, desktop entries, icon, and license files to standard system directories. No network downloads occur at build or package time beyond the declared source tarball. No obfuscated code, dangerous commands (eval, base64, curl pipes), backdoors, or exfiltration mechanisms are present. The use of checksums (all non-SKIP) ensures integrity of the fetched artifact. All operations are routine packaging tasks consistent with the application's stated purpose.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no malicious behavior found.</summary>
</security_assessment>

[4/9] Reviewing .SRCINFO, horizon-launcher.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no malicious behavior found.
[4/9] Reviewing .SRCINFO, horizon-launcher.desktop, horizon-launcher.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file for `horizon-launcher-bin` is a standard package metadata descriptor used by AUR helpers. It contains purely declarative information: package name, version, license, dependencies, source URLs, and SHA256 checksums. All source URLs point to the project's own official GitHub releases page. The file contains no executable code, no scripts, no obfuscated content, and no commands (such as `eval`, `curl`, `wget`, or `base64`). Its structure and content conform to standard AUR packaging practices and pose no security threat.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file, no executable code.</summary>
</security_assessment>

[4/9] Reviewing .SRCINFO, horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no executable code.
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file for the Horizon game launcher application. It defines the application name, icon, and execution command (`horizon-launcher play`). No network requests, obfuscation, dangerous commands, or unexpected operations are present. The file simply configures the system to recognize the application in desktop environments. There is no evidence of tampering or malicious intent.</details>
<evidence></evidence>
<summary>Standard desktop entry file with no security issues.</summary>
</security_assessment>

[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.svg...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop entry file with no security issues.
[7/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward wrapper for the Horizon Launcher binary. It sets environment variables to prevent self-update and to ensure desktop entries point to the system binary, then optionally cleans up old desktop entries and execs the launcher with any provided arguments. There are no network requests, obfuscated code, dangerous commands, or deviations from standard packaging practices. All operations are confined to the package&#x27;s own installation paths and are consistent with the stated purpose of managing launcher integration.
</details>
<evidence>
</evidence>
<summary>Standard wrapper script, no security issues.</summary>
</security_assessment>

[8/9] Reviewing horizon-launcher.desktop...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Standard wrapper script, no security issues.
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file used to register an application in the desktop environment. It contains only metadata fields (Name, Comment, Exec, Icon, etc.) and references `horizon-launcher` as the executable to run. There is no embedded code, no network operations, no obfuscation, and no system modifications. The file simply defines a launcher entry for the packaged application and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,710
  Completion Tokens: 5,790
  Total Tokens: 30,500
  Total Cost: $0.003266
  Execution Time: 31.36 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
