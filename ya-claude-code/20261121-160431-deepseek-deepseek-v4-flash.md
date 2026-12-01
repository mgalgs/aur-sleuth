---
package: ya-claude-code
pkgver: 2.1.330
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9908
completion_tokens: 1776
total_tokens: 11684
cost: 0.00121140
execution_time: 20.24
files_reviewed: 2
files_skipped: 1
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 3
injection_attempts: 0
date: 2026-11-21T16:04:31Z
file_verdicts:
  - file: anthropic-release-signing.key
    status: skipped
    summary: "Skipping binary file: anthropic-release-signing.key"
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with robust GPG-verified checksum pinning.
  - file: .SRCINFO
    status: safe
    summary: "Safe: standard .SRCINFO with verified upstream sources and signed manifest."
---

Materializing ya-claude-code from local mirror...
Materialized ya-claude-code
Analyzing ya-claude-code AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope consists entirely of standard variable assignments: package metadata, dependencies, source URLs, checksums, and the definition of the `prepare()` and `package()` functions. There are no command substitutions, backtick executions, `eval` calls, or any other executable statements in the global scope. `makepkg --printsrcinfo` only sources the file and evaluates the top-level code, which is purely declarative. None of the dangerous or suspicious operations (GPG verification, manifest parsing, etc.) occur outside the `prepare()` function, which is not executed during this step.
</details>
<evidence>
</evidence>
<summary>No executable code in global scope, safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No executable code in global scope, safe to parse.
Note: 3 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: manifest-2.1.330.json::https://downloads.claude.ai/claude-code-releases/2.1.330/manifest.json, manifest-2.1.330.json.pgpsig::https://downloads.claude.ai/claude-code-releases/2.1.330/manifest.json.sig, legal-2.1.330.md::https://code.claude.com/docs/en/legal-and-compliance.md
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
This PKGBUILD is well-constructed and follows security best practices for verifying a prebuilt binary at build time. The binary&amp;rsquo;s SHA-256 hash is pinned and additionally cross-checked against the checksum extracted from a detached GPG-signed release manifest. The signing key&amp;rsquo;s fingerprint is hardcoded and verified in the prepare() hook. The version in the manifest is also checked against pkgver to prevent manifest substitution attacks. No malicious behavior is present: all network sources point to official Anthropic/Claude domains, no obfuscated code, and no unauthorised file operations exist. The wrapper script that disables self-updates and installation checks is standard practice for packaged self-updating applications to avoid conflicts with the package manager.
</details>
<evidence></evidence>
<summary>Clean PKGBUILD with robust GPG-verified checksum pinning.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with robust GPG-verified checksum pinning.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a metadata-only definition of package sources, checksums, and dependencies. It contains no executable code or scripting. All source URLs point to official Anthropic domains (`downloads.claude.ai` and `code.claude.com`), which is the expected upstream for the Claude Code CLI. The binary tarball has a pinned SHA-256 checksum, and the release manifest is accompanied by a PGP signature file and a trusted signing key—providing a verified supply chain.  

The use of `SKIP` for the manifest and legal document checksums is a standard trust/hygiene decision (the manifest is authenticated via its PGP signature), not a sign of malice. No suspicious network requests, obfuscated content, or dangerous operations are present. The file is a straightforward, well-structured AUR metadata descriptor.
</details>
<evidence>
</evidence>
<summary>Safe: standard .SRCINFO with verified upstream sources and signed manifest.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Safe: standard .SRCINFO with verified upstream sources and signed manifest.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: anthropic-release-signing.key)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,908
  Completion Tokens: 1,776
  Total Tokens: 11,684
  Total Cost: $0.001211
  Execution Time: 20.24 seconds

Final Status: SAFE


No issues found.


Audit Skips:

anthropic-release-signing.key: [SKIPPED] Skipping binary file: anthropic-release-signing.key
