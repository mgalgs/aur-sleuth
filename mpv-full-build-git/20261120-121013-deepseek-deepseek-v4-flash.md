---
package: mpv-full-build-git
pkgver: 0.42.0.r102.g9c3a0f903d
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 28352
completion_tokens: 2935
total_tokens: 31287
cost: 0.00307998
execution_time: 30.94
files_reviewed: 4
files_skipped: 0
maintainer_files: 4
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T12:10:12Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard gitignore file, no security issues.
  - file: LICENSE
    status: safe
    summary: License text with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Legitimate AUR PKGBUILD; no supply-chain attack indicators.
---

Materializing mpv-full-build-git from local mirror...
Cloning https://aur.archlinux.org/mpv-full-build-git.git...
Cloned mpv-full-build-git
Analyzing mpv-full-build-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level code in this PKGBUILD consists only of standard variable assignments, a loop that populates `optdepends`, several conditional checks that modify `depends` or `makedepends` based on the presence of files on disk, and a couple of `export` statements. There is no command substitution, no invocation of `eval`, `curl`, `wget`, or any other network-capable command at the global scope. The conditional file‑existence tests (`[ -f ... ]`, `[ -d ... ]`) are a routine pattern for optional dependency detection and do not exfiltrate data, download code, or modify the system. All function bodies (`pkgver()`, `prepare()`, `build()`, `package()`) are defined but never called during the sourcing phase. Therefore, running `makepkg --printsrcinfo` will not execute any genuinely malicious code.
</details>
<evidence>
</evidence>
<summary>No malicious top-level code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code; safe to parse.
Reviewing the 4 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/4] Reviewing .SRCINFO...
[0/4] Reviewing .SRCINFO, LICENSE...
[0/4] Reviewing .SRCINFO, LICENSE, .gitignore...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file is a standard configuration file used by Git to ignore certain files from version control. Its content is typical for an AUR package repository: it ignores everything by default (`*`), then explicitly un-ignores the essential packaging files (`.gitignore`, `.SRCINFO`, `PKGBUILD`, `LICENSE`). This is an ordinary maintenance practice, not a security concern. There are no commands, network requests, obfuscated content, or any potentially dangerous operations.
</details>
<evidence></evidence>
<summary>Standard gitignore file, no security issues.</summary>
</security_assessment>

[0/4] Reviewing .SRCINFO, LICENSE, .gitignore, PKGBUILD...
[1/4] Reviewing .SRCINFO, LICENSE, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore file, no security issues.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a LICENSE file that describes licensing restrictions. It contains only plaintext statements about the software's license terms. There is no executable code, no network requests, obfuscated content, or file operations present. It poses no supply-chain security risk.
</details>
<evidence></evidence>
<summary>License text with no security issues.</summary>
</security_assessment>

[2/4] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- License text with no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata descriptor for an AUR package. It declares standard upstream git sources (mpv, ffmpeg, libass, libplacebo, nv-codec-headers) and a LICENSE file with a valid checksum. All VCS sources correctly have `sha256sums = SKIP`, which is normal for git-based packages. No executable code, obfuscation, suspicious network requests, or unexpected operations are present. The file only defines package dependencies, options, and source locations—consistent with legitimate AUR packaging.
</details>
<evidence>
</evidence>
<summary>Standard metadata; no malicious content.</summary>
</security_assessment>

[3/4] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata; no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for `mpv-full-build-git` is a typical AUR VCS package that builds mpv with all possible libraries. All source repositories point to official upstream projects (mpv-player, FFmpeg, libass, libplacebo, nv-codec-headers). The use of SKIP checksums is expected for git sources. Build logic includes auto-detection of optional system libraries (checking for `.so` files in `/usr/lib`) and conditional CUDA support, which are legitimate packaging decisions, not malicious. There is no obfuscated code, no unexpected network requests, no data exfiltration, and no execution of code from untrusted sources. The build system uses the upstream `mpv-build` scripts with minor sed customizations for Arch Linux compatibility, which is standard practice.
</details>
<evidence></evidence>
<summary>Legitimate AUR PKGBUILD; no supply-chain attack indicators.</summary>
</security_assessment>

[4/4] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate AUR PKGBUILD; no supply-chain attack indicators.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 28,352
  Completion Tokens: 2,935
  Total Tokens: 31,287
  Total Cost: $0.003080
  Execution Time: 30.94 seconds

Final Status: SAFE


No issues found.
