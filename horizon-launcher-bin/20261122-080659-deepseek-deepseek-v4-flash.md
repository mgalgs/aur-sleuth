---
package: horizon-launcher-bin
pkgver: 0.2.102
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24248
completion_tokens: 3103
total_tokens: 27351
cost: 0.00274086
execution_time: 28.61
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T08:06:59Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE.upstream
    status: safe
    summary: Standard LGPL-3.0 license text, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no issues.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard open-source license text, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious behavior.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
  - file: horizon-launcher.sh
    status: safe
    summary: Standard wrapper script, no malicious behavior.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#39;s global scope contains only standard variable declarations (<code>pkgname</code>, <code>pkgver</code>, <code>source</code>, <code>sha256sums</code>, etc.) and no command substitutions, function calls, or other executable constructs. The <code>package()</code> function is not executed during <code>makepkg --printsrcinfo</code>. There is no evidence of any code that would execute during sourcing, so the command is safe to run.
</details>
<evidence></evidence>
<summary>Global scope is purely declarative; no executable code.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Global scope is purely declarative; no executable code.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE.upstream...
[0/9] Reviewing .SRCINFO, LICENSE.upstream, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard MIT License text. It contains no executable code, no instructions, no network requests, no file operations, and no obfuscated content. It is a purely informational license file with no security implications.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, LICENSE.upstream, LICENSE, OFL-Geist.txt...
[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a copy of the GNU Lesser General Public License version 3. It contains no executable code, network requests, obfuscation, or any other potentially malicious operations. It is a standard open-source license text distributed with many software packages. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard LGPL-3.0 license text, no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard LGPL-3.0 license text, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file contains standard metadata for the `horizon-launcher-bin` AUR package. All source URLs point to the project's official GitHub releases (https://github.com/horizon-rust/horizon/releases/download/...). Every source file has a valid SHA256 checksum (none are set to SKIP). Dependencies and options are typical for a binary launcher package. No obfuscated code, unexpected network destinations, or dangerous commands are present. This file is purely declarative and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata; no issues.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no issues.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a plain text copy of the SIL Open Font License (OFL) version 1.1, attributed to the Geist Font Project. It contains no executable code, no network requests, no obfuscated commands, and no system manipulation instructions. It is a standard open-source license file and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard open-source license text, no security issues.</summary>
</security_assessment>

[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard open-source license text, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for a binary AUR package. It downloads a prebuilt tarball from the official GitHub releases of the project (`horizon-rust/horizon`) with a pinned tag and checksum. No suspicious commands (curl, wget, eval, base64) are present. The `package()` function only installs files into `$pkgdir`. All sources are verified with SHA256 sums, and there is no unexpected network activity or system modification.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD with no malicious behavior.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious behavior.
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file. It defines an application launcher for the Horizon game launcher. The file contains only metadata fields (Type, Name, GenericName, Comment, Exec, TryExec, Icon, Terminal, Categories, StartupWMClass). There are no network requests, file manipulations, obfuscated code, or any commands beyond specifying which executable to run. The content is exactly what is expected for a .desktop file in an AUR package. No security issues are present.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing horizon-launcher.sh, horizon.desktop, horizon.svg...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
[7/9] Reviewing horizon-launcher.sh, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file (`horizon.desktop`) for the Horizon game launcher. It declares the application type, name, comment, icon, categories, and an `Exec` command (`horizon-launcher play`). There is no embedded code, obfuscation, network requests, or system modifications beyond what is expected for a desktop shortcut. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[8/9] Reviewing horizon-launcher.sh...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `horizon-launcher.sh` is a simple wrapper script that sets environment variables to disable self-updates and specify the desktop exec path, then delegates to the actual launcher binary. It performs a cleanup of old desktop entries with a no-argument invocation, which is a routine housekeeping step expected from an application wrapper. There are no network requests, obfuscated code, file exfiltration, or any other signs of malicious behavior. The script is consistent with standard packaging practices and does not introduce any security threats.
</details>
<evidence>
</evidence>
<summary>Standard wrapper script, no malicious behavior.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Standard wrapper script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,248
  Completion Tokens: 3,103
  Total Tokens: 27,351
  Total Cost: $0.002741
  Execution Time: 28.61 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
