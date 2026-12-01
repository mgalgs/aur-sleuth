---
package: t3code-nightly-bin
pkgver: 0.1.14_nightly.20261128.5413
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 10360
completion_tokens: 1232
total_tokens: 11592
cost: 0.00115416
execution_time: 12.73
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T00:04:47Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata with pinned sources from official GitHub repo.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR package for a nightly AppImage release – no security issues.
---

Materializing t3code-nightly-bin from local mirror...
Materialized t3code-nightly-bin
Analyzing t3code-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable definitions and string manipulations at global scope. No command substitutions, backtick executions, `eval`, `curl`, `wget`, or any other executable code runs when the file is sourced. The `prepare()` and `package()` functions contain potentially sensitive operations (AppImage extraction, setting SUID on chrome-sandbox), but these are not executed during `makepkg --printsrcinfo` — only during later build/package steps which are out of scope for this gate. There is no top‑level code that would perform network requests, exfiltrate data, or execute untrusted payloads upon sourcing.
</details>
<evidence>

</evidence>
<summary>No top‑level execution risk during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top‑level execution risk during sourcing.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file is standard package metadata for an Arch User Repository (AUR) package. It declares a nightly binary release of "T3-Code", a desktop control surface for coding agents. All source URLs point to the official GitHub repository (`github.com/pingdotgg/t3code`). Cryptographic checksums (SHA-256) are provided and not skipped, ensuring the integrity of the downloaded files. The dependencies are typical for an Electron/GTK-based application. There is no obfuscation, dangerous command execution, network exfiltration, or any other indication of malicious activity. The file performs no actions on its own—it is purely declarative.
</details>
<evidence></evidence>
<summary>Standard package metadata with pinned sources from official GitHub repo.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata with pinned sources from official GitHub repo.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard Arch packaging script for a prebuilt binary AppImage from the project's official GitHub releases. All source URLs point to `github.com/pingdotgg/t3code`, the package's own upstream repository. Checksums are pinned and verified for the license and both architecture-specific AppImages. There is no obfuscated code, no execution of fetched content from untrusted origins, no `curl|bash` patterns, and no attempts to exfiltrate data or modify system files outside the package's installation paths. The `prepare()` function simply extracts the AppImage and verifies the presence of expected files (`AppRun` and `chrome-sandbox`), which is a normal sanity check. The `package()` function installs files into `/opt/$pkgname`, sets the SUID bit on the sandbox binary (standard for Chromium-based applications), and creates a wrapper script and desktop entry. Everything aligns with legitimate packaging practices for a nightly binary release. No supply-chain attack indicators were found.
</details>
<evidence></evidence>
<summary>Standard AUR package for a nightly AppImage release – no security issues.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR package for a nightly AppImage release – no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 10,360
  Completion Tokens: 1,232
  Total Tokens: 11,592
  Total Cost: $0.001154
  Execution Time: 12.73 seconds

Final Status: SAFE


No issues found.
