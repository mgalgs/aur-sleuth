---
package: horizon-launcher-bin
pkgver: 0.2.93
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24555
completion_tokens: 6920
total_tokens: 31475
cost: 0.00345555
execution_time: 40.19
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:10:49Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no executable content.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard font license file, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata, no malicious indicators.
  - file: LICENSE.upstream
    status: safe
    summary: Standard open-source license file, no malicious code.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned checksums, no malice.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file; no security concerns.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: horizon.desktop
    status: safe
    summary: Standard desktop launcher file with no malicious content.
  - file: horizon-launcher.sh
    status: safe
    summary: Standard launcher wrapper; no malicious behavior detected.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable definitions (pkgname, pkgver, url, source, depends, sha256sums, etc.) and a single function definition (package()). There are no command substitutions ($(...) or backticks), eval calls, curl/wget invocations, or any other executable statements in the global scope. Variable assignments like `pkgver=0.2.93` and `_tag=launcher@0.2.93` are plain strings with no injection vectors. The source array is defined, but sourcing this definition does not trigger any network activity or file execution—it merely stores the URL patterns for later use by makepkg.

The `--printsrcinfo` gate only sources the global scope; it does not execute functions like `pkgver()`, `prepare()`, `build()`, or `package()`. Since no code runs at the top level beyond safe variable assignments and function declaration, running `makepkg --printsrcinfo` on this PKGBUILD presents no execution risk. A full audit of the `package()` function and source integrity would be handled in the broader PKGBUILD review.
</details>
<evidence>
</evidence>
<summary>Safe: no top-level execution or dangerous code at global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Safe: no top-level execution or dangerous code at global scope.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard MIT License text. It contains no executable code, no network requests, no obfuscation, no system modifications, and no instructions of any kind. It is a plain-text legal document that poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard license file, no executable content.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream, OFL-Geist.txt...
[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no executable content.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is the SIL Open Font License (Version 1.1) for the Geist font project. It contains no executable code, network requests, system modifications, or any other malicious or suspicious content. It is a standard, unmodified text-only license file commonly distributed with open-source fonts. No security concerns are present.
</details>
<evidence></evidence>
<summary>Standard font license file, no security concerns.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, LICENSE.upstream...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard font license file, no security concerns.
[2/9] Reviewing .SRCINFO, LICENSE.upstream, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard AUR metadata descriptor for the `horizon-launcher-bin` package. It declares sources from the project's official GitHub releases, includes SHA256 checksums (none set to SKIP), and lists typical dependencies for a launcher application. There is no embedded code, no network requests beyond the declared download, no obfuscated content, and no instructions that could execute arbitrary commands. The file conforms to normal AUR packaging practices and presents no signs of a supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard metadata, no malicious indicators.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, LICENSE.upstream, PKGBUILD, horizon-launcher.desktop...
[3/9] Reviewing LICENSE.upstream, PKGBUILD, horizon-launcher.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata, no malicious indicators.
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `LICENSE.upstream` contains the full text of the GNU Lesser General Public License (LGPL), version 3. This is a standard, widely-used open-source software license and its inclusion in an AUR package is a normal and expected practice for distributing software under this license. The file contains no executable code, no network requests (e.g., `curl`, `wget`), no obfuscated or encoded strings, no dangerous system commands, and no references to external resources beyond the upstream FSF website mentioned in the license header. There is absolutely no evidence of malicious intent or supply-chain attack injection in this file.
</details>
<evidence></evidence>
<summary>Standard open-source license file, no malicious code.</summary>
</security_assessment>

[3/9] Reviewing LICENSE.upstream, PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard open-source license file, no malicious code.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a prebuilt binary (`-bin`) package. The upstream source is fetched from the project's own GitHub releases over HTTPS, and all eight source files carry pinned SHA-256 checksums, ensuring integrity. The `package()` function only installs files into the package directory (`$pkgdir`) using `install` with safe flags. There is no obfuscated code, no `eval`, no `curl|bash`, no unexpected network requests, no manipulation of system files outside the package scope, and no execution of unchecked content at build time. The dependencies and optional dependencies are appropriate for a Rust/Minecraft-replacement application with Vulkan and Wayland support. No evidence of supply-chain compromise, exfiltration, or backdoor behavior was found.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD with pinned checksums, no malice.</summary>
</security_assessment>

[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned checksums, no malice.
[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop...
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Freedesktop.org `.desktop` file for the Horizon game launcher. It declares the application name, icon, executable (`horizon-launcher`), and categories. There is no embedded code, no network requests, no obfuscation, and no system modification instructions. The file is entirely declarative and conforms to normal packaging practice.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file; no security concerns.</summary>
</security_assessment>

[5/9] Reviewing horizon-launcher.desktop, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing horizon-launcher.sh, horizon.desktop, horizon.svg...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file; no security concerns.
[7/9] Reviewing horizon-launcher.sh, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard .desktop entry launcher for the Horizon game application. It defines the application type, name, icon, and the command to run (`horizon-launcher play`). There is no embedded code, network requests, obfuscated content, or any operations beyond declaring how the application should be launched. The `NoDisplay=true` setting simply hides the entry from application menus, which is a common desktop file attribute and not a security concern. No evidence of malicious behavior or supply chain attack is present.
</details>
<evidence>
</evidence>
<summary>Standard desktop launcher file with no malicious content.</summary>
</security_assessment>

[8/9] Reviewing horizon-launcher.sh...
+ Reviewed horizon.desktop. Status: SAFE -- Standard desktop launcher file with no malicious content.
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard wrapper for the Horizon Launcher application. It sets environment variables to prevent self-updates and define the desktop entry path, then invokes the actual launcher binary. The only extra action is a conditional removal of old desktop entries, which is routine housekeeping for a launcher package. No network requests, obfuscation, unexpected file operations, or execution of untrusted code are present. All commands reference the system-installed binary and standard shell utilities. This matches expected packaging behavior.
</details>
<evidence></evidence>
<summary>Standard launcher wrapper; no malicious behavior detected.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Standard launcher wrapper; no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,555
  Completion Tokens: 6,920
  Total Tokens: 31,475
  Total Cost: $0.003456
  Execution Time: 40.19 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
