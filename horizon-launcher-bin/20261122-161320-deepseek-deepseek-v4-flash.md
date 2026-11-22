---
package: horizon-launcher-bin
pkgver: 0.2.105
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24238
completion_tokens: 3170
total_tokens: 27408
cost: 0.00275202
execution_time: 18.31
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T16:13:19Z
file_verdicts:
  - file: LICENSE.upstream
    status: safe
    summary: Standard license file, no security issues.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard open-font license text, no security issues.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file, no anomalies.
  - file: PKGBUILD
    status: safe
    summary: Standard binary AUR PKGBUILD, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious code.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon-launcher.sh
    status: safe
    summary: Clean wrapper script, no malicious code.
  - file: horizon.desktop
    status: safe
    summary: Clean desktop entry file, no security issues.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope contains only standard variable definitions (pkgname, pkgver, source, sha256sums, etc.) and a `package()` function. No commands, command substitutions, or function calls are executed at the top level. All code that could potentially be malicious resides inside `package()`, which is not run during `makepkg --printsrcinfo`. The source array references the upstream GitHub releases, and all checksums are pinned (none are `SKIP`). There is no evidence of any dangerous operations in the global scope.
</details>
<evidence></evidence>
<summary>Top-level scope has no dangerous code execution.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope has no dangerous code execution.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `LICENSE.upstream` contains the standard text of the GNU Lesser General Public License version 3. It is a plain text license file with no executable code, no commands, no network requests, and no obfuscation. There is no evidence of malicious or dangerous behavior. It is a typical and expected file in a software package.
</details>
<evidence>
</evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard license file, no security issues.
[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard MIT License text. It contains no executable code, no network requests, no obfuscation, and no system modifications. This is a purely legal declaration with no security implications.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is the SIL Open Font License (Version 1.1) for the Geist font project by Vercel. It contains no executable code, no network requests, no obfuscation, and no system modifications. It is a standard open-source license text. There are no security concerns.
</details>
<evidence>
</evidence>
<summary>Standard open-font license text, no security issues.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing .SRCINFO, PKGBUILD, horizon-launcher.desktop...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard open-font license text, no security issues.
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Linux desktop entry file. It declares an application launcher for "Horizon", a game launcher. It references a single executable `horizon-launcher` and an icon. No arbitrary commands, obfuscation, network requests, or file operations are present. This is a typical packaging file with no security concerns.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no anomalies.</summary>
</security_assessment>

[3/9] Reviewing .SRCINFO, PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
[4/9] Reviewing .SRCINFO, PKGBUILD, horizon-launcher.sh...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file, no anomalies.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary package. All source files are downloaded from the official GitHub releases page using a pinned tag, and each source has a fixed SHA-256 checksum (none are set to SKIP). The `package()` function only installs files into the package directory using `install` commands; there are no network requests, no execution of fetched code, no obfuscation, no encoded commands, and no manipulation of files outside the package&#39;s own scope. The dependencies and optdepends are reasonable for the described application. There is no evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Standard binary AUR PKGBUILD, no malicious content.</summary>
</security_assessment>

[5/9] Reviewing .SRCINFO, horizon-launcher.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary AUR PKGBUILD, no malicious content.
[5/9] Reviewing .SRCINFO, horizon-launcher.sh, horizon.desktop...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a declarative metadata file for the AUR package. It defines version numbers, dependencies, source URLs, and checksums. All source files originate from the project&#39;s official GitHub releases repository (github.com/horizon-rust/horizon) or are local files bundled with the AUR package. Every source has a pinned SHA-256 checksum. No encoded commands, suspicious network destinations, or unexpected system modifications are present. The dependencies and optional dependencies are consistent with a Minecraft launcher/rewritten client. There is no evidence of supply-chain attack or malicious injection.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious code.</summary>
</security_assessment>

[6/9] Reviewing horizon-launcher.sh, horizon.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious code.
[6/9] Reviewing horizon-launcher.sh, horizon.desktop, horizon.svg...
[7/9] Reviewing horizon-launcher.sh, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a straightforward wrapper script for the Horizon Launcher binary. It sets two environment variables to prevent self-updates and to inform the launcher of its system-wide desktop entry path. When called with no arguments, it cleans up any desktop entries created by previous launcher versions that did not use the wrapper. It then executes the actual launcher binary from `/usr/lib/horizon-launcher/horizon-launcher`. There are no network requests, no downloads, no obfuscated commands, no file operations outside the package's own scope, and no execution of untrusted content. The behavior is consistent with standard packaging practices for a launcher that manages desktop entries.
</details>
<evidence>
</evidence>
<summary>Clean wrapper script, no malicious code.</summary>
</security_assessment>

[8/9] Reviewing horizon.desktop...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Clean wrapper script, no malicious code.
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file (`.desktop`) that defines an application launcher for the Horizon game. It specifies the executable as `horizon-launcher play`, sets basic metadata like name, comment, icon, and category. There are no network requests, obfuscated code, system modifications, or any other suspicious operations. The file is entirely declarative and follows normal packaging conventions.
</details>
<evidence></evidence>
<summary>Clean desktop entry file, no security issues.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon.desktop. Status: SAFE -- Clean desktop entry file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,238
  Completion Tokens: 3,170
  Total Tokens: 27,408
  Total Cost: $0.002752
  Execution Time: 18.31 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
