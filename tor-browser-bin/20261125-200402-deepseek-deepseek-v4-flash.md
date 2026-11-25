---
package: tor-browser-bin
pkgver: 16.0.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 22340
completion_tokens: 11637
total_tokens: 33977
cost: 0.00410526
execution_time: 38.41
files_reviewed: 6
files_skipped: 2
maintainer_files: 8
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 2
injection_attempts: 0
date: 2026-11-25T20:04:02Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: No security issues - standard .gitignore file.
  - file: tor-browser.desktop.in
    status: safe
    summary: Standard desktop entry file; no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Clean metadata file, no malicious behavior.
  - file: PKGBUILD
    status: safe
    summary: Standard Tor Project packaging with no malicious code.
  - file: tor-browser.png
    status: skipped
    summary: "Skipping binary file: tor-browser.png"
  - file: tor-browser.svg
    status: skipped
    summary: "Skipping binary file: tor-browser.svg"
  - file: tor-browser.install
    status: safe
    summary: Safe install script with user guidance messages.
  - file: tor-browser.in
    status: safe
    summary: "Safe: clean AUR helper with no malicious code."
---

Materializing tor-browser-bin from local mirror...
Materialized tor-browser-bin
Analyzing tor-browser-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD defines variables, arrays, and functions; only two command substitutions execute when the file is sourced:

