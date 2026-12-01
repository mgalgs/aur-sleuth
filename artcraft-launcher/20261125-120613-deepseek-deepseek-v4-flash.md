---
package: artcraft-launcher
pkgver: 0.20.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9813
completion_tokens: 2628
total_tokens: 12441
cost: 0.00135621
execution_time: 19.07
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T12:06:13Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no malicious content.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust PKGBUILD with no security concerns.
---

Materializing artcraft-launcher from local mirror...
Materialized artcraft-launcher
Analyzing artcraft-launcher AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level code of this PKGBUILD contains only variable assignments and function definitions. No commands (such as `curl`, `wget`, `eval`, or command substitutions) are executed at the global scope. The functions `_srcenv()`, `prepare()`, `build()`, and `package()` are defined but not invoked during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD for metadata extraction poses no risk.
</details>
<evidence></evidence>
<summary>No malicious top-level code during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code during sourcing.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, .nvchecker.toml...
[0/3] Reviewing .SRCINFO, .nvchecker.toml, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard AUR metadata file containing package name, version, dependencies, source URL, and checksum. It does not contain any executable code, network requests, obfuscation, or suspicious operations. The source URL uses HTTPS and includes a SHA256 checksum for verification. No indicators of malicious or supply-chain attack behavior are present.</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no malicious content.</summary>
</security_assessment>

[1/3] Reviewing .nvchecker.toml, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no malicious content.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration for nvchecker, a tool that checks for new upstream versions of software. It simply declares that the source type is `git` and points to the official GitHub repository for the application, with a version prefix of `"v"`. There is no code to execute, no obfuscation, no suspicious network destinations, and no operations that could exfiltrate data or compromise the system. It is a standard, benign configuration file used in AUR packaging workflows.
</details>
<evidence></evidence>
<summary>Standard nvchecker config; no malicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config; no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows a standard and transparent pattern for building a Rust application from a tagged GitHub release. The source is fetched from the project&#39;s official upstream repository over HTTPS and is authenticated with a hardcoded SHA-256 checksum. Build steps use `cargo fetch --locked` and `cargo build --frozen`, which respect a lock file and ensure reproducible dependency resolution. File installation is restricted to standard directories under `$pkgdir`. There is no obfuscated code, no execution of externally fetched scripts (no curl|bash patterns), no network requests to unexpected hosts, and no modification of system files outside the package&#39;s own scope. The addition of `libgcc_s.so` to `depends` inside `package()` is a well-known AUR workaround for explicitly tracking a runtime library dependency, not a security threat.
</details>
<evidence>
</evidence>
<summary>Standard Rust PKGBUILD with no security concerns.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust PKGBUILD with no security concerns.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,813
  Completion Tokens: 2,628
  Total Tokens: 12,441
  Total Cost: $0.001356
  Execution Time: 19.07 seconds

Final Status: SAFE


No issues found.
