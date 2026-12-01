---
package: unreal-engine
pkgver: 5.8.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 40053
completion_tokens: 4529
total_tokens: 44582
cost: 0.00441999
execution_time: 48.23
files_reviewed: 8
files_skipped: 2
maintainer_files: 10
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T08:09:04Z
file_verdicts:
  - file: 0002-adapt-android-setup-script.patch
    status: skipped
    summary: "Skipping binary file: 0002-adapt-android-setup-script.patch"
  - file: 0003-disable-lumen-surface-cache-feedback-on-linux.patch
    status: safe
    summary: Legitimate upstream patch fixing a GPU driver compatibility issue.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: com.unrealengine.UE5Editor.desktop
    status: safe
    summary: Standard desktop entry, no security issues.
  - file: ue5editor.svg
    status: skipped
    summary: "Skipping binary file: ue5editor.svg"
  - file: 0001-override-shared-target-build.patch
    status: safe
    summary: Legitimate packaging adaptation, no security issues.
  - file: unreal-engine-5-pacman-cache.hook
    status: safe
    summary: Cache cleanup hook, no security concerns.
  - file: unreal-engine.install
    status: safe
    summary: "Safe: standard group ownership setup in install script"
  - file: PKGBUILD
    status: safe
    summary: Legitimate PKGBUILD for Unreal Engine, no security issues.
  - file: unreal-engine.sh
    status: safe
    summary: Safe script; no malicious behavior detected.
---

