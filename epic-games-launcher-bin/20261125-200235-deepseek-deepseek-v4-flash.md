---
package: epic-games-launcher-bin
pkgver: 0.123.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9245
completion_tokens: 1235
total_tokens: 10480
cost: 0.00105435
execution_time: 9.28
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T20:02:35Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Metadata only; no malicious code present.
  - file: PKGBUILD
    status: safe
    summary: Standard binary repackaging with pinned checksum, no malicious code.
---

Materializing epic-games-launcher-bin from local mirror...
Materialized epic-games-launcher-bin
Analyzing epic-games-launcher-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The global/top-level scope of this PKGBUILD contains only static variable assignments, comments, and array definitions (such as `depends`, `source`, `sha256sums`). There are no command substitutions, backticks, eval calls, or any other constructs that would execute arbitrary commands during sourcing. The `prepare()` and `package()` functions, which contain the main logic, are only invoked during later build stages and are not executed by `makepkg --printsrcinfo`. Therefore, running this parsing step is safe.
</details>
<evidence></evidence>
<summary>No malicious code in global scope; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code in global scope; safe to parse.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing PKGBUILD...
[0/2] Reviewing PKGBUILD, .SRCINFO...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .SRCINFO file containing metadata for the epic-games-launcher-bin AUR package. It declares dependencies, options, and a single source tarball downloaded from the official Epic Games CDN (`content-download-egs.distro.on.epicgames.com`). The checksum is provided and pinned (`sha256sums` is not SKIP). There are no scripts, no obfuscation, no suspicious network requests or system modifications. The file is purely declarative and poses no security risk.
</details>
<evidence></evidence>
<summary>Metadata only; no malicious code present.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata only; no malicious code present.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for `epic-games-launcher-bin` is a standard binary repackaging. The source is downloaded from the official Epic Games CDN over HTTPS, and the SHA-256 checksum is pinned (not SKIP). Extraction and installation follow normal Arch packaging practices: the `.deb` is extracted with `bsdtar`, then executables, libraries, desktop file, icons, and license are installed into `$pkgdir`. A thin shell wrapper is created that sets `EGL_DISABLE_SELF_UPDATE=1` by default (to disable the launcher's own updater) and then runs the real binary. No suspicious network requests, obfuscated code, dangerous commands (`curl`, `wget`, `eval`, `base64`), or attempts to exfiltrate data are present. The script is transparent and well-structured. No genuine malicious behavior was found.
</details>
<evidence></evidence>
<summary>Standard binary repackaging with pinned checksum, no malicious code.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard binary repackaging with pinned checksum, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,245
  Completion Tokens: 1,235
  Total Tokens: 10,480
  Total Cost: $0.001054
  Execution Time: 9.28 seconds

Final Status: SAFE


No issues found.
