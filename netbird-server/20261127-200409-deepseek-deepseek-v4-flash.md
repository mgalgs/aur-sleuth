---
package: netbird-server
pkgbase: netbird
pkgver: 0.84.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 19329
completion_tokens: 4040
total_tokens: 23369
cost: 0.00246681
execution_time: 38.08
files_reviewed: 7
files_skipped: 0
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T20:04:08Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR .SRCINFO file with no malicious content.
  - file: LICENSE
    status: safe
    summary: Plain license file, no security issues.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for version tracking; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious content detected.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: REUSE.toml
    status: safe
    summary: Static metadata file, no executable content.
  - file: netbird-server.service
    status: safe
    summary: Standard systemd service unit with no malicious content.
---

netbird-server is built from netbird
Materializing netbird-server from local mirror...
Materialized netbird-server
Analyzing netbird-server AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD was analyzed for immediate execution threats arising from sourcing the file. The global/top-level scope consists entirely of standard parameter assignments and array definitions (`pkgbase`, `pkgname`, `pkgver`, `pkgrel`, `url`, `arch`, `makedepends`, `source`, `sha256sums`). No command substitution (`$()`, backticks), arithmetic expansion, function calls, `source`/`.` instructions, `eval`, `exec`, or immediate network requests are present in the global scope. All build logic, dependency operations, and file installations are properly encapsulated within shell functions (`prepare`, `build`, `check`, `package_netbird`, `package_netbird-server`), which are explicitly NOT executed during the `makepkg --printsrcinfo` step. Therefore, sourcing this file to run `--printsrcinfo` presents no immediate security risk.
</details>
<evidence>
</evidence>
<summary>Global scope is entirely static.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Global scope is entirely static.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .nvchecker.toml...
[0/7] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard metadata descriptor for Arch Linux packages. It lists two package variants (netbird and netbird-server) sourced from the official netbirdio GitHub repository. Both source tarballs have explicit SHA-256 checksums, and no code is executed or hidden within this file. There is no evidence of obfuscation, unexpected network requests, or file operations. The file simply declares package metadata, dependencies, and sources in the normal AUR format.
</details>
<evidence></evidence>
<summary>Standard AUR .SRCINFO file with no malicious content.</summary>
</security_assessment>

[1/7] Reviewing .nvchecker.toml, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR .SRCINFO file with no malicious content.
[1/7] Reviewing .nvchecker.toml, LICENSE, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard permissive software license (ISC-style), containing only a copyright notice and permission/warranty disclaimer text. There is no executable code, no network operations, no obfuscation, and no system modification commands. It poses no security risk.
</details>
<evidence>
</evidence>
<summary>Plain license file, no security issues.</summary>
</security_assessment>

[2/7] Reviewing .nvchecker.toml, LICENSE...
+ Reviewed LICENSE. Status: SAFE -- Plain license file, no security issues.
[2/7] Reviewing .nvchecker.toml, LICENSE, PKGBUILD...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard configuration file for nvchecker, a tool that monitors upstream releases. It simply instructs nvchecker to check the GitHub repository `netbirdio/netbird` for the latest release with a `v` prefix. There is no executable code, no network requests initiated by this file itself, and no obfuscation or suspicious content. It is a benign metadata file used for version tracking.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for version tracking; no malicious content.</summary>
</security_assessment>

[2/7] Reviewing .nvchecker.toml, LICENSE, PKGBUILD, REUSE.toml...
[3/7] Reviewing LICENSE, PKGBUILD, REUSE.toml...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for version tracking; no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard packaging file for the Netbird overlay network application. It sources the upstream tarball from the official GitHub repository with a pinned version and provides SHA-256 checksums for integrity verification. The build process uses Go compilation with standard flags, and the package functions install binaries, licenses, completion scripts, and configuration files into normal system directories. There are no obfuscated commands, unexpected network requests, or any code that deviates from normal packaging practices. All operations are consistent with the application's stated purpose as a WireGuard-based overlay network.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious content detected.</summary>
</security_assessment>

[3/7] Reviewing LICENSE, PKGBUILD, REUSE.toml, netbird-server.service...
[4/7] Reviewing LICENSE, REUSE.toml, netbird-server.service...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious content detected.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard MIT-style license file attributed to Arch Linux Contributors. It contains no executable code, no network requests, no file operations, and no obfuscated content. It is a typical license file found in open-source software distributions and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[5/7] Reviewing REUSE.toml, netbird-server.service...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `REUSE.toml` is a configuration file for the REUSE specification, which standardizes copyright and license headers in source repositories. It contains only metadata: a version field and an annotation stanza that lists file path globs, along with `SPDX-FileCopyrightText` and `SPDX-License-Identifier` values. There is no executable code, no network requests, no file operations, no obfuscation, and no system modifications. It poses no security risk.
</details>
<evidence></evidence>
<summary>Static metadata file, no executable content.</summary>
</security_assessment>

[6/7] Reviewing netbird-server.service...
+ Reviewed REUSE.toml. Status: SAFE -- Static metadata file, no executable content.
LLM auditresponse for netbird-server.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the Netbird combined server. It defines a service that runs `/usr/bin/netbird-server` with a configuration file, includes typical restart behavior, and applies extensive systemd sandboxing/hardening options (e.g., `NoNewPrivileges`, `ProtectHome`, `ProtectSystem`). There are no network requests, file downloads, encoded commands, or any other malicious indicators. The file is entirely legitimate and follows best practices for service hardening.
</details>
<evidence></evidence>
<summary>Standard systemd service unit with no malicious content.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed netbird-server.service. Status: SAFE -- Standard systemd service unit with no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 19,329
  Completion Tokens: 4,040
  Total Tokens: 23,369
  Total Cost: $0.002467
  Execution Time: 38.08 seconds

Final Status: SAFE


No issues found.
