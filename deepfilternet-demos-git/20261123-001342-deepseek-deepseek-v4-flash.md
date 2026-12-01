---
package: deepfilternet-demos-git
pkgbase: deepfilternet-git
pkgver: v0.5.6.r89.gd375b2d
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 8754
completion_tokens: 1287
total_tokens: 10041
cost: 0.00101952
execution_time: 28.41
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-23T00:13:42Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no malicious code detected.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
---

deepfilternet-demos-git is built from deepfilternet-git
Materializing deepfilternet-demos-git from local mirror...
Materialized deepfilternet-demos-git
Analyzing deepfilternet-demos-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD contains no executable code in its global/top-level scope beyond standard variable assignments and two conditional blocks using `check_option`, which is a normal makepkg function. The functions `pkgver()`, `prepare()`, `build()`, and `package_*()` are only defined, not executed during `makepkg --printsrcinfo`. There are no top-level command substitutions, network requests, file operations, or obfuscated commands. Running `makepkg --printsrcinfo` on this file is safe.
</details>
<evidence>
</evidence>
<summary>No global scope execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global scope execution; safe to parse.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard packaging file for the `deepfilternet-git` AUR package. It fetches the source code from the official GitHub repository using a VCS source (git+https), which requires SKIP checksums – this is normal and expected for VCS packages. The build process uses `cargo fetch` and `cargo build` with standard flags, and installation is limited to copying built artifacts and license files into the package directory. No suspicious network requests, obfuscated code, unexpected file operations, or exfiltration attempts are present. The maintainer information is provided, and the package follows typical AUR conventions. There is no evidence of malicious or dangerous behavior.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no malicious code detected.</summary>
</security_assessment>

[1/2] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no malicious code detected.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` metadata file for a VCS-based AUR package. It declares the upstream source (`git+https://github.com/Rikorose/DeepFilterNet.git`), dependencies, and split packages. The `sha512sums = SKIP` is expected for VCS sources and is not a security concern. No evidence of malicious code, obfuscation, unauthorized network requests, or dangerous commands. The content is purely declarative packaging metadata.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 8,754
  Completion Tokens: 1,287
  Total Tokens: 10,041
  Total Cost: $0.001020
  Execution Time: 28.41 seconds

Final Status: SAFE


No issues found.
