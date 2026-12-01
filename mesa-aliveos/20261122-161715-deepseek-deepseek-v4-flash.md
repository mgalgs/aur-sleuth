---
package: mesa-aliveos
pkgver: 26.3.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 10924
completion_tokens: 1099
total_tokens: 12023
cost: 0.00118098
execution_time: 11.14
files_reviewed: 2
files_skipped: 5
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T16:17:15Z
file_verdicts:
  - file: 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch
    status: skipped
    summary: "Skipping binary file: 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch"
  - file: 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch
    status: skipped
    summary: "Skipping binary file: 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch"
  - file: 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch
    status: skipped
    summary: "Skipping binary file: 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch"
  - file: 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch
    status: skipped
    summary: "Skipping binary file: 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch"
  - file: 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch
    status: skipped
    summary: "Skipping binary file: 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch"
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no malicious indicators.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
---

Materializing mesa-aliveos from local mirror...
Materialized mesa-aliveos
Analyzing mesa-aliveos AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable assignments in its global/top-level scope. No command substitutions, evals, backticks, or any other executable constructs are present outside of the `prepare()`, `build()`, and `package()` functions. Since `makepkg --printsrcinfo` only sources the global scope and does not execute those functions, there is no risk of malicious code execution during this step. The `source` array and `sha256sums` are static string definitions. All top-level content is standard and benign.</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch...
[0/7] Reviewing .SRCINFO, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch, 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch...
[0/7] Reviewing .SRCINFO, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch, 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch...
[0/7] Reviewing .SRCINFO, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch, 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch, 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch...
[1/7] Reviewing .SRCINFO, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch, 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch...
! Reviewed 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch. Status: SKIPPED -- Skipping binary file: 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch
[2/7] Reviewing .SRCINFO, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch, 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch...
! Reviewed 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch. Status: SKIPPED -- Skipping binary file: 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch
[3/7] Reviewing .SRCINFO, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch...
! Reviewed 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch. Status: SKIPPED -- Skipping binary file: 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch
[3/7] Reviewing .SRCINFO, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch, 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch...
[4/7] Reviewing .SRCINFO, 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch...
! Reviewed 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch. Status: SKIPPED -- Skipping binary file: 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch
[4/7] Reviewing .SRCINFO, 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch, PKGBUILD...
[5/7] Reviewing .SRCINFO, PKGBUILD...
! Reviewed 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch. Status: SKIPPED -- Skipping binary file: 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard AUR packaging file for a patched version of Mesa. It fetches the upstream source from the official Mesa archive (`archive.mesa3d.org`), applies several patches with verified checksums, and builds using Meson with standard options. There are no suspicious network requests, obfuscated code, unexpected file operations, or dangerous commands. The VERSION file creation and symlink are normal packaging practices. No evidence of supply-chain attack or malicious intent.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[6/7] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no malicious indicators.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard AUR package metadata description. It declares the package name, version, dependencies, sources, and SHA256 checksums. All sources are from expected locations: the official Mesa archive archive.mesa3d.org and patch files within the AUR repository. There are no executable commands, no network requests, no obfuscated code, and no deviation from normal packaging practices. The file poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 5 files: 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch, 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch, 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch, 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch, 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 10,924
  Completion Tokens: 1,099
  Total Tokens: 12,023
  Total Cost: $0.001181
  Execution Time: 11.14 seconds

Final Status: SAFE


No issues found.


Audit Skips:

0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch: [SKIPPED] Skipping binary file: 0001-panfrost-Fix-types-of-panfrost_vdrm-functions.patch

0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch: [SKIPPED] Skipping binary file: 0002-Revert-mesa-don-t-advertise-APIs-that-are-not-built.patch

0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch: [SKIPPED] Skipping binary file: 0004-vl-compositor-fix-yuv420p-plane-order-and-v-plane.patch

0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch: [SKIPPED] Skipping binary file: 0003-nouveau-vaapi-vp4-fix-teardown-sync-and-m2mf-bounds.patch

0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch: [SKIPPED] Skipping binary file: 0005-nvc0-increase-ra-spill-retries-and-glsl-460.patch
