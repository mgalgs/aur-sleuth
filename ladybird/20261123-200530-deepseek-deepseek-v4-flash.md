---
package: ladybird
pkgver: 2026.47.7
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13444
completion_tokens: 1767
total_tokens: 15211
cost: 0.00152802
execution_time: 12.29
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T20:05:30Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no malicious content.
  - file: hb-fc-whole-archive.patch
    status: safe
    summary: Standard build patch; no security concerns.
  - file: gcc-build.patch
    status: safe
    summary: Benign GCC warning-suppression patch; no security concerns found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR package with no malicious indicators.
---

Materializing ladybird from local mirror...
Materialized ladybird
Analyzing ladybird AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#39;s global scope contains only standard variable assignments (pkgname, pkgver, source, sha256sums, etc.) and function definitions (prepare, build, package). There are no command substitutions, backtick executions, eval calls, or any other code that would execute during sourcing. All potentially dangerous operations are confined to functions that are not invoked by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD for metadata parsing is safe.
</details>
<evidence></evidence>
<summary>No top-level code execution; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution; safe to source.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, PKGBUILD...
[0/4] Reviewing .SRCINFO, PKGBUILD, gcc-build.patch...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is purely metadata describing the ladybird package. It references legitimate upstream sources (GitHub repositories for ladybird and vcpkg), patches with valid SHA-256 checksums, and standard build dependencies. There are no embedded commands, network requests, obfuscated code, or suspicious operations. The `SKIP` checksums on the git sources are standard for VCS-based packages and do not indicate malice. No evidence of supply-chain attack or malicious intent was found.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no malicious content.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, PKGBUILD, gcc-build.patch, hb-fc-whole-archive.patch...
[1/4] Reviewing PKGBUILD, gcc-build.patch, hb-fc-whole-archive.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no malicious content.
LLM auditresponse for hb-fc-whole-archive.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies a CMakeLists.txt to add linker flags `-Wl,--whole-archive` for `harfbuzz` and `fontconfig` libraries. This is a standard practice to force the inclusion of all symbols from static libraries, preventing undefined reference errors during linking. There is no malicious behavior such as code execution, data exfiltration, or network requests. The content is consistent with normal build system adjustments.
</details>
<evidence></evidence>
<summary>Standard build patch; no security concerns.</summary>
</security_assessment>

[2/4] Reviewing PKGBUILD, gcc-build.patch...
+ Reviewed hb-fc-whole-archive.patch. Status: SAFE -- Standard build patch; no security concerns.
LLM auditresponse for gcc-build.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a small patch that adds a single compile option `-Wno-restrict` to the Ladybird build system's CMake configuration. The change simply suppresses a GCC warning (potentially to avoid treating a `-Wrestrict` diagnostic as an error, given `-Werror` is enabled nearby). There is no evidence of malicious behavior: no network access, no encoded or obfuscated code, no file operations beyond a normal source patch, and no unexpected modifications. The patch is entirely consistent with standard packaging and upstream build configuration adjustments.
</details>
<evidence>
</evidence>
<summary>
Benign GCC warning-suppression patch; no security concerns found.
</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed gcc-build.patch. Status: SAFE -- Benign GCC warning-suppression patch; no security concerns found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard packaging practices for a complex project that uses vcpkg and CMake. All source references point to the project's own upstream (LadybirdBrowser/ladybird) or to the official Microsoft vcpkg repository. Patch files have valid sha256 checksums. No obfuscated code, unexpected network requests, insecure command execution, or data exfiltration is present. The use of SKIP checksums on VCS sources is normal and expected. The bootstrap-vcpkg.sh invocation is part of the project's established build system and does not represent a supply-chain attack within the scope of this AUR package.
</details>
<evidence></evidence>
<summary>Standard AUR package with no malicious indicators.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR package with no malicious indicators.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,444
  Completion Tokens: 1,767
  Total Tokens: 15,211
  Total Cost: $0.001528
  Execution Time: 12.29 seconds

Final Status: SAFE


No issues found.
