---
package: koral-bin-nightly
pkgver: 2.0.0alpha1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 7874
completion_tokens: 1193
total_tokens: 9067
cost: 0.00092340
execution_time: 11.43
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T08:04:26Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no security issues.
---

Materializing koral-bin-nightly from local mirror...
Cloning https://aur.archlinux.org/koral-bin-nightly.git...
Cloned koral-bin-nightly
Analyzing koral-bin-nightly AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable assignments (pkgname, pkgver, source, sha256sums, etc.) and a `package()` function definition. There are no command substitutions, eval statements, or any other executable code in the global scope that would run when the file is sourced. The `source` array simply defines a URL string; no download or network activity occurs at sourcing time. Running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No malicious top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; sourcing is safe.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard Arch Linux package metadata file for the `koral-bin-nightly` package. It declares a single source tarball sourced from the project&#39;s official GitHub releases page (`https://github.com/mafuzyk/koral/releases/download/v2.0.0-alpha.1/koral-x86_64-linux.tar.gz`) with a specific SHA256 checksum. Dependencies, options, and other fields are typical for a terminal emulator package. There are no unusual commands, obfuscated content, unexpected network destinations, or any other indicators of malicious behavior. This file is purely metadata and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard Arch packaging file. It downloads a pre-built binary tarball from the project's own GitHub releases over HTTPS, verifies it with a pinned SHA-256 checksum, and installs the binary, desktop file, icon, license, and optionally compiles a terminfo entry using `tic`. No obfuscation, network requests to unknown hosts, execution of fetched scripts, exfiltration of data, or other malicious behavior is present. The terminfo compilation is a normal upstream feature. The package follows typical AUR packaging practices without any red flags.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no security issues.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 7,874
  Completion Tokens: 1,193
  Total Tokens: 9,067
  Total Cost: $0.000923
  Execution Time: 11.43 seconds

Final Status: SAFE


No issues found.
