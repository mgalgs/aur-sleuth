---
package: netbird-server
pkgbase: netbird
pkgver: 0.83.2
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 19387
completion_tokens: 2637
total_tokens: 22024
cost: 0.00221949
execution_time: 67.81
files_reviewed: 7
files_skipped: 0
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T08:05:24Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious code.
  - file: LICENSE
    status: safe
    summary: Plain license text, no security concerns.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config; no malicious content.
  - file: REUSE.toml
    status: safe
    summary: Benign REUSE configuration file with no security concerns.
  - file: netbird-server.service
    status: safe
    summary: Standard systemd service unit with no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no signs of malicious code.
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
The PKGBUILD contains only standard global variable definitions (pkgbase, pkgname, pkgver, source, sha256sums, etc.) and function definitions for prepare(), build(), check(), package_netbird(), and package_netbird-server(). There are no top-level command substitutions, backtick executions, or dangerous operations that would execute during `makepkg --printsrcinfo`. The source array uses a typical GitHub archive URL with version variable expansion, which is normal. All checksums are pinned (not SKIP), though that is irrelevant for this gate. No malicious code is present in the global scope that could execute when the PKGBUILD is sourced.
</details>
<evidence></evidence>
<summary>No dangerous global-scope code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous global-scope code; safe to parse.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .nvchecker.toml...
[0/7] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text. It contains no executable code, no obfuscated content, no network requests, and no system modifications. It is a plain text license file with no security implications.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[0/7] Reviewing .SRCINFO, .nvchecker.toml, LICENSE, LICENSE...
[1/7] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard metadata file for Arch User Repository (AUR) packages. It contains no executable code, obfuscated strings, or dangerous commands. The file lists package metadata, source URLs pointing to the official GitHub repository, and SHA‑256 checksums for the tarball and the service file.  
There is no evidence of data exfiltration, backdoors, or execution of untrusted content. The sources are pinned to a specific version tag (v0.83.2) and verified by provided checksums, which is a secure packaging practice. No suspicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious code.</summary>
</security_assessment>

[2/7] Reviewing .nvchecker.toml, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious code.
[2/7] Reviewing .nvchecker.toml, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC-style software license. It contains no executable code, no network requests, no system-modifying instructions, and no obfuscated or encoded content. It is a plain text legal notice with no security implications.
</details>
<evidence></evidence>
<summary>Plain license text, no security concerns.</summary>
</security_assessment>

[2/7] Reviewing .nvchecker.toml, LICENSE, PKGBUILD, REUSE.toml...
[3/7] Reviewing .nvchecker.toml, PKGBUILD, REUSE.toml...
+ Reviewed LICENSE. Status: SAFE -- Plain license text, no security concerns.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is an nvchecker configuration file used by AUR maintainers to automatically check for new upstream releases on GitHub. It simply specifies the source type (&quot;github&quot;), the repository (&quot;netbirdio/netbird&quot;), a version prefix (&quot;v&quot;), and instructs nvchecker to use the latest GitHub release. There are no commands, no network requests outside of the declared upstream, no encoded payloads, and no file operations. The file is purely declarative and does not introduce any inobvious supply-chain risk beyond what is inherent in tracking a mutable release tag, which is standard practice for such automation. The behavior is entirely consistent with routine package maintenance.
</details>
<evidence></evidence>
<summary>Standard nvchecker config; no malicious content.</summary>
</security_assessment>

[3/7] Reviewing .nvchecker.toml, PKGBUILD, REUSE.toml, netbird-server.service...
[4/7] Reviewing PKGBUILD, REUSE.toml, netbird-server.service...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config; no malicious content.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard REUSE configuration file (REUSE.toml) used to manage copyright and licensing metadata. It contains only version info and annotations listing file patterns with SPDX copyright and license identifiers. There is no executable code, no network requests, no obfuscation, and no system modifications. This file is harmless and follows standard practices for open-source compliance.
</details>
<evidence></evidence>
<summary>Benign REUSE configuration file with no security concerns.</summary>
</security_assessment>

[5/7] Reviewing PKGBUILD, netbird-server.service...
+ Reviewed REUSE.toml. Status: SAFE -- Benign REUSE configuration file with no security concerns.
LLM auditresponse for netbird-server.service:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard systemd service unit for launching the netbird-server binary. It defines the execution command, restart policy, and sets directories for runtime, cache, configuration, logs, and state. The unit also applies a comprehensive set of systemd sandboxing/security hardening options (LockPersonality, MemoryDenyWriteExecute, NoNewPrivileges, PrivateTmp, ProtectHome, ProtectSystem, etc.) to limit the process. There are no network downloads, obfuscated code, dangerous commands, or any deviation from normal packaging practices. The file contains only configuration directives; no executable code or instructions are present.
</details>
<evidence></evidence>
<summary>Standard systemd service unit with no malicious content.</summary>
</security_assessment>

[6/7] Reviewing PKGBUILD...
+ Reviewed netbird-server.service. Status: SAFE -- Standard systemd service unit with no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices. The source is pinned to a specific version on the official GitHub repository with a sha256 checksum. The build process uses standard Go tooling (go mod download, go build) and installs binaries and auxiliary files to the expected locations. There are no obfuscated commands, no unexpected network requests, no execution of externally fetched code, and no modifications to system files outside the package's scope. The file is a clean, well-formed PKGBUILD with no evidence of supply-chain compromise.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no signs of malicious code.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no signs of malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 19,387
  Completion Tokens: 2,637
  Total Tokens: 22,024
  Total Cost: $0.002219
  Execution Time: 67.81 seconds

Final Status: SAFE


No issues found.