1. `_archstr=$([[ "${CARCH}" == 'aarch64' ]] && echo ... || echo ...)` – runs only `[[ ]]` and `echo`, no external commands.
2. `sha256sums_x86_64=(... "$(_dist_checksum ...)" ...)` – calls the `_dist_checksum` function, which executes `curl --silent --fail` against `https://archive.torproject.org/.../sha256sums-signed-build.txt` (or the unsigned variant). This is a network request to the official Tor Project archive, used solely to retrieve a SHA‑256 checksum for integrity verification. The output is piped through `awk` and stored as a string; no binaries are downloaded or executed. No data is exfiltrated, no eval‑like constructs are used, and no unexpected hosts are contacted. While fetching a checksum at parse time is unusual, it is not malicious and does not execute untrusted code. Therefore running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence/>
<summary>Top-level code only fetches checksums from official upstream.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level code only fetches checksums from official upstream.
Note: 2 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://archive.torproject.org/tor-package-archive/torbrowser/16.0.3/tor-browser-linux-x86_64-16.0.3.tar.xz.asc, https://archive.torproject.org/tor-package-archive/torbrowser/16.0.3/tor-browser-linux-aarch64-16.0.3.tar.xz.asc
Reviewing the 8 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/8] Reviewing .SRCINFO...
[0/8] Reviewing .SRCINFO, .gitignore...
[0/8] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.gitignore` file is a standard Git ignore file for an Arch User Repository package. It lists directories (`pkg/`, `src/`) and file patterns (`.tar.xz`, `.tar.xz.asc`, `.pkg.tar*`) that are commonly generated during package building. There is no executable code, no network requests, no obfuscation, and no system modifications. The file is entirely benign and serves only to prevent build artifacts from being tracked by Git.
</details>
<evidence></evidence>
<summary>No security issues - standard .gitignore file.</summary>
</security_assessment>

[1/8] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- No security issues - standard .gitignore file.
[1/8] Reviewing .SRCINFO, PKGBUILD, tor-browser.desktop.in...
LLM auditresponse for tor-browser.desktop.in:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file (`.desktop.in`) that defines application metadata for the Tor Browser launcher. It contains only static configuration fields such as name, icon, categories, MIME types, and the `Exec` line which launches `tor-browser %u`. There is no executable code, no network requests, no obfuscation, and no deviation from expected packaging practices. The file poses no security risk as part of an AUR package.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file; no security concerns.</summary>
</security_assessment>

[1/8] Reviewing .SRCINFO, PKGBUILD, tor-browser.desktop.in, tor-browser.in...
[2/8] Reviewing .SRCINFO, PKGBUILD, tor-browser.in...
+ Reviewed tor-browser.desktop.in. Status: SAFE -- Standard desktop entry file; no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a standard AUR metadata file containing no executable code or instructions. It declaratively specifies the package metadata, dependencies, upstream source URLs, version pins, checksums, and PGP key fingerprints. The source URLs point exclusively to the official Tor Project archive (`archive.torproject.org`). The `SKIP` entries in the `sha256sums` arrays correspond to the upstream `.asc` signature files, which is normal operating procedure when the tarball itself has a verified checksum and the signature is validated via PGP. No suspicious network destinations, obfuscated values, system modifications, or injected commands are present. The file adheres to legitimate and transparent AUR packaging practices.
</details>
<evidence>
</evidence>
<summary>Clean metadata file, no malicious behavior.</summary>
</security_assessment>

[3/8] Reviewing PKGBUILD, tor-browser.in...
+ Reviewed .SRCINFO. Status: SAFE -- Clean metadata file, no malicious behavior.
[3/8] Reviewing PKGBUILD, tor-browser.in, tor-browser.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD downloads the official Tor Browser binary from `archive.torproject.org`, includes PGP signature verification via the `validpgpkeys` array and `.asc` source files, and copies the tarball into the package without extracting at build time. The only network request is `curl` used to fetch the `sha256sums-signed-build.txt` (or unsigned) from the same host to compute dynamic checksums; the bowser tarballs themselves remain protected by PGP signature validation. No obfuscated code, backdoors, or unexpected network destinations are present. The dynamic checksum approach is an unpinned-reproducibility concern rather than a sign of malice, and is mitigated by the strong PGP-based integrity check. The file conforms to standard AUR packaging practices for a binary distribution.
</details>
<evidence></evidence>
<summary>Standard Tor Project packaging with no malicious code.</summary>
</security_assessment>

[3/8] Reviewing PKGBUILD, tor-browser.in, tor-browser.install, tor-browser.png...
[4/8] Reviewing tor-browser.in, tor-browser.install, tor-browser.png...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Tor Project packaging with no malicious code.
[4/8] Reviewing tor-browser.in, tor-browser.install, tor-browser.png, tor-browser.svg...
[5/8] Reviewing tor-browser.in, tor-browser.install, tor-browser.svg...
! Reviewed tor-browser.png. Status: SKIPPED -- Skipping binary file: tor-browser.png
[6/8] Reviewing tor-browser.in, tor-browser.install...
! Reviewed tor-browser.svg. Status: SKIPPED -- Skipping binary file: tor-browser.svg
LLM auditresponse for tor-browser.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `tor-browser.install` is a standard Arch Linux package installation script. It defines only three functions (`post_install`, `post_upgrade`, `post_remove`), each of which prints a plain-text message to the user informing them about the manual steps needed for the Tor Browser (extraction to `~/.local/opt/tor-browser`, upgrade, and removal). There are no network requests, no execution of external commands, no file modifications outside of echo statements, no obfuscated or encoded content, and no deviation from normal packaging practices. The script performs no actions that could be considered malicious or dangerous.
</details>
<evidence></evidence>
<summary>Safe install script with user guidance messages.</summary>
</security_assessment>

[7/8] Reviewing tor-browser.in...
+ Reviewed tor-browser.install. Status: SAFE -- Safe install script with user guidance messages.
LLM auditresponse for tor-browser.in:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard AUR helper for the `tor-browser-bin` package. It manages a local copy of Tor Browser in the user&#x27;s home directory, refreshing it from the system-installed archive under `/opt/` when the version is outdated. It also offers an optional `--update` flag that fetches the PKGBUILD from the official Arch User Repository and runs `makepkg -si` to update the system package—this is a user-triggered convenience feature, not an automatic supply-chain injection. There is no obfuscated code, no unexpected network destinations, no exfiltration, and no untrusted code execution beyond the intended package management workflow. All operations are transparent and consistent with the package&#x27;s stated purpose.
</details>
<evidence></evidence>
<summary>Safe: clean AUR helper with no malicious code.</summary>
</security_assessment>

[8/8] Reviewing ...
+ Reviewed tor-browser.in. Status: SAFE -- Safe: clean AUR helper with no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 2 files: tor-browser.png, tor-browser.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 22,340
  Completion Tokens: 11,637
  Total Tokens: 33,977
  Total Cost: $0.004105
  Execution Time: 38.41 seconds

Final Status: SAFE


No issues found.


Audit Skips:

tor-browser.png: [SKIPPED] Skipping binary file: tor-browser.png

tor-browser.svg: [SKIPPED] Skipping binary file: tor-browser.svg