Materializing unreal-engine from local mirror...
Materialized unreal-engine
Analyzing unreal-engine AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only standard variable definitions, conditional environment variable assignments, and benign command substitutions (e.g., `uname -m`, `find` for Polly.so, and a glibc ld.so help check). These operations do not download, execute, or exfiltrate data. All potentially risky code (e.g., `git clone`, `wget`, `curl`) resides inside `prepare()`, `build()`, or `package()` functions, which are **not** executed by `makepkg --printsrcinfo`. No global-level code attempts to fetch content from the network, run obfuscated commands, or modify system files outside normal packaging practice. The `msg` and `return` calls are standard makepkg functions and are safe in this context.
</details>
<evidence>
</evidence>
<summary>Global scope is safe; no malicious execution during printsrcinfo.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Global scope is safe; no malicious execution during printsrcinfo.
Reviewing the 10 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/10] Reviewing .SRCINFO...
[0/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch...
[0/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, 0002-adapt-android-setup-script.patch...
[0/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, 0002-adapt-android-setup-script.patch, 0003-disable-lumen-surface-cache-feedback-on-linux.patch...
[1/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, 0003-disable-lumen-surface-cache-feedback-on-linux.patch...
! Reviewed 0002-adapt-android-setup-script.patch. Status: SKIPPED -- Skipping binary file: 0002-adapt-android-setup-script.patch
LLM auditresponse for 0003-disable-lumen-surface-cache-feedback-on-linux.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a patch that adds two configuration lines to `LinuxEngine.ini` to disable Lumen surface cache feedback on Linux. The change is motivated by a known GPU driver bug (NVIDIA open kernel 610.x / Blackwell) that causes `VK_ERROR_DEVICE_LOST`. The patch is straightforward, with no obfuscation, no network operations, no command execution, and no access to sensitive data. It only modifies an engine configuration file within the package scope. There is no evidence of supply-chain attack or malicious intent.
</details>
<evidence></evidence>
<summary>Legitimate upstream patch fixing a GPU driver compatibility issue.</summary>
</security_assessment>

[1/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, 0003-disable-lumen-surface-cache-feedback-on-linux.patch, PKGBUILD...
[2/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, PKGBUILD...
+ Reviewed 0003-disable-lumen-surface-cache-feedback-on-linux.patch. Status: SAFE -- Legitimate upstream patch fixing a GPU driver compatibility issue.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata-only configuration file for the AUR package. It declares package metadata, dependencies, sources, and checksums. All sources are from the official Epic Games domain (cdn.unrealengine.com) or local files within the AUR repository. All checksums are present and pinned (none set to SKIP). There is no executable code, no obfuscated strings, no network requests or system modifications defined here. The file follows standard AUR packaging practices and contains no evidence of supply-chain attack or malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[2/10] Reviewing .SRCINFO, 0001-override-shared-target-build.patch, PKGBUILD, com.unrealengine.UE5Editor.desktop...
[3/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, com.unrealengine.UE5Editor.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for com.unrealengine.UE5Editor.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file for the Unreal Engine 5 Editor. It contains only metadata fields such as executable path, icon, categories, and comments. There are no scripts, commands, network requests, or any other executable content. The file does not deviate from expected packaging practices and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard desktop entry, no security issues.</summary>
</security_assessment>

[3/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, com.unrealengine.UE5Editor.desktop, ue5editor.svg...
[4/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, ue5editor.svg...
+ Reviewed com.unrealengine.UE5Editor.desktop. Status: SAFE -- Standard desktop entry, no security issues.
[4/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, ue5editor.svg, unreal-engine-5-pacman-cache.hook...
[5/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, unreal-engine-5-pacman-cache.hook...
! Reviewed ue5editor.svg. Status: SKIPPED -- Skipping binary file: ue5editor.svg
LLM auditresponse for 0001-override-shared-target-build.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch modifies `TargetRules.cs` to force a shared build environment when the engine is installed in a system-wide location (`Unreal.IsEngineInstalled()`). It overrides default behavior that normally selects a unique environment per project. This is a standard packaging adaptation for the Arch Linux AUR package, ensuring the engine uses a shared build directory when installed globally. No code is obfuscated, no network requests or data exfiltration occur, and no system files are tampered with outside the engine's own scope. The change is purely a logical conditional that adjusts build settings and poses no security threat.
</details>
<evidence></evidence>
<summary>Legitimate packaging adaptation, no security issues.</summary>
</security_assessment>

[5/10] Reviewing 0001-override-shared-target-build.patch, PKGBUILD, unreal-engine-5-pacman-cache.hook, unreal-engine.install...
[6/10] Reviewing PKGBUILD, unreal-engine-5-pacman-cache.hook, unreal-engine.install...
+ Reviewed 0001-override-shared-target-build.patch. Status: SAFE -- Legitimate packaging adaptation, no security issues.
LLM auditresponse for unreal-engine-5-pacman-cache.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This pacman hook file performs a routine cache cleanup operation after installing or upgrading the `unreal-engine` package. It executes `/usr/bin/paccache -rvk1 unreal-engine`, which is a standard tool from the `pacman-contrib` package that removes all but one version of the specified package from the local pacman cache. The purpose is explicitly stated as saving storage space. There are no signs of malicious activity: no network requests, no obfuscated commands, no unexpected file operations outside the package cache directory. This is a benign and common practice in Arch Linux packaging.
</details>
<evidence>
</evidence>
<summary>Cache cleanup hook, no security concerns.</summary>
</security_assessment>

[7/10] Reviewing PKGBUILD, unreal-engine.install...
+ Reviewed unreal-engine-5-pacman-cache.hook. Status: SAFE -- Cache cleanup hook, no security concerns.
[7/10] Reviewing PKGBUILD, unreal-engine.install, unreal-engine.sh...
LLM auditresponse for unreal-engine.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The install script is a standard post-installation helper for a multi-user Unreal Engine installation. It adds a system group `unreal` and sets the install directory's group ownership to that group so that multiple users can share the engine files. All commands (`getent`, `groupadd`, `chgrp`, `groupdel`) are routine system administration tools. There are no network requests, obfuscation, dangerous encoding, or unexpected file operations. The script does exactly what a packaging maintainer would write for this purpose and contains no supply‑chain attack indicators.
</details>
<evidence>
</evidence>
<summary>Safe: standard group ownership setup in install script</summary>
</security_assessment>

[8/10] Reviewing PKGBUILD, unreal-engine.sh...
+ Reviewed unreal-engine.install. Status: SAFE -- Safe: standard group ownership setup in install script
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a large, complex game engine. The source is fetched from official Epic Games hosts (cdn.unrealengine.com and github.com/EpicGames/UnrealEngine) using pinned tags and verified checksums where applicable. The build process involves typical git clone, patching, and running upstream build scripts (Setup.sh, RunUAT.sh). The only external download during packaging is an alternative SVG icon from a well-known GitHub repository (EliverLara/candy-icons), which is a cosmetic choice and not executable code. No obfuscation, suspicious network requests, data exfiltration, or backdoors are present. The use of `git fetch` + `git reset --hard` on the official upstream repo is acceptable for version-stable builds and does not introduce unchecked external content.
</details>
<evidence></evidence>
<summary>Legitimate PKGBUILD for Unreal Engine, no security issues.</summary>
</security_assessment>

[9/10] Reviewing unreal-engine.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate PKGBUILD for Unreal Engine, no security issues.
LLM auditresponse for unreal-engine.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a helper for launching Unreal Engine 5 from the AUR package. It performs routine setup: checks for root (aborts if so), ensures Steam compatibility symlinks, creates application config directories (including one with a benign typo `.cnfig`), copies a desktop file to the user's local applications directory, and then uses placeholder replacement (via `ChecksumPlaceholder` and `InstalledLocationPlaceholder`) to set the correct binary path before launching the editor via `gio launch`. There are no network requests, no execution of untrusted code, no obfuscation, and no exfiltration of data. The script is consistent with standard packaging practices and contains no evidence of a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>Safe script; no malicious behavior detected.</summary>
</security_assessment>

[10/10] Reviewing ...
+ Reviewed unreal-engine.sh. Status: SAFE -- Safe script; no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 2 files: 0002-adapt-android-setup-script.patch, ue5editor.svg)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 40,053
  Completion Tokens: 4,529
  Total Tokens: 44,582
  Total Cost: $0.004420
  Execution Time: 48.23 seconds

Final Status: SAFE


No issues found.


Audit Skips:

0002-adapt-android-setup-script.patch: [SKIPPED] Skipping binary file: 0002-adapt-android-setup-script.patch

ue5editor.svg: [SKIPPED] Skipping binary file: ue5editor.svg
