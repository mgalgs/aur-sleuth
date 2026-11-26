---
package: throne
pkgver: 1.4.5
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 13084
completion_tokens: 2112
total_tokens: 15196
cost: 0.00155772
execution_time: 27.53
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T20:09:14Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file with no security issues.
  - file: throne.sh
    status: safe
    summary: Simple wrapper script, no malicious behavior.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata with expected upstream sources; no malicious indicators found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD, no malicious behavior detected.
---

Materializing throne from local mirror...
Materialized throne
Analyzing throne AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#39;s top-level scope contains only static variable assignments (pkgname, pkgver, source, sha256sums, etc.) and function definitions for prepare(), build(), and package(). There are no command substitutions, network calls, eval statements, or other dangerous operations executed during sourcing. The `makepkg --printsrcinfo` command does not invoke any of the function bodies. Therefore, sourcing this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No malicious top-level code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; safe to parse.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .gitignore...
[0/4] Reviewing .gitignore, .SRCINFO...
[0/4] Reviewing .gitignore, .SRCINFO, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.gitignore` file contains two standard ignore patterns: `*.tar.gz` (ignores all gzip-compressed tarballs) and `routeprofiles/` (ignores a directory). There is no executable code, no network access, no obfuscation, and no system modification. It is a routine configuration file for version control and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .gitignore file with no security issues.</summary>
</security_assessment>

[1/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file with no security issues.
[1/4] Reviewing .SRCINFO, PKGBUILD, throne.sh...
LLM auditresponse for throne.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard launcher wrapper that invokes the main Throne binary with the `-appdata` flag and user-provided arguments. No malicious activity is present; it simply passes control to the packaged binary.
</details>
<evidence>
</evidence>
<summary>Simple wrapper script, no malicious behavior.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed throne.sh. Status: SAFE -- Simple wrapper script, no malicious behavior.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file contains only standard packaging metadata for the `throne` AUR package. The sources point to the project's own upstream GitHub repository (`throneproj/Throne`) and its related `routeprofiles` repository, both consistent with the package's stated purpose. The archive sources have pinned SHA-256 checksums, and the `git+https` source for `routeprofiles` correctly uses `SKIP` (required for VCS sources, not a sign of malice). There are no suspicious commands, no network requests beyond normal `makepkg` source fetching, no encoded payloads, and no unexpected file operations. The metadata does not include any install, prepare, or build functions, so nothing here warrants an UNSAFE classification.
</details>
<evidence>
</evidence>
<summary>
Standard AUR metadata with expected upstream sources; no malicious indicators found.
</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata with expected upstream sources; no malicious indicators found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. All sources are fetched from the package&#39;s own upstream (GitHub repository `throneproj/Throne` and `throneproj/routeprofiles`), with no unexpected network destinations. Build steps are ordinary: cmake for the Qt frontend, Go toolchain for the core, and standard `install` commands for binaries, desktop file, and icon. The `go install` commands fetch official protobuf tools from Google&#39;s module proxy, which is normal. There is no obfuscation, no data exfiltration, no backdoors, and no execution of untrusted remote code. The use of `SKIP` for the VCS source&#39;s checksum is expected and not a security concern.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD, no malicious behavior detected.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD, no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 13,084
  Completion Tokens: 2,112
  Total Tokens: 15,196
  Total Cost: $0.001558
  Execution Time: 27.53 seconds

Final Status: SAFE


No issues found.
