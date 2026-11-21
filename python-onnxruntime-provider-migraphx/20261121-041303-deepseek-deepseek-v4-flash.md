---
package: python-onnxruntime-provider-migraphx
pkgbase: onnxruntime-split-migraphx
pkgver: 1.29.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 70598
completion_tokens: 3708
total_tokens: 74306
cost: 0.00702126
execution_time: 34.64
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:13:03Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata; no executable or malicious content.
  - file: PKGBUILD
    status: safe
    summary: No malicious code found; standard AUR packaging.
---

python-onnxruntime-provider-migraphx is built from onnxruntime-split-migraphx
Materializing python-onnxruntime-provider-migraphx from local mirror...
Materialized python-onnxruntime-provider-migraphx
Analyzing python-onnxruntime-provider-migraphx AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level code that executes when the PKGBUILD is sourced performs only standard operations: variable assignments, function definitions, reading two benign header files (cuda.h and cudnn_version.h) for version strings, and constructing package names via pure bash string processing. No network requests, no downloads, no file writes, no execution of untrusted code, no obfuscated commands. The `eval` statements define package functions from controlled internal strings (numbers and preset names only) and are not executed during sourcing. All network-related code (curl/wget), file operations, and command execution are confined to the `prepare()`, `build()`, and `package()` functions, which are never run during `makepkg --printsrcinfo`. Therefore, this step is safe.
</details>
<evidence></evidence>
<summary>No dangerous top-level execution during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level execution during sourcing.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license file. It contains only the license text and no executable code, scripts, network requests, file operations, or any other potentially dangerous content. There is no evidence of malicious or suspicious behavior.
</details>
<evidence></evidence>
<summary>Standard license file with no security issues.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file with no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package metadata file (`.SRCINFO`) describing the `onnxruntime-split-migraphx` package. It contains only declarative fields: version, architecture, dependencies, source URLs, and checksums. There is no executable code, no script logic, no obfuscated or encoded content, and no commands to download or run external payloads.  

All source URLs point to well-known hosting platforms (GitHub, uxlfoundation, etc.) and include pinned commit hashes or release tags. Every source entry has a corresponding BLAKE2 checksum (none are `SKIP`), so integrity is verifiable at build time. The main tarball originates from a user fork (`rsd/omarchy-onnxruntime`) rather than the official repository, but this is not uncommon for patched or customized package builds, and the checksum provides a means to detect tampering.  

No evidence of supply-chain injection, data exfiltration, backdoors, or other malicious behavior was found. The file conforms to normal AUR packaging conventions.
</details>
<evidence></evidence>
<summary>Declarative metadata; no executable or malicious content.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata; no executable or malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a long, well-documented, and thoroughly commented packaging recipe for ONNX Runtime split packages. It follows standard AUR practices: sources are pinned to a specific commit with b2sums, build inputs are controlled via environment variables with sensible defaults, and the package functions install only the expected libraries and files. No obfuscated code, suspicious network requests (beyond fetching the upstream source via git or a pinned mirror archive), data exfiltration, backdoors, or commands like `curl|bash` are present. The use of `eval` to construct package functions for varying CUDA architectures is standard for such multi-variant packages and is not malicious. The file is safe.
</details>
<evidence>
</evidence>
<summary>No malicious code found; standard AUR packaging.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- No malicious code found; standard AUR packaging.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 70,598
  Completion Tokens: 3,708
  Total Tokens: 74,306
  Total Cost: $0.007021
  Execution Time: 34.64 seconds

Final Status: SAFE


No issues found.
