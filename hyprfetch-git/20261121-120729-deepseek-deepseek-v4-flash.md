---
package: hyprfetch-git
pkgver: 0.1.0.r16.gd4cdb07
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 7690
completion_tokens: 1219
total_tokens: 8909
cost: 0.00091152
execution_time: 21.74
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T12:07:28Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no executable or malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust AUR package, no malicious behavior.
---

Materializing hyprfetch-git from local mirror...
Materialized hyprfetch-git
Analyzing hyprfetch-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD contains only static variable assignments and function definitions. The `source` array uses `${url}` interpolation, which expands to `https://github.com/polarours/hyprfetch` — a normal upstream URL. No command substitutions, eval, backtick execution, network requests, or data exfiltration occur during sourcing. All potentially dangerous commands (e.g., `git`, `cargo`) are inside function bodies that are **not** executed by `makepkg --printsrcinfo`. Therefore, parsing this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No top-level malicious code; all definitions are static.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level malicious code; all definitions are static.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard AUR `.SRCINFO` metadata file. It contains only package declarations, dependencies, and a VCS source reference (`git+https://github.com/polarours/hyprfetch.git`) with a `SKIP` checksum, which is normal for VCS packages. There is no executable code, no suspicious network requests, no obfuscation, and no deviation from expected packaging practices. The content is purely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no executable or malicious content.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no executable or malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR practices for a Rust VCS package. It clones the upstream repository from the declared GitHub URL, fetches cargo dependencies with `cargo fetch --locked`, builds with `cargo build --release`, runs tests, and installs the binary and documentation files. There is no obfuscated code, no unexpected network requests, no file exfiltration, and no execution of downloaded content outside of the normal build process. The `sha256sums` being `SKIP` is expected for `-git` packages and is not a security issue. The package does exactly what it claims: build and install a Hyprland fetch utility from its source.
</details>
<evidence></evidence>
<summary>Standard Rust AUR package, no malicious behavior.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust AUR package, no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 7,690
  Completion Tokens: 1,219
  Total Tokens: 8,909
  Total Cost: $0.000912
  Execution Time: 21.74 seconds

Final Status: SAFE


No issues found.
