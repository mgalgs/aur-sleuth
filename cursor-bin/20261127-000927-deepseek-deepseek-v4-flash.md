---
package: cursor-bin
pkgver: 3.32.10
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13100
completion_tokens: 2260
total_tokens: 15360
cost: 0.00158580
execution_time: 14.49
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T00:09:27Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Benign .gitignore file with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Legitimate repackaging of upstream binary; no malware indicators.
  - file: rg.sh
    status: safe
    summary: Safe wrapper replacing a flag argument.
---

Materializing cursor-bin from local mirror...
Materialized cursor-bin
Analyzing cursor-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and function definitions at the top level. No command substitutions, backtick executions, or function calls are present in the global scope that would execute during `makepkg --printsrcinfo`. All variable assignments (including arrays like `source` and `sha512sums`) are static strings. The `package()` function is defined but not invoked during sourcing. There is no evidence of malicious code that would run when this PKGBUILD is sourced.
</details>
<evidence>
</evidence>
<summary>No dangerous top-level execution found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level execution found.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .gitignore...
[0/4] Reviewing .gitignore, .SRCINFO...
[0/4] Reviewing .gitignore, .SRCINFO, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` file used in AUR package repositories. It lists only filenames and paths that should be ignored by git version control, such as the upstream AppImage, the built package archive, and build artifacts in the `pkg/` and `src/` directories. There is no executable code, no network requests, no obfuscation, and no system-modifying instructions. This file poses no security threat.
</details>
<evidence></evidence>
<summary>Benign .gitignore file with no security issues.</summary>
</security_assessment>

[0/4] Reviewing .gitignore, .SRCINFO, PKGBUILD, rg.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, rg.sh...
+ Reviewed .gitignore. Status: SAFE -- Benign .gitignore file with no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a metadata file describing the AUR package `cursor-bin`. It defines the package name, version, dependencies, and four source entries: the official upstream `.deb` binary from `downloads.cursor.com`, two helper scripts from the official Arch Linux packaging repository (`gitlab.archlinux.org`), and a local file `rg.sh`. All sources include SHA-512 checksums (none are `SKIP`), and no download destinations are unexpected or unrelated. No malicious code, obfuscation, or dangerous commands are present. This is a standard, correctly formatted `.SRCINFO` file with no security issues.
</details>
<evidence></evidence>
<summary>Standard metadata, no security concerns.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, rg.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for repackaging a pre-built upstream binary (Cursor editor). All file sources are legitimate: the main artifact is downloaded from the official Cursor downloads domain (`downloads.cursor.com`), and the supplementary scripts come from the Arch Linux packaging repository on GitLab, with SHA‑512 checksums provided for verification. No unnecessary network requests, encoded/obfuscated commands, or unexpected file operations are present. The `package()` function performs routine integration steps - extracting the Debian archive, creating symlinks to system binaries, and patching launcher scripts to use the system electron. There is no evidence of data exfiltration, backdoors, or execution of untrusted code.
</details>
<evidence></evidence>
<summary>Legitimate repackaging of upstream binary; no malware indicators.</summary>
</security_assessment>

[3/4] Reviewing rg.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate repackaging of upstream binary; no malware indicators.
LLM auditresponse for rg.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a simple shell wrapper for ripgrep (`/usr/bin/rg`). It replaces any occurrence of the argument `--cursor-ignore` with `--ignore-file` before passing the arguments to ripgrep. There are no network requests, no obfuscated code, no file system operations beyond executing the intended binary, and no indication of any malicious or supply-chain attack behavior. The use of `&quot;` (HTML entity) is likely an artifact of how the file was presented, but the script functions as a benign parameter translation for a tool used in the Cursor editor context.
</details>
<evidence></evidence>
<summary>Safe wrapper replacing a flag argument.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed rg.sh. Status: SAFE -- Safe wrapper replacing a flag argument.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,100
  Completion Tokens: 2,260
  Total Tokens: 15,360
  Total Cost: $0.001586
  Execution Time: 14.49 seconds

Final Status: SAFE


No issues found.
