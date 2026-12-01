---
package: ya-claude-code
pkgver: 2.1.331
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9979
completion_tokens: 5370
total_tokens: 15349
cost: 0.00186471
execution_time: 50.57
files_reviewed: 2
files_skipped: 1
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 3
injection_attempts: 0
date: 2026-11-24T20:11:14Z
file_verdicts:
  - file: anthropic-release-signing.key
    status: skipped
    summary: "Skipping binary file: anthropic-release-signing.key"
  - file: PKGBUILD
    status: safe
    summary: Thorough verification, no malicious code found.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious code detected.
---

Materializing ya-claude-code from local mirror...
Materialized ya-claude-code
Analyzing ya-claude-code AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The top-level scope of this PKGBUILD exclusively contains variable definitions (e.g., pkgname, pkgver, source, sha256sums), comments, and function definitions (prepare, package). No top-level command substitutions, backtick executions, eval statements, or network commands (curl, wget, etc.) are present. All potentially dangerous operations, such as GPG key import, signature verification, and file installation, are confined within the prepare() and package() functions, which are not executed by `makepkg --printsrcinfo`. Therefore, sourcing this PKGBUILD to run `makepkg --printsrcinfo` poses no immediate security risk.
</details>
<evidence></evidence>
<summary>No top-level commands execute here.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level commands execute here.
Note: 3 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: manifest-2.1.331.json::https://downloads.claude.ai/claude-code-releases/2.1.331/manifest.json, manifest-2.1.331.json.pgpsig::https://downloads.claude.ai/claude-code-releases/2.1.331/manifest.json.sig, legal-2.1.331.md::https://code.claude.com/docs/en/legal-and-compliance.md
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
The PKGBUILD follows a robust, defense-in-depth verification strategy. The binary tarball is pinned with a fixed SHA-256 checksum, and the GPG signing key is also pinned. In `prepare()`, the detached signature over the release manifest is verified against a keyring imported from the pinned key, the key's fingerprint is checked against the expected Anthropic identity, the manifest's version field is validated to match `$pkgver`, and the binary's checksum from the signed manifest is compared to the pinned `sha256sums[0]`. These steps prevent substitution attacks, downgrade attacks, and tampered binaries. The wrapper script in `package()` simply sets two environment variables (`DISABLE_UPDATES`, `DISABLE_INSTALLATION_CHECKS`) to prevent the upstream binary from overwriting pacman-managed files or warning about its installation path — this is standard packaging hygiene, not malicious. All network sources (`downloads.claude.ai`, `code.claude.com`) belong to the upstream project (Anthropic), so fetching from them is expected. No obfuscation, encoded commands, unexpected file operations, exfiltration, or backdoors are present. The use of `SKIP` for the manifest, signature, and legal text is justified because the manifest is verified cryptographically, and the legal text is a prose document that upstream edits in place. The binary and GPG key have pinned checksums, so overall trust is anchored in those.
</details>
<evidence></evidence>
<summary>Thorough verification, no malicious code found.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Thorough verification, no malicious code found.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is standard AUR package metadata for `ya-claude-code`. It declares sources from the official Claude Code domains (`downloads.claude.ai` and `code.claude.com`), an included signing key, and dependencies typical of a CLI tool (`git`, `ripgrep`, `tmux`, `bubblewrap`, etc.). No network requests, command execution, or data exfiltration are present in this file—it only describes the package structure.

Checksums are set to `SKIP` for manifest, signature, and legal files; this is expected when those files are verified via cryptographic signature at build time rather than by hash. The binary itself has a pinned SHA-256 sum, and the signing key is also checksummed. These are normal supply-chain hygiene practices for a prebuilt binary package and do not indicate malice.

There is no obfuscated code, encoded commands, suspicious destinations, or any deviation from standard AUR packaging conventions in this file. The content is consistent with the stated purpose of distributing the Claude Code CLI with build-time verification against Anthropic&#x2019;s signed release manifest.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious code detected.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious code detected.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: anthropic-release-signing.key)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,979
  Completion Tokens: 5,370
  Total Tokens: 15,349
  Total Cost: $0.001865
  Execution Time: 50.57 seconds

Final Status: SAFE


No issues found.


Audit Skips:

anthropic-release-signing.key: [SKIPPED] Skipping binary file: anthropic-release-signing.key
