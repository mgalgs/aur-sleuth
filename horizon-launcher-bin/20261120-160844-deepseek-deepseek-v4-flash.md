---
package: horizon-launcher-bin
pkgver: 0.2.89
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24560
completion_tokens: 3879
total_tokens: 28439
cost: 0.00290862
execution_time: 21.9
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T16:08:44Z
file_verdicts:
  - file: LICENSE.upstream
    status: safe
    summary: Standard license file, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Metadata only; no code, all hashes pinned, safe.
  - file: LICENSE
    status: safe
    summary: Standard MIT license, no security concerns.
  - file: OFL-Geist.txt
    status: safe
    summary: License text file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with no malicious content.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file, no security concerns.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon-launcher.sh
    status: safe
    summary: Standard wrapper script, no malicious indicators.
  - file: horizon.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope consists only of variable and array assignments (pkgname, pkgver, source, sha256sums, etc.) and a function definition for package(). There are no command substitutions, evals, or any executable statements outside of the package() function. Running `makepkg --printsrcinfo` simply sources this file, which performs no downloads, exfiltration, or other dangerous actions.
</details>
<evidence></evidence>
<summary>No dangerous code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous code in global scope.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a verbatim copy of the GNU Lesser General Public License version 3. It contains no executable code, no network requests, no file operations, and no system modifications. It is a standard open-source license file, which is a routine part of any software distribution and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard license file, no security concerns.
[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is an AUR `.SRCINFO` metadata descriptor for the `horizon-launcher-bin` package. It contains no executable code, shell commands, or logic of any kind. All entries are static declarative fields: package metadata, dependency listings, source URLs, and SHA‑256 checksums.

The single external source is a tarball fetched from the project&#39;s official GitHub releases page (`https://github.com/horizon-rust/horizon/releases/...`), which is normal and expected. All eight source entries have explicit, non‑`SKIP` SHA‑256 checksums listed, ensuring integrity of the downloaded files. No obfuscation, encoded data, or references to unrelated hosts are present.

There is no evidence of supply‑chain injection, data exfiltration, backdoors, or any deviation from standard AUR packaging practices. The file is purely descriptive and poses no security risk.
</details>
<evidence></evidence>
<summary>Metadata only; no code, all hashes pinned, safe.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing LICENSE, OFL-Geist.txt, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only; no code, all hashes pinned, safe.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard MIT License text, containing only copyright and permission terms. There is no executable code, no network operations, no file manipulation, and no obfuscation. It serves solely as a legal declaration and presents no security concerns. The presence of HTML entities (e.g., &amp;quot;) is a common artifact of recopying and does not alter the analysis.
</details>
<evidence></evidence>
<summary>Standard MIT license, no security concerns.</summary>
</security_assessment>

[2/9] Reviewing LICENSE, OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
+ Reviewed LICENSE. Status: SAFE -- Standard MIT license, no security concerns.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a license text file (SIL Open Font License Version 1.1) for the Geist font by Vercel. It contains no executable code, no network requests, no obfuscated commands, no file operations, and no system modifications. It is a standard open-source license document distributed with font software. There are no security concerns whatsoever.
</details>
<evidence>
</evidence>
<summary>License text file, no security issues.</summary>
</security_assessment>

[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
+ Reviewed OFL-Geist.txt. Status: SAFE -- License text file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a well-formed Arch Linux package recipe for the `horizon-launcher-bin` application. It downloads a pre-compiled binary tarball from the official GitHub releases page over HTTPS, with all source files pinned to explicit SHA-256 checksums (no `SKIP`). The `package()` function installs the launcher binary, a wrapper script, desktop entries, application icons, and license files into standard directories using only `install` commands. There are no dangerous commands (no `eval`, `curl|bash`, `base64` obfuscation), no unexpected network requests beyond the declared upstream source, and no data exfiltration or system tampering. All dependencies are typical for a game launcher (Vulkan, Wayland, X11, GLibc, etc.). The file shows no evidence of a supply-chain attack and follows standard packaging practices.
</details>
<evidence></evidence>
<summary>Clean PKGBUILD with no malicious content.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with no malicious content.
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file for the horizon-launcher application. It contains only metadata fields (Name, GenericName, Comment, Exec, TryExec, Icon, Terminal, Categories, StartupWMClass) that define how the launcher appears in the system menu and what command it executes. The `Exec=horizon-launcher` simply runs the package's own binary. There are no network requests, obfuscated code, dangerous commands, or any signs of malicious intent. The file follows normal packaging conventions and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no security concerns.</summary>
</security_assessment>

[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing horizon-launcher.sh, horizon.desktop, horizon.svg...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file, no security concerns.
[7/9] Reviewing horizon-launcher.sh, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a straightforward wrapper for the Horizon Launcher binary. It sets two environment variables to control self-update and desktop entry behavior, then optionally removes stale desktop entries via the launcher's own `desktop-entry --remove` command, and finally executes the launcher with any passed arguments. All commands are ordinary and serve the package's stated purpose: ensuring the launcher's system integration works correctly when installed via pacman. There is no obfuscated code, no unexpected network requests, no exfiltration, and no execution of unverified content. The behavior is consistent with standard AUR packaging practices for a precompiled binary application.
</details>
<evidence></evidence>
<summary>Standard wrapper script, no malicious indicators.</summary>
</security_assessment>

[8/9] Reviewing horizon.desktop...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Standard wrapper script, no malicious indicators.
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard freedesktop.org .desktop entry file. It defines an application launcher for a game called "Horizon", running `horizon-launcher play`. There are no network requests, obfuscated code, file operations, or system modifications. The content is a simple key-value configuration with no executable or encoded content. It follows standard packaging practices and does not contain any evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,560
  Completion Tokens: 3,879
  Total Tokens: 28,439
  Total Cost: $0.002909
  Execution Time: 21.90 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
