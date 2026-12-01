---
package: proton-ge-custom-bin
pkgver: GE_Proton11_14
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 27890
completion_tokens: 3635
total_tokens: 31525
cost: 0.00316440
execution_time: 26.35
files_reviewed: 8
files_skipped: 0
maintainer_files: 8
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T20:02:56Z
file_verdicts:
  - file: .nvchecker.toml
    status: safe
    summary: Benign configuration file for version checking.
  - file: .gitignore
    status: safe
    summary: Benign .gitignore file for AUR package.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata; no malicious content found.
  - file: pam_limits.conf
    status: safe
    summary: Standard PAM limit for gaming group, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD for Proton GE binary; no malicious indicators.
  - file: pleasenote.install
    status: safe
    summary: Informational install script, no security issues
  - file: user_settings.py
    status: safe
    summary: Safe configuration template with no active code.
  - file: launcher.sh
    status: safe
    summary: Standard launcher script, no malicious behavior.
---

Materializing proton-ge-custom-bin from local mirror...
Materialized proton-ge-custom-bin
Analyzing proton-ge-custom-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only top-level variable assignments and arrays. There are no command substitutions, function calls, external commands (curl, wget, eval), or any other executable code in the global scope. All definitions are simple strings or arrays made up of static values and shell parameter expansions (e.g., `pkgver//_/-`). No untrusted network requests or system modifications occur during the sourcing phase. `makepkg --printsrcinfo` will only parse these definitions without executing anything dangerous.
</details>
<evidence></evidence>
<summary>No dangerous top-level code detected.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code detected.
Reviewing the 8 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/8] Reviewing .SRCINFO...
[0/8] Reviewing .SRCINFO, .nvchecker.toml...
[0/8] Reviewing .SRCINFO, .nvchecker.toml, .gitignore...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a plain configuration file for `nvchecker`, used to track upstream releases. It references the official GitHub repository of the project (GloriousEggroll/proton-ge-custom) and defines a regex pattern to match version tags. There is no embedded code, no network exfiltration, no obfuscation, and no deviation from standard packaging practices. The file is entirely benign.
</details>
<evidence></evidence>
<summary>Benign configuration file for version checking.</summary>
</security_assessment>

