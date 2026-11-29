---
package: whatson-bin
pkgver: 2.0.95
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 16046
completion_tokens: 2922
total_tokens: 18968
cost: 0.00197010
execution_time: 18.2
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-29T20:10:39Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata file, no security issues.
  - file: whatson-bin.install
    status: safe
    summary: Informational output only, no threats found.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with no signs of malice.
  - file: whatson.sysusers
    status: safe
    summary: Standard sysusers.d service account file, no security issues.
  - file: whatson.tmpfiles
    status: safe
    summary: Standard tmpfiles configuration for default config copy.
---

Materializing whatson-bin from local mirror...
Materialized whatson-bin
Analyzing whatson-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable declarations in the global scope (e.g., pkgver, source, sha256sums, install). No command substitution, backtick execution, eval, or any invocation of external commands is present at the top level. All potentially dangerous operations (rm, bsdtar, install, sed) are confined to the `prepare()` and `package()` functions, which are not executed by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD to print its metadata poses no immediate risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No top-level dangerous code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level dangerous code; safe to parse.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing .SRCINFO...
[0/5] Reviewing .SRCINFO, PKGBUILD...
[0/5] Reviewing .SRCINFO, PKGBUILD, whatson-bin.install...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
.SRCINFO is a metadata file that describes the AUR package. It contains source URLs pointing to the project&#39;s official GitHub releases, SHA-256 checksums for verification, dependency listings, and noextract directives. There is no executable code, no network requests, no obfuscation, and no system modification operations. The file is purely declarative and used by AUR helpers to fetch and build the package. No security issues are present.
</details>
<evidence>
</evidence>
<summary>
Standard package metadata file, no security issues.
</summary>
</security_assessment>

[0/5] Reviewing .SRCINFO, PKGBUILD, whatson-bin.install, whatson.sysusers...
[1/5] Reviewing PKGBUILD, whatson-bin.install, whatson.sysusers...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata file, no security issues.
LLM auditresponse for whatson-bin.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The install script contains only standard informational messages printed via `cat` with a heredoc. It does not execute any commands, fetch external content, modify files, or perform any operation beyond outputting text to the terminal. There is no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Informational output only, no threats found.</summary>
</security_assessment>

[1/5] Reviewing PKGBUILD, whatson-bin.install, whatson.sysusers, whatson.tmpfiles...
[2/5] Reviewing PKGBUILD, whatson.sysusers, whatson.tmpfiles...
+ Reviewed whatson-bin.install. Status: SAFE -- Informational output only, no threats found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard practices: it fetches release tarballs from the project's official GitHub releases, pins them with SHA-256 checksums, extracts, and installs files into the package directory. No suspicious network requests, obfuscated code, or unexpected system modifications are present. The file only performs expected packaging operations (extraction, installation of binaries, systemd units, config files, and sysusers/tmpfiles). There is no evidence of supply-chain compromise or malware injection.
</details>
<evidence></evidence>
<summary>Clean PKGBUILD with no signs of malice.</summary>
</security_assessment>

[3/5] Reviewing whatson.sysusers, whatson.tmpfiles...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with no signs of malice.
LLM auditresponse for whatson.sysusers:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard systemd sysusers.d configuration file. It creates a system user `whatson` with auto-generated UID/GID, a description, and the home directory `/var/lib/whatson`. There is no obfuscated code, network access, data exfiltration, or unexpected command execution. The content is consistent with a normal service account setup. The XML entity `&quot;` is likely an artifact of how the file was presented; in a real sysusers.d file these would be literal quotation marks. Even if interpreted literally, the line simply defines a user with a quoted description string and does nothing harmful.
</details>
<evidence></evidence>
<summary>Standard sysusers.d service account file, no security issues.</summary>
</security_assessment>

[4/5] Reviewing whatson.tmpfiles...
+ Reviewed whatson.sysusers. Status: SAFE -- Standard sysusers.d service account file, no security issues.
LLM auditresponse for whatson.tmpfiles:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd-tmpfiles configuration file. It creates a directory `/etc/whatson` owned by the `whatson` user and group, and optionally copies a default configuration file from the package's data directory (`/usr/share/whatson/channels.yaml`) to `/etc/whatson/channels.yaml` if it does not already exist. This is a typical pattern for providing default configuration files that the service can then write to, and poses no security risk. There are no dangerous commands, network requests, or obfuscation.
</details>
<evidence>

</evidence>
<summary>Standard tmpfiles configuration for default config copy.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed whatson.tmpfiles. Status: SAFE -- Standard tmpfiles configuration for default config copy.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 16,046
  Completion Tokens: 2,922
  Total Tokens: 18,968
  Total Cost: $0.001970
  Execution Time: 18.20 seconds

Final Status: SAFE


No issues found.
