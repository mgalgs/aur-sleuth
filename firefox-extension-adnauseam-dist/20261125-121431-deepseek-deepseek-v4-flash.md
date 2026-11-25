---
package: firefox-extension-adnauseam-dist
pkgbase: extension-adnauseam-dist
pkgver: 3.29.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 26873
completion_tokens: 4444
total_tokens: 31317
cost: 0.00321849
execution_time: 42.04
files_reviewed: 9
files_skipped: 0
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T12:14:30Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard AUR .gitignore, no malicious content.
  - file: brave-extension-adnauseam-dist.install
    status: safe
    summary: Standard install script with only informational output.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata, no security issues.
  - file: chromium-extension-adnauseam-dist.install
    status: safe
    summary: Standard installation instructions, no malicious code.
  - file: edge-extension-adnauseam-dist.install
    status: safe
    summary: Standard informative install script, no malicious behavior.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious behavior found.
  - file: firefox-extension-adnauseam-dist.install
    status: safe
    summary: Informational post-install message, no malicious code.
  - file: opera-extension-adnauseam-dist.install
    status: safe
    summary: Informational install script with no security issues.
  - file: update-release.sh
    status: safe
    summary: Standard maintainer update script, no malicious behavior.
---

firefox-extension-adnauseam-dist is built from extension-adnauseam-dist
Materializing firefox-extension-adnauseam-dist from local mirror...
Materialized firefox-extension-adnauseam-dist
Analyzing firefox-extension-adnauseam-dist AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD consists entirely of standard variable and array declarations (pkgbase, pkgname, pkgver, source, sha256sums, etc.) and a single array definition for `_firefox_browsers`. No command substitutions, external commands, or function calls are present in the global scope. All values are literal strings or simple variable expansions that do not trigger network activity or code execution. Therefore, running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence></evidence>
<summary>Top-level scope is purely declarative; no code execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope is purely declarative; no code execution risk.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, .gitignore...
[0/9] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file is a standard Git ignore configuration used in AUR repositories. It ignores all files by default and explicitly whitelists only the essential packaging files: `.gitignore` itself, `PKGBUILD`, `.SRCINFO`, `*.install` files, and `update-release.sh`. This is a normal and expected pattern for AUR packages that do not want to commit build artifacts or source tarballs into the git repository. There is no obfuscated code, no network requests, no file system modifications outside the repository scope, and no attempt to execute arbitrary commands. The file is safe.
</details>
<evidence></evidence>
<summary>Standard AUR .gitignore, no malicious content.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, .gitignore, PKGBUILD, brave-extension-adnauseam-dist.install...
[1/9] Reviewing .SRCINFO, PKGBUILD, brave-extension-adnauseam-dist.install...
+ Reviewed .gitignore. Status: SAFE -- Standard AUR .gitignore, no malicious content.
LLM auditresponse for brave-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.install` script for an Arch Linux package. It defines a `_notes` function that prints instructions for manually loading the AdNauseam unpacked extension in Brave, and calls it in `post_install`. The `post_upgrade` function echoes a simple reload reminder. There are no network requests, file operations, system modifications, obfuscated code, or any other malicious or suspicious behavior. The script only outputs text to the terminal and performs no dangerous operations.
</details>
<evidence></evidence>
<summary>Standard install script with only informational output.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, PKGBUILD, brave-extension-adnauseam-dist.install, chromium-extension-adnauseam-dist.install...
[2/9] Reviewing .SRCINFO, PKGBUILD, chromium-extension-adnauseam-dist.install...
+ Reviewed brave-extension-adnauseam-dist.install. Status: SAFE -- Standard install script with only informational output.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.SRCINFO` metadata file for an AUR package. It defines package metadata, sources, and checksums. All source URLs point to official repositories (GitHub releases for the AdNauseam project and the Mozilla Add-ons store). Checksums are provided and pinned for each source. There is no executable code, no suspicious network destinations, no obfuscation, and no deviation from normal AUR packaging practices. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata, no security issues.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, PKGBUILD, chromium-extension-adnauseam-dist.install, edge-extension-adnauseam-dist.install...
[3/9] Reviewing PKGBUILD, chromium-extension-adnauseam-dist.install, edge-extension-adnauseam-dist.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata, no security issues.
LLM auditresponse for chromium-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux .install script that simply displays informational messages to the user during package installation and upgrade. It instructs the user to manually load the unpacked extension from the system directory and to reload it after upgrades. There are no network requests, file system modifications, execution of external code, or any other dangerous operations. The content is entirely benign and follows normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard installation instructions, no malicious code.</summary>
</security_assessment>

