---
package: restish-mcp
pkgbase: restish
pkgver: 2.3.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 21257
completion_tokens: 2798
total_tokens: 24055
cost: 0.00241677
execution_time: 49.76
files_reviewed: 8
files_skipped: 0
maintainer_files: 8
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T16:11:38Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security concerns.
  - file: .nvchecker.toml
    status: safe
    summary: Safe nvchecker config for restish package.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore, no malicious content.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: restish-plugin.install
    status: safe
    summary: Informational install script, no malicious code.
  - file: REUSE.toml
    status: safe
    summary: Safe metadata configuration file.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no security issues found.
---

restish-mcp is built from restish
Materializing restish-mcp from local mirror...
Materialized restish-mcp
Analyzing restish-mcp AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions and function declarations at the top level. No commands or command substitutions execute during sourcing. The `_env()` function uses `$(go env GOCACHE)` but it is defined, not invoked. No network requests, file operations, or data exfiltration occur when `makepkg --printsrcinfo` sources the file. All package functions (`prepare`, `build`, `check`, `package_*`) are defined but not executed during this step.
</details>
<evidence></evidence>
<summary>No top-level executable code; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level executable code; safe to source.
Reviewing the 8 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/8] Reviewing .SRCINFO...
[0/8] Reviewing .SRCINFO, .nvchecker.toml...
[0/8] Reviewing .SRCINFO, .nvchecker.toml, .gitignore...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file describes the `restish` package and its split sub-packages (`restish-bulk`, `restish-csv`, `restish-mcp`, `restish-pkcs11`). The source is a pinned GitHub release tarball with a valid sha256 checksum. There is no obfuscated code, no suspicious network requests, no unexpected file operations, and no commands that deviate from standard AUR packaging practices. The file is purely metadata and poses no security threat.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security concerns.</summary>
</security_assessment>

[0/8] Reviewing .SRCINFO, .nvchecker.toml, .gitignore, LICENSE...
[1/8] Reviewing .nvchecker.toml, .gitignore, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security concerns.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration for nvchecker, a tool that monitors upstream releases. It instructs nvchecker to check the official GitHub repository `rest-sh/restish` for new releases with a `v` prefix. There is no embedded malicious code, no obfuscation, no unexpected network destinations, and no execution of arbitrary commands. This is a standard and safe packaging helper file.
</details>
<evidence></evidence>
<summary>Safe nvchecker config for restish package.</summary>
</security_assessment>

[2/8] Reviewing .gitignore, LICENSE...
+ Reviewed .nvchecker.toml. Status: SAFE -- Safe nvchecker config for restish package.
[2/8] Reviewing .gitignore, LICENSE, LICENSE...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file is a standard Git ignore configuration. It ignores all files by default and then explicitly un-ignores files needed for the AUR package (e.g., PKGBUILD, .SRCINFO, license files). There is no code, no network activity, no obfuscation, and no system modifications. It is a benign configuration file with no security implications.
</details>
<evidence></evidence>
<summary>Standard .gitignore, no malicious content.</summary>
</security_assessment>

[3/8] Reviewing LICENSE, LICENSE...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore, no malicious content.
[3/8] Reviewing LICENSE, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC-style license file used by the Arch Linux Contributors. It contains no executable code, no instructions, no network requests, no system modifications, and no obfuscated content. It is a purely declarative legal text with no security implications.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[4/8] Reviewing LICENSE, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
[4/8] Reviewing LICENSE, PKGBUILD, REUSE.toml...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text. It contains no executable code, no network operations, no obfuscation, and no system modifications. This is a routine license file that accompanies the package and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[4/8] Reviewing LICENSE, PKGBUILD, REUSE.toml, restish-plugin.install...
[5/8] Reviewing PKGBUILD, REUSE.toml, restish-plugin.install...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for restish-plugin.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script that only outputs informational text to the user. It does not perform any network operations, execute external commands, modify system files, or contain obfuscated code. The content is purely educational, advising users how to manually enable plugins via symlinks. No malicious behavior is present.
</details>
<evidence></evidence>
<summary>Informational install script, no malicious code.</summary>
</security_assessment>

[6/8] Reviewing PKGBUILD, REUSE.toml...
+ Reviewed restish-plugin.install. Status: SAFE -- Informational install script, no malicious code.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a REUSE.toml configuration file used to declare copyright and license metadata for project files. It contains only static, declarative content: a version number and an annotation block listing paths and associated SPDX copyright/license identifiers. There is no executable code, no network requests, no file operations, and no obfuscation. It poses no security risk.
</details>
<evidence></evidence>
<summary>Safe metadata configuration file.</summary>
</security_assessment>

[7/8] Reviewing PKGBUILD...
+ Reviewed REUSE.toml. Status: SAFE -- Safe metadata configuration file.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch Linux packaging practices for a Go application. It fetches the source from the upstream GitHub repository with a pinned version tarball and a valid SHA256 checksum for integrity verification. The build process uses standard Go tooling (`go mod download`, `go build`, `go test`) and installs files into `$pkgdir` using `install` commands. The `_env()` function sets sanitized environment variables (including a local `HOME` inside `$srcdir`) and unsets `BROWSER` and XDG variables to prevent unintended interactions with the builder’s environment — a normal, defensive practice. No malicious or suspicious patterns (obfuscated code, unauthorized network requests, data exfiltration, backdoors, or unexpected file operations) are present. The reference to `restish-plugin.install` is an expected AUR install script for split packages; its contents are not included in this file, but nothing in the PKGBUILD itself is problematic.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no security issues found.</summary>
</security_assessment>

[8/8] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no security issues found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 21,257
  Completion Tokens: 2,798
  Total Tokens: 24,055
  Total Cost: $0.002417
  Execution Time: 49.76 seconds

Final Status: SAFE


No issues found.
