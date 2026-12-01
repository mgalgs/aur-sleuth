---
package: azur-promilia-launcher
pkgver: 1.0.0
pkgrel: 7
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 21949
completion_tokens: 5465
total_tokens: 27414
cost: 0.00295911
execution_time: 23.62
files_reviewed: 7
files_skipped: 1
maintainer_files: 8
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T20:09:01Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Declarative AUR metadata; no executable or suspicious content.
  - file: README.md
    status: safe
    summary: Documentation only; no malicious content found.
  - file: azur-promilia-launcher.install
    status: safe
    summary: Standard install script, no security concerns.
  - file: azur-promilia-login.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: azur-promilia.png
    status: skipped
    summary: "Skipping binary file: azur-promilia.png"
  - file: azur-promilia.desktop
    status: safe
    summary: Standard .desktop file, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: No security issues; standard AUR packaging.
  - file: azur-promilia.sh
    status: safe
    summary: Standard game launcher, no malicious code.
---

Materializing azur-promilia-launcher from local mirror...
Materialized azur-promilia-launcher
Analyzing azur-promilia-launcher AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions (pkgname, pkgver, etc.) and function definitions for `build()` and `package()`. No code is executed at the global/top-level scope besides these assignments and function declarations. There are no command substitutions, external command invocations, or any network requests in the global scope. Therefore, running `makepkg --printsrcinfo` (which only sources the PKGBUILD's global scope) is safe. Any potentially concerning commands inside `build()` or `package()` are not executed during this step and will be audited separately.
</details>
<evidence></evidence>
<summary>No malicious code in global scope; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in global scope; safe to source.
Reviewing the 8 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/8] Reviewing .SRCINFO...
[0/8] Reviewing .SRCINFO, PKGBUILD...
[0/8] Reviewing .SRCINFO, PKGBUILD, README.md...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR `.SRCINFO` metadata file that defines package attributes, sources, dependencies, and checksum policies. It contains no executable code, no network fetch/execute logic, no obfuscation, and no unexpected operations. All content is declarative metadata (package name, version, license, URLs, dependency lists, source definitions) consistent with normal AUR packaging. The `sha256sums = SKIP` entries are standard for VCS sources and non-binary packages. The git source points to the package maintainer's own repository, which is expected. No evidence of malicious or supply-chain attack behavior is present.
</details>
<evidence></evidence>
<summary>Declarative AUR metadata; no executable or suspicious content.</summary>
</security_assessment>

[1/8] Reviewing PKGBUILD, README.md...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative AUR metadata; no executable or suspicious content.
[1/8] Reviewing PKGBUILD, README.md, azur-promilia-launcher.install...
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a README documentation file for the `azur-promilia-launcher` AUR package. Contains only descriptive text, usage instructions, dependency lists, and build/packaging notes. No executable code, obfuscated strings, network requests, file operations, or system modifications are present in this file. All described behaviors (wine/proton bridging, SDK replacement, X11 connection management) are explicit features of the upstream application, not injected malicious code. The AUR publishing commands shown are standard workflow examples. No evidence of a supply-chain attack.
</details>
<evidence></evidence>
<summary>Documentation only; no malicious content found.</summary>
</security_assessment>

[1/8] Reviewing PKGBUILD, README.md, azur-promilia-launcher.install, azur-promilia-login.desktop...
[2/8] Reviewing PKGBUILD, azur-promilia-launcher.install, azur-promilia-login.desktop...
+ Reviewed README.md. Status: SAFE -- Documentation only; no malicious content found.
LLM auditresponse for azur-promilia-launcher.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `azur-promilia-launcher.install` contains only a `post_install()` and `post_upgrade()` function that echo informational messages about how to use the launcher. There are no network requests, file manipulations, system modifications, obfuscated code, or any other potentially dangerous operations. This is a standard package installation script that provides user guidance.
</details>
<evidence>

</evidence>
<summary>Standard install script, no security concerns.</summary>
</security_assessment>

