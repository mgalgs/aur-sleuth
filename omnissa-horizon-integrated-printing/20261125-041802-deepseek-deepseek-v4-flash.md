---
package: omnissa-horizon-integrated-printing
pkgbase: omnissa-horizon-client
pkgver: 2609
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 24000
completion_tokens: 3035
total_tokens: 27035
cost: 0.00270630
execution_time: 40.42
files_reviewed: 6
files_skipped: 1
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:18:02Z
file_verdicts:
  - file: horizon-icon.svg
    status: skipped
    summary: "Skipping binary file: horizon-icon.svg"
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD; no malicious activity detected.
  - file: horizon-usb.service
    status: safe
    summary: Standard systemd service unit, no security issues.
  - file: view-localhost.rr
    status: safe
    summary: Simple configuration file; no malicious content.
  - file: omnissa-horizon-usb.install
    status: safe
    summary: Informational install script, no security issues.
  - file: omnissa-horizon-client.install
    status: safe
    summary: Standard .install script, no malicious code.
---

omnissa-horizon-integrated-printing is built from omnissa-horizon-client
Materializing omnissa-horizon-integrated-printing from local mirror...
Materialized omnissa-horizon-integrated-printing
Analyzing omnissa-horizon-integrated-printing AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope consists solely of variable definitions (strings, arrays) and function definitions. No command substitution (`$()` or backticks) or any other executable code appears outside of function bodies. The `makepkg --printsrcinfo` command only sources this top-level scope, which does not perform any network requests, file writes, or system modifications. Therefore, running this command is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; safe to parse.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing horizon-icon.svg...
[0/7] Reviewing horizon-icon.svg, PKGBUILD...
[0/7] Reviewing horizon-icon.svg, PKGBUILD, .SRCINFO...
[0/7] Reviewing horizon-icon.svg, PKGBUILD, .SRCINFO, horizon-usb.service...
[1/7] Reviewing PKGBUILD, .SRCINFO, horizon-usb.service...
! Reviewed horizon-icon.svg. Status: SKIPPED -- Skipping binary file: horizon-icon.svg
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard AUR metadata definition. It references the official Omnissa download URL and provides SHA256 checksums for all sources. Dependencies, conflicts, and replacements are appropriate for rebranding VMware Horizon packages. No obfuscated code, suspicious network destinations, or dangerous commands are present. The file is consistent with legitimate packaging practices.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security issues.</summary>
</security_assessment>

[1/7] Reviewing PKGBUILD, .SRCINFO, horizon-usb.service, omnissa-horizon-client.install...
[2/7] Reviewing PKGBUILD, horizon-usb.service, omnissa-horizon-client.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard packaging conventions for a proprietary binary application. It downloads the official upstream source tarball from Omnissa's legitimate download domain (<code>download3.omnissa.com</code>) and verifies it with a fixed SHA-256 checksum (no SKIP). All subsequent operations—extracting bundled tarballs, installing file associations, multimedia redirection, printing, scanner, serial port, and USB components—are normal, expected steps for packaging the Omnissa Horizon Client suite.  

No obfuscated commands, unexpected network requests, data exfiltration, backdoors, or unusual system modifications are present. The script does not execute any code from untrusted sources at build time (no `git pull` or `curl|bash`). Commented warnings about library removal are purely documentation. The PKGBUILD is clean and follows AUR best practices.
</details>
<evidence>
</evidence>
<summary>Standard AUR PKGBUILD; no malicious activity detected.</summary>
</security_assessment>

[2/7] Reviewing PKGBUILD, horizon-usb.service, omnissa-horizon-client.install, omnissa-horizon-usb.install...
[3/7] Reviewing horizon-usb.service, omnissa-horizon-client.install, omnissa-horizon-usb.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD; no malicious activity detected.
LLM auditresponse for horizon-usb.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard systemd service unit for starting the Omnissa Horizon USB daemon. It specifies a legitimate binary path under `/usr/lib/omnissa/` and includes a `ConditionPathExists` check for USB sysfs, which is normal for USB-related services. No obfuscated code, network requests, or dangerous operations are present. The file contains no executable logic and follows expected packaging practices.
</details>
<evidence>
</evidence>
<summary>Standard systemd service unit, no security issues.</summary>
</security_assessment>

[4/7] Reviewing omnissa-horizon-client.install, omnissa-horizon-usb.install...
+ Reviewed horizon-usb.service. Status: SAFE -- Standard systemd service unit, no security issues.
[4/7] Reviewing omnissa-horizon-client.install, omnissa-horizon-usb.install, view-localhost.rr...
LLM auditresponse for view-localhost.rr:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a JSON configuration snippet defining a key named &quot;view-localhost&quot; and an IPv4 address (127.0.0.2). It contains no executable code, network requests, obfuscation, or system modifications. The non-standard loopback address is likely an application-specific configuration for local network handling within the integrated printing service. No evidence of supply chain attack or malicious intent.
</details>
<evidence></evidence>
<summary>Simple configuration file; no malicious content.</summary>
</security_assessment>

[5/7] Reviewing omnissa-horizon-client.install, omnissa-horizon-usb.install...
+ Reviewed view-localhost.rr. Status: SAFE -- Simple configuration file; no malicious content.
LLM auditresponse for omnissa-horizon-usb.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is an install script that only prints informational messages to the user about enabling a systemd service. No commands beyond `echo` are used, no network requests, file modifications, or obfuscated code. The content is consistent with standard AUR packaging practices for notifying users of post-install steps.
</details>
<evidence></evidence>
<summary>Informational install script, no security issues.</summary>
</security_assessment>

[6/7] Reviewing omnissa-horizon-client.install...
+ Reviewed omnissa-horizon-usb.install. Status: SAFE -- Informational install script, no security issues.
LLM auditresponse for omnissa-horizon-client.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Arch Linux package install script for the Omnissa Horizon Client. It performs two routine actions: displaying an EULA notice on installation, and removing a `view-localhost` entry from `/etc/hosts` during upgrade or removal. The `/etc/hosts` modification is expected for Horizon clients that manage a localhost mapping for integrated printing. There is no obfuscation, no network requests, no execution of untrusted code, and no exfiltration of data. The script follows normal AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard .install script, no malicious code.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed omnissa-horizon-client.install. Status: SAFE -- Standard .install script, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: horizon-icon.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 24,000
  Completion Tokens: 3,035
  Total Tokens: 27,035
  Total Cost: $0.002706
  Execution Time: 40.42 seconds

Final Status: SAFE


No issues found.


Audit Skips:

horizon-icon.svg: [SKIPPED] Skipping binary file: horizon-icon.svg
