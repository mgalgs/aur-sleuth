---
package: onnxruntime-provider-migraphx
pkgbase: onnxruntime-split-migraphx
pkgver: 1.29.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 70515
completion_tokens: 3025
total_tokens: 73540
cost: 0.00689085
execution_time: 33.21
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T04:14:02Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Metadata-only file, no malicious code.
  - file: PKGBUILD
    status: safe
    summary: Safe, no malicious behavior detected.
---

onnxruntime-provider-migraphx is built from onnxruntime-split-migraphx
Materializing onnxruntime-provider-migraphx from local mirror...
Materialized onnxruntime-provider-migraphx
Analyzing onnxruntime-provider-migraphx AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD consists entirely of variable declarations, helper function definitions (pure bash string manipulation and local file reads like `include/cuda.h`), and a conditional `eval` block that constructs package function definitions for later use. No network requests, file downloads, obfuscated commands, or data exfiltration occur when the file is sourced. The `eval` constructs function bodies from strings built from the PKGBUILD's own variables, not from external input, and those functions are not executed during `makepkg --printsrcinfo`. All suspicious patterns (curl, wget, eval, base64, etc.) appear inside function bodies (prepare/build/package) that are out of scope for this gate.
</details>
<evidence></evidence>
<summary>No dangerous top-level code during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code during sourcing.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, LICENSE...
[0/3] Reviewing .SRCINFO, LICENSE, PKGBUILD...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard ISC license (a permissive open-source license). It contains only legal text granting permission to use, copy, modify, and distribute the software, with a disclaimer of warranty. There are no executable instructions, network requests, file operations, obfuscation, or any other indicators of malicious or suspicious behavior. This is a normal and expected component of a software package.
</details>
<evidence>
</evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is purely metadata describing the package name, version, sources, checksums, and dependencies. It contains no executable code, no obfuscated or encoded commands, no network requests, and no file operations. All sources are downloaded from GitHub with pinned commit refs or version tags, and each source has a corresponding BLAKE2 checksum, which verifies content integrity. Although the primary source tarball comes from a non-official fork (rsd/omarchy-onnxruntime) rather than Microsoft's main ONNX Runtime repository, this is a legitimate choice for a custom provider package (MIGraphX) and does not in itself indicate malicious intent. The file presents no security threats.
</details>
<evidence></evidence>
<summary>Metadata-only file, no malicious code.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Metadata-only file, no malicious code.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a well-documented, legitimate build recipe for the onnxruntime-provider-migraphx AUR package. It contains no obfuscated code, no suspicious network requests beyond the package's own upstream sources (GitHub mirror or git tag), and no commands that would exfiltrate data, install backdoors, or execute attacker-controlled code. The use of `eval` for dynamically generating package function names and `patchelf` for adjusting RUNPATH are standard packaging practices. The file has extensive validation checks (_ortf_check_libs, _ortf_check_runpaths, _ortf_check_symbols) and clearly documents the build process. No indicators of a supply-chain attack are present.</details>
<evidence></evidence>
<summary>Safe, no malicious behavior detected.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Safe, no malicious behavior detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 70,515
  Completion Tokens: 3,025
  Total Tokens: 73,540
  Total Cost: $0.006891
  Execution Time: 33.21 seconds

Final Status: SAFE


No issues found.
