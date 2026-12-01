---
package: stably-orca-bin
pkgver: 1.4.268
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13452
completion_tokens: 2860
total_tokens: 16312
cost: 0.00172548
execution_time: 35.26
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T08:06:26Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: stably-orca.desktop
    status: safe
    summary: A standard application desktop entry file, no security issues.
  - file: stably-orca.sh
    status: safe
    summary: Standard wrapper script, no issues found.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for AppImage, no malicious code.
---

Materializing stably-orca-bin from local mirror...
Materialized stably-orca-bin
Analyzing stably-orca-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD contains only static variable assignments and function definitions. No command substitutions, eval, curl, wget, or any other executable code is present outside the function bodies. The `source` array constructs a URL string from variables, but that is a standard practice and does not trigger execution. Since `makepkg --printsrcinfo` only sources the file and executes the global scope (not the `prepare()`, `build()`, or `package()` functions), no malicious code can execute during this step. All potentially dangerous operations (AppImage extraction, file installation) are confined to the function bodies and are out of scope for this narrow gate.
</details>
<evidence></evidence>
<summary>No executable code in global scope; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No executable code in global scope; safe to source.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing PKGBUILD...
[0/4] Reviewing PKGBUILD, stably-orca.desktop...
[0/4] Reviewing PKGBUILD, stably-orca.desktop, .SRCINFO...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for the `stably-orca-bin` package. It defines the package name, version, description, dependencies, and sources. The only sources are an AppImage downloaded via HTTPS from the project's official GitHub releases, a shell script (`stably-orca.sh`), and a desktop file (`stably-orca.desktop`). All three sources have valid SHA256 checksums (none are skipped). There are no suspicious commands, obfuscated strings, network requests beyond the upstream source, or any other indicators of malicious activity. The file contains no executable code and follows normal AUR packaging conventions.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[0/4] Reviewing PKGBUILD, stably-orca.desktop, .SRCINFO, stably-orca.sh...
[1/4] Reviewing PKGBUILD, stably-orca.desktop, stably-orca.sh...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
LLM auditresponse for stably-orca.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file that defines how the application appears in the system menu. All fields are conventional: `Name`, `GenericName`, `Comment`, `Exec`, `Terminal`, `Type`, `Icon`, `Categories`, `StartupWMClass`. The `Exec` line runs `stably-orca %U`, which is identical to many other desktop entries for GUI applications that handle URLs. There are no suspicious commands, network requests, obfuscation, or any behavior that deviates from normal packaging practices. The file poses no security risk.
</details>
<evidence></evidence>
<summary>A standard application desktop entry file, no security issues.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, stably-orca.sh...
+ Reviewed stably-orca.desktop. Status: SAFE -- A standard application desktop entry file, no security issues.
LLM auditresponse for stably-orca.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This wrapper script is a standard, minimal shell script that sets the `APPDIR` environment variable to `/opt/stably-orca` (where the package installs the extracted AppImage tree) and then executes the bundled `AppRun` binary with a `--disable-features=Vulkan` flag. There are no network requests, obfuscated commands, dangerous operations (e.g., `eval`, `base64`, `curl`, `wget`), or any file manipulations outside the package's own installed location. The script behaves exactly as expected for a prebuilt binary package wrapper, with no evidence of injected or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard wrapper script, no issues found.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed stably-orca.sh. Status: SAFE -- Standard wrapper script, no issues found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard packaging practices for a prebuilt AppImage binary from the project's official GitHub releases. All sources have pinned checksums, and the extraction process is standard for AppImage-based packages. There are no suspicious network requests, obfuscated code, unexpected file operations, or any commands that could be considered malicious. The script only installs files into the standard directories under /opt and /usr, and performs no post-install hooks or modifications outside the application scope.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for AppImage, no malicious code.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for AppImage, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,452
  Completion Tokens: 2,860
  Total Tokens: 16,312
  Total Cost: $0.001725
  Execution Time: 35.26 seconds

Final Status: SAFE


No issues found.
