---
package: microsoft-edge-stable-bin
pkgver: 158.0.4370.45
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 17452
completion_tokens: 3479
total_tokens: 20931
cost: 0.00219690
execution_time: 18.93
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T12:02:52Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard gitignore file, no security concerns.
  - file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
    status: skipped
    summary: "Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf"
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for version tracking from official source.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: microsoft-edge-stable.install
    status: safe
    summary: Standard install script with informational messages only.
  - file: microsoft-edge-stable.sh
    status: safe
    summary: Standard wrapper script; no malicious behavior detected.
  - file: PKGBUILD
    status: safe
    summary: Legitimate AUR package from Microsoft official source.
---

Materializing microsoft-edge-stable-bin from local mirror...
Materialized microsoft-edge-stable-bin
Analyzing microsoft-edge-stable-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope contains only static variable assignments (pkgname, pkgver, source array, sha256sums, etc.) and the definition of the `package()` function. There are no command substitutions, backtick executions, `eval`, `curl`, `wget`, or other dynamic code in the global scope that would execute when sourcing the file for `makepkg --printsrcinfo`. All potentially dangerous operations (e.g., chmod on msedge-sandbox, running ImageMagick) occur inside `package()`, which is not invoked by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD poses no risk of executing malicious code at this stage.
</details>
<evidence></evidence>
<summary>No top-level malicious code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level malicious code; safe to source.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .gitignore...
[0/7] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` used in Arch Linux packaging repositories. It lists common build artifacts (`.log`, `.zst`, `.deb`, `.rpm`) that should not be tracked by Git. There is no obfuscation, no network requests, no system modifications, and no executable content. This file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard gitignore file, no security concerns.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, .nvchecker.toml...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore file, no security concerns.
[1/7] Reviewing .SRCINFO, .nvchecker.toml, Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf...
[1/7] Reviewing .SRCINFO, .nvchecker.toml, Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf, PKGBUILD...
[2/7] Reviewing .SRCINFO, .nvchecker.toml, PKGBUILD...
! Reviewed Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf. Status: SKIPPED -- Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration for `nvchecker`, a tool used to check for new upstream versions of software. It instructs nvchecker to parse the Microsoft Edge stable package repository's `Packages` file using a regex to extract the version number. The URL points to the official Microsoft package repository (`packages.microsoft.com`), which is the expected source for this package. There is no obfuscation, no dangerous commands, and no data exfiltration. This is a standard, non-malicious use of nvchecker for version monitoring.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for version tracking from official source.</summary>
</security_assessment>

[3/7] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for version tracking from official source.
[3/7] Reviewing .SRCINFO, PKGBUILD, microsoft-edge-stable.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for the `microsoft-edge-stable-bin` AUR package. It declares package metadata, dependencies, and sources with SHA256 checksums. All source URLs point to Microsoft&#39;s official package repository (`packages.microsoft.com`) or are bundled files (`microsoft-edge-stable.sh` and a PDF license). There is no executable code, obfuscation, or unexpected network destinations. The file does not contain any commands or scripts that could perform malicious actions. The use of a single pinned version and checksums indicates a standard packaging approach.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[4/7] Reviewing PKGBUILD, microsoft-edge-stable.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
[4/7] Reviewing PKGBUILD, microsoft-edge-stable.install, microsoft-edge-stable.sh...
LLM auditresponse for microsoft-edge-stable.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux .install script for the microsoft-edge-stable-bin package. It defines helper functions for colored output and then implements `post_install()` and `post_upgrade()` which simply print informational messages to the user. There are no network requests, no file operations, no execution of external code, no obfuscation, and no system modifications. The messages are purely informational, guiding the user on where to place custom flags and reminding them of the launcher command. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard install script with informational messages only.</summary>
</security_assessment>

[5/7] Reviewing PKGBUILD, microsoft-edge-stable.sh...
+ Reviewed microsoft-edge-stable.install. Status: SAFE -- Standard install script with informational messages only.
LLM auditresponse for microsoft-edge-stable.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a straightforward wrapper script for launching Microsoft Edge Stable. It reads optional user-specified flags from a config file under `$XDG_CONFIG_HOME/microsoft-edge-stable-flags.conf` and passes them to the browser binary. The script performs no network requests, no file modifications outside the user's own config directory, no obfuscation, and no execution of untrusted code. The use of `cat` and command substitution to read the flags file is standard and safe because the file is entirely controlled by the user. There are no signs of a supply-chain attack or injected malicious behavior. The minor inconsistency in the comment (mentioning `microsoft-edge-beta-flags.conf` instead of `microsoft-edge-stable-flags.conf`) is a cosmetic issue, not a security concern.
</details>
<evidence></evidence>
<summary>Standard wrapper script; no malicious behavior detected.</summary>
</security_assessment>

[6/7] Reviewing PKGBUILD...
+ Reviewed microsoft-edge-stable.sh. Status: SAFE -- Standard wrapper script; no malicious behavior detected.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD describes a standard Arch Linux package that downloads the official Microsoft Edge Stable browser from Microsoft's packages.microsoft.com repository. All source files have pinned SHA256 checksums, integrity is verified, and no unexpected network requests or data exfiltration occur. The `package()` function extracts the .deb archive, sets the SUID bit on the browser's sandbox binary (expected upstream behavior), generates icons using ImageMagick (a declared build dependency), and installs a launcher script and license file. No obfuscated code, dangerous commands like eval/curl|bash, or deviations from standard packaging practices are present. The microsoft-edge-stable.sh script is a bundled launcher for the browser and, in the absence of evidence to the contrary, is assumed to be a normal user-facing entry point.
</details>
<evidence></evidence>
<summary>Legitimate AUR package from Microsoft official source.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate AUR package from Microsoft official source.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 17,452
  Completion Tokens: 3,479
  Total Tokens: 20,931
  Total Cost: $0.002197
  Execution Time: 18.93 seconds

Final Status: SAFE


No issues found.


Audit Skips:

Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf: [SKIPPED] Skipping binary file: Microsoft Standard Application License Terms - Standalone (free) Use Terms.pdf
