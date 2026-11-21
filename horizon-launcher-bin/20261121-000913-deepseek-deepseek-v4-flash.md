---
package: horizon-launcher-bin
pkgver: 0.2.92
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24716
completion_tokens: 4275
total_tokens: 28991
cost: 0.00299394
execution_time: 24.63
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T00:09:13Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard MIT license file, no security concerns.
  - file: LICENSE.upstream
    status: safe
    summary: License file with no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Pure metadata file; official source and checksums; no malicious code found.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard font license file; no issues.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard .desktop file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard binary-release PKGBUILD with pinned checksums.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
  - file: horizon-launcher.sh
    status: safe
    summary: Clean wrapper script with no suspicious behavior.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable assignments (pkgname, epoch, pkgver, etc.) and a function definition for `package()`. There are no top-level command substitutions, backticks, `eval`, or other code execution constructs that would run during `makepkg --printsrcinfo`. The source array uses normal variable interpolation, and the checksums are all pinned. No malicious activity is possible in the global scope.
</details>
<evidence></evidence>
<summary>No dangerous top-level code present.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code present.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard MIT License template. It contains no executable code, no network requests, no file operations, or any other potentially malicious content. It is purely a documentation file providing the software license terms.
</details>
<evidence></evidence>
<summary>Standard MIT license file, no security concerns.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream, OFL-Geist.txt...
[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt...
+ Reviewed LICENSE. Status: SAFE -- Standard MIT license file, no security concerns.
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a verbatim copy of the GNU Lesser General Public License version 3. It contains no executable code, network requests, file operations, or any other potentially dangerous content. It serves solely to document the licensing terms of the upstream package and presents no security concerns.
</details>
<evidence>
</evidence>
<summary>License file with no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD...
+ Reviewed LICENSE.upstream. Status: SAFE -- License file with no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a `.SRCINFO` metadata file for the AUR package `horizon-launcher-bin`. It contains only package metadata: description, version, dependencies, source URLs, and SHA-256 checksums. There is no executable code, no shell commands, no network requests beyond the declared upstream GitHub release URL, and no obfuscated content.

The source tarball is fetched from the project's own official GitHub releases page (`github.com/horizon-rust/horizon`), and every source file has a specific SHA-256 checksum rather than `SKIP`. The dependencies and optdepends are consistent with a Rust-based Minecraft launcher requiring Vulkan, Wayland/X11 libraries, and Java-related tooling. No behavior in this file deviates from standard AUR packaging practice.
</details>
<evidence>
</evidence>
<summary>
Pure metadata file; official source and checksums; no malicious code found.
</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Pure metadata file; official source and checksums; no malicious code found.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>This file is a standard SIL Open Font License (OFL-1.1) text document for the Geist font by Vercel. It contains no executable code, network operations, obfuscation, or system modifications. It is an ordinary license file, presenting no security concerns.</details>
<evidence></evidence>
<summary>Standard font license file; no issues.</summary>
</security_assessment>

[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard font license file; no issues.
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.desktop` launcher specification. It defines metadata (name, icon, category) and an `Exec` line that runs a simple executable `horizon-launcher`. There is no obfuscation, no network requests, no embedded commands, and no dangerous operations. The content is exactly what is expected for a desktop entry file in an Arch package and does not exhibit any malicious or suspicious behavior.
</details>
<evidence></evidence>
<summary>Standard .desktop file, no security issues.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard .desktop file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD for `horizon-launcher-bin` is a straightforward binary-release package. It downloads a prebuilt tarball from the project's own GitHub releases using a pinned tag and includes explicit SHA-256 checksums for all source files. No `prepare()` or `build()` steps are defined; the only action is installing the extracted binaries, wrapper script, desktop entries, icons, and license files into standard system paths. There are no network requests, no use of dangerous commands (eval, curl, wget, base64), no obfuscation, and no operations that modify files outside the package's intended installation directories. The package does not contain any code that could exfiltrate data, execute attacker-controlled code, or behave as a backdoor.
</details>
<evidence>
</evidence>
<summary>Standard binary-release PKGBUILD with pinned checksums.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing horizon-launcher.sh, horizon.desktop, horizon.svg...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary-release PKGBUILD with pinned checksums.
[7/9] Reviewing horizon-launcher.sh, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file for the Horizon game launcher. It defines an application shortcut with the expected `Exec=horizon-launcher play` command. There are no signs of malicious code, obfuscation, network requests, or unusual operations. The `NoDisplay=true` flag is typical for launchers that run in the background. No security issues detected.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[8/9] Reviewing horizon-launcher.sh...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard wrapper script for the `horizon-launcher` binary. It sets environment variables to disable self-update and specify the correct desktop-exec path, then runs the launcher. The only non-trivial action is a cleanup of old desktop entries (run when no arguments are given), which is a legitimate maintenance step. There are no network requests, no downloads, no obfuscated code, no file system operations outside of executing the packaged binary, and no deviations from normal packaging practices.
</details>
<evidence></evidence>
<summary>Clean wrapper script with no suspicious behavior.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Clean wrapper script with no suspicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,716
  Completion Tokens: 4,275
  Total Tokens: 28,991
  Total Cost: $0.002994
  Execution Time: 24.63 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
