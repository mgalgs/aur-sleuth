---
package: epic-games-launcher-bin
pkgver: 0.122.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9228
completion_tokens: 1211
total_tokens: 10439
cost: 0.00104850
execution_time: 9.31
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T04:06:35Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard metadata file, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR binary repackaging, no malicious code found.
---

Materializing epic-games-launcher-bin from local mirror...
Materialized epic-games-launcher-bin
Analyzing epic-games-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD&#8217;s global/top-level scope only contains variable definitions, array declarations, and comments. There are no command substitutions, backtick expressions, or function calls that would execute during sourcing. The `prepare()` and `package()` functions are not invoked by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD poses no risk of code execution.
</details>
<evidence></evidence>
<summary>No dangerous code in global scope; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous code in global scope; safe to source.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing PKGBUILD...
[0/2] Reviewing PKGBUILD, .SRCINFO...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a metadata descriptor for the AUR package. It defines package dependencies, options, and a single source URL pointing to an official Epic Games CDN (`content-download-egs.distro.on.epicgames.com`). The source is a `.deb` binary with a pinned SHA256 checksum. There are no executable commands, no obfuscation, no unexpected network destinations, and no signs of supply-chain tampering. The file conforms to standard packaging practices.
</details>
<evidence></evidence>
<summary>Standard metadata file, no security issues.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata file, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a straightforward repackaging of the official Epic Games Launcher binary for Linux. The source is fetched from the official Epic Games CDN (`content-download-egs.distro.on.epicgames.com`) and the SHA256 checksum is pinned and verified. The package function extracts the Debian package and installs the launcher binary, a shared library, and required assets. A simple wrapper shell script is created that sets `EGL_DISABLE_SELF_UPDATE=1` (standard for Linux repackaging) and then execs the original binary. There is no obfuscated code, no unexpected network requests, no base64/curl/wget abuse, and no data exfiltration. The package follows standard AUR packaging practices for a precompiled binary package. No malicious or suspicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard AUR binary repackaging, no malicious code found.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR binary repackaging, no malicious code found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,228
  Completion Tokens: 1,211
  Total Tokens: 10,439
  Total Cost: $0.001048
  Execution Time: 9.31 seconds

Final Status: SAFE


No issues found.
