---
package: ladybird-bin
pkgver: 2026.47.8
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8496
completion_tokens: 1612
total_tokens: 10108
cost: 0.00105480
execution_time: 16.64
files_reviewed: 2
files_skipped: 1
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 2
injection_attempts: 0
date: 2026-11-25T04:03:46Z
file_verdicts:
  - file: keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
    status: skipped
    summary: "Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc"
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata; no malicious content detected.
  - file: PKGBUILD
    status: safe
    summary: Standard binary package; no malicious code found.
---

Materializing ladybird-bin from local mirror...
Cloning https://aur.archlinux.org/ladybird-bin.git...
Cloned ladybird-bin
Analyzing ladybird-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level code in this PKGBUILD consists entirely of variable and array assignments, comments, and function definitions. There are no command substitutions, `eval`, `curl`, `wget`, or any other executable statements at the global scope that would run when the file is sourced by `makepkg --printsrcinfo`. All network URLs and checksum values are simple string literals, not executed. The `package()` function is defined but not invoked during sourcing. Therefore, sourcing this PKGBUILD poses no security risk.
</details>
<evidence>
</evidence>
<summary>No top-level execution; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level execution; sourcing is safe.
Note: 2 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://apt.ladybird.org/pool/main/l/ladybird/ladybird_2026.47.8-1~ubuntu26.04_amd64.deb.asc, https://apt.ladybird.org/pool/main/l/ladybird/ladybird_2026.47.8-1~ubuntu26.04_arm64.deb.asc
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc...
[1/3] Reviewing .SRCINFO, PKGBUILD...
! Reviewed keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc. Status: SKIPPED -- Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file describes the ladybird-bin package, a precompiled binary distribution of the Ladybird web browser from the official apt.ladybird.org repository. All sources point to the project's own domains (apt.ladybird.org and raw.githubusercontent.com/LadybirdBrowser). Cryptographic verification is supported: the .deb archives have SHA256 checksums, and the .asc signature files are accompanied by a valid PGP key fingerprint. The SKIP checksums on the .asc files are standard (signatures are not hashed). There are no obfuscated commands, unexpected network destinations, or any executable content—the file is a pure metadata descriptor. No indication of a supply-chain attack.
</details>
<evidence>

</evidence>
<summary>Standard package metadata; no malicious content detected.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata; no malicious content detected.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR binary packaging practices. It downloads the Ladybird browser from the official APT repository (`apt.ladybird.org`) over HTTPS, verifies the package with a GPG key, and extracts the `.deb` archive. The only file removal (`package-format`) prevents an unwanted `apt update` hook from running on Arch, which is a sensible packaging adjustment. No network requests, encoded commands, or unexpected system modifications occur. All operations serve the stated purpose of installing the browser.
</details>
<evidence></evidence>
<summary>Standard binary package; no malicious code found.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary package; no malicious code found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,496
  Completion Tokens: 1,612
  Total Tokens: 10,108
  Total Cost: $0.001055
  Execution Time: 16.64 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc: [SKIPPED] Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
