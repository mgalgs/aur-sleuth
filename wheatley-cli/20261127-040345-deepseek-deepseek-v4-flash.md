---
package: wheatley-cli
pkgver: 0.3.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 7393
completion_tokens: 1072
total_tokens: 8465
cost: 0.00085833
execution_time: 15.84
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T04:03:44Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard npm PKGBUILD with pinned checksum.
---

Materializing wheatley-cli from local mirror...
Cloning https://aur.archlinux.org/wheatley-cli.git...
Cloned wheatley-cli
Analyzing wheatley-cli AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only top-level variable assignments and a single `package()` function. No command substitutions, backticks, `eval`, `curl`, `wget`, or other dangerous constructs appear in the global scope. The source array points to the official npm registry over HTTPS with a pinned checksum. Running `makepkg --printsrcinfo` will only source the file and evaluate these static assignments, which is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; safe to source.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an AUR package. It declares the package name, version, description, dependencies, and source location. The source is pulled from the official npm registry (`registry.npmjs.org`) with a pinned version and a SHA-256 checksum provided. There are no scripts, network requests, file operations, or any executable code present. The file simply describes the package for the AUR build system. No indicators of malicious behavior or supply-chain attack are present.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata, no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD installs the `@wheatley-ai/cli` npm package from the official npm registry with a pinned sha256 checksum. The `package()` function uses standard `npm install -g` with `--prefix` and `--cache`, then fixes permissions and ownership. A `sed` command removes the local install prefix from `package.json` files, which is a common hygiene practice. The license is symlinked. There are no suspicious network requests, no obfuscated code, no dangerous commands (eval, base64, curl, wget), and no unexpected file operations. The checksum is pinned, so the source integrity is verified.
</details>
<evidence></evidence>
<summary>Standard npm PKGBUILD with pinned checksum.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard npm PKGBUILD with pinned checksum.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 7,393
  Completion Tokens: 1,072
  Total Tokens: 8,465
  Total Cost: $0.000858
  Execution Time: 15.84 seconds

Final Status: SAFE


No issues found.
