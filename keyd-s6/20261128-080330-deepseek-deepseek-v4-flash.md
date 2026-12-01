---
package: keyd-s6
pkgver: 2.6.0.r2.f564288
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 18467
completion_tokens: 3857
total_tokens: 22324
cost: 0.00235629
execution_time: 14.54
files_reviewed: 7
files_skipped: 0
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T08:03:30Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no malicious content.
  - file: Makefile.patch
    status: safe
    summary: Standard init system adaptation patch, no malicious code.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore for an AUR package.
  - file: keyd.conf
    status: safe
    summary: Simple config file, no malicious content.
  - file: keyd.run
    status: safe
    summary: Standard s6 service wrapper, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR package; no malicious behavior detected.
  - file: keyd.install
    status: safe
    summary: Standard post-install/remove user group management.
---

Materializing keyd-s6 from local mirror...
Cloning https://aur.archlinux.org/keyd-s6.git...
Cloned keyd-s6
Analyzing keyd-s6 AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions, arrays, and function declarations at the top level. There are no command substitutions, backticks, or any executable statements that would run during `makepkg --printsrcinfo`. The `pkgver()` function contains shell code, but it is defined as a function and is not called during the sourcing step. Therefore, running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .gitignore...
[0/7] Reviewing .SRCINFO, .gitignore, Makefile.patch...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a metadata file (.SRCINFO) describing the package. It declares sources from the project's own upstream Git repository plus local configuration files. All checksums are SKIP, which is standard practice for VCS sources. No commands, obfuscated code, or unexpected network destinations are present. No evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard metadata file, no malicious content.</summary>
</security_assessment>

[0/7] Reviewing .SRCINFO, .gitignore, Makefile.patch, PKGBUILD...
[1/7] Reviewing .gitignore, Makefile.patch, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no malicious content.
LLM auditresponse for Makefile.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch modifies the upstream Makefile to remove systemd-related installation steps (service files, sysusers.d, group creation) and adapts the uninstall target accordingly. This is standard practice for packaging software with an alternative init system like s6. The changes are transparent, well-defined, and contain no obfuscated code, network operations, or suspicious system modifications. There is no evidence of malicious intent or supply chain attack.
</details>
<evidence></evidence>
<summary>Standard init system adaptation patch, no malicious code.</summary>
</security_assessment>

[2/7] Reviewing .gitignore, PKGBUILD...
+ Reviewed Makefile.patch. Status: SAFE -- Standard init system adaptation patch, no malicious code.
[2/7] Reviewing .gitignore, PKGBUILD, keyd.conf...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This .gitignore file contains standard patterns for ignoring build artifacts (`pkg/`, `src/`, `*.pkg.tar*`) and the upstream source directory (`keyd/`). There is no executable code, network requests, obfuscation, or any suspicious behavior. It is a routine part of AUR package maintenance.
</details>
<evidence></evidence>
<summary>Standard .gitignore for an AUR package.</summary>
</security_assessment>

[2/7] Reviewing .gitignore, PKGBUILD, keyd.conf, keyd.install...
[3/7] Reviewing PKGBUILD, keyd.conf, keyd.install...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore for an AUR package.
LLM auditresponse for keyd.conf:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a simple configuration file for the keyd s6 service. It defines a single variable `OPTS` with an empty value. There is no code execution, no network activity, no obfuscation, and no file modifications. The file serves its intended purpose of allowing optional arguments to be passed to the keyd daemon. No security concerns.
</details>
<evidence></evidence>
<summary>Simple config file, no malicious content.</summary>
</security_assessment>

[4/7] Reviewing PKGBUILD, keyd.install...
+ Reviewed keyd.conf. Status: SAFE -- Simple config file, no malicious content.
[4/7] Reviewing PKGBUILD, keyd.install, keyd.run...
LLM auditresponse for keyd.run:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard s6 service wrapper. It reads configuration from `/etc/s6/config/keyd.conf` using `envfile`, imports the `OPTS` variable, and then executes `/usr/bin/keyd` with those options. There are no network requests, obfuscated code, dangerous commands, or deviations from expected packaging practices. The file performs only the routine task of launching the keyd daemon with user-provided options, consistent with its purpose as a service finit for s6.
</details>
<evidence>
</evidence>
<summary>Standard s6 service wrapper, no security issues.</summary>
</security_assessment>

[5/7] Reviewing PKGBUILD, keyd.install...
+ Reviewed keyd.run. Status: SAFE -- Standard s6 service wrapper, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a key remapping daemon (`keyd`) adapted for the `s6` init system. The source is fetched from the official upstream GitHub repository via git, which is expected. All checksums are set to `SKIP`, which is normal for VCS sources and not indicative of malice. The build process applies a local patch, runs `make`, and installs files including a configuration file and s6 service scripts. There are no obfuscated commands, no unexpected network requests, no dangerous operations like `curl|bash`, and no attempts to exfiltrate data or tamper with system files. The package provides its own service runner and config, which is consistent with its purpose. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard AUR package; no malicious behavior detected.</summary>
</security_assessment>

[6/7] Reviewing keyd.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR package; no malicious behavior detected.
LLM auditresponse for keyd.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux `.install` script run by pacman during package installation and removal. It solely manages a system group (`keyd`) that the upstream keyd daemon requires for granting non-root users permission to use application-specific keyboard mappings. 

`post_install()` creates the group idempotently with `groupadd -f`, and `post_remove()` cleans it up with `groupdel`. There are no network requests, obfuscated commands, unusual file operations, or execution of fetched code. The behavior is exactly what is expected for an input-method daemon package and poses no supply-chain security risk.
</details>
<evidence></evidence>
<summary>Standard post-install/remove user group management.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed keyd.install. Status: SAFE -- Standard post-install/remove user group management.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 18,467
  Completion Tokens: 3,857
  Total Tokens: 22,324
  Total Cost: $0.002356
  Execution Time: 14.54 seconds

Final Status: SAFE


No issues found.
