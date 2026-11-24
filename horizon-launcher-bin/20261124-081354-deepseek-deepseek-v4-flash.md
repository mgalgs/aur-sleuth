---
package: horizon-launcher-bin
pkgver: 0.2.108
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24318
completion_tokens: 3724
total_tokens: 28042
cost: 0.00285894
execution_time: 29.89
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T08:13:54Z
file_verdicts:
  - file: LICENSE.upstream
    status: safe
    summary: Standard LGPL-3.0 license text; no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata, all checksums pinned, no malicious content.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard font license text; no malicious or suspicious content found.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry; no security concerns.
  - file: horizon-launcher.sh
    status: safe
    summary: Straightforward wrapper script with no security issues.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon.desktop
    status: safe
    summary: Standard desktop entry file, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR binary PKGBUILD with no malicious code.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD contains only static variable definitions and array assignments (pkgname, pkgver, depends, source, sha256sums, etc.). There are no command substitutions, no function calls, no eval statements, and no embedded scripts that execute when the file is sourced. All potentially dangerous operations (file installation) are confined to the `package()` function, which is not executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD for metadata parsing is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code executed.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code executed.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
This file contains only the text of the GNU Lesser General Public License version 3, a standard open-source software license. There is no executable code, no network requests, no obfuscation, no file operations, and no system modifications. The content is purely a legal document and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard LGPL-3.0 license text; no security concerns.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream, OFL-Geist.txt...
[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard LGPL-3.0 license text; no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR .SRCINFO metadata file containing package metadata, source URLs, and checksums. All sources are fetched from the official GitHub releases page of the Horizon project (horizon-rust/horizon). All seven source files have explicit SHA-256 checksums (none set to SKIP), ensuring integrity verification. The file contains no executable code, no network requests, no obfuscated content, and no instructions that could be followed. The dependencies and optional dependencies are reasonable for a Minecraft-compatible Rust application. The file adheres to normal AUR packaging practices and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard metadata, all checksums pinned, no malicious content.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing LICENSE, OFL-Geist.txt, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata, all checksums pinned, no malicious content.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard MIT License text. It contains no executable code, no network requests, no file operations, and no obfuscated content. It is a simple legal notice and poses no security risk. The use of HTML entities (&amp;quot;) is a formatting artifact and not indicative of malicious intent.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[2/9] Reviewing LICENSE, OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing OFL-Geist.txt, PKGBUILD, horizon-launcher.desktop...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is the SIL Open Font License 1.1 text accompanying the Geist font. It contains only standard license terms, copyright attribution, and disclaimers. There are no executable instructions, no network requests, no obfuscated content, and no file operations. It is a routine license file bundled with the package and poses no security risk.
</details>
<evidence>
</evidence>
<summary>
Standard font license text; no malicious or suspicious content found.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard font license text; no malicious or suspicious content found.
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Freedesktop `.desktop` file. It defines metadata for the Horizon game launcher (Name, GenericName, Comment, Icon) and specifies the executable to run (`horizon-launcher`) via the `Exec` and `TryExec` keys. No network requests, obfuscation, file operations, or any other suspicious behavior is present. The content is purely declarative and follows the expected format for desktop integration.
</details>
<evidence></evidence>
<summary>Standard desktop entry; no security concerns.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry; no security concerns.
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard wrapper that sets environment variables to prevent self-update and set the desktop exec path, then executes the Horizon Launcher binary. It clears old desktop entries when called without arguments, which is part of the application's expected maintenance behavior. No network requests, obfuscation, or suspicious file operations are present. The script only interacts with its own installed binary and desktop entries, both within normal packaging scope.
</details>
<evidence></evidence>
<summary>Straightforward wrapper script with no security issues.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing PKGBUILD, horizon.desktop, horizon.svg...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Straightforward wrapper script with no security issues.
[7/9] Reviewing PKGBUILD, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `horizon.desktop` is a standard freedesktop.org desktop entry file. It defines an application launcher that executes `horizon-launcher play`, a command related to the package's own launcher binary. There are no external network requests, encoded commands, file operations, or any other suspicious content. The entry is minimal and consistent with its stated purpose of providing a game launcher shortcut.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no malicious content.</summary>
</security_assessment>

[8/9] Reviewing PKGBUILD...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop entry file, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a precompiled binary package. The source tarball is fetched from the official upstream GitHub releases over HTTPS, and all files have pinned SHA-256 checksums. The `package()` function performs only routine installation of files into the package directory using `install`. There are no suspicious network requests, obfuscation, dangerous commands (`eval`, `curl`, `wget`, etc.), or unexpected file modifications. The dependencies are appropriate for a Rust-based graphical launcher (Wayland, Vulkan, libxcb, etc.). The optional dependencies logically support the application&#x27;s stated functionality (Java JDK, Python, keyring services). No supply-chain attack vectors are present in this file.
</details>
<evidence>
</evidence>
<summary>Standard AUR binary PKGBUILD with no malicious code.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR binary PKGBUILD with no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,318
  Completion Tokens: 3,724
  Total Tokens: 28,042
  Total Cost: $0.002859
  Execution Time: 29.89 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
