---
package: ladybird
pkgver: 2026.48.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13538
completion_tokens: 2403
total_tokens: 15941
cost: 0.00165096
execution_time: 23.03
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T04:04:25Z
file_verdicts:
  - file: gcc-build.patch
    status: safe
    summary: Patch adds a compiler flag; no security issues.
  - file: hb-fc-whole-archive.patch
    status: safe
    summary: Innocuous build system patch, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata, no security concerns
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with pinned sources, no malicious behavior.
---

Materializing ladybird from local mirror...
Cloning https://aur.archlinux.org/ladybird.git...
Cloned ladybird
Analyzing ladybird AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable declarations and function definitions at the top level. No commands are executed outside of the `prepare()`, `build()`, or `package()` functions, which are not invoked during `makepkg --printsrcinfo`. There are no dangerous top-level command substitutions, network requests, or obfuscated code. The use of `SKIP` checksums for git sources is normal AUR practice and does not pose a risk at this stage.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; safe to source.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, gcc-build.patch...
LLM auditresponse for gcc-build.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a straightforward patch that adds a single compiler warning flag (`-Wno-restrict`) to suppress a specific GCC warning during the build. The change is benign and follows standard packaging practices for handling build warnings. There is no evidence of malicious behavior, obfuscation, or unintended side effects.
</details>
<evidence></evidence>
<summary>Patch adds a compiler flag; no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, gcc-build.patch, hb-fc-whole-archive.patch...
[1/4] Reviewing .SRCINFO, PKGBUILD, hb-fc-whole-archive.patch...
+ Reviewed gcc-build.patch. Status: SAFE -- Patch adds a compiler flag; no security issues.
LLM auditresponse for hb-fc-whole-archive.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a patch that modifies a CMake build file to add linker flags (`-Wl,--whole-archive harfbuzz fontconfig -Wl,--no-whole-archive`) to the `ladybird` executable target. This is a standard build system change to ensure that all symbols from the static libraries `harfbuzz` and `fontconfig` are fully linked. There is no obfuscation, no network requests, no file system manipulation outside the build system, and no execution of untrusted code. The change serves the application's stated purpose and follows normal packaging and build practices. No evidence of supply chain attack or malicious behavior is present.
</details>
<evidence>

</evidence>
<summary>Innocuous build system patch, no security concerns.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed hb-fc-whole-archive.patch. Status: SAFE -- Innocuous build system patch, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file contains standard metadata for the ladybird AUR package. Sources point to the official LadybirdBrowser GitHub repository and the Microsoft vcpkg project, both legitimate. Checksums for VCS sources are correctly set to SKIP, which is normal for git sources. Patch files have valid sha256sums. No obfuscated code, suspicious URLs, or malicious commands are present. The file follows standard AUR packaging conventions without any evidence of supply-chain compromise.
</details>
<evidence>
</evidence>
<summary>Standard package metadata, no security concerns</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata, no security concerns
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a complex project that relies on vcpkg for dependencies. The sources are pinned: the ladybird source uses a specific tag, and vcpkg is pinned to a specific commit. The two patches are provided locally with valid SHA-256 checksums. The prepare() function performs typical tasks: setting up the Rust toolchain, patching upstream files, bootstrapping vcpkg (which may download a prebuilt binary from a pinned commit, but this is an expected vcpkg behavior and not unique to this package), and configuring the build with CMake. No obfuscated commands, external code executions beyond declared sources, data exfiltration, or backdoors are present. The package() function installs only expected application components and creates standard symlinks. The use of `VCPKG_DISABLE_METRICS` and `-disableMetrics` suggests respect for privacy. Overall, the file shows no evidence of a supply-chain attack.
</details>
<evidence>

</evidence>
<summary>Standard AUR PKGBUILD with pinned sources, no malicious behavior.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with pinned sources, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,538
  Completion Tokens: 2,403
  Total Tokens: 15,941
  Total Cost: $0.001651
  Execution Time: 23.03 seconds

Final Status: SAFE


No issues found.
