---
package: omnissa-horizon-scanner-client
pkgbase: omnissa-horizon-client
pkgver: 2609
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23993
completion_tokens: 2940
total_tokens: 26933
cost: 0.00268857
execution_time: 54.19
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:19:43Z
file_verdicts:
  - file: horizon-icon.svg
    status: skipped
    summary: "Skipping binary file: horizon-icon.svg"
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: horizon-usb.service
    status: safe
    summary: Safe systemd service unit for USB daemon.
  - file: omnissa-horizon-usb.install
    status: safe
    summary: Informational install script, no malicious content.
  - file: view-localhost.rr
    status: safe
    summary: Static config file, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for proprietary binary; no malicious indicators.
  - file: omnissa-horizon-client.install
    status: safe
    summary: "Clean install script, removes package's own hosts entry."
---

omnissa-horizon-scanner-client is built from omnissa-horizon-client
Materializing omnissa-horizon-scanner-client from local mirror...
Materialized omnissa-horizon-scanner-client
Analyzing omnissa-horizon-scanner-client AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD consists solely of static variable and array assignments (pkgbase, pkgname, pkgver, _build1, _build2, _long_ver, _cart, pkgrel, pkgdesc, arch, makedepends, options, url, license, source, sha256sums). There are no command substitutions, function calls, or any executable code that would run during `makepkg --printsrcinfo`. All dangerous operations (file extraction, mv, rm, sed, etc.) are confined to the `prepare()`, `build()`, and `package_*()` functions, which are not executed during this parsing step. Therefore, running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence></evidence>
<summary>Top-level code is static; no executable commands.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level code is static; no executable commands.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, horizon-icon.svg...
[0/7] Reviewing .SRCINFO, horizon-icon.svg, PKGBUILD...
[0/7] Reviewing .SRCINFO, horizon-icon.svg, PKGBUILD, horizon-usb.service...
[1/7] Reviewing .SRCINFO, PKGBUILD, horizon-usb.service...
! Reviewed horizon-icon.svg. Status: SKIPPED -- Skipping binary file: horizon-icon.svg
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR metadata file that describes package sources, dependencies, and splits. All sources are from the official Omnissa download domain (download3.omnissa.com) with valid SHA256 checksums provided. No executable code, network commands, obfuscation, or unusual content is present. The file simply defines package metadata and is purely declarative.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[2/7] Reviewing PKGBUILD, horizon-usb.service...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
[2/7] Reviewing PKGBUILD, horizon-usb.service, omnissa-horizon-client.install...
LLM auditresponse for horizon-usb.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the Omnissa Horizon USB daemon. It defines a simple forking service that starts a binary located at `/usr/lib/omnissa/horizon/usb/horizon-eucusbarbitrator`. The `ConditionPathExists` check on `/sys/bus/usb/devices/usb1` is a normal sysfs path used to ensure USB hardware is present. There are no network operations, no obfuscation, no dangerous commands, and no deviation from expected packaging practices. The file contains only declarative systemd configuration and poses no security risk.
</details>
<evidence></evidence>
<summary>Safe systemd service unit for USB daemon.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install...
+ Reviewed horizon-usb.service. Status: SAFE -- Safe systemd service unit for USB daemon.
[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install...
LLM auditresponse for omnissa-horizon-usb.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script. It contains only a `post_install()` function that prints an informational message to the user about enabling a systemd service for USB redirection. There is no code execution, network access, obfuscation, or any behavior that deviates from normal packaging practices. It poses no security risk.
</details>
<evidence></evidence>
<summary>Informational install script, no malicious content.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
[4/7] Reviewing PKGBUILD, omnissa-horizon-client.install, view-localhost.rr...
+ Reviewed omnissa-horizon-usb.install. Status: SAFE -- Informational install script, no malicious content.
LLM auditresponse for view-localhost.rr:
<security_assessment>
<decision>SAFE</decision>
<details>
The file "view-localhost.rr" is a static JSON configuration snippet defining a localhost view with address 127.0.0.2. It contains no executable code, obfuscation, network requests, or file operations. The encoded quotes (&amp;quot;) are likely an artifact of how the file was presented, not an indication of malice. The content is consistent with expected upstream application configuration for the Omniissa Horizon Scanner Client.
</details>
<evidence></evidence>
<summary>Static config file, no malicious content.</summary>
</security_assessment>

[5/7] Reviewing PKGBUILD, omnissa-horizon-client.install...
+ Reviewed view-localhost.rr. Status: SAFE -- Static config file, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard split package for the proprietary Omnissa Horizon Client. All sources are downloaded from the official Omnissa domain (`download3.omnissa.com`) over HTTPS with pinned SHA-256 checksums. The build process extracts bundled tarballs, removes duplicate libraries, and rearranges files into subpackages — all normal for repackaging a vendor-supplied binary. There are no network fetches at build time (no `curl`, `wget`, or `git pull`), no obfuscated code, no `eval`, no unexpected file writes outside `$pkgdir`, and no exfiltration attempts. The package is maintained by a trusted AUR maintainer and follows standard Arch packaging conventions.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for proprietary binary; no malicious indicators.</summary>
</security_assessment>

[6/7] Reviewing omnissa-horizon-client.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for proprietary binary; no malicious indicators.
LLM auditresponse for omnissa-horizon-client.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script. It performs two actions: displaying a EULA notice, and removing a specific line containing &quot;view-localhost&quot; from /etc/hosts during upgrades and removals. This is a routine cleanup of a hosts entry that the package itself likely added for its own functionality (e.g., for local scanner communication). The operation is scoped to a single known pattern and does not exfiltrate data, download or execute external code, or perform any obfuscated actions. No evidence of supply-chain injection or malicious behavior is present.
</details>
<evidence>
</evidence>
<summary>Clean install script, removes package's own hosts entry.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed omnissa-horizon-client.install. Status: SAFE -- Clean install script, removes package's own hosts entry.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon-icon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,993
  Completion Tokens: 2,940
  Total Tokens: 26,933
  Total Cost: $0.002689
  Execution Time: 54.19 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon-icon.svg: [SKIPPED] Skipping binary file: horizon-icon.svg
