---
package: ghostty-terminfo-nightly-bin
pkgbase: ghostty-nightly-bin
pkgver: 20261120.r18867.gd69f9ed
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 11374
completion_tokens: 3147
total_tokens: 14521
cost: 0.00159012
execution_time: 36.5
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T12:11:23Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: LICENSE
    status: safe
    summary: ISC license file, no executable or suspicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with verified sources and no malicious code.
---

ghostty-terminfo-nightly-bin is built from ghostty-nightly-bin
Materializing ghostty-terminfo-nightly-bin from local mirror...
Cloning https://aur.archlinux.org/ghostty-nightly-bin.git...
Cloned ghostty-terminfo-nightly-bin
Analyzing ghostty-terminfo-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level global scope contains only variable definitions (string assignments and arrays). There are no command substitutions, function executions, or any other statements that would execute code during sourcing. Therefore `makepkg --printsrcinfo` will not run any potentially malicious code.</details>
<evidence></evidence>
<summary>Sourcing the PKGBUILD is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Sourcing the PKGBUILD is safe.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a declarative metadata file for an Arch User Repository (AUR) package. It specifies the package name, version, dependencies, source URLs (all pointing to GitHub releases from `jpenilla/ghostty-nightly-bin`), and SHA-256 checksums for each source. There are no executable commands, no obfuscated code, no network requests beyond declaring upstream download URLs, and no suspicious file operations. The file follows standard AUR packaging practices. The checksums are provided (not SKIP), and the sources point to the expected upstream project. No evidence of malicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[1/3] Reviewing LICENSE, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text, commonly used for open-source software. It contains no executable code, no network operations, no file manipulation, and no instructions. There is nothing in this file that deviates from a typical license file included in a software distribution. No security concerns are present.
</details>
<evidence>
</evidence>
<summary>ISC license file, no executable or suspicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- ISC license file, no executable or suspicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard packaging practices for a prebuilt binary package. It downloads tarballs from a GitHub releases URL with pinned SHA256 checksums, extracts them into the package directory using `bsdtar`, and defines appropriate dependencies and metadata. There are no evals, base64 decoding, unexpected network calls beyond the declared source array, file operations beyond standard extraction, or other suspicious commands. The only potential concern is that the source originates from a third-party GitHub account (jpenilla) rather than the official upstream; however, this is common for nightly-bin packages when official binaries are not provided directly, and the use of SHA256 checksums provides integrity verification. No genuinely malicious behavior is present.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD with verified sources and no malicious code.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with verified sources and no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 11,374
  Completion Tokens: 3,147
  Total Tokens: 14,521
  Total Cost: $0.001590
  Execution Time: 36.50 seconds

Final Status: SAFE


No issues found.
