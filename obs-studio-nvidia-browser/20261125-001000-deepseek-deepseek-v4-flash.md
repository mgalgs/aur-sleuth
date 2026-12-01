---
package: obs-studio-nvidia-browser
pkgver: 33.0.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23217
completion_tokens: 3009
total_tokens: 26226
cost: 0.00263115
execution_time: 17.93
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T00:10:00Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file; no malicious content detected.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with no malicious content.
  - file: obs-unit-tests.patch
    status: safe
    summary: Patch adds unit tests, no malicious behavior.
  - file: obs-browser-nvidia-gpu-rendering.patch
    status: safe
    summary: Legitimate NVIDIA GPU rendering workaround, no malicious behavior.
---

Materializing obs-studio-nvidia-browser from local mirror...
Materialized obs-studio-nvidia-browser
Analyzing obs-studio-nvidia-browser AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions (pkgname, pkgver, source, etc.) and function definitions (prepare, build, check, package). No executable code resides in the global or top-level scope beyond simple string/array assignments. There are no command substitutions, backtick expressions, eval, curl, wget, or any other commands that could execute during sourcing. All potentially risky operations are contained within the function bodies, which are not executed by `makepkg --printsrcinfo`. The source array references the project's own upstream repositories and patches, which is expected. No evidence of malicious top-level execution exists.
</details>
<evidence></evidence>
<summary>No malicious top-level code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; safe to source.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, LICENSE...
[0/5] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a plain text license file containing the ISC license text attributed to Arch Linux Contributors. It contains no executable code, no network requests, no obfuscation, and no system operations. This is a standard license file commonly found in open-source projects and AUR packages. There are no security concerns.
</details>
<evidence>
</evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, LICENSE, PKGBUILD, obs-browser-nvidia-gpu-rendering.patch...
[1/5] Reviewing .SRCINFO, PKGBUILD, obs-browser-nvidia-gpu-rendering.patch...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for the `obs-studio-nvidia-browser` package. It declares package metadata, dependencies, and sources. All sources are from official upstream GitHub repositories (`github.com/obsproject/*`), which is expected. Two sources have `SKIP` checksums, which is standard for VCS sources and not inherently suspicious. Two patch files have pinned sha256sums. There is no executable code, no obfuscated content, no network requests beyond normal source fetching, and no system modifications defined. Nothing in this file deviates from normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard metadata file; no malicious content detected.</summary>
</security_assessment>

[2/5] Reviewing PKGBUILD, obs-browser-nvidia-gpu-rendering.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file; no malicious content detected.
[2/5] Reviewing PKGBUILD, obs-browser-nvidia-gpu-rendering.patch, obs-unit-tests.patch...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch Linux packaging practices. All sources are fetched from the official OBS Project GitHub repositories (obsproject/obs-studio, obsproject/libdshowcapture, obsproject/obs-browser, obsproject/obs-websocket). The main source (obs-studio) is pinned to a specific tag with a verified checksum. The three submodules use `SKIP` checksums, which is normal for VCS-type sources in the AUR and not a sign of malice. The `prepare()` function configures submodule URLs to local paths and applies two patches (one for NVIDIA GPU rendering, one for unit tests) that are included in the source array with pinned checksums. The `build()` and `package()` phases use standard cmake and install commands, with no unusual network requests, obfuscated code, or dangerous operations. No data exfiltration, backdoors, or unexpected system modifications are present.
</details>
<evidence/>
<summary>Clean PKGBUILD with no malicious content.</summary>
</security_assessment>

[3/5] Reviewing obs-browser-nvidia-gpu-rendering.patch, obs-unit-tests.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with no malicious content.
LLM auditresponse for obs-unit-tests.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch adds standard CMake testing infrastructure to OBS Studio. It includes `CTest` and conditionally adds a test subdirectory (`test/cmocka`) when `BUILD_TESTING` is enabled. There are no suspicious operations, network requests, obfuscated code, or unexpected system modifications. The changes are consistent with normal packaging and development practices for enabling unit tests.
</details>
<evidence></evidence>
<summary>Patch adds unit tests, no malicious behavior.</summary>
</security_assessment>

[4/5] Reviewing obs-browser-nvidia-gpu-rendering.patch...
+ Reviewed obs-unit-tests.patch. Status: SAFE -- Patch adds unit tests, no malicious behavior.
LLM auditresponse for obs-browser-nvidia-gpu-rendering.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch file modifies OBS browser source code to improve GPU rendering compatibility with NVIDIA drivers on Linux. It adds a GBM buffer allocation shim (`gbm-no-linear.c`) that uses `dlsym(RTLD_NEXT)` to intercept libgbm calls and request renderable buffers instead of linear ones when `--obs-gbm-no-linear` is detected in `/proc/self/cmdline`. It also introduces environment variables (`OBS_BROWSER_GPU_MODE`, `OBS_BROWSER_NVIDIA_GBM_FIX`) for user-controlled GPU mode selection. The code fixes a buffer overflow in `OnAcceleratedPaint` by using `kAcceleratedPaintMaxPlanes` instead of `info.plane_count` for stack array sizes.  

All operations are standard for a hardware-acceleration workaround — reading `/proc/self/cmdline` is normal for detecting command-line flags, `dlsym(RTLD_NEXT)` is a standard interposition technique, and no network requests, obfuscation, or exfiltration are present. The changes are well-documented in comments and serve the stated purpose of making the NVIDIA driver work with OBS browser sources. There is no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Legitimate NVIDIA GPU rendering workaround, no malicious behavior.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed obs-browser-nvidia-gpu-rendering.patch. Status: SAFE -- Legitimate NVIDIA GPU rendering workaround, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,217
  Completion Tokens: 3,009
  Total Tokens: 26,226
  Total Cost: $0.002631
  Execution Time: 17.93 seconds

Final Status: SAFE


No issues found.
