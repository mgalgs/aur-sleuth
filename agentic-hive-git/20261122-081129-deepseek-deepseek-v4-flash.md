---
package: agentic-hive-git
pkgver: 0.1.0.r62.g4840de9
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11941
completion_tokens: 2618
total_tokens: 14559
cost: 0.00154593
execution_time: 23.53
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T08:11:29Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious content.
  - file: agentic-hive.install
    status: safe
    summary: Standard package install script, no malicious behavior.
---

Materializing agentic-hive-git from local mirror...
Materialized agentic-hive-git
Analyzing agentic-hive-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains variable assignments and function definitions in its global scope. All variable values are static strings or simple arrays with no command substitutions, backtick expansions, `eval`, or any other executable code that would run during sourcing. The `source` array uses normal parameter expansion (`$_pkgname` and `$url`), which is a safe string operation. The functions `pkgver()`, `check()`, and `package()` are defined but never executed by `makepkg --printsrcinfo`, which only sources the top-level scope. There is no code at global scope that downloads, runs, or exfiltrates data. The SKIP checksum on the VCS source is standard and poses no risk during this command.
</details>
<evidence></evidence>
<summary>No executable top-level code; only variable and function definitions.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No executable top-level code; only variable and function definitions.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, agentic-hive.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard Arch User Repository metadata file. It defines the package name, description, version, dependencies, and source location. All dependencies are legitimate system packages (bash, coreutils, git, sudo, systemd, etc.). The source is fetched from the project's own GitHub repository via `git+https://github.com/tctinh/agentic-hive.git`, which is the expected upstream for a `-git` package. The `sha256sums = SKIP` entry is normal and required for VCS sources. There are no suspicious network requests, obfuscated code, or dangerous commands in this file. The `install = agentic-hive.install` and `backup` entries are routine packaging elements.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues found.</summary>
</security_assessment>

[1/3] Reviewing PKGBUILD, agentic-hive.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD for `agentic-hive-git` follows standard AUR packaging practices for a VCS-flagged package. It clones the upstream repository (`https://github.com/tctinh/agentic-hive.git`) via git in the source array and uses `sha256sums=('SKIP')`, which is normal for VCS sources. There are no unexpected network requests, obfuscated commands, or dangerous operations. The `package()` function installs files from the cloned repository into standard system locations (`/usr/bin`, `/usr/share`, `/etc`, etc.) using standard `install` commands. The `check()` function runs the project's own test suite. There is no use of `eval`, `curl`, `wget`, base64 decoding, or any mechanism that would pull and execute untrusted code at build time. No evidence of exfiltration, backdoors, or tampering with files outside the package's scope was found. The absence of the `agentic-hive.install` file from the analysis scope is noted, but the PKGBUILD itself is clean.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no malicious content.</summary>
</security_assessment>

[2/3] Reviewing agentic-hive.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious content.
LLM auditresponse for agentic-hive.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard pacman .install file for the agentic-hive package. It performs routine install/upgrade/remove operations: creating system users with systemd-sysusers, setting up tmpfiles, enabling/disabling systemd services, and managing a configuration file for integration with Claude Code (`/etc/claude-code/managed-settings.json`). All operations target the package&apos;s own scope or well-known system integration points. There is no evidence of obfuscated code, external downloads, data exfiltration, or any behavior that deviates from normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard package install script, no malicious behavior.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed agentic-hive.install. Status: SAFE -- Standard package install script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,941
  Completion Tokens: 2,618
  Total Tokens: 14,559
  Total Cost: $0.001546
  Execution Time: 23.53 seconds

Final Status: SAFE


No issues found.
