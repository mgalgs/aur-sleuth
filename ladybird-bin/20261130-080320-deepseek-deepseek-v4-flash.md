---
package: ladybird-bin
pkgver: 2026.48.2
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8581
completion_tokens: 1732
total_tokens: 10313
cost: 0.00108405
execution_time: 12.42
files_reviewed: 2
files_skipped: 1
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 2
injection_attempts: 0
date: 2026-11-30T08:03:20Z
file_verdicts:
  - file: keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
    status: skipped
    summary: "Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc"
  - file: PKGBUILD
    status: safe
    summary: Standard binary package with verified upstream source.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO for prebuilt binary; no malicious content.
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
The PKGBUILD only defines variables and arrays at the top level. There are no command substitutions, backticks, or any executable code outside of the `package()` function. Since `makepkg --printsrcinfo` only sources the global scope (not function bodies), no dangerous operations can execute during this step. All source URLs, checksums, and metadata are standard static definitions.
</details>
<evidence></evidence>
<summary>No top-level execution in PKGBUILD.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level execution in PKGBUILD.
Note: 2 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://apt.ladybird.org/pool/main/l/ladybird/ladybird_2026.48.2-1~ubuntu26.04_amd64.deb.asc, https://apt.ladybird.org/pool/main/l/ladybird/ladybird_2026.48.2-1~ubuntu26.04_arm64.deb.asc
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc...
[1/3] Reviewing .SRCINFO, PKGBUILD...
! Reviewed keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc. Status: SKIPPED -- Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD downloads a prebuilt binary `.deb` from the official Ladybird APT repository (`apt.ladybird.org`) using HTTPS. The download is pinned by PGP signature verification (`validpgpkeys` and `.asc` files) and SHA256 checksums (the `.asc` files are `SKIP`, which is standard for detached signatures). The `package()` function extracts the `.deb` contents using `bsdtar` (standard Arch tooling), removes a `package-format` file that is only relevant to Debian/APT packaging, and installs the project&#x27;s LICENSE file. There are no obfuscated commands, no unexpected network requests, no backdoors, and no exfiltration of data. All operations are consistent with standard AUR packaging practices for a binary package.
</details>
<evidence></evidence>
<summary>Standard binary package with verified upstream source.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary package with verified upstream source.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is an AUR metadata file (.SRCINFO) describing a prebuilt binary package (ladybird-bin) for the Ladybird web browser. It fetches the precompiled .deb packages from the official Ladybird APT repository (apt.ladybird.org) along with their OpenPGP signatures. The SHA-256 checksums for the .deb files are pinned, and the GPG signature verification key is provided (validpgpkeys). The SKIP entries for the .asc signature files are standard practice (signature files are not typically checksummed). No obfuscated commands, data exfiltration, unexpected network destinations, or other malicious code patterns are present. The file is a straightforward packaging manifest that conforms to standard AUR practices for distributing prebuilt binaries.
</details>
<evidence>
</evidence>
<summary>Standard .SRCINFO for prebuilt binary; no malicious content.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO for prebuilt binary; no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,581
  Completion Tokens: 1,732
  Total Tokens: 10,313
  Total Cost: $0.001084
  Execution Time: 12.42 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc: [SKIPPED] Skipping binary file: 4F3D5DFE64EBD9BB35D58FBDCF9EF7324C4B27AE.asc
