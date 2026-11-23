---
package: claude-desktop-extra
pkgver: 6.28899.6
pkgrel: 3
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 20553
completion_tokens: 2533
total_tokens: 23086
cost: 0.00230571
execution_time: 35.69
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T04:03:49Z
file_verdicts:
  - file: claude-desktop-extra.install
    status: safe
    summary: Standard install hook; no malicious behavior detected.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file with pinned checksums, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: No malicious code found; standard packaging practices.
---

Materializing claude-desktop-extra from local mirror...
Materialized claude-desktop-extra
Analyzing claude-desktop-extra AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only standard variable definitions (pkgname, pkgver, depends, optdepends, source arrays, checksums, etc.) and a function definition for `package()`. No command substitutions, backtick executions, eval invocations, or other code that would execute at source time are present. `makepkg --printsrcinfo` will source this file and safely parse the metadata; no code outside the normal variable assignments runs during this step. There is no risk of downloading or executing untrusted content at the parsing stage.
</details>
<evidence></evidence>
<summary>No global code execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global code execution; safe to parse.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, claude-desktop-extra.install...
LLM auditresponse for claude-desktop-extra.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard pacman install script that performs legitimate post‑install tasks: setting SUID on the Chrome sandbox binary (required by Electron/Chromium-based apps), installing an unconfined AppArmor profile so user namespace sandboxing works on modern kernels, refreshing desktop and icon caches, and printing informational notes about optional dependencies and a package rename. All operations are scoped to the application&#x27;s own files (`/usr/lib/claude-desktop/...`) and standard system caches. There is no obfuscated code, no network requests, no exfiltration of data, and no execution of untrusted content. The script follows the same pattern as the official Claude Desktop .deb postinst. This is safe.
</details>
<evidence></evidence>
<summary>Standard install hook; no malicious behavior detected.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed claude-desktop-extra.install. Status: SAFE -- Standard install hook; no malicious behavior detected.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard AUR package metadata file. It declares the package name, version, dependencies, source URLs (pointing to the maintainer's own GitHub releases), and SHA256 checksums for both x86_64 and aarch64 architectures. No checksums are skipped. The file contains no executable code, no obfuscated strings, no suspicious network requests, and no file operations beyond normal packaging declarations. All dependencies and optional dependencies are typical for an Electron-based application with features like Computer Use and workspace VMs. The sources come from the project's own GitHub releases with pinned checksums, which is a secure practice. There is no evidence of any supply chain attack or malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file with pinned checksums, no malicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file with pinned checksums, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a well-structured, thoroughly commented packaging script for the `claude-desktop-extra` package. All sources are downloaded from the maintainer's own GitHub releases with pinned SHA-256 checksums, providing integrity verification. The `package()` function performs standard operations: installing application files into `/usr/lib/claude-desktop`, setting the required SUID bit on `chrome-sandbox` (normal for Chromium-based apps), writing a small metadata JSON for in-app update checking, installing launcher scripts, desktop entries, icons, MIME types, GNOME search provider configs, and the expected udev/polkit rules for the application's Cowork VM feature (TPM/KVM access). 

There is no obfuscated code, no unexpected network requests, no downloading and executing code from untrusted sources, no exfiltration of sensitive data, and no tampering with system files outside the application's scope. The code includes helpful validation checks (e.g., verifying pkgver/pkgrel format, checking for required files in the tarball) which are signs of careful maintainer practices rather than any attack. While the `.install` file is not included in this review, the PKGBUILD comments describing its behavior (re-assigning root ownership + 4755 on chrome-sandbox) are standard for packaging Electron apps and are not inherently suspicious.
</details>
<evidence>
</evidence>
<summary>No malicious code found; standard packaging practices.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- No malicious code found; standard packaging practices.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 20,553
  Completion Tokens: 2,533
  Total Tokens: 23,086
  Total Cost: $0.002306
  Execution Time: 35.69 seconds

Final Status: SAFE


No issues found.
