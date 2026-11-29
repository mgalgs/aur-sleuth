---
package: craft-launcher-bin
pkgver: 0.20.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8491
completion_tokens: 1714
total_tokens: 10205
cost: 0.00107271
execution_time: 13.29
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T04:15:10Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata file; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with pinned checksums and no suspicious behavior.
---

Materializing craft-launcher-bin from local mirror...
Materialized craft-launcher-bin
Analyzing craft-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions, a function definition for `package()`, and source/checksum arrays. No command substitutions, backticks, or other executable constructs appear in the global scope. The `source` URLs are simple strings and are not fetched or executed during sourcing. All content is static and does not execute any external commands. Therefore, running `makepkg --printsrcinfo` (which sources the file) poses no security risk.
</details>
<evidence>
</evidence>
<summary>No dangerous top-level code present.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code present.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` file for an AUR package. It contains only declarative metadata (package name, version, dependencies, source URLs with pinned SHA256 checksums, etc.). There is no executable code, no suspicious network destinations, no obfuscation, and no unexpected file operations. The source tarballs are fetched via HTTPS from the project's own GitHub releases page, with checksums provided. All content is consistent with legitimate AUR packaging practices.
</details>
<evidence>
</evidence>
<summary>Declarative metadata file; no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata file; no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard AUR package for distributing a prebuilt binary from the upstream GitHub repository (storytold/artcraft-launcher). The source URLs point to the project's own release assets, with pinned SHA-256 checksums for both x86_64 and aarch64. The package() function only copies the binary and associated shared files into the package directory; there are no network requests, obfuscated code, dangerous commands (eval, curl, wget, etc.), or any operations that manipulate data outside the package‘s intended scope. No evidence of supply-chain injection or malicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with pinned checksums and no suspicious behavior.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with pinned checksums and no suspicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,491
  Completion Tokens: 1,714
  Total Tokens: 10,205
  Total Cost: $0.001073
  Execution Time: 13.29 seconds

Final Status: SAFE


No issues found.
