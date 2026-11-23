---
package: stremio-linux-shell-git
pkgver: 1.2.2.r36.gd7b2c91
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 10779
completion_tokens: 1534
total_tokens: 12313
cost: 0.00124623
execution_time: 15.89
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T04:07:23Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard VCS PKGBUILD, no malicious indicators.
  - file: patch-server-path-env.patch
    status: safe
    summary: Safe packaging patch providing a default path.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
---

Materializing stremio-linux-shell-git from local mirror...
Materialized stremio-linux-shell-git
Analyzing stremio-linux-shell-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope consists solely of standard variable definitions and function declarations. There are no command substitutions, backtick expressions, or any other code that would execute at source time. All operations that involve downloading, building, or installing are confined within `pkgver()`, `prepare()`, `build()`, and `package()` functions, which are not executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD presents no risk of running malicious code during metadata generation.
</details>
<evidence></evidence>
<summary>No top-level code execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution risk.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, patch-server-path-env.patch...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a VCS-based AUR package. It clones from the official upstream GitHub repository (`stremio-linux-shell`), applies a single patch with a verified checksum, builds with `cargo build --release --locked` (which pins dependencies via `Cargo.lock`), and installs the binary, server.js, desktop file, icons, metainfo, schema, man page, and locale files into `$pkgdir`. No unexpected network requests, obfuscated code, or operations outside the package's own installation directory are present. The `sha256sums` entry for the git source is `SKIP`, which is required for VCS sources and is not a security concern. The `sed` command to remove the `DBusActivatable` line from the desktop file is a harmless packaging tweak. All operations are consistent with the stated purpose of the package.</details>
<evidence></evidence>
<summary>Standard VCS PKGBUILD, no malicious indicators.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, patch-server-path-env.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Standard VCS PKGBUILD, no malicious indicators.
LLM auditresponse for patch-server-path-env.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch modifies the server startup to fall back to a hardcoded default path (`/usr/lib/stremio/server.js`) when the `SERVER_PATH` environment variable is not set, instead of panicking with `expect()`. This is a common and safe packaging practice: it ensures the application can locate its required component without requiring the environment variable to be set. There is no evidence of obfuscation, network activity, data exfiltration, or any other malicious behavior.
</details>
<evidence>
</evidence>
<summary>Safe packaging patch providing a default path.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed patch-server-path-env.patch. Status: SAFE -- Safe packaging patch providing a default path.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR `.SRCINFO` metadata file for the `stremio-linux-shell-git` package. It declares the package name, version, description, dependencies, and sources. The sources include the upstream Git repository from the legitimate GitHub project (`https://github.com/Stremio/stremio-linux-shell.git`) and a local patch file with a proper SHA-256 checksum. The checksum for the Git source is set to `SKIP`, which is normal and expected for VCS-type sources. There is no malicious content, obfuscated code, or suspicious functionality. The file serves purely as metadata for package building and does not execute any commands or perform any network operations on its own.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 10,779
  Completion Tokens: 1,534
  Total Tokens: 12,313
  Total Cost: $0.001246
  Execution Time: 15.89 seconds

Final Status: SAFE


No issues found.
