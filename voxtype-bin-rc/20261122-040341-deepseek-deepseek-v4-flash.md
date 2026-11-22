---
package: voxtype-bin-rc
pkgver: 1.3.2.rc1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 49597
completion_tokens: 3946
total_tokens: 53543
cost: 0.00517401
execution_time: 43.19
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 40
injection_attempts: 0
date: 2026-11-22T04:03:40Z
file_verdicts:
  - file: voxtype-bin-rc.install
    status: safe
    summary: No malicious behavior found; standard install script.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious code.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR binary package with no malicious behavior.
---

Materializing voxtype-bin-rc from local mirror...
Materialized voxtype-bin-rc
Analyzing voxtype-bin-rc AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope defines variables, arrays, and helper functions. The only top-level execution is a for loop that selects variants by calling `_vt_select` and `_vt_add_sources`, plus a conditional printf that is skipped during `--printsrcinfo`. These functions read local system files (`/proc/cpuinfo`, `/usr/lib/voxtype/package-variants`) and run `ldconfig` for CUDA detection — all local read-only operations. No network requests, command execution, or code loading occurs in global scope. There is no obfuscation, no use of `eval`, `curl`, `wget`, or other dangerous commands in the sourced content. `makepkg --printsrcinfo` is safe to run.
</details>
<evidence></evidence>
<summary>No dangerous top-level execution in PKGBUILD global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level execution in PKGBUILD global scope.
Note: 40 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: voxtype-1.3.2.rc1.tar.gz.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1.tar.gz.asc, voxtype-1.3.2.rc1-baseline.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-baseline.asc, voxtype-1.3.2.rc1-baseline.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-baseline.gguf-worker.asc, voxtype-1.3.2.rc1-avx2.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-avx2.asc, voxtype-1.3.2.rc1-avx2.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-avx2.gguf-worker.asc, voxtype-1.3.2.rc1-avx512.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-avx512.asc, voxtype-1.3.2.rc1-avx512.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-avx512.gguf-worker.asc, voxtype-1.3.2.rc1-vulkan.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-vulkan.asc, voxtype-1.3.2.rc1-vulkan.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-vulkan.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-avx2.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-avx2.asc, voxtype-1.3.2.rc1-onnx-avx2.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-avx2.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-avx512.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-avx512.asc, voxtype-1.3.2.rc1-onnx-avx512.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-avx512.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-cuda-12.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-12.asc, voxtype-1.3.2.rc1-onnx-cuda-12.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-12.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-cuda-12.libonnxruntime_providers_cuda.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-12.libonnxruntime_providers_cuda.so.asc, voxtype-1.3.2.rc1-onnx-cuda-12.libonnxruntime_providers_shared.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-12.libonnxruntime_providers_shared.so.asc, voxtype-1.3.2.rc1-onnx-cuda-13.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-13.asc, voxtype-1.3.2.rc1-onnx-cuda-13.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-13.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-cuda-13.libonnxruntime_providers_cuda.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-13.libonnxruntime_providers_cuda.so.asc, voxtype-1.3.2.rc1-onnx-cuda-13.libonnxruntime_providers_shared.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-13.libonnxruntime_providers_shared.so.asc, voxtype-1.3.2.rc1-onnx-cuda-13.libonnxruntime.so.1.24.4.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-cuda-13.libonnxruntime.so.1.24.4.asc, voxtype-1.3.2.rc1-onnx-migraphx.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-migraphx.asc, voxtype-1.3.2.rc1-onnx-migraphx.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-migraphx.gguf-worker.asc, voxtype-1.3.2.rc1-onnx-migraphx.libonnxruntime_providers_migraphx.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-migraphx.libonnxruntime_providers_migraphx.so.asc, voxtype-1.3.2.rc1-onnx-migraphx.libonnxruntime_providers_shared.so.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-onnx-migraphx.libonnxruntime_providers_shared.so.asc, voxtype-1.3.2.rc1-osd.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-osd.asc, voxtype-1.3.2.rc1-osd-gtk4.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-osd-gtk4.asc, voxtype-1.3.2.rc1-osd-quickshell.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-osd-quickshell.asc, voxtype-1.3.2.rc1-audio-bridge.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-audio-bridge.asc, voxtype-1.3.2.rc1-meetings-gtk4.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-x86_64-meetings-gtk4.asc, voxtype-1.3.2.rc1-cpu.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-cpu.asc, voxtype-1.3.2.rc1-cpu.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-cpu.gguf-worker.asc, voxtype-1.3.2.rc1-onnx.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-onnx.asc, voxtype-1.3.2.rc1-onnx.gguf-worker.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-onnx.gguf-worker.asc, voxtype-1.3.2.rc1-osd.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-osd.asc, voxtype-1.3.2.rc1-osd-gtk4.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-osd-gtk4.asc, voxtype-1.3.2.rc1-osd-quickshell.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-osd-quickshell.asc, voxtype-1.3.2.rc1-audio-bridge.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-audio-bridge.asc, voxtype-1.3.2.rc1-meetings-gtk4.asc::https://github.com/peteonrails/voxtype/releases/download/v1.3.2-rc1/voxtype-1.3.2-rc1-linux-aarch64-meetings-gtk4.asc
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, voxtype-bin-rc.install...
LLM auditresponse for voxtype-bin-rc.install:
<security_association>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script for voxtype-bin-rc. It manages binary backend selection, symlink creation, and CUDA runtime detection—all legitimate operations confined to the package's own installation paths (/usr/bin/voxtype and /usr/lib/voxtype). No suspicious network requests, obfuscated code, data exfiltration, or backdoors are present. All CPU/GPU detection is local and informational. The script is well-commented and follows expected packaging patterns.
</details>
<evidence></evidence>
<summary>No malicious behavior found; standard install script.</summary>
</security_association>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed voxtype-bin-rc.install. Status: SAFE -- No malicious behavior found; standard install script.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard AUR `.SRCINFO` metadata file for `voxtype-bin-rc`, a pre-built binary release candidate of the Voxtype voice-to-text application. All source URLs point to the project's official GitHub repository (`github.com/peteonrails/voxtype`). The package uses PGP signature verification via `validpgpkeys` and provides `.asc` files for both the source tarball and binary distributions. Many binaries have `sha256sums` set to `SKIP`, which is a best-practice concern (lack of integrity verification) but not evidence of malicious intent per the assessment guidelines. No obfuscated code, hidden network requests, or unusual system operations are present—this file only declares sources, dependencies, and metadata. The package is correctly configured for its purpose.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious code.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious code.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for `voxtype-bin-rc` is a standard pre-built binary package for the Arch User Repository. All source URLs point to the project&#39;s own GitHub repository under tagged release versions (`v$_vt_ver`), and every binary asset has a pinned SHA256 checksum. The detached `.asc` signature files use `SKIP` as is normal for signature checksums. The code performs CPU detection via `/proc/cpuinfo` and CUDA detection via `ldconfig` solely to select the appropriate pre-built variant for the build host — this is expected upstream functionality, not data exfiltration. The `package()` function installs files from the verified source archive and downloaded assets into `$pkgdir` using standard `install`, `cp`, and `ln` commands; it also runs one helper script (`stage-omarchy-plugin.sh`) from the signed source archive, which is verified by checksum. There are no obfuscated commands, no unexpected network requests, and no execution of code from untrusted origins. The PKGBUILD is transparent and follows AUR best practices for binary packages.
</details>
<evidence></evidence>
<summary>Standard AUR binary package with no malicious behavior.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR binary package with no malicious behavior.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 49,597
  Completion Tokens: 3,946
  Total Tokens: 53,543
  Total Cost: $0.005174
  Execution Time: 43.19 seconds

Final Status: SAFE


No issues found.
