---
package: mangowm-wlonly
pkgver: 0.19.7
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9562
completion_tokens: 5566
total_tokens: 15128
cost: 0.00186246
execution_time: 31.91
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-30T20:15:29Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Gitignore file with build artifacts; no security concern.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata with pinned commit; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD, no evidence of malicious behavior.
---

Materializing mangowm-wlonly from local mirror...
Cloning https://aur.archlinux.org/mangowm-wlonly.git...
Cloned mangowm-wlonly
Analyzing mangowm-wlonly AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD consists only of variable assignments and function definitions. There are no top-level command substitutions, eval statements, or calls to external commands (like curl, wget, or git) that would execute during sourcing. The `source` array uses variable expansion of `$pkgname` and `$stablecommit`, but these are simple string substitutions, not command executions. The `build()` and `package()` functions are defined but not invoked at parse time. Therefore, running `makepkg --printsrcinfo` on this PKGBUILD is safe.
</details>
<evidence></evidence>
<summary>No malicious code executes at top-level.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code executes at top-level.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, .gitignore...
[0/3] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` file that lists file patterns to be ignored by Git. It contains only build artifacts and temporary file patterns typical of an AUR PKGBUILD directory (e.g., `*.pkg.tar.*`, `/src/*`, `/pkg/*`, `.PKGINFO`). There is no executable code, no network requests, no obfuscation, and no system-modifying commands. The file does not perform any action and cannot be used to inject malicious behavior. It is purely a configuration file for version control.
</details>
<evidence></evidence>
<summary>Gitignore file with build artifacts; no security concern.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Gitignore file with build artifacts; no security concern.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for an AUR package. It specifies a pinned git commit (`85606ec5f6612749474c97dbb2cc1d7e4fc0ebe1`) from the project's own upstream repository (`https://github.com/mangowm/mango.git`). The `md5sums = SKIP` line is normal for VCS sources. No dangerous commands, obfuscated code, network requests, or unexpected file operations are present. The file is purely declarative and contains no executed logic.
</details>
<evidence></evidence>
<summary>Standard AUR metadata with pinned commit; no malicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata with pinned commit; no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for a VCS-based Wayland compositor. The source is pinned to a specific commit (`$stablecommit`). The `build()` and `package()` functions exclusively use the upstream build toolchain (`arch-meson`, `ninja`), with no execution of arbitrary or obfuscated commands. There are no network operations beyond the standard VCS source fetch (which is pinned), no `curl`/`wget`/`eval` invocations, and no file operations outside the build directory. The package does not exfiltrate data, modify unrelated system files, or introduce backdoors.

One minor packaging hygiene concern is the dependency declaration `&#39;libwlroots-0.20.so&#39;`, which depends on a soname directly rather than the providing package; however, this is a packaging quality issue and does not constitute malicious behavior.
</details>
<evidence></evidence>
<summary>Clean PKGBUILD, no evidence of malicious behavior.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD, no evidence of malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,562
  Completion Tokens: 5,566
  Total Tokens: 15,128
  Total Cost: $0.001862
  Execution Time: 31.91 seconds

Final Status: SAFE


No issues found.
