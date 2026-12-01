---
package: python-whenever
pkgver: 0.11.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 7140
completion_tokens: 961
total_tokens: 8101
cost: 0.00081558
execution_time: 8.29
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T08:08:15Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file for a Python package.
  - file: PKGBUILD
    status: safe
    summary: Standard, pinned-source Python wheel PKGBUILD with no malicious code.
---

Materializing python-whenever from local mirror...
Materialized python-whenever
Analyzing python-whenever AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable assignments and function definitions in its global scope. No command substitutions, backticks, `eval`, `exec`, or any other code execution constructs are present at the top level. The `source` and `sha256sums` arrays are simple strings. The `package()` function is defined but not invoked during `makepkg --printsrcinfo`, so no code in that function executes. Therefore, sourcing this PKGBUILD for metadata extraction is safe.
</details>
<evidence></evidence>
<summary>No top-level code execution; parsing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution; parsing is safe.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Arch User Repository (AUR) metadata file for the `python-whenever` package. It declares a single source: a pre-built Python wheel from the official Python Package Index (PyPI) via `files.pythonhosted.org`. The checksum is provided (not SKIP), and the dependencies and build metadata are typical for a Python package. There is no obfuscation, no unusual commands, no extra network requests, and no file operations beyond normal packaging. No evidence of malicious or suspicious behavior.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file for a Python package.</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file for a Python package.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a Python wheel from PyPI. The source is fetched from the official pythonhosted.org domain with a pinned SHA256 checksum. The package() function uses `python -m installer` and extracts a license from the wheel archive — both are routine operations. No malicious code, obfuscation, network requests beyond the declared source, or system modifications outside the package's own directories are present. The file is safe.
</details>
<evidence></evidence>
<summary>Standard, pinned-source Python wheel PKGBUILD with no malicious code.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard, pinned-source Python wheel PKGBUILD with no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 7,140
  Completion Tokens: 961
  Total Tokens: 8,101
  Total Cost: $0.000816
  Execution Time: 8.29 seconds

Final Status: SAFE


No issues found.
