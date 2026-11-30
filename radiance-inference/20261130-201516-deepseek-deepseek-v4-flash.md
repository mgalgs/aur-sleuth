---
package: radiance-inference
pkgver: 2.4.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 26492
completion_tokens: 3954
total_tokens: 30446
cost: 0.00309600
execution_time: 20.11
files_reviewed: 7
files_skipped: 0
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-30T20:15:15Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious content.
  - file: inkling2-format-security.patch
    status: safe
    summary: Format string security fix, not malicious.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious indicators.
  - file: radiance.env
    status: safe
    summary: Safe configuration template; no suspicious content.
  - file: radiance-inference.install
    status: safe
    summary: Standard install script, no malicious code.
  - file: radiance.service
    status: safe
    summary: Standard systemd service file, no malicious content.
  - file: radiance.yaml
    status: safe
    summary: Configuration file; no malicious code detected.
---

Materializing radiance-inference from local mirror...
Materialized radiance-inference
Analyzing radiance-inference AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions and function declarations at the top level. No command substitutions, backtick executions, eval, or external commands (curl, wget, etc.) are present in the global scope. The functions `prepare()`, `build()`, and `package()` are defined but will not be executed by `makepkg --printsrcinfo`. All top-level code is limited to setting variables like `pkgname`, `pkgver`, `source`, `sha256sums`, and `_hip_archs`. There is no risk of malicious code execution during the sourcing phase.
</details>
<evidence></evidence>
<summary>No malicious top-level code detected.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level code detected.
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, PKGBUILD...
[0/7] Reviewing .SRCINFO, PKGBUILD, inkling2-format-security.patch...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard packaging practices for the Arch User Repository. It fetches the upstream source from the project's official Codeberg repository with pinned checksums. The build uses cmake and ninja, and installation targets standard system paths. There are no suspicious network requests, obfuscated code, or unexpected system modifications. The package includes standard service files, configuration templates, and a patch for a format-security issue, all of which are legitimate packaging elements. The maintainer's comments and install steps demonstrate careful consideration of file permissions and system integration. No evidence of supply-chain attack or malicious behavior was found.
</details>
<evidence>
</evidence>
<summary>Standard PKGBUILD with no malicious content.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, inkling2-format-security.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious content.
[1/7] Reviewing .SRCINFO, inkling2-format-security.patch, radiance-inference.install...
LLM auditresponse for inkling2-format-security.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch fixes a potential format string vulnerability by replacing a direct use of a string (`names[s]`) as a format argument with an explicit format specifier `&quot;%s&quot;`. In the original code, if `names[s]` contained user-controlled percent sequences, it could lead to undefined behavior or information disclosure. The patched version eliminates that risk. There is no evidence of malicious intent or supply-chain attack; it is a standard security hardening change.
</details>
<evidence>
</evidence>
<summary>Format string security fix, not malicious.</summary>
</security_assessment>

[2/7] Reviewing .SRCINFO, radiance-inference.install...
+ Reviewed inkling2-format-security.patch. Status: SAFE -- Format string security fix, not malicious.
[2/7] Reviewing .SRCINFO, radiance-inference.install, radiance.env...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file contains standard package metadata for the `radiance-inference` AUR package. All source URLs point to the project's own upstream repository on codeberg.org, with pinned version `v2.4.1` and valid SHA-256 checksums provided for every source file. Dependencies, build options, and optional dependencies are typical for an AMD GPU inference server. There is no obfuscation, no suspicious network destinations, no dangerous commands, and no manipulation of system files outside the package scope. The optdepends for `curl` and `jq` relate to a model-download helper script (`hfget.sh`), which is a legitimate upstream feature for downloading models, not an injection attack. The file conforms to normal AUR packaging practices without any signs of malice.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata, no malicious indicators.</summary>
</security_assessment>

[3/7] Reviewing radiance-inference.install, radiance.env...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious indicators.
[3/7] Reviewing radiance-inference.install, radiance.env, radiance.service...
LLM auditresponse for radiance.env:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard systemd EnvironmentFile template for the `radiance` service. It contains only comments and a single unset variable (`RADIANCE_API_KEY=`). There are no executable commands, network requests, obfuscation, or suspicious operations. The comments describe proper configuration practices and note that empty values will cause a fail-closed startup. The file does not contain any malicious or dangerous behavior.
</details>
<evidence></evidence>
<summary>Safe configuration template; no suspicious content.</summary>
</security_assessment>

[3/7] Reviewing radiance-inference.install, radiance.env, radiance.service, radiance.yaml...
[4/7] Reviewing radiance-inference.install, radiance.service, radiance.yaml...
+ Reviewed radiance.env. Status: SAFE -- Safe configuration template; no suspicious content.
LLM auditresponse for radiance-inference.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script that handles configuration migration and permission hardening for the radiance-inference package. It performs local file operations (reading and writing configuration files, adjusting file permissions) using standard shell utilities like `find`, `chmod`, `grep`, `sed`, `awk`, and `mv`. There are no network requests, no execution of downloaded code, no obfuscation, and no references to external hosts. The script's behavior is entirely consistent with the stated purpose of maintaining application configuration and secrets.
</details>
<evidence>
</evidence>
<summary>Standard install script, no malicious code.</summary>
</security_assessment>

[5/7] Reviewing radiance.service, radiance.yaml...
+ Reviewed radiance-inference.install. Status: SAFE -- Standard install script, no malicious code.
LLM auditresponse for radiance.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit for the radiance LLM inference server. It follows normal distribution packaging patterns: it sets environment variables, defines an ExecStart command using the installed binary, and applies security hardening (NoNewPrivileges, ProtectSystem, ProtectHome, PrivateTmp, UMask, LimitMEMLOCK). The use of EnvironmentFile to load optional credentials is expected and properly documented with a security note about file permissions. There are no suspicious network requests, obfuscated commands, file exfiltration attempts, or unexpected system modifications. All paths and behaviors are consistent with the application's stated purpose.
</details>
<evidence></evidence>
<summary>Standard systemd service file, no malicious content.</summary>
</security_assessment>

[6/7] Reviewing radiance.yaml...
+ Reviewed radiance.service. Status: SAFE -- Standard systemd service file, no malicious content.
LLM auditresponse for radiance.yaml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a YAML configuration file for the `radiance` server, intended to be read by the `radiance` binary at startup. It contains no executable code, no inline scripts, and no commands such as `curl`, `wget`, `eval`, or `base64`. All model references point to Hugging Face repository IDs with pinned commit revisions, which is the expected upstream source for this application. The configuration includes security-conscious practices (e.g., API key via environment variable, recommended file permissions, `ProtectSystem` paths). No obfuscation, encoded blobs, or unexpected network destinations are present. The file is purely declarative and follows standard packaging conventions.
</details>
<evidence></evidence>
<summary>Configuration file; no malicious code detected.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed radiance.yaml. Status: SAFE -- Configuration file; no malicious code detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 26,492
  Completion Tokens: 3,954
  Total Tokens: 30,446
  Total Cost: $0.003096
  Execution Time: 20.11 seconds

Final Status: SAFE


No issues found.
