---
package: mutter-native-xwayland
pkgver: 51.1
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 40601
completion_tokens: 4358
total_tokens: 44959
cost: 0.00443853
execution_time: 28.31
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T16:11:09Z
file_verdicts:
  - file: .INSTALL
    status: safe
    summary: Informational install script only; no security issues.
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata file, no executable or malicious content.
  - file: LICENSE
    status: safe
    summary: Standard GPLv2 license text, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no security issues.
  - file: 0001-xwayland-native-scaling-mode.patch
    status: safe
    summary: Legitimate mutter patch, no malicious code.
  - file: README.md
    status: safe
    summary: README.md is documentation; no malicious content.
---

Materializing mutter-native-xwayland from local mirror...
Materialized mutter-native-xwayland
Analyzing mutter-native-xwayland AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope contains only standard variable definitions (package metadata, dependencies, source URLs, checksums). There are no command substitutions, external command executions, or any other top-level operations that would execute during `makepkg --printsrcinfo`. All function definitions (prepare, build, _pick, package_*) are inert until explicitly called, so they pose no risk at this stage. The source array references git repositories and a patch file, but these are just string declarations—no downloads or executions occur when the PKGBUILD is sourced. There is no evidence of malicious code in the top-level scope.
</details>
<evidence></evidence>
<summary>Top-level scope is safe; no dangerous operations during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope is safe; no dangerous operations during sourcing.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .INSTALL...
[0/6] Reviewing .INSTALL, .SRCINFO...
[0/6] Reviewing .INSTALL, .SRCINFO, 0001-xwayland-native-scaling-mode.patch...
LLM auditresponse for .INSTALL:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.INSTALL` file contains only `post_install()` and `post_upgrade()` functions that print an informational message to the user. The message explains how to optionally enable a scaling mode using `gsettings` commands. There are no network operations, no downloads, no execution of untrusted code, no obfuscation, no file writes outside standard stdout output, and no system modifications. This is standard packaging practice for providing post-install instructions.
</details>
<evidence></evidence>
<summary>Informational install script only; no security issues.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, 0001-xwayland-native-scaling-mode.patch...
+ Reviewed .INSTALL. Status: SAFE -- Informational install script only; no security issues.
[1/6] Reviewing .SRCINFO, 0001-xwayland-native-scaling-mode.patch, LICENSE...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a declarative metadata file used by AUR helpers. It contains no executable code, no scripts, and no instructions that could perform network requests, file operations, or system modifications. All source URLs point to legitimate GitLab repositories under gitlab.gnome.org (the upstream GNOME project), and the patch file is bundled within the package. The checksums (b2sums) are provided and non-SKIP, allowing verification of the patch. No obfuscation, encoded commands, or suspicious references are present. The content follows standard AUR packaging practices and presents no supply-chain attack indicators.
</details>
<evidence>
</evidence>
<summary>Declarative metadata file, no executable or malicious content.</summary>
</security_assessment>

[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata file, no executable or malicious content.
[2/6] Reviewing 0001-xwayland-native-scaling-mode.patch, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is the standard GNU General Public License version 2 text. It contains no executable code, no network requests, no file operations, and no obfuscated content. It is a plain-text license file commonly distributed with open-source software. There is no evidence of any malicious or suspicious behavior.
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
The PKGBUILD follows standard AUR packaging practices for a GNOME mutter fork. All sources are fetched from official GitLab repositories (GNOME/mutter and GNOME/gvdb) with pinned tags/commits. The build process uses meson, and the only external patch is a local file (`0001-xwayland-native-scaling-mode.patch`) with a valid checksum. No obfuscated code, suspicious network requests, dangerous command invocations, or unexpected system modifications are present. The package splits into subpackages using a helper function, which is standard. There are no signs of supply-chain injection or malicious behavior.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no security issues.</summary>
</security_assessment>

[4/6] Reviewing 0001-xwayland-native-scaling-mode.patch, README.md...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no security issues.
LLM auditresponse for 0001-xwayland-native-scaling-mode.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard GNU diff/patch that adds a "native" scaling mode for Xwayland in the mutter compositor. The changes introduce a new GSettings enum `xwayland-scaling-mode` with options "automatic" (existing behavior) and "native" (new), and refactor internal scale types from `int`/`float` to `double` to support fractional scaling. All modifications are confined to mutter's own source tree: gschema XML, C source files (settings, compositor, wayland surface handling, X11 display, monitor management, cursor/painter code), and test infrastructure.  
There is no evidence of injected malicious code: no network requests, no data exfiltration, no obfuscation, no execution of attacker-controlled content, no file operations outside the application's scope, and no tampering with unrelated system files. The 2026 copyright year in the new test file is a typo/mistake, not a sign of malice. The patch serves the stated purpose of adding an Xwayland scaling mode to mutter.
</details>
<evidence></evidence>
<summary>Legitimate mutter patch, no malicious code.</summary>
</security_assessment>

[5/6] Reviewing README.md...
+ Reviewed 0001-xwayland-native-scaling-mode.patch. Status: SAFE -- Legitimate mutter patch, no malicious code.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard README.md for an AUR package that provides a patched version of GNOME Mutter. It contains only documentation, including a description of the patch, installation instructions, usage examples, caveats, and licensing information. There is no embedded code, no network requests, no obfuscation, no dangerous commands, and no reference to untrusted external hosts. The content is entirely benign and consistent with legitimate AUR packaging practices.
</details>
<evidence></evidence>
<summary>README.md is documentation; no malicious content.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed README.md. Status: SAFE -- README.md is documentation; no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 40,601
  Completion Tokens: 4,358
  Total Tokens: 44,959
  Total Cost: $0.004439
  Execution Time: 28.31 seconds

Final Status: SAFE


No issues found.
