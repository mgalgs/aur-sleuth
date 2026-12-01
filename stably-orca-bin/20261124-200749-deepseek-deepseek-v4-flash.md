---
package: stably-orca-bin
pkgver: 1.4.273
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13534
completion_tokens: 2498
total_tokens: 16032
cost: 0.00166770
execution_time: 25.39
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T20:07:49Z
file_verdicts:
  - file: stably-orca.desktop
    status: safe
    summary: Standard .desktop file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file; no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR packaging with pinned checksums.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper script, no malicious behavior.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level (global) scope of this PKGBUILD consists solely of variable assignments, array definitions (e.g., `source`, `sha256sums`, `depends`, `noextract`), and function definitions (`prepare`, `package`). None of these execute any commands when the file is sourced. No command substitutions (`$()`, `` ` ` ``) appear in any global assignment, so there is no risk of arbitrary code execution during `makepkg --printsrcinfo`. The `source` array contains a URL constructed via parameter expansion (`${url}/releases/...`), but that expansion only produces a string; it does not trigger a network request. All function bodies use safe string operations and file utilities, but they are not invoked by `--printsrcinfo`.
</details>
<evidence></evidence>
<summary>Top-level scope is safe; no code execution.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope is safe; no code execution.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop...
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file used for application launchers in Linux desktop environments. It defines metadata such as the application name, icon, categories, and the executable command (`stably-orca %U`). There are no signs of malicious behavior: no network requests, obfuscated code, unusual file operations, or dangerous commands. The file is consistent with normal packaging practices for an Electron-based IDE.
</details>
<evidence></evidence>
<summary>Standard .desktop file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.desktop, stably-orca.sh...
[1/4] Reviewing .SRCINFO, PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- Standard .desktop file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR metadata file for the `stably-orca-bin` package. It declares the package name, version, dependencies, sources, and checksums. The sources are all from the official GitHub repository (stablyai/orca) and include an AppImage, a shell script, and a desktop file. All three sources have SHA-256 checksums provided, which is a good practice. There are no executable commands, obfuscated code, suspicious network requests, or any other signs of malicious activity. The file is purely declarative and follows normal AUR packaging conventions.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file; no security issues.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file; no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The `PKGBUILD` follows standard AUR packaging practices for an Electron-based IDE distributed as a prebuilt AppImage. All sources are fetched from the project's official GitHub releases (`https://github.com/stablyai/orca/releases/`) with pinned SHA256 checksums, ensuring integrity. The `prepare()` function extracts the AppImage using `--appimage-extract`, a normal operation for repackaging AppImages. The `package()` function copies the extracted files into the package directory, installs a launcher script and desktop file, and handles icon installation — all routine steps. There are no suspicious network requests, obfuscated code, data exfiltration, backdoors, or commands that deviate from the declared purpose of packaging the application. The file contains no evidence of malicious injection; it is a clean, well-structured PKGBUILD.
</details>
<evidence></evidence>
<summary>Standard AUR packaging with pinned checksums.</summary>
</security_assessment>

[3/4] Reviewing stably-orca.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR packaging with pinned checksums.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a simple wrapper script that sets the `APPDIR` environment variable to `/opt/stably-orca` and then executes the AppRun binary with `--disable-features=Vulkan` and any user-provided arguments. There are no network requests, no encoded/obfuscated commands, no file downloads, and no modifications to system files beyond launching the application. The comments explain the rationale for the environment variable and the Vulkan flag. This is standard packaging practice for a prebuilt binary distributed in /opt.
</details>
<evidence>
</evidence>
<summary>Standard wrapper script, no malicious behavior.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper script, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,534
  Completion Tokens: 2,498
  Total Tokens: 16,032
  Total Cost: $0.001668
  Execution Time: 25.39 seconds

Final Status: SAFE


No issues found.
