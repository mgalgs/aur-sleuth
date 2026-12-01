---
package: obs-studio-plugin-browser-nvidia
pkgver: 33.0.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23126
completion_tokens: 5347
total_tokens: 28473
cost: 0.00304380
execution_time: 22.35
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-12-01T00:03:02Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned sources and no malice.
  - file: CMakeLists.txt
    status: safe
    summary: Standard CMake build file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO, no security concerns.
  - file: obs-browser-nvidia-gpu-rendering.patch
    status: safe
    summary: Legitimate NVIDIA GPU rendering support patch; no malicious behavior.
  - file: obs-studio-plugin-browser-nvidia.install
    status: safe
    summary: Standard post-install message, no malicious activity.
  - file: obs-nvidia
    status: safe
    summary: Benign NVIDIA OBS plugin launcher
---

Materializing obs-studio-plugin-browser-nvidia from local mirror...
Materialized obs-studio-plugin-browser-nvidia
Analyzing obs-studio-plugin-browser-nvidia AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
No malicious code exists in the global/top-level scope of this PKGBUILD. All variable definitions are standard and harmless. No command substitutions, backticks, eval, or other dynamic execution constructs appear outside of function bodies (`prepare()`, `build()`, `check()`, `package()`), and those functions are not executed during `makepkg --printsrcinfo`. The source and checksum arrays are normal packaging metadata with no dangerous operations. Therefore, running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, PKGBUILD...
[0/6] Reviewing .SRCINFO, PKGBUILD, CMakeLists.txt...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices. It fetches the upstream source from the official GitHub repository using a pinned commit hash, applies a patch, and builds with CMake. All source files have SHA256 checksums (none are SKIP). The only non-upstream component is the `obs-nvidia` script, which is provided as a local file in the AUR source array and installed as a helper binary — this is typical for AUR packages that need wrapper scripts. There are no obfuscated commands, unexpected network requests, or dangerous operations. No evidence of a supply-chain attack is present in this file.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned sources and no malice.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, CMakeLists.txt...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned sources and no malice.
[1/6] Reviewing .SRCINFO, CMakeLists.txt, obs-browser-nvidia-gpu-rendering.patch...
LLM auditresponse for CMakeLists.txt:
<security_assessment>
<decision>SAFE</decision>
<details>
This CMakeLists.txt is a standard build configuration for an OBS Studio plugin. It uses typical CMake commands to find required packages (libobs, obs-frontend-api, obs-websocket-api, libdrm), sets build flags, includes a subdirectory for the browser component, and installs the resulting libraries. There are no network requests (curl, wget, git pull), no execution of external commands (eval, bash), no obfuscation or encoding, and no suspicious file operations. The file only configures the build process and does not introduce any supply-chain attack vectors. All dependencies are declared through standard CMake package management.
</details>
<evidence></evidence>
<summary>Standard CMake build file, no security issues.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, CMakeLists.txt, obs-browser-nvidia-gpu-rendering.patch, obs-nvidia...
[2/6] Reviewing .SRCINFO, obs-browser-nvidia-gpu-rendering.patch, obs-nvidia...
+ Reviewed CMakeLists.txt. Status: SAFE -- Standard CMake build file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>This .SRCINFO file is a package metadata file for an AUR package. It contains standard fields: package name, version, description, dependencies, sources with pinned commit hashes and SHA-256 checksums. All sources are from the official upstream repository (codeload.github.com/obsproject/obs-browser) with verified checksums. No suspicious URLs, executable code, or unexpected network requests are present. The file is entirely passive metadata and does not introduce any supply-chain attack vectors. It follows standard AUR packaging practices.</details>
<evidence></evidence>
<summary>Standard .SRCINFO, no security concerns.</summary>
</security_assessment>

[3/6] Reviewing obs-browser-nvidia-gpu-rendering.patch, obs-nvidia...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO, no security concerns.
[3/6] Reviewing obs-browser-nvidia-gpu-rendering.patch, obs-nvidia, obs-studio-plugin-browser-nvidia.install...
LLM auditresponse for obs-browser-nvidia-gpu-rendering.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies the obs-browser plugin to add NVIDIA GPU rendering support on Linux through CEF command-line switches, a GBM buffer allocation shim (using `dlsym(RTLD_NEXT, ...)`), and environment-variable-based configuration (`OBS_BROWSER_NVIDIA_GBM_FIX`, `OBS_BROWSER_GPU_MODE`). All code is direct C/C++ with no obfuscation, network requests, or data exfiltration. The shim reads `/proc/self/cmdline` to check for a flag—this is reading its own process state, not exfiltrating data. Symbol interposition via `RTLD_NEXT` is an advanced but legitimate technique for overriding libgbm entry points within the same process. The changes are consistent with the stated purpose of enabling hardware-accelerated browser sources under the proprietary NVIDIA driver on Linux. No supply-chain injection, backdoor, or unexpected behavior is present.
</details>
<evidence></evidence>
<summary>Legitimate NVIDIA GPU rendering support patch; no malicious behavior.</summary>
</security_assessment>

[4/6] Reviewing obs-nvidia, obs-studio-plugin-browser-nvidia.install...
+ Reviewed obs-browser-nvidia-gpu-rendering.patch. Status: SAFE -- Legitimate NVIDIA GPU rendering support patch; no malicious behavior.
LLM auditresponse for obs-studio-plugin-browser-nvidia.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.install` script for an AUR package. It contains only a `post_install()` function that prints an informational message to the user. The message explains how to use NVIDIA acceleration for OBS Browser Sources. There are no network requests, file operations, system modifications, obfuscated code, or any other potentially dangerous actions. The content is purely informational and follows normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard post-install message, no malicious activity.</summary>
</security_assessment>

[5/6] Reviewing obs-nvidia...
+ Reviewed obs-studio-plugin-browser-nvidia.install. Status: SAFE -- Standard post-install message, no malicious activity.
LLM auditresponse for obs-nvidia:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a launcher for OBS Studio that uses bubblewrap to overlay custom browser plugin files for NVIDIA hardware. It checks for the required browser components and constructs `--ro-bind` arguments to mount plugin files over the stock OBS module paths, then executes OBS inside a lightweight bwrap environment. The script performs no network requests, no downloads, no obfuscated code execution, and no system modifications outside the application scope. All file references are to static paths provided by the package itself. The use of `bwrap` is a standard packaging technique to replace files in a process’s view without altering host system files. There is no evidence of a supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Benign NVIDIA OBS plugin launcher</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed obs-nvidia. Status: SAFE -- Benign NVIDIA OBS plugin launcher
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,126
  Completion Tokens: 5,347
  Total Tokens: 28,473
  Total Cost: $0.003044
  Execution Time: 22.35 seconds

Final Status: SAFE


No issues found.
