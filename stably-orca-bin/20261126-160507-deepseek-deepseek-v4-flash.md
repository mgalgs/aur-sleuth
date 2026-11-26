---
package: stably-orca-bin
pkgver: 1.4.278
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14208
completion_tokens: 3896
total_tokens: 18104
cost: 0.00198000
execution_time: 26.1
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T16:05:07Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for prebuilt AppImage; no malicious indicators.
  - file: stably-orca.desktop
    status: safe
    summary: Standard desktop entry file, no security concerns.
  - file: stably-orca.sh
    status: safe
    summary: "Safe wrapper: sets APPDIR, launches AppRun with flags."
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file with pinned upstream checksums.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD contains only variable assignments (strings and arrays) and function definitions (`prepare()`, `package()`). There are no command substitutions ($(...) or backticks), no calls to `eval`, `curl`, `wget`, `base64`, or any other potentially dangerous commands at top level. The source URLs are simply string assignments and are not executed during `makepkg --printsrcinfo`. The function bodies are only defined, not invoked. Therefore sourcing this PKGBUILD to print srcinfo poses no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No dangerous top-level code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code found.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary (AppImage) application. It downloads the upstream AppImage from the project's own GitHub releases (`https://github.com/stablyai/orca`), verifies checksums (not SKIP), extracts it, and installs the contents into the expected locations. All commands (`chmod`, `cp`, `install`, `for` loops for icons) are routine packaging operations. There is no obfuscated code, no unexpected network requests, no execution of code from untrusted sources, and no exfiltration or system modification outside the package's own scope. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for prebuilt AppImage; no malicious indicators.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, stably-orca.desktop, stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for prebuilt AppImage; no malicious indicators.
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org Desktop Entry file. It defines metadata for an application launcher: name, description, icon, and the command to run (`stably-orca %U`). The file contains no executable code, no network requests, no obfuscated strings, and no file operations. The `Exec` line references a binary in the system PATH, which is normal for any desktop entry. There are no indicators of supply-chain compromise or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security concerns.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard desktop entry file, no security concerns.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard wrapper script for launching the Stably AI Orca application. It exports the `APPDIR` environment variable to ensure the upstream AppRun can locate its resources when called with flags, and disables Vulkan to work around known rendering issues on NVIDIA and Wayland. The script contains no network requests, no obfuscated code, no unexpected file operations, and does not fetch or execute any external content. It only launches the packaged binary (`/opt/stably-orca/AppRun`) with appropriate flags. There is no evidence of malicious behavior or supply-chain attack.
</details>
<evidence>

</evidence>
<summary>Safe wrapper: sets APPDIR, launches AppRun with flags.</summary>
</security_assessment>

[3/4] Reviewing .SRCINFO...
+ Reviewed stably-orca.sh. Status: SAFE -- Safe wrapper: sets APPDIR, launches AppRun with flags.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is an AUR `.SRCINFO` metadata file automatically generated by `makepkg`. It contains only static, declarative key-value pairs describing the package (dependencies, version, sources, checksums). There are no executable scripts, shell commands, network request logic, or obfuscated data present within it.

The prebuilt binary AppImages are sourced from the official project GitHub releases page (`https://github.com/stablyai/orca/releases/...`), which is the expected upstream for this package. The integrity of these binary downloads is strongly verified by hardcoded SHA256 checksums, which is a secure packaging practice that mitigates supply chain risks during the download process. No deviation from standard packaging conventions or evidence of malicious intent is found.
</details>
<evidence>
</evidence>
<summary>Standard metadata file with pinned upstream checksums.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file with pinned upstream checksums.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,208
  Completion Tokens: 3,896
  Total Tokens: 18,104
  Total Cost: $0.001980
  Execution Time: 26.10 seconds

Final Status: SAFE


No issues found.
