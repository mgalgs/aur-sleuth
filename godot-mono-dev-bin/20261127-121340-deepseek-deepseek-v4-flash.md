---
package: godot-mono-dev-bin
pkgbase: godot-dev-bin
pkgver: 4.8beta5
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 19040
completion_tokens: 2100
total_tokens: 21140
cost: 0.00209160
execution_time: 32.87
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-27T12:13:39Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no security issues.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore, no security issues.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config for godot-dev-bin, safe.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for official Godot binaries, no malicious content.
---

godot-mono-dev-bin is built from godot-dev-bin
Materializing godot-mono-dev-bin from local mirror...
Cloning https://aur.archlinux.org/godot-dev-bin.git...
Cloned godot-mono-dev-bin
Analyzing godot-mono-dev-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD only contains variable definitions and a single command substitution that performs string transformation on a hardcoded version string using `printf` and `sed`. There are no network requests, file writes, obfuscated code, or any other dangerous operations that could execute during sourcing. The function bodies (`prepare()`, `package_*()`) are not executed by `makepkg --printsrcinfo`, so they are out of scope for this gate. No evidence of malicious code at the global scope.</details>
<evidence></evidence>
<summary>Top-level code only has safe string manipulation; no malice.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level code only has safe string manipulation; no malice.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, .nvchecker.toml...
[0/4] Reviewing .SRCINFO, .nvchecker.toml, .gitignore...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR metadata file for the `godot-mono-dev-bin` package. It declares the package name, version, architecture-specific sources, and cryptographic hash checksums for all downloads. All source URLs point to the official Godot GitHub releases (`github.com/godotengine/godot-builds`), and every source has corresponding SHA-256 and SHA-512 checksums—none are skipped. There is no obfuscated content, no dangerous commands, and no unexpected network destinations. The file is a straightforward, well-formed packaging description and contains no evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Standard metadata file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, .nvchecker.toml, .gitignore, PKGBUILD...
[1/4] Reviewing .nvchecker.toml, .gitignore, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.gitignore` file is a standard version-control configuration file used in AUR package repositories. It instructs Git to ignore all files except the specific ones listed (`PKGBUILD`, `.SRCINFO`, `.gitignore`, `.nvchecker.toml`). This is a routine practice for maintaining AUR packages, ensuring only the essential files are tracked. No malicious behavior, obfuscation, or dangerous operations are present.
</details>
<evidence>
</evidence>
<summary>Standard .gitignore, no security issues.</summary>
</security_assessment>

[2/4] Reviewing .nvchecker.toml, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore, no security issues.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.nvchecker.toml` is a standard configuration for the `nvchecker` tool, which automates version checking for AUR packages. It uses the `jq` source type to query the GitHub API for the official godotengine/godot-builds repository, extracting version numbers from JSON filenames. There is no code execution, no external downloads, no obfuscation, and no data exfiltration. The commented-out sections are alternative configuration attempts that are not active. This file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard nvchecker config for godot-dev-bin, safe.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config for godot-dev-bin, safe.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch Linux binary package that downloads official Godot Engine binaries from the project's own GitHub builds repository (`github.com/godotengine/godot-builds`). All source URLs point to this trusted upstream, and every source file has a `sha256sums` and `sha512sums` entry (none set to 'SKIP') providing integrity verification.

The `prepare()` function only modifies desktop file metadata (name, icon, exec command) and fixes a MIME XML namespace string – all routine packaging tasks. The `package_*()` functions simply install the precompiled binaries, documentation, icons, desktop files, and man pages, along with creating symlinks. There are no network requests outside the declared source array, no obfuscated code, no execution of downloaded content, no system modifications beyond installation into `$pkgdir`, and no exfiltration of data.

The PKGBUILD is transparent, well-structured, and contains only expected packaging operations for distributing Godot Engine development binaries.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for official Godot binaries, no malicious content.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for official Godot binaries, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 19,040
  Completion Tokens: 2,100
  Total Tokens: 21,140
  Total Cost: $0.002092
  Execution Time: 32.87 seconds

Final Status: SAFE


No issues found.
