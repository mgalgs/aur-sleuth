---
package: alpm-html
pkgver: 0.11.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14000
completion_tokens: 1508
total_tokens: 15508
cost: 0.00153144
execution_time: 18.41
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T04:11:15Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE
    status: safe
    summary: Standard license file, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: REUSE.toml
    status: safe
    summary: Declarative metadata file, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with pinned source and checksums.
---

Materializing alpm-html from local mirror...
Materialized alpm-html
Analyzing alpm-html AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains standard variable assignments, array definitions, and function declarations. No top-level command substitutions, evals, or other executable code that would run during `makepkg --printsrcinfo`. The `build()` and `package()` functions are not executed during this command, so their contents are out of scope for this gate. There is no risk of executing malicious code during parsing.
</details>
<evidence></evidence>
<summary>Top-level scope contains only safe variable definitions.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level scope contains only safe variable definitions.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, LICENSE...
[0/5] Reviewing .SRCINFO, LICENSE, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC software license, containing no executable code, obfuscated content, or suspicious operations. It is a plaintext legal notice and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, LICENSE, LICENSE, PKGBUILD...
[1/5] Reviewing .SRCINFO, LICENSE, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a plain text license file (ISC-style) with no executable code, network requests, obfuscation, or any suspicious content. It contains only the standard copyright and permission notice, which is typical for software distribution. There is no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard license file, no malicious content.</summary>
</security_assessment>

[1/5] Reviewing .SRCINFO, LICENSE, PKGBUILD, REUSE.toml...
[2/5] Reviewing .SRCINFO, PKGBUILD, REUSE.toml...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard metadata file for Arch User Repository (AUR) packages. It declares the package name, version, description, dependencies, source URL, and checksums. The source URL points to the official upstream repository (code.aether.earth/nogweii/alpm-html) and is pinned to a specific version (v0.11.0.tar.gz) with both sha512 and b2 checksums provided. There are no executable commands, obfuscated content, or unusual constructs. The file contains only declarative metadata in the expected AUR format. No evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[3/5] Reviewing PKGBUILD, REUSE.toml...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard REUSE configuration file that declares copyright and license metadata for a set of files in the package. It contains only static path lists and SPDX identifiers. There is no executable code, network requests, obfuscation, or any deviation from normal packaging practices. The file is entirely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Declarative metadata file, no security concerns.</summary>
</security_assessment>

[4/5] Reviewing PKGBUILD...
+ Reviewed REUSE.toml. Status: SAFE -- Declarative metadata file, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard Arch package build file for the `alpm-html` package. It defines a pinned version (0.11.0) with a source tarball from the project's own upstream repository (`code.aether.earth`). Both SHA-512 and BLAKE2 checksums are provided for integrity verification. The `build()` function only compiles a man page using `a2x` (AsciiDoc to man page converter), and the `package()` function installs files (resources, the main Python script, changelog, and man page) into standard system directories under `$pkgdir`. There are no suspicious network requests, obfuscated code, dangerous commands (like `eval`, `curl`, `wget`, or `git pull`), or any modifications outside the package's own scope. The behavior is fully consistent with legitimate packaging practices.
</details>
<evidence>
</evidence>
<summary>Clean PKGBUILD with pinned source and checksums.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with pinned source and checksums.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,000
  Completion Tokens: 1,508
  Total Tokens: 15,508
  Total Cost: $0.001531
  Execution Time: 18.41 seconds

Final Status: SAFE


No issues found.
