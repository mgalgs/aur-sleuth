---
package: claude-desktop
pkgver: 6.28899.2
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 16813
completion_tokens: 3971
total_tokens: 20784
cost: 0.00222795
execution_time: 32.76
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:03:27Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard AUR .gitignore, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no code or malicious content.
  - file: PKGBUILD
    status: safe
    summary: Clean standard PKGBUILD with pinned checksums.
  - file: claude-desktop.sh
    status: safe
    summary: Standard launcher script, no malicious behavior detected.
---

Materializing claude-desktop from local mirror...
Cloning https://aur.archlinux.org/claude-desktop.git...
Cloned claude-desktop
Analyzing claude-desktop AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable assignments (pkgname, pkgver, source arrays with pinned checksums, dependencies, etc.) and a `package()` function definition at the top level. No command substitutions (`$()`, backticks), no calls to `eval`, `curl`, `wget`, or other external commands are present in the global scope. The `[[ $CARCH == x86_64 ]]` test and all other logic reside inside `package()`, which does not execute during `makepkg --printsrcinfo`. There is nothing in the top‑level code that would download, exfiltrate, or execute arbitrary content.
</details>
<evidence></evidence>
<summary>Top-level code is static; no execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level code is static; no execution risk.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .gitignore...
[0/4] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.gitignore` file is a standard exclusion list for AUR packaging artifacts. It prevents accidental commits of build outputs (`.deb`, `.pkg.tar*`, `src/`, `pkg/`) into the AUR repository. There is no executable code, no network requests, no obfuscation, and no deviation from normal packaging practices. The file is entirely benign.
</details>
<evidence></evidence>
<summary>Standard AUR .gitignore, no security concerns.</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard AUR .gitignore, no security concerns.
[1/4] Reviewing .SRCINFO, PKGBUILD, claude-desktop.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an Arch User Repository package. It contains only package configuration declarations: name, description, version, source URLs, checksums, dependencies, and build options. There is no executable code, no obfuscated content, no network requests to unexpected hosts, and no file manipulations. The source URLs point to the official Anthropic downloads domain (`downloads.claude.ai`) over HTTPS, and each architecture-specific source has a pinned SHA256 checksum for integrity verification.

The `source = claude-desktop.sh` specifies a build script included in the package, which is a normal AUR pattern for repackaging binary software from `.deb` files. Without viewing that script's contents, the metadata file itself shows no indicators of malicious intent.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no code or malicious content.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, claude-desktop.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no code or malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard repackaging of Anthropic&#x27;s official Debian package for Arch Linux. It downloads the upstream `.deb` files from the official Anthropic downloads server (`downloads.claude.ai`) and extracts their payload. All sources (the `.deb` files and the included launcher script) are pinned with SHA-256 checksums, ensuring integrity. The `package()` function performs only expected operations: extracting the archive, installing a launcher script, setting the `chrome-sandbox` setuid bit (standard for Chromium-based packages), removing a Debian-specific file, and creating compatibility symlinks for the Cowork VM feature. There are no obfuscated commands, no unexpected network requests, no data exfiltration, and no execution of untrusted downloaded code. The PKGBUILD is well-documented and follows standard Arch packaging practices.
</details>
<evidence></evidence>
<summary>Clean standard PKGBUILD with pinned checksums.</summary>
</security_assessment>

[3/4] Reviewing claude-desktop.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Clean standard PKGBUILD with pinned checksums.
LLM auditresponse for claude-desktop.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward launcher for the Claude Desktop application. It reads user-provided flags from a standard configuration file, detects the Wayland display environment, and appends appropriate Electron platform flags before executing the main binary. There is no network activity, no obfuscation, no code execution from untrusted sources, no file exfiltration, and no system modifications outside the application&#8217;s own startup logic.
</details>
<evidence>
</evidence>
<summary>Standard launcher script, no malicious behavior detected.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed claude-desktop.sh. Status: SAFE -- Standard launcher script, no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 16,813
  Completion Tokens: 3,971
  Total Tokens: 20,784
  Total Cost: $0.002228
  Execution Time: 32.76 seconds

Final Status: SAFE


No issues found.
