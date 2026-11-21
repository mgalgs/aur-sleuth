---
package: mutter-native-xwayland-docs
pkgbase: mutter-native-xwayland
pkgver: 51.1
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 40615
completion_tokens: 4052
total_tokens: 44667
cost: 0.00438471
execution_time: 28.37
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T16:07:54Z
file_verdicts:
  - file: .INSTALL
    status: safe
    summary: Routine installation message script, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata, no security concerns.
  - file: LICENSE
    status: safe
    summary: Standard GPLv2 license text, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious behavior detected.
  - file: README.md
    status: safe
    summary: Documentation file with no executable content.
  - file: 0001-xwayland-native-scaling-mode.patch
    status: safe
    summary: "The patch is a legitimate feature addition for Mutter's Xwayland scaling."
---

mutter-native-xwayland-docs is built from mutter-native-xwayland
Materializing mutter-native-xwayland-docs from local mirror...
Materialized mutter-native-xwayland-docs
Analyzing mutter-native-xwayland-docs AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope contains only standard variable declarations and function definitions. There are no command substitutions, eval statements, or other code that would execute during `makepkg --printsrcinfo`. All potentially dangerous operations (patching, building, installing) are confined to the `prepare()`, `build()`, and `package_*()` functions, which are not invoked during metadata parsing. No anomalies or malicious patterns are present at the top level.</details>
<evidence></evidence>
<summary>No dangerous top-level code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; safe to source.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .INSTALL...
[0/6] Reviewing .INSTALL, .SRCINFO...
[0/6] Reviewing .INSTALL, .SRCINFO, 0001-xwayland-native-scaling-mode.patch...
LLM auditresponse for .INSTALL:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script that only displays a configuration message to the user. It contains no network requests, file operations, command execution, obfuscation, or other potentially dangerous behavior. The script purely informs the user about how to enable a native Xwayland scaling mode via gsettings. This is normal packaging practice.
</details>
<evidence></evidence>
<summary>Routine installation message script, no security concerns.</summary>
</security_assessment>

[0/6] Reviewing .INSTALL, .SRCINFO, 0001-xwayland-native-scaling-mode.patch, LICENSE...
[1/6] Reviewing .SRCINFO, 0001-xwayland-native-scaling-mode.patch, LICENSE...
+ Reviewed .INSTALL. Status: SAFE -- Routine installation message script, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a `.SRCINFO` metadata descriptor for the `mutter-native-xwayland` AUR package. It contains only declarative fields such as package name, version, dependencies, source URLs, and checksums. All source URLs point to the official GNOME GitLab instance (`gitlab.gnome.org`). The patch file is listed with a non-SKIP checksum (b2sums). There is no executable code, no network requests, no obfuscation, and no suspicious system manipulation. The file conforms to standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard package metadata, no security concerns.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD...
[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata, no security concerns.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is the standard GNU General Public License version 2 (GPLv2) text, commonly included in open source software packages. It contains no executable code, no network operations, no system modifications, and no obfuscated content. It is purely a legal document describing the terms of the license. There is no evidence of any supply chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard GPLv2 license text, no security concerns.</summary>
</security_assessment>

[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD, README.md...
[3/6] Reviewing 0001-xwayland-native-scaling-mode.patch, PKGBUILD, README.md...
+ Reviewed LICENSE. Status: SAFE -- Standard GPLv2 license text, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices. All sources are fetched from official GNOME repositories (gitlab.gnome.org) with pinned commits/tags, and checksums are provided for verification. The build process uses meson and applies a single upstream patch for native Xwayland scaling. There are no obfuscated commands, unexpected network requests, or suspicious file operations. The subpackage splitting and file movement are routine. No evidence of supply-chain attack or malicious code injection.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no malicious behavior detected.</summary>
</security_assessment>

[4/6] Reviewing 0001-xwayland-native-scaling-mode.patch, README.md...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious behavior detected.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The provided file is a README.md documentation file that describes the purpose, installation, usage, and contents of the `mutter-native-xwayland` AUR package. It contains no executable code, no network requests, no obfuscated commands, and no system modifications beyond standard gsettings usage instructions. The file is purely informative and follows standard documentation practices for an AUR package. No security issues are present.
</details>
<evidence></evidence>
<summary>Documentation file with no executable content.</summary>
</security_assessment>

[5/6] Reviewing 0001-xwayland-native-scaling-mode.patch...
+ Reviewed README.md. Status: SAFE -- Documentation file with no executable content.
LLM auditresponse for 0001-xwayland-native-scaling-mode.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch file is a standard diff adding a new "native" Xwayland scaling mode to the Mutter compositor. All changes are source code modifications within the upstream project's scope: new GSettings enum entry, new region scaling functions, updates to buffer scale handling from integer to double precision, adjustments to coordinate transformations for cursor and window positioning, and corresponding unit tests. No network requests, no opaque data, no dangerous command execution, and no system file manipulation outside application boundaries are present. The code is consistent with normal GNOME/Mutter development. The only notable oddity is a copyright year of 2026 in the new test file, but that appears to be a typo rather than a sign of malice.
</details>
<evidence>
</evidence>
<summary>
The patch is a legitimate feature addition for Mutter's Xwayland scaling.
</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed 0001-xwayland-native-scaling-mode.patch. Status: SAFE -- The patch is a legitimate feature addition for Mutter's Xwayland scaling.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 40,615
  Completion Tokens: 4,052
  Total Tokens: 44,667
  Total Cost: $0.004385
  Execution Time: 28.37 seconds

Final Status: SAFE


No issues found.
