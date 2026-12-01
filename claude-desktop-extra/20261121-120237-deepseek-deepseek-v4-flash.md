---
package: claude-desktop-extra
pkgver: 6.28899.2
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 20578
completion_tokens: 2903
total_tokens: 23481
cost: 0.00237456
execution_time: 26.9
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:02:36Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: claude-desktop-extra.install
    status: safe
    summary: Routine install hook; no malicious behavior found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR binary PKGBUILD with no malicious behavior.
---

Materializing claude-desktop-extra from local mirror...
Materialized claude-desktop-extra
Analyzing claude-desktop-extra AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions (pkgname, pkgver, arch, depends, source arrays, etc.) and a `package()` function definition at the top level. No command substitutions, external downloads, obfuscated code, or other dangerous operations exist in the global scope that would execute when the PKGBUILD is sourced by `makepkg --printsrcinfo`. The `package()` function is not executed during this step and will be audited separately in the full review. The `install` variable references an external `.install` file, but it is not sourced during `makepkg --printsrcinfo` — it only runs during install/upgrade/remove steps.
</details>
<evidence></evidence>
<summary>No top-level malicious code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level malicious code; safe to source.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, claude-desktop-extra.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is standard AUR package metadata. It declares source tarballs hosted on the project's own GitHub releases, with SHA256 checksums provided for both architectures. Dependencies and optional dependencies are normal for an Electron-based desktop application. There is no executable code, obfuscation, suspicious network requests, or system modification instructions in this file. The checksums are pinned (not SKIP), and the URLs point to the project's own upstream. No evidence of supply-chain attack or malicious intent.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[1/3] Reviewing PKGBUILD, claude-desktop-extra.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
LLM auditresponse for claude-desktop-extra.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard pacman install hook for the `claude-desktop-extra` package. It performs four routine post-installation tasks: (1) setting the SUID bit on the Chrome sandbox binary, (2) writing an AppArmor profile (with unconfined flags and userns allowlisting) when the system supports AppArmor 4.0, (3) refreshing desktop and icon caches, and (4) printing informational notes about optional dependencies (Cowork VM) and a legacy repository name migration. All operations are confined to the package&apos;s own files (`/usr/lib/claude-desktop/`) or standard system directories (`/etc/apparmor.d/`, `/usr/share/applications/`, `/usr/share/icons/`). There are no network requests, no data exfiltration, no obfuscated code, and no execution of untrusted content. The script follows the same pattern used by official upstream packaging for Chromium-based applications (Chrome, VS Code, 1Password).
</details>
<evidence></evidence>
<summary>Routine install hook; no malicious behavior found.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed claude-desktop-extra.install. Status: SAFE -- Routine install hook; no malicious behavior found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD for `claude-desktop-extra` follows standard packaging practices for a pre-built binary AUR package. It downloads a checksum-pinned tarball from the maintainer&#8217;s GitHub releases, installs the application tree verbatim, configures desktop integration (launcher, icons, MIME types, search provider, polkit actions), and sets the SUID bit on chrome-sandbox (expected for Chromium sandboxing). No obfuscated code, unexpected network requests, eval/curl/wget in build functions, data exfiltration, backdoors, or tampering with unrelated system files is present. The pre-patched nature of the tarball is an inherent trust characteristic of a fork/extra-features package, not a supply-chain attack indicator. The .install hook is not shown but is referenced for standard post-install tasks (e.g., reasserting sandbox ownership); nothing in the PKGBUILD itself raises security concerns.
</details>
<evidence></evidence>
<summary>Standard AUR binary PKGBUILD with no malicious behavior.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR binary PKGBUILD with no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 20,578
  Completion Tokens: 2,903
  Total Tokens: 23,481
  Total Cost: $0.002375
  Execution Time: 26.90 seconds

Final Status: SAFE


No issues found.
