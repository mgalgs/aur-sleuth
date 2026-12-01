---
package: whatson-bin
pkgver: 2.0.57
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15881
completion_tokens: 2455
total_tokens: 18336
cost: 0.00187119
execution_time: 15.82
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T04:03:07Z
file_verdicts:
  - file: whatson-bin.install
    status: safe
    summary: Benign .install script with only informational messages.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file with no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with pinned sources and checksums.
  - file: whatson.sysusers
    status: safe
    summary: Standard systemd sysusers file, no malicious content.
  - file: whatson.tmpfiles
    status: safe
    summary: Standard tmpfiles config, no security concerns.
---

Materializing whatson-bin from local mirror...
Cloning https://aur.archlinux.org/whatson-bin.git...
Cloned whatson-bin
Analyzing whatson-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope consists solely of variable assignments, array definitions, and string interpolation (e.g., `${pkgver}`). There are no command substitutions, function calls, or executable statements that would run when the file is sourced. All potentially dangerous operations (file extraction, installation) are confined to `prepare()`, `build()`, and `package()` functions, which are not executed during `makepkg --printsrcinfo`. The `source` array uses variable interpolation with predefined variables and points to the package's official GitHub release URLs — this is normal and inert at parse time. No code in the top-level scope performs network access, file writes, or system modifications.
</details>
<evidence></evidence>
<summary>Top-level only variable definitions, safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level only variable definitions, safe to parse.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, PKGBUILD...
[0/5] Reviewing .SRCINFO, PKGBUILD, whatson-bin.install...
LLM auditresponse for whatson-bin.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR `.install` script that prints informational messages to the user during package installation and upgrade. It contains only `cat` commands with heredocs, which are used to display post-installation instructions. There are no dangerous operations such as network requests, file manipulation, execution of external code, or any other suspicious behavior. The messages are purely advisory, guiding the user on configuration and service management. No security concerns are present.
</details>
<evidence></evidence>
<summary>Benign .install script with only informational messages.</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, PKGBUILD, whatson-bin.install, whatson.sysusers...
[1/5] Reviewing .SRCINFO, PKGBUILD, whatson.sysusers...
+ Reviewed whatson-bin.install. Status: SAFE -- Benign .install script with only informational messages.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR .SRCINFO metadata file for the `whatson-bin` package. It declares package metadata, dependencies, and sources with SHA-256 checksums. All sources point to the official GitHub releases page of the upstream project (`https://github.com/Jbsco/whatsOn/releases/`). There is no executable code, no obfuscation, no suspicious network requests, and no deviation from normal packaging practices. The file is entirely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file with no malicious content.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, PKGBUILD, whatson.sysusers, whatson.tmpfiles...
[2/5] Reviewing PKGBUILD, whatson.sysusers, whatson.tmpfiles...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file with no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a straightforward packaging script for the `whatson-bin` AUR package. It downloads three prebuilt release artifacts (server, Linux desktop, and Windows desktop) from the project's own GitHub releases page, all with pinned version and SHA-256 checksums. The package function installs the server binary, web frontend, clients, systemd units, sysusers/tmpfiles configuration, and example config files. No obfuscated code, no unexpected network requests, no dangerous commands like eval or curl|bash, and no exfiltration of data. The Windows `.zip` file is included only as a client artifact served by the application, not executed during build or install. All operations are standard for a binary package.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with pinned sources and checksums.</summary>
</security_assessment>

[3/5] Reviewing whatson.sysusers, whatson.tmpfiles...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with pinned sources and checksums.
LLM auditresponse for whatson.sysusers:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `whatson.sysusers` is a standard systemd-sysusers configuration file. It creates a system user `whatson` with home directory `/var/lib/whatson` and the comment `whatsOn`. There is no obfuscation, no network activity, no execution of commands, no file operations beyond user creation, and no deviation from normal packaging practices for a service account. The `&quot;` encoding of the comment string is harmless and does not introduce any security risk. The file does not contain any element of a supply-chain attack.
</details>
<evidence></evidence>
<summary>Standard systemd sysusers file, no malicious content.</summary>
</security_assessment>

[4/5] Reviewing whatson.tmpfiles...
+ Reviewed whatson.sysusers. Status: SAFE -- Standard systemd sysusers file, no malicious content.
LLM auditresponse for whatson.tmpfiles:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd tmpfiles.d configuration file. It creates a directory `/etc/whatson` with appropriate ownership and permissions, and conditionally copies a default configuration file from `/usr/share/whatson/channels.yaml` into that directory. These are expected packaging practices for ensuring the service has its required configuration directory and default config. There is no network access, code execution, obfuscation, or any other malicious behavior.
</details>
<evidence></evidence>
<summary>Standard tmpfiles config, no security concerns.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed whatson.tmpfiles. Status: SAFE -- Standard tmpfiles config, no security concerns.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,881
  Completion Tokens: 2,455
  Total Tokens: 18,336
  Total Cost: $0.001871
  Execution Time: 15.82 seconds

Final Status: SAFE


No issues found.
