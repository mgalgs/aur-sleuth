---
package: linuxqq
pkgver: 3.2.36_55123
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13418
completion_tokens: 6596
total_tokens: 20014
cost: 0.00239490
execution_time: 33.25
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-30T08:05:59Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious content.
  - file: linuxqq.sh
    status: safe
    summary: Safe launcher with cleanup of app config data.
  - file: PKGBUILD
    status: safe
    summary: Binary repackage with verified checksums, standard AUR practices.
---

Materializing linuxqq from local mirror...
Cloning https://aur.archlinux.org/linuxqq.git...
Cloned linuxqq
Analyzing linuxqq AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD content only defines standard package metadata (variables like pkgname, pkgver, source arrays, checksums) and a `package()` function. No code executes at global scope beyond variable assignments with static strings or simple parameter expansions. There are no command substitutions, backtick executions, or any other constructs that would trigger dangerous operations when the file is sourced. The `package()` function is not executed during `makepkg --printsrcinfo`. All URLs point to the official Tencent QQ download domain (qqdl.gtimg.cn). Checksums are provided (not SKIPped). No malicious behavior is evident in the global scope.
</details>
<evidence></evidence>
<summary>No dangerous code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous code in global scope.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .gitignore...
[0/4] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This .gitignore file contains standard patterns for ignoring build artifacts and binary packages in an AUR repository. There is no code, no network requests, no obfuscated content, and no system modifications. It is a routine configuration file with no security implications.
</details>
<evidence></evidence>
<summary>Standard .gitignore file, no security issues.</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file, no security issues.
[1/4] Reviewing .SRCINFO, PKGBUILD, linuxqq.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard Arch Linux AUR metadata file for the linuxqq package. It declares the package source (a helper script `linuxqq.sh` with a pinned sha512sum, and per-architecture .deb packages from the official Tencent QQ CDN `qqdl.gtimg.cn` with pinned checksums). There are no obfuscated commands, no dangerous operations (no curl|bash, no eval, no file exfiltration), and no deviations from normal packaging practices. All sources are from the official upstream domain and checksums are provided (not SKIP), ensuring integrity. No concerns.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious content.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, linuxqq.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious content.
LLM auditresponse for linuxqq.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard launcher wrapper for the QQ messaging application. It performs two cleanup operations on the application's own configuration directory (~/.config/QQ): removing a known problematic library (`libssh2.so.1`) from the versions subdirectory, and clearing crash files. Both operations are confined to the application's data scope and do not affect system files or other users' data. The script then reads optional user flags from a configuration file (`qq-flags.conf`) and passes them to the QQ binary along with command-line arguments. All file paths are properly quoted, and the exec call is normal. No obfuscated code, network requests, or unexpected system modifications are present. The behavior is consistent with a benign packaging convenience script.
</details>
<evidence></evidence>
<summary>Safe launcher with cleanup of app config data.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed linuxqq.sh. Status: SAFE -- Safe launcher with cleanup of app config data.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD repackages Tencent's official QQ binary (.deb) for Arch Linux. All sources are downloaded from the vendor's CDN (qqdl.gtimg.cn) and are pinned with explicit SHA-512 checksums for every architecture, ensuring strong integrity guarantees against upstream tampering.

The `package()` function extracts the binary, installs a launcher wrapper, and patches the application's .desktop file—standard AUR repackaging and integration steps. The `rm -fv ${pkgdir}/opt/QQ/.../libssh2.so.1` command removes a bundled copy of libssh2 that conflicts with the system package; it operates strictly within the application's own directory and is a documented compatibility resolution, not a backdoor or injection.

There are no obfuscated commands, no unexpected network calls (the download URL is the project's official source), no eval/curl|bash patterns, no exfiltration of system data, and no tampering with files outside the application's scope. The build process is fully transparent and constrained to the declared upstream source.
</details>
<evidence></evidence>
<summary>Binary repackage with verified checksums, standard AUR practices.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Binary repackage with verified checksums, standard AUR practices.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,418
  Completion Tokens: 6,596
  Total Tokens: 20,014
  Total Cost: $0.002395
  Execution Time: 33.25 seconds

Final Status: SAFE


No issues found.
