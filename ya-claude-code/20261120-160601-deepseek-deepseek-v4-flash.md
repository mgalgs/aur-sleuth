---
package: ya-claude-code
pkgver: 2.1.329
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9991
completion_tokens: 3060
total_tokens: 13051
cost: 0.00144999
execution_time: 36.58
files_reviewed: 2
files_skipped: 1
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 3
injection_attempts: 0
date: 2026-11-20T16:06:00Z
file_verdicts:
  - file: anthropic-release-signing.key
    status: skipped
    summary: "Skipping binary file: anthropic-release-signing.key"
  - file: PKGBUILD
    status: safe
    summary: Legitimate PKGBUILD with strong signature verification chain.
  - file: .SRCINFO
    status: safe
    summary: Standard metadata for verified upstream binary
---

Materializing ya-claude-code from local mirror...
Materialized ya-claude-code
Analyzing ya-claude-code AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable definitions and function declarations at the top level. No command substitutions, backtick executions, eval calls, or network operations are present in the global scope. The source array and sha256sums array use standard variable expansion (e.g. `${pkgver}`, `${_rel}`) which is normal PKGBUILD syntax and does not execute external commands. The `prepare()` and `package()` functions, which contain verification logic and file operations, are not executed during `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD poses no immediate risk.
</details>
<evidence></evidence>
<summary>Sourcing this PKGBUILD for metadata is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Sourcing this PKGBUILD for metadata is safe.
Note: 3 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: manifest-2.1.329.json::https://downloads.claude.ai/claude-code-releases/2.1.329/manifest.json, manifest-2.1.329.json.pgpsig::https://downloads.claude.ai/claude-code-releases/2.1.329/manifest.json.sig, legal-2.1.329.md::https://code.claude.com/docs/en/legal-and-compliance.md
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, anthropic-release-signing.key...
[1/3] Reviewing .SRCINFO, PKGBUILD...
! Reviewed anthropic-release-signing.key. Status: SKIPPED -- Skipping binary file: anthropic-release-signing.key
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows secure packaging practices: the binary is pinned by a SHA-256 checksum, and the manifest and its detached GPG signature are downloaded from Anthropic&#x27;s official release server. The `prepare()` function verifies the GPG key fingerprint, validates the manifest signature, checks that the manifest version matches `pkgver`, and confirms the binary&#x27;s checksum in the signed manifest matches the pinned value. This chain of verification ensures the binary is authentic. The wrapper script that disables self-updates and installation checks is standard for Arch Linux packages to prevent the upstream binary from overwriting pacman-managed files. All network destinations (`downloads.claude.ai`, `code.claude.com`) are the package&#x27;s own upstream. No obfuscation, unusual encoding, exfiltration, or backdoor behavior is present. The SKIP checksums on the manifest, signature, and legal text are expected because those files are authenticated by the GPG signature or are mutable prose.
</details>
<evidence>
</evidence>
<summary>Legitimate PKGBUILD with strong signature verification chain.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate PKGBUILD with strong signature verification chain.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a `.SRCINFO` metadata descriptor for the `ya-claude-code` AUR package. It contains no executable code, system calls, or logic that could be malicious. All sources originate from Anthropic&#39;s official domains (`downloads.claude.ai`, `code.claude.com`) and the canonical upstream GitHub repository. The binary is pinned with a SHA256 checksum; the manifest and its GPG signature have `SKIP` checksums, which is consistent with the stated GPG-based verification workflow. Optional dependencies (sandboxing tools) follow normal packaging patterns. No evidence of obfuscation, network exfiltration, or unexpected operations is present.
</details>
<evidence></evidence>
<summary>Standard metadata for verified upstream binary</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard metadata for verified upstream binary
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: anthropic-release-signing.key)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,991
  Completion Tokens: 3,060
  Total Tokens: 13,051
  Total Cost: $0.001450
  Execution Time: 36.58 seconds

Final Status: SAFE


No issues found.


Audit Skips:

anthropic-release-signing.key: [SKIPPED] Skipping binary file: anthropic-release-signing.key
