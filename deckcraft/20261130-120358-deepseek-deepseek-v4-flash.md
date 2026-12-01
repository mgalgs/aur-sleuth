---
package: deckcraft
pkgver: 0.20.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9974
completion_tokens: 1605
total_tokens: 11579
cost: 0.00118656
execution_time: 15.74
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-30T12:03:58Z
file_verdicts:
  - file: .nvchecker.toml
    status: safe
    summary: Static config file, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust PKGBUILD; no security issues found.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO with pinned source and checksum.
---

Materializing deckcraft from local mirror...
Cloning https://aur.archlinux.org/deckcraft.git...
Cloned deckcraft
Analyzing deckcraft AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable assignments and function definitions at the global scope. There are no command substitutions, external command executions, network requests, or any code that would execute during `makepkg --printsrcinfo`. All potentially dangerous operations (such as `cargo fetch`, `cargo build`, `install`) are confined within the `prepare()`, `build()`, and `package()` functions, which are not sourced during the `--printsrcinfo` step. The top-level `source` array defines a standard archive URL, but this is merely a string definition and does not trigger any download or execution at this stage.
</details>
<evidence>
</evidence>
<summary>Sourcing this PKGBUILD for metadata is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Sourcing this PKGBUILD for metadata is safe.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, .nvchecker.toml...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a configuration file for nvchecker, a tool that checks for new versions of software. It defines the source as a git repository pointing to the official upstream project on GitHub (`https://github.com/storytold/deckcraft.git`). There is no executable code, no obfuscation, no network operations initiated by this file itself, and no deviation from expected packaging tools. It poses no security risk.
</details>
<evidence>
</evidence>
<summary>Static config file, no security concerns.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Static config file, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a Rust project. It fetches the source from the official GitHub repository with a pinned checksum, uses `cargo fetch --locked` in prepare() and `cargo build --frozen --release` in build()—both safe and deterministic operations. The package() function installs binaries, desktop entries, MIME metadata, icons, and license files using standard `install` commands. There are no obfuscated commands, no unexpected network requests, no execution of untrusted code, and no exfiltration of system data. The file contains only legitimate build and packaging logic.
</details>
<evidence></evidence>
<summary>Standard Rust PKGBUILD; no security issues found.</summary>
</security_assessment>

[2/3] Reviewing .SRCINFO...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust PKGBUILD; no security issues found.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard AUR `.SRCINFO` metadata file for the `deckcraft` package. It declares the package name, version, description, dependencies, and source URL. The source is pinned to a specific tag on GitHub (`v0.20.0`) with a valid SHA-256 checksum provided. No suspicious commands, obfuscated content, or network destinations outside the upstream repository are present. The file contains no executable code and follows normal Arch packaging conventions.
</details>
<evidence>
</evidence>
<summary>Standard .SRCINFO with pinned source and checksum.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO with pinned source and checksum.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,974
  Completion Tokens: 1,605
  Total Tokens: 11,579
  Total Cost: $0.001187
  Execution Time: 15.74 seconds

Final Status: SAFE


No issues found.
