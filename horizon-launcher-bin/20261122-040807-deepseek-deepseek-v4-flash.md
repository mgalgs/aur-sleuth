---
package: horizon-launcher-bin
pkgver: 0.2.100
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24245
completion_tokens: 2826
total_tokens: 27071
cost: 0.00269073
execution_time: 21.14
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T04:08:07Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard MIT License text, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Static metadata file with no security concerns.
  - file: OFL-Geist.txt
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE.upstream
    status: safe
    summary: Standard software license file, no security issues.
  - file: horizon-launcher.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: horizon-launcher.sh
    status: safe
    summary: Standard wrapper script, no malicious behavior found.
  - file: horizon.svg
    status: skipped
    summary: "Skipping binary file: horizon.svg"
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious indicators.
  - file: horizon.desktop
    status: safe
    summary: Standard .desktop file, no security issues.
---

Materializing horizon-launcher-bin from local mirror...
Materialized horizon-launcher-bin
Analyzing horizon-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable definitions (pkgname, pkgver, source, etc.) and a `package()` function definition. No command substitutions, backtick expressions, `eval`, or any other code execution constructs exist at the global scope. All variable expansions within double-quoted strings are normal and used solely to construct file names and URLs. Since `makepkg --printsrcinfo` only sources the top-level scope and does not execute the `package()` function, there is no risk of malicious code running during this operation.
</details>
<evidence></evidence>
<summary>No malicious top-level code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code found.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, LICENSE...
[0/9] Reviewing .SRCINFO, LICENSE, LICENSE.upstream...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard MIT License text. It contains no executable code, network requests, system modifications, or any other potentially malicious behavior. It is purely a legal document and does not introduce any supply-chain attack vectors.
</details>
<evidence></evidence>
<summary>Standard MIT License text, no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE.upstream...
+ Reviewed LICENSE. Status: SAFE -- Standard MIT License text, no security concerns.
[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a `.SRCINFO` metadata file for the `horizon-launcher-bin` AUR package. It contains only static package metadata: version, dependencies, source URLs, and SHA-256 checksums. All sources are fetched from the project&#x27;s official GitHub releases, and checksums are provided (not skipped). No executable code, obfuscation, or suspicious network destinations are present. The file adheres to standard AUR packaging practices for a prebuilt binary package.
</details>
<evidence>
</evidence>
<summary>Static metadata file with no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, LICENSE.upstream, OFL-Geist.txt, PKGBUILD...
[2/9] Reviewing LICENSE.upstream, OFL-Geist.txt, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Static metadata file with no security concerns.
LLM auditresponse for OFL-Geist.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a copy of the SIL Open Font License (Version 1.1) for the Geist font project. It contains no executable code, no network requests, no obfuscated commands, and no system modifications. It is a standard open-source license text file and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[3/9] Reviewing LICENSE.upstream, PKGBUILD...
+ Reviewed OFL-Geist.txt. Status: SAFE -- Standard license file, no security concerns.
[3/9] Reviewing LICENSE.upstream, PKGBUILD, horizon-launcher.desktop...
LLM auditresponse for LICENSE.upstream:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is the standard GNU Lesser General Public License version 3 (LGPL-3.0). It is a static legal text file with no executable code, no network operations, no obfuscation, and no system modifications. It poses no security risk whatsoever.
</details>
<evidence></evidence>
<summary>Standard software license file, no security issues.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, horizon-launcher.desktop...
+ Reviewed LICENSE.upstream. Status: SAFE -- Standard software license file, no security issues.
[4/9] Reviewing PKGBUILD, horizon-launcher.desktop, horizon-launcher.sh...
LLM auditresponse for horizon-launcher.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org `.desktop` entry file. It defines an application launcher for the Horizon game launcher. The file contains no executable code, no network requests, no file operations, and no obfuscated content. The `Exec` and `TryExec` lines simply invoke the binary `horizon-launcher`, which is the expected behavior for a desktop entry. There is no evidence of any malicious or suspicious activity.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, horizon-launcher.sh...
+ Reviewed horizon-launcher.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop...
LLM auditresponse for horizon-launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This wrapper script for the horizon-launcher package performs standard packaging operations: setting environment variables to prevent self-updates and specify the desktop exec path, then executing the launcher binary from a hardcoded system path. The optional call to `desktop-entry --remove` with no arguments is part of the application's own cleanup of old menu entries and does not access unrelated files or exfiltrate data. There are no network requests, obfuscated code, dangerous commands (eval, base64, curl, wget), or modifications outside the package's scope. The script is consistent with normal AUR packaging practices and does not exhibit any indicators of a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>Standard wrapper script, no malicious behavior found.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, horizon-launcher.sh, horizon.desktop, horizon.svg...
[6/9] Reviewing PKGBUILD, horizon.desktop, horizon.svg...
+ Reviewed horizon-launcher.sh. Status: SAFE -- Standard wrapper script, no malicious behavior found.
[7/9] Reviewing PKGBUILD, horizon.desktop...
! Reviewed horizon.svg. Status: SKIPPED -- Skipping binary file: horizon.svg
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch User Repository (AUR) package for a pre-built binary release of the Horizon launcher. All source URLs point to the official GitHub releases (`github.com/horizon-rust/horizon`). Checksums are provided and pinned for every source file. The `package()` function uses only `install -D` to copy files into the package directory. There is no obfuscated code, no download-then-execute pattern, no system modification outside the package's own scope, and no data exfiltration. The file follows normal AUR packaging practices.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[8/9] Reviewing horizon.desktop...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious indicators.
LLM auditresponse for horizon.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux `.desktop` file. It contains no executable code, no network requests, no obfuscation, and no system modifications beyond defining an application launcher. The `Exec=horizon-launcher play` line simply runs the package's own binary. The `NoDisplay=true` is a normal desktop entry option, not a security concern. There is no evidence of malicious or suspicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard .desktop file, no security issues.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed horizon.desktop. Status: SAFE -- Standard .desktop file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,245
  Completion Tokens: 2,826
  Total Tokens: 27,071
  Total Cost: $0.002691
  Execution Time: 21.14 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon.svg: [SKIPPED] Skipping binary file: horizon.svg