[3/9] Reviewing PKGBUILD, chromium-extension-adnauseam-dist.install, edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install...
[4/9] Reviewing PKGBUILD, edge-extension-adnauseam-dist.install, firefox-extension-adnauseam-dist.install...
+ Reviewed chromium-extension-adnauseam-dist.install. Status: SAFE -- Standard installation instructions, no malicious code.
LLM auditresponse for edge-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file contains only informational messages displayed during package installation and upgrade. It does not perform any network requests, file operations, system modifications, or execute untrusted code. The instructions are standard for unpacked browser extensions and pose no security risk.
</details>
<evidence></evidence>
<summary>Standard informative install script, no malicious behavior.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, firefox-extension-adnauseam-dist.install...
+ Reviewed edge-extension-adnauseam-dist.install. Status: SAFE -- Standard informative install script, no malicious behavior.
[5/9] Reviewing PKGBUILD, firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard AUR split-package definition for packaging the AdNauseam browser extension from its official upstream sources. It downloads release archives from GitHub and Mozilla over HTTPS with pinned version numbers and SHA-256 checksums. There is no obfuscated code, no unexpected network destinations, no dangerous command usage (eval, base64, curl|bash, etc.), and no unconventional file operations. All installation steps are limited to copying files into the package directory. The only removal is an upstream maintainer script that is not needed by the extension. No evidence of a supply-chain attack or malicious intent was found.
</details>
<evidence>
</evidence>
<summary>Standard AUR PKGBUILD, no malicious behavior found.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install, update-release.sh...
[6/9] Reviewing firefox-extension-adnauseam-dist.install, opera-extension-adnauseam-dist.install, update-release.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious behavior found.
LLM auditresponse for firefox-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.install` script for an AUR package. It defines a `_notes` function that outputs an informational message about the extension being installed for multiple Firefox-based browsers and advises restarting the browser. The `post_install()` and `post_upgrade()` hooks simply call `_notes`. There are no network requests, no file modifications, no dangerous command invocations (e.g., `eval`, `curl`, `wget`, `base64`), and no obfuscated or encoded content. This is a routine, harmless post-installation notice.
</details>
<evidence></evidence>
<summary>Informational post-install message, no malicious code.</summary>
</security_assessment>

[7/9] Reviewing opera-extension-adnauseam-dist.install, update-release.sh...
+ Reviewed firefox-extension-adnauseam-dist.install. Status: SAFE -- Informational post-install message, no malicious code.
LLM auditresponse for opera-extension-adnauseam-dist.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a simple `.install` script for an Arch Linux package of an Opera browser extension. It contains only informational output: a post-install message telling the user how to load the unpacked extension, and a post-upgrade reminder to reload the extension in Opera. There are no network requests, no file system modifications outside of normal package installation, no execution of external scripts, no obfuscated code, and no deviations from standard packaging practices. The script is purely instructional and does not perform any potentially dangerous actions.
</details>
<evidence></evidence>
<summary>Informational install script with no security issues.</summary>
</security_assessment>

[8/9] Reviewing update-release.sh...
+ Reviewed opera-extension-adnauseam-dist.install. Status: SAFE -- Informational install script with no security issues.
LLM auditresponse for update-release.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard maintainer helper that automates bumping the AUR package to the latest upstream release. It fetches the latest tag from the project's own GitHub repository and checks that the same version is available on addons.mozilla.org (the official signed XPI source). It then updates `pkgver`, `pkgrel`, and `_amo_file` in `PKGBUILD`, recalculates checksums with `updpkgsums`, and regenerates `.SRCINFO`. All network requests target the package's own upstream resources (GitHub API, AMO API), and no code is downloaded or executed from untrusted sources. The script only manipulates the local packaging files as expected for a release update workflow. No obfuscation, backdoors, or data exfiltration is present.
</details>
<evidence></evidence>
<summary>Standard maintainer update script, no malicious behavior.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed update-release.sh. Status: SAFE -- Standard maintainer update script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 26,873
  Completion Tokens: 4,444
  Total Tokens: 31,317
  Total Cost: $0.003218
  Execution Time: 42.04 seconds

Final Status: SAFE


No issues found.