[3/8] Reviewing PKGBUILD, azur-promilia-login.desktop...
+ Reviewed azur-promilia-launcher.install. Status: SAFE -- Standard install script, no security concerns.
[3/8] Reviewing PKGBUILD, azur-promilia-login.desktop, azur-promilia.desktop...
LLM auditresponse for azur-promilia-login.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org `.desktop` file for a game launcher named "Azur Promilia (Bridge Login)". It contains only metadata (Name, Comment, Icon, Categories, Keywords) and an `Exec` line that launches the program `azur-promilia --bridge`. There are no obfuscated commands, network requests, file operations, or any code execution beyond launching the intended application. The file conforms to normal packaging practices and contains no indicators of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[4/8] Reviewing PKGBUILD, azur-promilia.desktop...
+ Reviewed azur-promilia-login.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
[4/8] Reviewing PKGBUILD, azur-promilia.desktop, azur-promilia.png...
[4/8] Reviewing PKGBUILD, azur-promilia.desktop, azur-promilia.png, azur-promilia.sh...
[5/8] Reviewing PKGBUILD, azur-promilia.desktop, azur-promilia.sh...
! Reviewed azur-promilia.png. Status: SKIPPED -- Skipping binary file: azur-promilia.png
LLM auditresponse for azur-promilia.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org .desktop file used to register the application in the system menu. It contains only metadata (Name, GenericName, Comment, Categories, Keywords) and references a launcher command (`Exec=azur-promilia`) and an icon (`Icon=azur-promilia`). No obfuscated code, dangerous commands, network requests, or file operations are present. The file is entirely declarative and performs no actions during packaging or runtime beyond serving as a menu entry.
</details>
<evidence></evidence>
<summary>Standard .desktop file, no malicious content.</summary>
</security_assessment>

[6/8] Reviewing PKGBUILD, azur-promilia.sh...
+ Reviewed azur-promilia.desktop. Status: SAFE -- Standard .desktop file, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD fetches its source from the package&#39;s own GitHub repository (https://github.com/puji4810/azur-sdk-qt), cross-compiles two helper PE files using <code>mingw-w64-gcc</code>, and installs Python scripts, icons, and desktop entries into standard package directories. No obfuscated commands, unexpected network calls, file exfiltration, or malicious code injection are present. Checksums are marked <code>SKIP</code>, which is normal for VCS sources and bundled files. The maintainer&#39;s email is generic but does not, by itself, indicate malice. All operations serve the stated purpose of building and installing a game launcher with SDK bridging functionality.</details>
<evidence></evidence>
<summary>No security issues; standard AUR packaging.</summary>
</security_assessment>

[7/8] Reviewing azur-promilia.sh...
+ Reviewed PKGBUILD. Status: SAFE -- No security issues; standard AUR packaging.
LLM auditresponse for azur-promilia.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard game launcher for Azur Promilia on Linux. It sets up Wine/Proton environment variables, locates the game launcher executable, and provides modes for normal launch, bridge login, X11 connection repair, and game directory checks. All operations are confined to the game's own directories (`$GAME_ROOT`, `$BRIDGE_DIR`) and standard system utilities (`lsof`, `pgrep`, `kill`, `python3`). No obfuscated code, unexpected network requests, or attempts to exfiltrate data are present. The sourcing of `~/.config/azur-promilia/env` reads from the user's own configuration, not from the package. The script performs no actions outside the scope of launching the game and troubleshooting common Linux gaming issues.
</details>
<evidence>
</evidence>
<summary>Standard game launcher, no malicious code.</summary>
</security_assessment>

[8/8] Reviewing ...
+ Reviewed azur-promilia.sh. Status: SAFE -- Standard game launcher, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: azur-promilia.png)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 21,949
  Completion Tokens: 5,465
  Total Tokens: 27,414
  Total Cost: $0.002959
  Execution Time: 23.62 seconds

Final Status: SAFE


No issues found.


Audit Skips:

azur-promilia.png: [SKIPPED] Skipping binary file: azur-promilia.png
