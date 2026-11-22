---
package: snappie-purpose-git
pkgbase: snappie-git
pkgver: 0.1.0.r9.g99b2060
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 9168
completion_tokens: 1233
total_tokens: 10401
cost: 0.00104706
execution_time: 18.97
files_reviewed: 2
files_skipped: 0
maintainer_files: 2
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T00:02:27Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata for a VCS package; no malicious behavior found.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD for a Git-based package.
---

snappie-purpose-git is built from snappie-git
Materializing snappie-purpose-git from local mirror...
Materialized snappie-purpose-git
Analyzing snappie-purpose-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
Running `makepkg --printsrcinfo` sources the PKGBUILD and executes only top‑level code. The top‑level code in this PKGBUILD consists solely of variable and array assignments and function definitions. There are no command substitutions (`$()`, backticks), no `eval`, no `curl`, `wget`, or similar dangerous commands at the top level. All potentially risky operations (git describe, python building, cmake, etc.) are confined inside `pkgver()`, `build()`, and `package_*()` functions, which are **not** executed during `--printsrcinfo`. The source array points to the project’s own upstream git repository, which is standard for a `-git` package. No obfuscated or encoded content is present. Therefore, there is no risk from simply sourcing this PKGBUILD for metadata extraction.
</details>
<evidence></evidence>
<summary>No executable top‑level code; all functions safe for sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No executable top‑level code; all functions safe for sourcing.
Reviewing the 2 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/2] Reviewing .SRCINFO...
[0/2] Reviewing .SRCINFO, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.SRCINFO` file is standard AUR package metadata. It declares a VCS package (`snappie-git`) sourced from the project's own upstream GitHub repository, with `sha256sums = SKIP` as is normal and required for VCS sources. The dependencies and optional dependencies are all consistent with the package's stated purpose (KDE Plasma screenshot, annotation, recording, and sharing). The second package, `snappie-purpose-git`, is a KDE Share menu integration plugin and depends on the main package plus relevant KDE/Qt libraries. There are no network operations, no downloaded code, no obfuscation, no file modifications, and no suspicious commands in this file. The only notable point is the unpinned mutable `master` branch source, which is an ordinary supply-chain hygiene consideration for `-git` AUR packages, not evidence of malice.
</details>
<evidence>
</evidence>
<summary>
Standard AUR metadata for a VCS package; no malicious behavior found.
</summary>
</security_assessment>

[1/2] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata for a VCS package; no malicious behavior found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD builds the `snappie` application from its official GitHub repository. The source is a git clone from the project's own URL, which is standard for `-git` packages. The `sha256sums` entry is `SKIP`, which is required for VCS sources and is not a security concern. The build and package steps only use typical tools (`python`, `cmake`, `install`) and install files into the package directory. The inline Python snippet that generates a desktop entry imports a module from the just-built package - this is normal and expected for generating configuration. The D-Bus service file is created directly without fetching external content. There are no signs of obfuscation, unexpected network requests, or malicious data manipulation. The package does exactly what it claims: it packages the snappie screenshot tool and its KDE Purpose integration.
</details>
<evidence>
</evidence>
<summary>Standard AUR PKGBUILD for a Git-based package.</summary>
</security_assessment>

[2/2] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD for a Git-based package.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 9,168
  Completion Tokens: 1,233
  Total Tokens: 10,401
  Total Cost: $0.001047
  Execution Time: 18.97 seconds

Final Status: SAFE


No issues found.
