---
package: libdeep_filter_ladspa-git
pkgbase: deepfilternet-git
pkgver: v0.5.6.r89.gd375b2d
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8757
completion_tokens: 1048
total_tokens: 9805
cost: 0.00097677
execution_time: 41.09
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T00:11:25Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD; no malicious code detected.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
---

libdeep_filter_ladspa-git is built from deepfilternet-git
Materializing libdeep_filter_ladspa-git from local mirror...
Materialized libdeep_filter_ladspa-git
Analyzing libdeep_filter_ladspa-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains standard variable assignments and a conditional that sets environment variables based on build options. No command substitutions, evals, network requests, or other dangerous operations exist in the global scope. The functions (pkgver, prepare, build, package) are not executed during `makepkg --printsrcinfo`, so their content is out of scope for this gate.
</details>
<evidence></evidence>
<summary>No dangerous global-scope code detected.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous global-scope code detected.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a VCS package. It clones the official upstream repository from https://github.com/Rikorose/DeepFilterNet, uses `cargo fetch` and `cargo build` to compile Rust crates, and installs built artifacts into standard directories (`/usr/lib/`, `/usr/lib/ladspa/`, `/usr/bin/`). There are no obfuscated commands, no unexpected network destinations, no data exfiltration, and no execution of untrusted code outside of the normal build toolchain. The `SHA512SUMS` being `SKIP` is required for git sources. Everything is consistent with the package&#39;s stated purpose as a speech enhancement library.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD; no malicious code detected.</summary>
</security_assessment>

[1/2] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD; no malicious code detected.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file is a standard metadata descriptor for an Arch User Repository (AUR) package. It contains purely declarative fields such as package name, description, version, dependencies, source URL, and checksums. There is no executable code, no obfuscation, no network requests beyond specifying the upstream git repository (`https://github.com/Rikorose/DeepFilterNet.git`), and no unusual file operations or system modifications. The `sha512sums = SKIP` is normal for VCS packages and does not indicate malice. The file adheres to standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,757
  Completion Tokens: 1,048
  Total Tokens: 9,805
  Total Cost: $0.000977
  Execution Time: 41.09 seconds

Final Status: SAFE


No issues found.
