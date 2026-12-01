---
package: gnome-shell-extension-waywallen
pkgbase: waywallen-display
pkgver: 0.4.7
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 15851
completion_tokens: 3461
total_tokens: 19312
cost: 0.00204957
execution_time: 22.47
files_reviewed: 5
files_skipped: 1
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T12:15:14Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no security issues.
  - file: .nvchecker.toml
    status: safe
    summary: Standard version-checking configuration file, safe.
  - file: 0002-cmake-Install-gnome-extensions-separately.patch
    status: skipped
    summary: "Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch"
  - file: 0001-cmake-Install-kde-wallpaper-to-correct-path.patch
    status: safe
    summary: Patch corrects install paths, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no malicious activity.
  - file: .gitignore
    status: safe
    summary: Inert .gitignore file, no malicious content.
---

gnome-shell-extension-waywallen is built from waywallen-display
Materializing gnome-shell-extension-waywallen from local mirror...
Materialized gnome-shell-extension-waywallen
Analyzing gnome-shell-extension-waywallen AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only static variable assignments (package metadata, source URLs, checksums) and function definitions. No command substitutions, backtick expressions, `eval`, or any other executable code appears outside of function bodies. The source URLs and checksums are standard strings. Since `makepkg --printsrcinfo` only sources the top-level scope, it cannot trigger any dangerous operations. The build process will be audited separately, but for this gate the PKGBUILD is safe to parse.
</details>
<evidence>
</evidence>
<summary>No malicious top-level code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; safe to parse.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard AUR `.SRCINFO` metadata file for the `waywallen-display` package and its subpackages. It declares sources from the official upstream GitHub repository (`github.com/waywallen/waywallen-display`), along with two patches. All three sources have pinned sha256 checksums. No executable code, network requests, obfuscation, or unusual operations are present. The file is purely declarative and follows normal Arch packaging conventions. There are no signs of malicious activity or injection.
</details>
<evidence></evidence>
<summary>Standard metadata file, no security issues.</summary>
</security_assessment>

[0/6] Reviewing .SRCINFO, .gitignore, .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
[1/6] Reviewing .gitignore, .nvchecker.toml, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no security issues.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.nvchecker.toml` configuration for the `nvchecker` tool, used to check for new releases of the `waywallen-display` project on GitHub. It specifies the source type (`github`), repository, version prefix (`v`), and instructs nvchecker to use the latest release. No executable code, network requests, file operations, or obfuscation is present. This is a routine packaging helper file and contains no malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard version-checking configuration file, safe.</summary>
</security_assessment>

[2/6] Reviewing .gitignore, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard version-checking configuration file, safe.
[2/6] Reviewing .gitignore, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, 0002-cmake-Install-gnome-extensions-separately.patch...
[2/6] Reviewing .gitignore, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, 0002-cmake-Install-gnome-extensions-separately.patch, PKGBUILD...
[3/6] Reviewing .gitignore, 0001-cmake-Install-kde-wallpaper-to-correct-path.patch, PKGBUILD...
! Reviewed 0002-cmake-Install-gnome-extensions-separately.patch. Status: SKIPPED -- Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch
LLM auditresponse for 0001-cmake-Install-kde-wallpaper-to-correct-path.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard patch file that adjusts installation paths in the CMakeLists.txt of the waywallen project. It changes KDE wallpaper component destinations from a relative path (`org.waywallen.kde`) to an absolute path under `${CMAKE_INSTALL_DATADIR}/plasma/wallpapers/org.waywallen.kde`, which is the correct location for Plasma wallpapers. The patch also removes an outdated install directive for translation files under the old relative path. No suspicious operations, network requests, code execution, or data exfiltration are present. The patch serves the legitimate purpose of fixing a packaging issue and does not indicate any malicious intent.
</details>
<evidence></evidence>
<summary>Patch corrects install paths, no security issues.</summary>
</security_assessment>

[4/6] Reviewing .gitignore, PKGBUILD...
+ Reviewed 0001-cmake-Install-kde-wallpaper-to-correct-path.patch. Status: SAFE -- Patch corrects install paths, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a straightforward and well-structured build file for the `waywallen-display` package group, which includes the GNOME shell extension. It downloads the source from the official GitHub repository (`https://github.com/waywallen/waywallen-display`) with a pinned version tag and provides checksums for the tarball and patches. The build process uses standard tools (`cmake`, `cargo`) and applies two local patches that modify CMake install paths—both normal packaging steps. There are no unexpected network requests (the only external source is the official GitHub repo), no obfuscated code, no dangerous commands like `eval`, `curl`, or `wget` to fetch and execute arbitrary scripts, and no attempts to exfiltrate data or modify system files outside the package’s scope. The `RUSTUP_TOOLCHAIN=stable` and `cargo fetch --locked` are standard Rust packaging practices. All operations serve the application’s stated purpose. No evidence of injected malicious code or supply-chain attack indicators is present.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no malicious activity.</summary>
</security_assessment>

[5/6] Reviewing .gitignore...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no malicious activity.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file is a standard Git repository configuration file. Its purpose is to specify intentionally untracked files that Git should ignore, while using negation patterns to explicitly track packaging-specific files. In the context of an AUR package, this ensures that build artifacts and temporary files generated by `makepkg` are not accidentally committed or visible in the repository index.

The file contains no executable code, makes no network requests, references no external resources, and performs no operations during the package build or installation process. It is entirely declarative and consists solely of plain file path patterns and comments. There is no evidence of malicious behavior, obfuscation, or deviation from standard packaging practices.
</details>
<evidence>
</evidence>
<summary>Inert .gitignore file, no malicious content.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed .gitignore. Status: SAFE -- Inert .gitignore file, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 0002-cmake-Install-gnome-extensions-separately.patch)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 15,851
  Completion Tokens: 3,461
  Total Tokens: 19,312
  Total Cost: $0.002050
  Execution Time: 22.47 seconds

Final Status: SAFE


No issues found.


Audit Skips:

0002-cmake-Install-gnome-extensions-separately.patch: [SKIPPED] Skipping binary file: 0002-cmake-Install-gnome-extensions-separately.patch
