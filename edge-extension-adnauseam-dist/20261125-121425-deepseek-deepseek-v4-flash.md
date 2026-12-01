---
package: edge-extension-adnauseam-dist
pkgbase: extension-adnauseam-dist
pkgver: 3.29.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 26942
completion_tokens: 4211
total_tokens: 31153
cost: 0.00318276
execution_time: 38.56
files_reviewed: 9
files_skipped: 0
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T12:14:25Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore for AUR package, safe.
  - file: .SRCINFO
    status: safe
    summary: Package metadata only, no malicious content detected.
  - file: brave-extension-adnauseam-dist.install
    status: safe
    summary: Standard non-malicious post-installation script.
  - file: chromium-extension-adnauseam-dist.install
    status: safe
    summary: No security issues found; purely informational.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR packaging; no malicious code found.
  - file: firefox-extension-adnauseam-dist.install
    status: safe
    summary: Informational only, no security concerns.
  - file: edge-extension-adnauseam-dist.install
    status: safe
    summary: Install script is purely informational, no malicious behavior.
  - file: update-release.sh
    status: safe
    summary: Standard AUR version bump helper; no malicious behavior.
  - file: opera-extension-adnauseam-dist.install
    status: safe
    summary: Standard AUR install script with no malicious content.
---

edge-extension-adnauseam-dist is built from extension-adnauseam-dist
Materializing edge-extension-adnauseam-dist from local mirror...
Materialized edge-extension-adnauseam-dist
Analyzing edge-extension-adnauseam-dist AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains variable definitions and function definitions in its top-level scope. No command substitutions, backticks, `eval`, or other executable statements exist at the global level. The `source` array uses `${pkgver}` and `${_rel}` variable expansions within URL strings, but these are simple string assignments and do not trigger any network operations or code execution during sourcing. All function bodies (`_package_unpacked`, `package_*`) are defined but not invoked. Therefore, running `makepkg --printsrcinfo` (which only sources the top-level scope) is completely safe.
</details>
<evidence></evidence>
<summary>No top-level code execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution risk.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, PKGBUILD...
[0/9] Reviewing .SRCINFO, PKGBUILD, .gitignore...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file for an AUR Git repository. It ignores all files by default and then un-ignores only the files needed for the package: `.gitignore`, `PKGBUILD`, `.SRCINFO`, `*.install` (install scripts), and `update-release.sh`. There is no code execution, network activity, obfuscation, or system modification. It is a normal version control configuration.
</details>
<evidence>
</evidence>
<summary>Standard .gitignore for AUR package, safe.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore for AUR package, safe.
[1/9] Reviewing .SRCINFO, PKGBUILD, brave-extension-adnauseam-dist.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR package metadata descriptor. It defines the package base name, version, description, and subpackages for various browsers. All source URLs point to the official upstream repository (github.com/dhowe/AdNauseam) and Mozilla's addons site. Checksums are provided for each source, not skipped. No executable code, obfuscation, suspicious network requests, or system modifications are present. The file simply records metadata and dependencies; there is no possibility for malicious behavior within a .SRCINFO file beyond pointing to compromised sources. The sources themselves are pinned to a specific release tag (`v3.29.4`), which mitigates supply chain risk from mutable references.
</details>
<evidence></evidence>
<summary>Package metadata only, no malicious content detected.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, PKGBUILD, brave-extension-adnauseam-dist.install, chromium-extension-adnauseam-dist.install...
[2/9] Reviewing PKGBUILD, brave-extension-adnauseam-dist.install, chromium-extension-adnauseam-dist.install...
+ Reviewed .SRCINFO. Status: SAFE -- Package metadata only, no malicious content detected.
LLM auditresponse for brave-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux `.install` script that displays post-installation messages to the user. It contains only `echo` commands and does not perform any network requests, file writes, or execute any untrusted code. There is no obfuscation, encoded commands, or any malicious behavior. The script simply instructs the user on how to load the unpacked extension and reminds them to reload after upgrade.</details>
<evidence></evidence>
<summary>Standard non-malicious post-installation script.</summary>
</security_assessment>

[2/9] Reviewing PKGBUILD, brave-extension-adnauseam-dist.install, chromium-extension-adnauseam-dist.install, edge-extension-adnauseam-dist.install...
[3/9] Reviewing PKGBUILD, chromium-extension-adnauseam-dist.install, edge-extension-adnauseam-dist.install...
+ Reviewed brave-extension-adnauseam-dist.install. Status: SAFE -- Standard non-malicious post-installation script.
LLM auditresponse for chromium-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux .install script for the AdNauseam browser extension package. It contains only informational messages displayed to the user after installation or upgrade. There are no network requests, file operations, command execution, obfuscation, or any other potentially dangerous actions. The script simply echoes text to the terminal. This is normal and expected behavior for a package install script.
</details>
<evidence></evidence>
<summary>No security issues found; purely informational.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, edge-extension-adnauseam-dist.install...
+ Reviewed chromium-extension-adnauseam-dist.install. Status: SAFE -- No security issues found; purely informational.
[4/9] Reviewing PKGBUILD, edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for distributing browser extensions. It downloads official release archives from GitHub and Mozilla AMO using pinned checksums, extracts them with `bsdtar`, removes an upstream maintainer script (``assets/update-git.sh``) from the unpacked extension, and installs the files into the appropriate browser directories. All source URLs point to the project&#x27;s own upstream or to Mozilla&#x27;s official add-on distribution. The SHA-256 checksums are explicitly provided and non‑SKIP, ensuring integrity of the downloaded artifacts. No obfuscated code, unexpected network operations, dangerous commands (``eval``, ``curl|bash``, etc.), or modifications outside the application&#x27;s own scope are present. The use of ``install``, ``bsdtar``, and inline variable expansion is normal for packaging. The file shows no evidence of injected malicious behavior.</details>
<evidence></evidence>
<summary>Standard AUR packaging; no malicious code found.</summary>
</security_assessment>

[4/9] Reviewing PKGBUILD, edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install...
[5/9] Reviewing edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR packaging; no malicious code found.
LLM auditresponse for firefox-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard PKGBUILD `.install` script that only prints an informational note to the user after installation or upgrade. It contains no network activity, no execution of arbitrary code, no file operations, and no obfuscation. The content is purely a `cat` of a heredoc message, which is a normal and benign packaging practice.
</details>
<evidence></evidence>
<summary>Informational only, no security concerns.</summary>
</security_assessment>

[5/9] Reviewing edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install, update-release.sh...
[6/9] Reviewing edge-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install, update-release.sh...
+ Reviewed firefox-extension-adnauseam-dist.install. Status: SAFE -- Informational only, no security concerns.
LLM auditresponse for edge-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is an install script for an Arch Linux package that only prints usage instructions for loading an unpacked browser extension. It contains no network requests, file modifications, obfuscated code, or dangerous commands. The functions `post_install` and `post_upgrade` simply display informational messages to the user, which is standard packaging practice.
</details>
<evidence></evidence>
<summary>Install script is purely informational, no malicious behavior.</summary>
</security_assessment>

[7/9] Reviewing opera-extension-adnauseam-dist.install, update-release.sh...
+ Reviewed edge-extension-adnauseam-dist.install. Status: SAFE -- Install script is purely informational, no malicious behavior.
LLM auditresponse for update-release.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard AUR maintainer helper that automates version bumping. It queries the official upstream GitHub release API and the addons.mozilla.org API to verify version consistency before updating the PKGBUILD. All network requests go to the legitimate upstream project (dhowe/AdNauseam) and Mozilla&#x27;s official API. The script then updates local packaging files using standard Arch tooling (updpkgsums, makepkg --printsrcinfo). No obfuscation, unexpected downloads, or execution of untrusted code is present. The operations are entirely routine for maintaining an AUR package that tracks upstream releases and Mozilla-signed extensions.
</details>
<evidence></evidence>
<summary>Standard AUR version bump helper; no malicious behavior.</summary>
</security_assessment>

[8/9] Reviewing opera-extension-adnauseam-dist.install...
+ Reviewed update-release.sh. Status: SAFE -- Standard AUR version bump helper; no malicious behavior.
LLM auditresponse for opera-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This install script only displays informational messages to the user after installation and upgrade. It prints instructions on how to load the unpacked extension in Opera and reminds users to reload the extension after an update. There is no malicious behavior: no network requests, no execution of untrusted code, no file modifications, no obfuscation, and no system configuration changes. The script uses only safe commands (`cat` and `echo`) in a straightforward manner.
</details>
<evidence>
</evidence>
<summary>Standard AUR install script with no malicious content.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed opera-extension-adnauseam-dist.install. Status: SAFE -- Standard AUR install script with no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 26,942
  Completion Tokens: 4,211
  Total Tokens: 31,153
  Total Cost: $0.003183
  Execution Time: 38.56 seconds

Final Status: SAFE


No issues found.
