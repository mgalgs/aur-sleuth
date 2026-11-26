---
package: plasma-wallpaper-waywallen
pkgbase: waywallen-display
pkgver: 0.4.7
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15918
completion_tokens: 4370
total_tokens: 20288
cost: 0.00221922
execution_time: 29.21
files_reviewed: 5
files_skipped: 1
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T12:13:58Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore, no security issues.
  - file: 0002-cmake-Install-gnome-extensions-separately.patch
    status: skipped
    summary: "Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch"
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for version tracking
  - file: 0001-cmake-Install-kde-wallpaper-to-correct-path.patch
    status: safe
    summary: Routine CMake install path patch, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with pinned sources and no malware.
---

plasma-wallpaper-waywallen is built from waywallen-display
Materializing plasma-wallpaper-waywallen from local mirror...
Materialized plasma-wallpaper-waywallen
Analyzing plasma-wallpaper-waywallen AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD consists solely of static variable assignments and function definitions. No command substitutions, backticks, arithmetic expansions, or other code execution constructs are present outside of the `prepare()`, `build()`, or `package_*()` functions. Since `makepkg --printsrcinfo` only sources the PKGBUILD and does not invoke any of those functions, there is no risk of executing dangerous operations at this step. All source URLs and checksums are defined with standard quoting; no obfuscated or encoded payloads appear in the global scope.</details>
<evidence></evidence>
<summary>Global scope is static variable definitions only; no execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Global scope is static variable definitions only; no execution risk.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard .SRCINFO metadata file for an Arch Linux AUR package. It contains only declarative fields: package name, version, upstream URL, dependencies, sources, and checksums. All sources point to the legitimate GitHub repository of the project, and checksums are provided (none are SKIP). There are no executable commands, no obfuscated strings, no unexpected network references, and no code that could perform file operations or system modifications. The file poses no security risk; it is a normal packaging metadata file.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[0/6] Reviewing .SRCINFO, .gitignore, .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
[1/6] Reviewing .gitignore, .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file for a Git repository. It ignores all files by default (`*`), then un-ignores specific files necessary for the AUR package: patch files, PKGBUILD, .SRCINFO, .gitignore, and a `.nvchecker.toml` configuration. There is no code to execute, no network requests, no obfuscation, and no dangerous operations. This file does not present any security concerns.
</details>
<evidence>

</evidence>
<summary>Standard .gitignore, no security issues.</summary>
</security_assessment>

[2/6] Reviewing .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore, no security issues.
[2/6] Reviewing .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, 0002-cmake-Install-gnome-extensions-separately.patch...
[2/6] Reviewing .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, 0002-cmake-Install-gnome-extensions-separately.patch, PKGBUILD...
[3/6] Reviewing .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, PKGBUILD...
! Reviewed 0002-cmake-Install-gnome-extensions-separately.patch. Status: SKIPPED -- Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a configuration file for `nvchecker`, a tool that monitors upstream releases for version bumps. It simply defines how to check for new versions of the `waywallen-display` repository on GitHub. There is no executable code, no network requests beyond the expected API call to GitHub, no obfuscation, and no file operations or system modifications. The file is entirely benign and serves a standard packaging workflow purpose.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for version tracking</summary>
</security_assessment>

[4/6] Reviewing 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for version tracking
LLM auditresponse for 0001-cmake-Install-kde-wallpaper-to-correct-path.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies the install destination paths in `CMakeLists.txt` for a KDE Plasma wallpaper plugin. It changes from a relative path (`org.waywallen.kde`) to an absolute path under `${CMAKE_INSTALL_DATADIR}/plasma/wallpapers/org.waywallen.kde`, which is the correct standard location for Plasma wallpaper packages. This is a routine packaging fix and contains no network requests, obfuscation, dangerous commands, or any other indicators of malicious behavior.
</details>
<evidence></evidence>
<summary>Routine CMake install path patch, no security issues.</summary>
</security_assessment>

[5/6] Reviewing PKGBUILD...
+ Reviewed 0001-cmake-Install-kde-wallpaper-to-correct-path.patch. Status: SAFE -- Routine CMake install path patch, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard and secure AUR packaging practices. The source tarball is fetched from the official upstream GitHub release tag (`v$pkgver`) and all three source files (tarball and two patches) are verified with pinned SHA-256 checksums. The `prepare()` and `build()` functions execute standard upstream build steps (`cmake`, `cargo fetch --locked`, `cargo build --frozen`) within the extracted source directory, which is expected behavior for a Rust/CMake project. The installation routines place files into standard system paths (`/usr/bin`, `/usr/share`, etc.) using standard `cmake --install` and `install` commands. There are no signs of obfuscated code, extraneous network requests to untrusted hosts, data exfiltration attempts, or other supply-chain attack vectors. The use of `--locked` and `--frozen` with Cargo further strengthens supply-chain integrity by pinning dependency versions to the project's lockfile.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with pinned sources and no malware.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with pinned sources and no malware.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 0002-cmake-Install-gnome-extensions-separately.patch)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,918
  Completion Tokens: 4,370
  Total Tokens: 20,288
  Total Cost: $0.002219
  Execution Time: 29.21 seconds

Final Status: SAFE


No issues found.


Audit Skips:

0002-cmake-Install-gnome-extensions-separately.patch: [SKIPPED] Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch
