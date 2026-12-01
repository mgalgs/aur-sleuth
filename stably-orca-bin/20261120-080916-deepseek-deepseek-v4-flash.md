---
package: stably-orca-bin
pkgver: 1.4.265
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13695
completion_tokens: 3483
total_tokens: 17178
cost: 0.00185949
execution_time: 34.58
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T08:09:16Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard prebuilt AppImage PKGBUILD, no malicious indicators.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper script; no security issues found.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope consists solely of variable assignments and function definitions. No commands such as `curl`, `wget`, `eval`, or command substitutions are present in the global scope. The source array references the official GitHub releases URL, which is expected for a prebuilt binary package. The `prepare()` and `package()` functions are defined but are not executed during `makepkg --printsrcinfo`, so they are out of scope for this safety gate. There is no code that would download, execute, or exfiltrate data when the PKGBUILD is sourced. Therefore, running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence></evidence>
<summary>No malicious code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in global scope.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .SRCINFO metadata file for an AUR package. It defines package metadata, dependencies, and sources (an AppImage from the official GitHub releases, along with a wrapper script and desktop file). There are no executable instructions, obfuscated code, network requests, or system modifications present. The file simply declares package attributes and checksums. No supply-chain attack indicators are found.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing PKGBUILD, stably-orca.desktop, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard desktop entry file for a Linux application. It defines the application name, icon, category, and the command to launch (`stably-orca %U`). There are no network requests, no encoded or obfuscated content, and no unusual file operations. The file follows the expected format for `.desktop` files and contains no evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard practices for packaging a prebuilt AppImage from a known upstream GitHub repository.  The source array points to the project's own release URL and includes pinned SHA-256 checksums for every source file.  The `prepare()` function extracts the AppImage by running it with `--appimage-extract`, which is a normal step for this packaging pattern – the binary is verified by its checksum before execution.  The `package()` function copies the extracted tree into `/opt/stably-orca`, installs a launcher script and a desktop file, and locates icons from the extracted bundle.  There are no network connections, obfuscated commands, writes outside the packaging directories, or other indicators of a supply-chain attack.  The maintainer's commentary explaining the extraction decision (avoiding binfmt_misc interception and the fuse dependency) is consistent with legitimate packaging rationale.
</details>
<evidence></evidence>
<summary>Standard prebuilt AppImage PKGBUILD, no malicious indicators.</summary>
</security_assessment>

[3/4] Reviewing stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard prebuilt AppImage PKGBUILD, no malicious indicators.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This wrapper script simply sets the `APPDIR` environment variable and executes the application binary (`AppRun`) with a `--disable-features=Vulkan` flag. There are no network requests, obfuscated commands, dangerous operations, or deviations from standard packaging practices. The comments explain the rationale for the APPDIR override and Vulkan disabling. The script does not introduce any supply-chain attack vectors.
</details>
<evidence></evidence>
<summary>Standard wrapper script; no security issues found.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper script; no security issues found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,695
  Completion Tokens: 3,483
  Total Tokens: 17,178
  Total Cost: $0.001859
  Execution Time: 34.58 seconds

Final Status: SAFE


No issues found.
