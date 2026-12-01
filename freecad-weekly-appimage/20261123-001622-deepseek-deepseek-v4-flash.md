---
package: freecad-weekly-appimage
pkgver: 1.2.0_2026.11.18
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14337
completion_tokens: 1779
total_tokens: 16116
cost: 0.00161055
execution_time: 41.75
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T00:16:21Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore with no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, all sources pinned with checksums.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned upstream source and checksums.
  - file: freecad.sh
    status: safe
    summary: Safe launch wrapper, no malicious content.
  - file: org.freecad.FreeCAD.desktop.patch
    status: safe
    summary: Safe desktop entry patch for AppImage.
---

Materializing freecad-weekly-appimage from local mirror...
Materialized freecad-weekly-appimage
Analyzing freecad-weekly-appimage AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and function definitions (prepare() and package()) at the global scope. No top-level command substitutions, backtick executions, eval calls, network requests, or file operations are present that would execute during `makepkg --printsrcinfo`. The source array defines URLs, but these are only strings and are not fetched at this stage. Therefore, sourcing this PKGBUILD is safe.
</details>
<evidence>
</evidence>
<summary>No top-level executable code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level executable code; safe to parse.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, .gitignore...
[0/5] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The .gitignore file contains standard ignore patterns for common build artifacts (compressed archives, build directories, and AppImage files). There is no code, no network requests, no obfuscation, and no system modifications. This file is purely a configuration file for git and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .gitignore with no security concerns.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore with no security concerns.
[1/5] Reviewing .SRCINFO, PKGBUILD, freecad.sh...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata-only file that declares package sources, checksums, and dependencies. All sources point to standard upstream locations: the FreeCAD AppImage from the official GitHub releases, and two auxiliary files (a shell script and a desktop patch) from the AUR repository. SHA256 checksums are provided for every source, none are skipped. There are no commands, encoded payloads, network requests, or any executable logic in this file. It conforms to standard AUR packaging practices and presents no supply-chain risk.
</details>
<evidence></evidence>
<summary>Standard metadata file, all sources pinned with checksums.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, PKGBUILD, freecad.sh, org.freecad.FreeCAD.desktop.patch...
[2/5] Reviewing PKGBUILD, freecad.sh, org.freecad.FreeCAD.desktop.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, all sources pinned with checksums.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD fetches the FreeCAD AppImage from the official FreeCAD GitHub releases page with a pinned version and valid SHA-256 checksums. The prepare() function extracts files from the AppImage (desktop file, icons, MIME data) using the application's own `--appimage-extract` command — this is standard practice for AppImage packaging and does not introduce external code. The package() function installs these files into the appropriate system directories. No obfuscated code, unexpected network requests, or dangerous operations are present. All actions serve the stated purpose of packaging the upstream FreeCAD application.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned upstream source and checksums.</summary>
</security_assessment>

[3/5] Reviewing freecad.sh, org.freecad.FreeCAD.desktop.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned upstream source and checksums.
LLM auditresponse for freecad.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a trivial shell script that invokes the FreeCAD AppImage located at `/opt/appimages/freecad.AppImage`, forwarding all arguments. There is no obfuscation, no network access, no file operations outside launching the intended application, and no indication of supply-chain compromise. The `&quot;` sequences are HTML entity encodings that likely resulted from copy-pasting but resolve to regular double quotes in the shell; they do not introduce any risk.
</details>
<evidence>
</evidence>
<summary>Safe launch wrapper, no malicious content.</summary>
</security_assessment>

[4/5] Reviewing org.freecad.FreeCAD.desktop.patch...
+ Reviewed freecad.sh. Status: SAFE -- Safe launch wrapper, no malicious content.
LLM auditresponse for org.freecad.FreeCAD.desktop.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies the `Exec` line in the FreeCAD desktop file from `AppRun - --single-instance %F` to `freecad %F`. This is a routine adjustment for AppImage packaging, ensuring the desktop entry invokes the correct binary name. There is no suspicious content, obfuscation, or dangerous operations. The change is benign and follows standard packaging practices.
</details>
<evidence></evidence>
<summary>Safe desktop entry patch for AppImage.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed org.freecad.FreeCAD.desktop.patch. Status: SAFE -- Safe desktop entry patch for AppImage.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,337
  Completion Tokens: 1,779
  Total Tokens: 16,116
  Total Cost: $0.001611
  Execution Time: 41.75 seconds

Final Status: SAFE


No issues found.