[0/8] Reviewing .SRCINFO, .nvchecker.toml, .gitignore, PKGBUILD...
[1/8] Reviewing .SRCINFO, .gitignore, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Benign configuration file for version checking.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` for a PKGBUILD repository. It lists typical patterns to exclude build artifacts (`pkg/`, `*.tar.zst`, `GE*.tar.gz*`, `src/`) and development/editor files (`.trunk/`, `.vscode/`, `.idea`). There is no executable code, network access, obfuscation, or any deviation from normal version control configuration. No security concerns.
</details>
<evidence></evidence>
<summary>Benign .gitignore file for AUR package.</summary>
</security_assessment>

[1/8] Reviewing .SRCINFO, .gitignore, PKGBUILD, launcher.sh...
[2/8] Reviewing .SRCINFO, PKGBUILD, launcher.sh...
+ Reviewed .gitignore. Status: SAFE -- Benign .gitignore file for AUR package.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for the `proton-ge-custom-bin` package. It contains no executable code, no obfuscated content, and no suspicious network requests. The sources are pinned to a specific upstream release from the official GloriousEggroll GitHub repository, with SHA-512 checksums provided. The local script sources (`user_settings.py`, `launcher.sh`, `pam_limits.conf`) also have checksums. There is no evidence of any supply-chain attack or malicious behavior; the file follows normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata; no malicious content found.</summary>
</security_assessment>

[2/8] Reviewing .SRCINFO, PKGBUILD, launcher.sh, pam_limits.conf...
[3/8] Reviewing PKGBUILD, launcher.sh, pam_limits.conf...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata; no malicious content found.
LLM auditresponse for pam_limits.conf:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard PAM limits configuration snippet that sets the nice priority for the `games` group to -11. This is a common and expected configuration for gaming-related packages to allow higher scheduling priority. There is no obfuscation, network activity, code execution, or any indication of malicious behavior. The content is consistent with normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard PAM limit for gaming group, no security issues.</summary>
</security_assessment>

[3/8] Reviewing PKGBUILD, launcher.sh, pam_limits.conf, pleasenote.install...
[4/8] Reviewing PKGBUILD, launcher.sh, pleasenote.install...
+ Reviewed pam_limits.conf. Status: SAFE -- Standard PAM limit for gaming group, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a pre-built binary release. All sources are fetched from the official upstream GitHub repository (GloriousEggroll/proton-ge-custom) with pinned SHA-512 checksums. The `build()` and `package()` functions perform routine operations: cosmetic `sed` patches, binary stripping, copying/moving files, and installing configuration files. No unexpected network requests, obfuscated code, or dangerous commands (e.g., `curl | bash`, `eval`, base64 decoding) are present. File permissions (e.g., 0775 with group 50 on user_settings.py) are slightly permissive but not malicious—they are a configuration choice for the application’s intended use. There is no evidence of exfiltration, backdoors, or other supply-chain attack patterns.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD for Proton GE binary; no malicious indicators.</summary>
</security_assessment>

[4/8] Reviewing PKGBUILD, launcher.sh, pleasenote.install, user_settings.py...
[5/8] Reviewing launcher.sh, pleasenote.install, user_settings.py...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD for Proton GE binary; no malicious indicators.
LLM auditresponse for pleasenote.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `pleasenote.install` is a simple post-installation script that only outputs informational messages to the user. It advises users to add themselves to the `games` group so that Wine/Proton can adjust process niceness. No commands like `curl`, `wget`, `eval`, `base64`, `exec`, or any file modifications, network requests, or obfuscated code are present. The script does nothing beyond printing text to stdout. There are no security concerns.
</details>
<evidence>
</evidence>
<summary>Informational install script, no security issues</summary>
</security_assessment>

[6/8] Reviewing launcher.sh, user_settings.py...
+ Reviewed pleasenote.install. Status: SAFE -- Informational install script, no security issues
LLM auditresponse for user_settings.py:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `user_settings.py` is a configuration template containing only commented-out environment variable assignments. No code is executed, no network requests are made, no file operations occur, and no obfuscation is present. All lines are prefixed with `#` (or `#    `), making them inactive comments. The content describes standard Proton GE, Wine, DXVK, and vkd3d configuration flags, all of which are expected for this package's purpose. There is no evidence of malicious or dangerous behavior.
</details>
<evidence></evidence>
<summary>Safe configuration template with no active code.</summary>
</security_assessment>

[7/8] Reviewing launcher.sh...
+ Reviewed user_settings.py. Status: SAFE -- Safe configuration template with no active code.
LLM auditresponse for launcher.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard launcher script for Proton (a Wine-based compatibility layer for Windows games). It sets required environment variables (STEAM\_COMPAT\_DATA\_PATH, DXVK\_STATE\_CACHE\_PATH, etc.), creates necessary directories under the user's home (with `install -d`), and then executes the Proton binary (`$_proton`) with the provided mode and executable argument.  

No network requests, no obfuscated code, no `eval`, no downloads, and no unexpected system modifications are present. The script only writes to user‑local data/cache directories (under `$XDG_DATA_HOME` or `$XDG_CACHE_HOME`), which is normal for a gaming compatibility tool. All operations are transparent and well‑documented within the script.  

There is nothing that deviates from expected packaging or introduces a supply‑chain risk.
</details>
<evidence></evidence>
<summary>Standard launcher script, no malicious behavior.</summary>
</security_assessment>

[8/8] Reviewing ...
+ Reviewed launcher.sh. Status: SAFE -- Standard launcher script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 27,890
  Completion Tokens: 3,635
  Total Tokens: 31,525
  Total Cost: $0.003164
  Execution Time: 26.35 seconds

Final Status: SAFE


No issues found.
