---
package: omnissa-horizon-usb
pkgbase: omnissa-horizon-client
pkgver: 2609
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23986
completion_tokens: 2633
total_tokens: 26619
cost: 0.00263268
execution_time: 40.02
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T08:08:17Z
file_verdicts:
  - file: horizon-icon.svg
    status: skipped
    summary: "Skipping binary file: horizon-icon.svg"
  - file: horizon-usb.service
    status: safe
    summary: Standard systemd service unit; no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file; no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned source; no malicious content.
  - file: omnissa-horizon-usb.install
    status: safe
    summary: Informational post-install message, no malicious code.
  - file: view-localhost.rr
    status: safe
    summary: Static config file with no security concerns.
  - file: omnissa-horizon-client.install
    status: safe
    summary: Clean install script with expected cleanup of localhost entry.
---

omnissa-horizon-usb is built from omnissa-horizon-client
Materializing omnissa-horizon-usb from local mirror...
Materialized omnissa-horizon-usb
Analyzing omnissa-horizon-usb AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable and array definitions in its top-level scope. There are no command substitutions, backticks, or immediately-executing expressions that would run during sourcing. All code with potential side effects (file operations, downloads, etc.) is confined within `prepare()`, `build()`, or `package()` functions, which are never executed by `makepkg --printsrcinfo`. Therefore, running this command poses no risk.
</details>
<evidence></evidence>
<summary>No dangerous top-level code in PKGBUILD.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code in PKGBUILD.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, PKGBUILD...
[0/7] Reviewing .SRCINFO, PKGBUILD, horizon-icon.svg...
[0/7] Reviewing .SRCINFO, PKGBUILD, horizon-icon.svg, horizon-usb.service...
[1/7] Reviewing .SRCINFO, PKGBUILD, horizon-usb.service...
! Reviewed horizon-icon.svg. Status: SKIPPED -- Skipping binary file: horizon-icon.svg
LLM auditresponse for horizon-usb.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the Omnissa Horizon USB daemon. It defines a forking service that executes a binary at `/usr/lib/omnissa/horizon/usb/horizon-eucusbarbitrator` when `/sys/bus/usb/devices/usb1` exists. There are no suspicious commands, network requests, obfuscated code, or unexpected file operations. The file follows normal packaging practices for a systemd service and does not contain any signs of supply-chain compromise or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard systemd service unit; no malicious content.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, PKGBUILD, horizon-usb.service, omnissa-horizon-client.install...
[2/7] Reviewing .SRCINFO, PKGBUILD, omnissa-horizon-client.install...
+ Reviewed horizon-usb.service. Status: SAFE -- Standard systemd service unit; no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a standard Arch Linux package metadata file containing only declarative fields: package name, version, dependencies, sources, and checksums. The sources point to the official Omnissa download server (`download3.omnissa.com`) and include SHA-256 checksums for integrity verification. The file contains no executable code, no obfuscated strings, no network calls beyond the declared source URLs, and no suspicious operations. It describes a legitimate AUR package for the Omnissa Horizon Client, following normal packaging conventions.
</details>
<evidence></evidence>
<summary>Standard metadata file; no security issues.</summary>
</security_assessment>

[2/7] Reviewing .SRCINFO, PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install...
[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file; no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard Arch Linux package build file for the Omnissa Horizon Client. It downloads the official upstream tarball from `download3.omnissa.com` with a pinned SHA256 checksum. The build process extracts bundled tarballs, removes duplicate libraries, generates icons using `resvg` and `oxipng` (declared in `makedepends`), and installs files into the package directory. All commands are standard packaging operations (tar, mv, rm, sed, install, ln, cp). There are no obfuscated commands, no unexpected network requests, no execution of downloaded code beyond the declared upstream source, and no exfiltration or backdoor mechanisms. The package splits into multiple subpackages and provides a systemd service file for USB redirection, which aligns with the intended functionality. No malicious behavior detected.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned source; no malicious content.</summary>
</security_assessment>

[3/7] Reviewing PKGBUILD, omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
[4/7] Reviewing omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned source; no malicious content.
LLM auditresponse for omnissa-horizon-usb.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux `.install` script that only prints informational messages to the user. It contains no network requests, file operations, code execution, or any other potentially dangerous behavior. It simply advises the user to enable a systemd service manually.
</details>
<evidence></evidence>
<summary>Informational post-install message, no malicious code.</summary>
</security_assessment>

[5/7] Reviewing omnissa-horizon-client.install, view-localhost.rr...
+ Reviewed omnissa-horizon-usb.install. Status: SAFE -- Informational post-install message, no malicious code.
LLM auditresponse for view-localhost.rr:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a simple JSON configuration snippet that defines a key named "view-localhost" and an IPv4 address of 127.0.0.2. It appears to be a static configuration file, likely used to redirect network traffic to the local loopback interface for the USB-over-IP functionality of the Omnissa Horizon package. There is no executable code, no network requests, no obfuscation, and no system modifications. The content is benign and consistent with expected packaging practices.
</details>
<evidence></evidence>
<summary>Static config file with no security concerns.</summary>
</security_assessment>

[6/7] Reviewing omnissa-horizon-client.install...
+ Reviewed view-localhost.rr. Status: SAFE -- Static config file with no security concerns.
LLM auditresponse for omnissa-horizon-client.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux package install script (`omnissa-horizon-client.install`). It provides three hooks:  
- `post_install` displays a EULA reminder (informational only).  
- `post_upgrade` and `post_remove` run `hosts_remove()`, which removes any line containing `view-localhost` from `/etc/hosts`.  

The `view-localhost` hostname is a well-known entry used by VMware Horizon View (and its Omnissa fork) to support USB redirection and other client‑side features. Removing this entry on upgrade or removal is a normal, expected cleanup operation that does not harm system integrity or exfiltrate data.  

The script uses only `sed` in a safe, well-defined manner. There are no network requests, encoded payloads, dangerous commands (`eval`, `curl`/`wget` to unknown hosts), or any other signs of malicious injection. The code is entirely routine for a VDI client package.
</details>
<evidence></evidence>
<summary>Clean install script with expected cleanup of localhost entry.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed omnissa-horizon-client.install. Status: SAFE -- Clean install script with expected cleanup of localhost entry.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon-icon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,986
  Completion Tokens: 2,633
  Total Tokens: 26,619
  Total Cost: $0.002633
  Execution Time: 40.02 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon-icon.svg: [SKIPPED] Skipping binary file: horizon-icon.svg
