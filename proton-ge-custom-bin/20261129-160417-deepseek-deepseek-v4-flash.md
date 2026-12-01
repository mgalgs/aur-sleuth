---
package: proton-ge-custom-bin
pkgver: GE_Proton11_15
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 28136
completion_tokens: 7956
total_tokens: 36092
cost: 0.00396432
execution_time: 23.03
files_reviewed: 8
files_skipped: 0
maintainer_files: 8
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T16:04:16Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Benign .gitignore file, no malicious content.
  - file: .nvchecker.toml
    status: safe
    summary: Innocuous nvchecker configuration for version tracking.
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata, no malicious content found.
  - file: pam_limits.conf
    status: safe
    summary: Standard PAM limits config, no security concerns.
  - file: pleasenote.install
    status: safe
    summary: Benign informational install script, no malicious behavior.
  - file: user_settings.py
    status: safe
    summary: Static config template, no malicious code.
  - file: launcher.sh
    status: safe
    summary: Legitimate Proton launcher script, no malicious behavior.
  - file: PKGBUILD
    status: safe
    summary: Standard Proton GE binary package, no malicious code.
---

Materializing proton-ge-custom-bin from local mirror...
Cloning https://aur.archlinux.org/proton-ge-custom-bin.git...
Cloned proton-ge-custom-bin
Analyzing proton-ge-custom-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only defines variables, arrays, and two functions (`build()` and `package()`). There are no top-level command substitutions, backticks, `eval`, `curl`, `wget`, or any other command executions that would run when the file is sourced by `makepkg --printsrcinfo`. The functions contain shell commands, but they are not invoked during this narrow parsing step. Therefore, no malicious code executes when sourcing this PKGBUILD.
</details>
<evidence></evidence>
<summary>No top-level code execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution; safe to parse.
Reviewing the 8 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/8] Reviewing .gitignore...
[0/8] Reviewing .gitignore, .SRCINFO...
[0/8] Reviewing .gitignore, .SRCINFO, .nvchecker.toml...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.gitignore` is a standard Git ignore file containing patterns for build artifacts and editor/IDE directories. It contains no executable code, no network operations, no obfuscation, and no system modifications. This is entirely normal for version-controlled projects and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Benign .gitignore file, no malicious content.</summary>
</security_assessment>

[1/8] Reviewing .SRCINFO, .nvchecker.toml...
+ Reviewed .gitignore. Status: SAFE -- Benign .gitignore file, no malicious content.
[1/8] Reviewing .SRCINFO, .nvchecker.toml, PKGBUILD...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard nvchecker configuration file for tracking upstream releases of the proton-ge-custom project. It specifies the source as the official GitHub repository, uses tag matching to identify new versions, and defines patterns to convert tag names into version strings. There are no executable commands, no network requests beyond a standard git reference to the project&#39;s own upstream, and no obfuscated or encoded content. The configuration serves a purely informational role for version checks and contains no supply-chain attack indicators such as data exfiltration, code execution, or modifications to system files.
</details>
<evidence></evidence>
<summary>Innocuous nvchecker configuration for version tracking.</summary>
</security_assessment>

[2/8] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Innocuous nvchecker configuration for version tracking.
[2/8] Reviewing .SRCINFO, PKGBUILD, launcher.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a declarative metadata file for the AUR package. It contains only standard fields: package name, version, dependencies, sources, and checksums. The upstream sources are tarballs from the legitimate GitHub releases repository of GloriousEggroll/proton-ge-custom, with valid SHA-512 checksums provided. The local source files (user_settings.py, launcher.sh, pam_limits.conf) are referenced but their contents are not included in this file; there is no embedded executable code, obfuscation, or suspicious network destinations. No evidence of supply-chain attack or malicious behavior is present in this file.
</details>
<evidence></evidence>
<summary>Declarative metadata, no malicious content found.</summary>
</security_assessment>

[2/8] Reviewing .SRCINFO, PKGBUILD, launcher.sh, pam_limits.conf...
[3/8] Reviewing PKGBUILD, launcher.sh, pam_limits.conf...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata, no malicious content found.
LLM auditresponse for pam_limits.conf:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a PAM limits configuration snippet that adjusts the nice priority limit for the `games` group. Granting a higher scheduling priority (negative nice value) to a dedicated group is a standard and expected practice in gaming or real-time audio packages. There is no obfuscation, no network activity, no dangerous commands, and no deviation from normal packaging conventions. The content is entirely benign.
</details>
<evidence></evidence>
<summary>Standard PAM limits config, no security concerns.</summary>
</security_assessment>

[4/8] Reviewing PKGBUILD, launcher.sh...
+ Reviewed pam_limits.conf. Status: SAFE -- Standard PAM limits config, no security concerns.
[4/8] Reviewing PKGBUILD, launcher.sh, pleasenote.install...
LLM auditresponse for pleasenote.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The `pleasenote.install` script is a standard Arch Linux install script that only prints informational messages to the user during package installation and upgrades. It advises the user to add themselves to the `games` group to allow Wine/Proton to adjust process niceness. There are no dangerous commands (no `curl`, `wget`, `eval`, `base64`, file operations, network calls, or any code execution beyond `echo`). The script does nothing malicious; it is a typical post-install notice.
</details>
<evidence></evidence>
<summary>Benign informational install script, no malicious behavior.</summary>
</security_assessment>

[4/8] Reviewing PKGBUILD, launcher.sh, pleasenote.install, user_settings.py...
[5/8] Reviewing PKGBUILD, launcher.sh, user_settings.py...
+ Reviewed pleasenote.install. Status: SAFE -- Benign informational install script, no malicious behavior.
LLM auditresponse for user_settings.py:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a static configuration template for Proton GE. It defines a Python dictionary `user_settings` containing various environment variable flags for Proton, DXVK, Wine, and other components, but every flag is commented out (prefixed with `#`). No commands are executed; no network requests are made; no file operations or system modifications occur. The file serves only as documentation for available options. There is no evidence of malicious behavior, obfuscation, or deviation from standard packaging practices.
</details>
<evidence></evidence>
<summary>Static config template, no malicious code.</summary>
</security_assessment>

