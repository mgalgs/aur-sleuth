---
package: mutter-native-xwayland-devkit
pkgbase: mutter-native-xwayland
pkgver: 51.1
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 40457
completion_tokens: 3159
total_tokens: 43616
cost: 0.00420975
execution_time: 29.34
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T16:09:29Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata, no malicious content.
  - file: .INSTALL
    status: safe
    summary: Package install message only, no malicious activity.
  - file: LICENSE
    status: safe
    summary: Standard open-source license file, no security concerns.
  - file: README.md
    status: safe
    summary: Documentation file, no executable content.
  - file: 0001-xwayland-native-scaling-mode.patch
    status: safe
    summary: Legitimate feature patch, no malicious behavior found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious code found.
---

mutter-native-xwayland-devkit is built from mutter-native-xwayland
Materializing mutter-native-xwayland-devkit from local mirror...
Materialized mutter-native-xwayland-devkit
Analyzing mutter-native-xwayland-devkit AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope contains only variable assignments (pkgbase, pkgname, etc.) and function definitions (prepare, build, _pick, package_*). No command substitutions, eval calls, or any other executable code that runs during sourcing is present. The source array references standard Git repositories and a patch file, but these are not fetched or executed at this stage. `makepkg --printsrcinfo` simply sources this file and extracts metadata; no malicious operations can occur from the global scope of this PKGBUILD.
</details>
<evidence>
</evidence>
<summary>No dangerous code in global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous code in global scope.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .INSTALL...
[0/6] Reviewing .INSTALL, .SRCINFO...
[0/6] Reviewing .INSTALL, .SRCINFO, 0001-xwayland-native-scaling-mode.patch...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .SRCINFO metadata file for an AUR package. It declares package metadata, dependencies, sources (all pointing to official GNOME git repositories with a specific tag and commit), and checksums (b2sums). No executable code, obfuscation, suspicious network requests, or unexpected operations are present. The file follows normal AUR packaging conventions and does not contain any supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata, no malicious content.</summary>
</security_assessment>

[1/6] Reviewing .INSTALL, 0001-xwayland-native-scaling-mode.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata, no malicious content.
[1/6] Reviewing .INSTALL, 0001-xwayland-native-scaling-mode.patch, LICENSE...
LLM auditresponse for .INSTALL:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.INSTALL` file contains only standard package installation messages. It prints introductory instructions about an Xwayland scaling mode feature and how to configure it via `gsettings`. There are no network requests, file system modifications, code execution, or any other behavior that deviates from normal packaging practices. The content is purely informational.
</details>
<evidence>
</evidence>
<summary>Package install message only, no malicious activity.</summary>
</security_assessment>

[1/6] Reviewing .INSTALL, 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD...
[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD...
+ Reviewed .INSTALL. Status: SAFE -- Package install message only, no malicious activity.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a copy of the GNU General Public License version 2, a standard software license. It contains no executable code, no network requests, no file operations, and no instructions that could be interpreted as malicious. This is a typical license file found in many open-source packages.
</details>
<evidence></evidence>
<summary>Standard open-source license file, no security concerns.</summary>
</security_assessment>

[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD, README.md...
[3/6] Reviewing 0001-xwayland-native-scaling-mode.patch, PKGBUILD, README.md...
+ Reviewed LICENSE. Status: SAFE -- Standard open-source license file, no security concerns.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a Markdown README documenting the purpose, installation, and usage of the `mutter-native-xwayland` AUR package. It contains no executable code, no network requests, no file operations, and no embedded scripts. Everything is plain text explaining the package's patch and how to use GSettings to enable native Xwayland scaling. There are no security concerns whatsoever.
</details>
<evidence></evidence>
<summary>Documentation file, no executable content.</summary>
</security_assessment>

[4/6] Reviewing 0001-xwayland-native-scaling-mode.patch, PKGBUILD...
+ Reviewed README.md. Status: SAFE -- Documentation file, no executable content.
LLM auditresponse for 0001-xwayland-native-scaling-mode.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a patch that adds a native scaling mode for Xwayland in mutter. It introduces a new GSettings key `xwayland-scaling-mode` with values "automatic" and "native", and modifies several source files to support fractional scale values, round coordinates appropriately, and propagate the new setting. All changes are consistent with legitimate upstream feature development. There are no network requests, no execution of external code, no obfuscation, no attempts to exfiltrate data, and no modification of unrelated system files. The patch is a standard set of modifications for an AUR package that aims to improve Xwayland scaling behavior.
</details>
<evidence>
</evidence>
<summary>Legitimate feature patch, no malicious behavior found.</summary>
</security_assessment>

[5/6] Reviewing PKGBUILD...
+ Reviewed 0001-xwayland-native-scaling-mode.patch. Status: SAFE -- Legitimate feature patch, no malicious behavior found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch Linux packaging script for the mutter-native-xwayland package.  
All source URLs point to official GNOME GitLab repositories (mutter and gvdb) or a local patch file.  
BLAKE2 checksums are provided and non-SKIP, ensuring source integrity.  
The build process uses meson as expected, and the `MESON_PACKAGE_CACHE_DIR` export is a legitimate subproject injection.  
No obfuscated code, dangerous commands (e.g., curl, eval, base64), data exfiltration, or backdoors are present.  
The only external file referenced that is not listed in the `source` array is `.INSTALL`, which is a standard Arch packaging mechanism for install scripts; its content is not available here but does not by itself indicate malice.  
Overall, the file adheres to safe packaging practices.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no malicious code found.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious code found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 40,457
  Completion Tokens: 3,159
  Total Tokens: 43,616
  Total Cost: $0.004210
  Execution Time: 29.34 seconds

Final Status: SAFE


No issues found.
