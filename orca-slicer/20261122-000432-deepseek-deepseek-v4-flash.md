---
package: orca-slicer
pkgver: 2.5.2
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 25134
completion_tokens: 1965
total_tokens: 27099
cost: 0.00261576
execution_time: 23.55
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T00:04:31Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO, no security issues.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD; no malicious indicators found.
  - file: README.md
    status: safe
    summary: README.md is documentation; no security issues.
  - file: orca-slicer.sh
    status: safe
    summary: Clean wrapper script; no malicious behavior detected.
---

Materializing orca-slicer from local mirror...
Materialized orca-slicer
Analyzing orca-slicer AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only defines standard variables (pkgname, pkgver, source, checksums, dependencies, etc.) at the top level. No command substitutions, evals, or other executable code exists outside of the prepare(), build(), and package() functions. The source URLs point to the legitimate upstream GitHub repository and patches. The checksums are present and not skipped. Because `makepkg --printsrcinfo` only sources the top-level scope and does not run any of the build functions, there is no risk of executing malicious code during this step. The file is safe to parse for metadata.
</details>
<evidence></evidence>
<summary>No top-level malicious code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level malicious code; safe to source.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, LICENSE...
[0/5] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux .SRCINFO metadata file for the orca-slicer package. It declares package metadata, dependencies, and three source files:
- The main source tarball from the official OrcaSlicer GitHub repository (tag v2.5.2)
- An accompanying shell script (orca-slicer.sh)
- A patch from a GitHub pull request on the same repository

All three sources have valid SHA-256 checksums listed, and each source URL points to the project's own upstream (github.com/OrcaSlicer). No obfuscated code, suspicious network requests, dangerous commands, or unusual operations are present. The file contains only declarative metadata consistent with legitimate AUR packaging.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO, no security issues.</summary>
</security_assessment>

[1/5] Reviewing LICENSE, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO, no security issues.
[1/5] Reviewing LICENSE, PKGBUILD, README.md...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is the standard GNU Affero General Public License version 3 text. It contains no executable code, no network requests, no obfuscation, and no system modifications. It is a static license file commonly distributed with open-source software. There are no security concerns.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/5] Reviewing LICENSE, PKGBUILD, README.md, orca-slicer.sh...
[2/5] Reviewing PKGBUILD, README.md, orca-slicer.sh...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a CMake-based project. Sources are fetched from the official GitHub repository and a PR patch (both with SHA256 checksums). No obfuscated code, suspicious network requests, or data exfiltration mechanisms are present. The build process uses typical CMake/Ninja steps, and the package() function installs files into standard locations. The use of `patchelf` to adjust RPATH is normal for bundled library layouts. The script calculates memory for parallel builds and removes unused Python artifacts, both benign operations. No signs of a supply-chain attack or injected malicious behavior.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD; no malicious indicators found.</summary>
</security_assessment>

[3/5] Reviewing README.md, orca-slicer.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD; no malicious indicators found.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a simple README.md that describes the AUR package. It contains no executable code, no network requests, no file operations, and no obfuscated content. It is purely informational text with a known issue link to the upstream repository. No security concerns are present.
</details>
<evidence></evidence>
<summary>README.md is documentation; no security issues.</summary>
</security_assessment>

[4/5] Reviewing orca-slicer.sh...
+ Reviewed README.md. Status: SAFE -- README.md is documentation; no security issues.
LLM auditresponse for orca-slicer.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard wrapper script for launching the OrcaSlicer application. It sets library paths, forces the C locale to work around segfaults, and detects NVIDIA GPUs on Wayland to apply Zink (Mesa OpenGL-on-Vulkan) workarounds if the driver version is &gt; 555. All commands (glxinfo, nvidia-smi) only query local system information for display compatibility purposes—they do not exfiltrate data or fetch code. The script then executes the package binary with an exec call. No evidence of malicious behavior; the file follows normal packaging practices.
</details>
<evidence></evidence>
<summary>Clean wrapper script; no malicious behavior detected.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed orca-slicer.sh. Status: SAFE -- Clean wrapper script; no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 25,134
  Completion Tokens: 1,965
  Total Tokens: 27,099
  Total Cost: $0.002616
  Execution Time: 23.55 seconds

Final Status: SAFE


No issues found.