[6/8] Reviewing PKGBUILD, launcher.sh...
+ Reviewed user_settings.py. Status: SAFE -- Static config template, no malicious code.
LLM auditresponse for launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a legitimate Proton standalone launcher. It sets up environment variables required by Proton (STEAM_COMPAT_DATA_PATH, DXVK_STATE_CACHE_PATH, STEAM_COMPAT_CLIENT_INSTALL_PATH), creates prefix and cache directories as needed, and invokes the Proton binary with the provided mode and executable path. No network requests, obfuscated code, credential theft, backdoors, or unexpected system modifications are present. The script only operates within the user's home directory and performs standard tasks consistent with its stated purpose. There is no evidence of a supply-chain attack.
</details>
<evidence></evidence>
<summary>Legitimate Proton launcher script, no malicious behavior.</summary>
</security_assessment>

[7/8] Reviewing PKGBUILD...
+ Reviewed launcher.sh. Status: SAFE -- Legitimate Proton launcher script, no malicious behavior.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging conventions for a binary distribution package. It fetches a prebuilt tarball from the upstream GitHub releases (the project's own repository) and verifies it with SHA‑512 checksums. The build/package functions perform only predictable file operations: path patching with `sed`, stripping of debug symbols from bundled Wine binaries, creation of directories, and installation of configuration files and executables. There are no obfuscated commands, no `eval`/`base64`/`curl`/`wget` calls, no dynamic fetching of code at build time, and no attempts to access or exfiltrate sensitive local data. The PAM limits file (installed to `/etc/security/limits.d/`) is appropriate for the stated gaming purpose (realtime priority for the games group). All operations are transparent and consistently with the package's declared goal of providing a custom Proton distribution.
</details>
<evidence>
</evidence>
<summary>Standard Proton GE binary package, no malicious code.</summary>
</security_assessment>

[8/8] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Proton GE binary package, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 28,136
  Completion Tokens: 7,956
  Total Tokens: 36,092
  Total Cost: $0.003964
  Execution Time: 23.03 seconds

Final Status: SAFE


No issues found.
