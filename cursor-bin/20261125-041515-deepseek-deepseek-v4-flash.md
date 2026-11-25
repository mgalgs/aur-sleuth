---
package: cursor-bin
pkgver: 3.32.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13013
completion_tokens: 2840
total_tokens: 15853
cost: 0.00168237
execution_time: 35.19
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:15:15Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Safe .gitignore file with no security concerns
  - file: rg.sh
    status: safe
    summary: Simple argument substitution wrapper for ripgrep, safe.
  - file: .SRCINFO
    status: safe
    summary: Metadata file, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for a prebuilt app; no malicious behavior found.
---

Materializing cursor-bin from local mirror...
Materialized cursor-bin
Analyzing cursor-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only safe top-level variable definitions and a function declaration (`package()`). No commands, command substitutions, or other executable code appear in the global scope. `makepkg --printsrcinfo` will source this file and only evaluate these variable assignments and the function definition, none of which perform any network requests, download and execute code, exfiltrate data, or modify the system. The `source()` array is merely a list of URLs and is not downloaded during parsing. Therefore, running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence>
</evidence>
<summary>No dangerous top-level code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code found.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .gitignore...
[0/4] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` used to exclude build artifacts and generated files from version control. It contains only file and directory patterns, no executable code, no network requests, and no system modifications. This is normal packaging practice and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Safe .gitignore file with no security concerns</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Safe .gitignore file with no security concerns
[1/4] Reviewing .SRCINFO, PKGBUILD, rg.sh...
LLM auditresponse for rg.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script `rg.sh` is a simple wrapper that replaces the argument `--cursor-ignore` with `--ignore-file` before executing `/usr/bin/rg` (ripgrep). This is a common pattern in AUR packages to adapt command-line options for compatibility. There are no network requests, obfuscated code, unusual file operations, or any behavior that deviates from standard packaging practices. The substitution is purely textual and does not introduce any dynamic or dangerous operations.
</details>
<evidence></evidence>
<summary>Simple argument substitution wrapper for ripgrep, safe.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed rg.sh. Status: SAFE -- Simple argument substitution wrapper for ripgrep, safe.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file contains only package metadata (name, version, dependencies, sources, and checksums) for the cursor-bin AUR package. All external sources are from the official Cursor downloads domain or the Arch Linux GitLab packaging repository, and each source has a corresponding SHA-512 checksum (none are `SKIP`). The file contains no executable code, obfuscated strings, or suspicious directives. The local source `rg.sh` is referenced with a checksum, which is a normal practice for AUR helper scripts. There is no evidence of any supply-chain attack or malicious behavior in this file.
</details>
<evidence></evidence>
<summary>Metadata file, no malicious content.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata file, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD downloads a prebuilt `.deb` from the official Cursor downloads server (`downloads.cursor.com`) and applies standard repackaging steps. All other source files come from the Arch Linux GitLab (`gitlab.archlinux.org`) or the local source directory (`rg.sh`), which are trusted. Checksums are provided for all non-VCS sources (the `.deb` has an explicit `sha512sums[0]`, not SKIP). The `package()` function only extracts, moves files, creates symlinks, and installs adapted launcher scripts. There is no execution of fetched code, no obfuscation, no suspicious network requests, and no attempt to exfiltrate data or modify system files outside the package&apos;s own installation paths. The use of `rg.sh` is a local helper script included in the AUR repository; without seeing its content there is no evidence of malice within the PKGBUILD itself. All operations are consistent with normal AUR packaging for a prebuilt binary application.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for a prebuilt app; no malicious behavior found.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for a prebuilt app; no malicious behavior found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,013
  Completion Tokens: 2,840
  Total Tokens: 15,853
  Total Cost: $0.001682
  Execution Time: 35.19 seconds

Final Status: SAFE


No issues found.
