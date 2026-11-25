---
package: omnissa-horizon-client-next
pkgbase: omnissa-horizon-client
pkgver: 2609
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23986
completion_tokens: 2470
total_tokens: 26456
cost: 0.00260334
execution_time: 50.64
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:11:36Z
file_verdicts:
  - file: horizon-icon.svg
    status: skipped
    summary: "Skipping binary file: horizon-icon.svg"
  - file: horizon-usb.service
    status: safe
    summary: Standard systemd service file, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Metadata only, no executable content.
  - file: PKGBUILD
    status: safe
    summary: Standard binary package with pinned checksums and no malicious behavior.
  - file: omnissa-horizon-usb.install
    status: safe
    summary: Standard install script with user instructions only.
  - file: view-localhost.rr
    status: safe
    summary: Safe configuration file with no malicious content.
  - file: omnissa-horizon-client.install
    status: safe
    summary: Standard install script with safe host cleanup.
---

omnissa-horizon-client-next is built from omnissa-horizon-client
Materializing omnissa-horizon-client-next from local mirror...
Materialized omnissa-horizon-client-next
Analyzing omnissa-horizon-client-next AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope contains only static variable and array assignments (pkgbase, pkgname, pkgver, _build1, _build2, _long_ver, _cart, pkgrel, pkgdesc, arch, makedepends, options, url, license, source, sha256sums). No command substitutions, backticks, eval, or any other executable code appear in the top-level scope. All source array values are simple strings with variable interpolation that does not trigger execution. Functions (prepare, build, package_*) are defined but not called during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD poses no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No executable code in global scope; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No executable code in global scope; safe to source.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, horizon-icon.svg...
[0/7] Reviewing .SRCINFO, horizon-icon.svg, PKGBUILD...
[0/7] Reviewing .SRCINFO, horizon-icon.svg, PKGBUILD, horizon-usb.service...
[1/7] Reviewing .SRCINFO, PKGBUILD, horizon-usb.service...
! Reviewed horizon-icon.svg. Status: SKIPPED -- Skipping binary file: horizon-icon.svg
LLM auditresponse for horizon-usb.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the Omnissa Horizon USB daemon. It defines a forking service that starts the horizon-eucusbarbitrator executable from the expected installation path under /usr/lib/omnissa/horizon/usb/. The `ConditionPathExists` directive checks for the presence of USB sysfs entries, which is a normal prerequisite for USB-related services. There are no suspicious commands, network operations, obfuscated content, or any behavior that deviates from conventional packaging or legitimate system administration. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard systemd service file, no security concerns.</summary>
</security_assessment>

[2/7] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed horizon-usb.service. Status: SAFE -- Standard systemd service file, no security concerns.
[2/7] Reviewing .SRCINFO, PKGBUILD, omnissa-horizon-client.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata file describing the package structure, sources, checksums, dependencies, and subpackages for the `omnissa-horizon-client` AUR package. All sources point to the official omnissa.com download server with valid SHA256 checksums. There are no obfuscated commands, no suspicious network requests, no encoded scripts, and no operations that deviate from standard AUR packaging practices. The file contains only declarative information and does not execute any code. No evidence of a supply-chain attack or malicious behavior is present.
</details>
<evidence>
</evidence>
<summary>Metadata only, no executable content.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only, no executable content.
[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a pre‑binary client. The source tarball is fetched over HTTPS from the official Omnissa download server (download3.omnissa.com) with a fixed SHA‑256 checksum. There are no obfuscated commands, no unexpected network requests, and no execution of fetched code beyond standard extraction and installation steps. The package splits a vendor-supplied bundle into several sub‑packages, replaces bundled libraries with system equivalents, creates symlinks, and installs a systemd service unit and icons. No evidence of supply‑chain attack or malicious injection is present.
</details>
<evidence></evidence>
<summary>Standard binary package with pinned checksums and no malicious behavior.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
[4/7] Reviewing omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary package with pinned checksums and no malicious behavior.
LLM auditresponse for omnissa-horizon-usb.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux .install script for the omnissa-horizon-usb package. It only contains a `post_install()` function that echoes a user-facing message about enabling the `horizon-usb.service` systemd unit. There are no network requests, no execution of downloaded content, no obfuscated code, no file operations beyond standard output, and no data exfiltration. The content is entirely benign and follows normal packaging practices.
</details>
<evidence>
</evidence>
<summary>Standard install script with user instructions only.</summary>
</security_assessment>

[5/7] Reviewing omnissa-horizon-client.install, view-localhost.rr...
+ Reviewed omnissa-horizon-usb.install. Status: SAFE -- Standard install script with user instructions only.
LLM auditresponse for view-localhost.rr:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a static configuration snippet in JSON-like format (though using `&quot;` for quotes). It defines a key with type and name, and an address of `[127, 0, 0, 2]`, which is a loopback address. There is no executable code, no network requests, no file operations, no obfuscation, and no deviation from expected package data. It appears to be a simple routing or configuration entry for the application. No security issues are present.
</details>
<evidence></evidence>
<summary>Safe configuration file with no malicious content.</summary>
</security_assessment>

[6/7] Reviewing omnissa-horizon-client.install...
+ Reviewed view-localhost.rr. Status: SAFE -- Safe configuration file with no malicious content.
LLM auditresponse for omnissa-horizon-client.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux .install script for the Omnissa Horizon client package. It contains three functions: `EULA` displays a license acknowledgment message; `hosts_remove` removes lines matching `view-localhost` from `/etc/hosts`; `post_install`, `post_upgrade`, and `post_remove` call these functions as appropriate during package lifecycle events.  
Modifying `/etc/hosts` is expected cleanup behavior for a Horizon client that may add such entries during operation. There is no obfuscation, no network requests, no data exfiltration, and no execution of downloaded content. The script follows normal packaging conventions and poses no security threat.
</details>
<evidence></evidence>
<summary>Standard install script with safe host cleanup.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed omnissa-horizon-client.install. Status: SAFE -- Standard install script with safe host cleanup.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon-icon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,986
  Completion Tokens: 2,470
  Total Tokens: 26,456
  Total Cost: $0.002603
  Execution Time: 50.64 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon-icon.svg: [SKIPPED] Skipping binary file: horizon-icon.svg
