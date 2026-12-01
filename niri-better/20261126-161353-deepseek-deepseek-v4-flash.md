---
package: niri-better
pkgver: 26.4.0.elite
pkgrel: 5
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 27442
completion_tokens: 2961
total_tokens: 30403
cost: 0.00300276
execution_time: 103.6
files_reviewed: 5
files_skipped: 0
maintainer_files: 5
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-26T16:13:53Z
file_verdicts:
  - file: better-desktop.README.md
    status: safe
    summary: Documentation-only file; no malicious behavior or suspicious content found.
  - file: .SRCINFO
    status: safe
    summary: Standard declarative metadata; no malicious content found.
  - file: better-settings.desktop
    status: safe
    summary: Standard desktop entry file, no security concerns.
  - file: PKGBUILD
    status: safe
    summary: Legitimate split PKGBUILD with no malicious content.
  - file: better-desktop.install
    status: safe
    summary: Post-install message only, no malicious code.
---

Materializing niri-better from local mirror...
Materialized niri-better
Analyzing niri-better AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains variable assignments and function definitions at the global scope. No command substitutions, `eval`, network requests, or other dangerous operations are performed when the file is sourced. The `source` array and `sha256sums` declarations are standard packaging syntax. Running `makepkg --printsrcinfo` will only parse these declarations and is not dangerous.
</details>
<evidence></evidence>
<summary>No harmful code executes during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No harmful code executes during sourcing.
Reviewing the 5 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/5] Reviewing PKGBUILD...
[0/5] Reviewing PKGBUILD, better-desktop.README.md...
[0/5] Reviewing PKGBUILD, better-desktop.README.md, .SRCINFO...
LLM auditresponse for better-desktop.README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a README/documentation file for the `better-desktop` meta package. It contains only tables of components, installation instructions using standard AUR helpers (`paru`, `yay`), post-install user configuration steps, and example config snippets for the package's own portal and session components. There are no network downloads, no obfuscated or encoded content, no execution of fetched code, no file manipulation outside the package's own scope, and no attempt to exfiltrate data or install backdoors. The commands shown are routine user-facing setup commands (systemctl user unit management, starting the compositor, optional daemon startup lines, and checking Vulkan support), all consistent with the stated purpose of the package.
</details>
<evidence>
</evidence>
<summary>
Documentation-only file; no malicious behavior or suspicious content found.
</summary>
</security_assessment>

[0/5] Reviewing PKGBUILD, better-desktop.README.md, .SRCINFO, better-desktop.install...
[1/5] Reviewing PKGBUILD, .SRCINFO, better-desktop.install...
+ Reviewed better-desktop.README.md. Status: SAFE -- Documentation-only file; no malicious behavior or suspicious content found.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is standard AUR package metadata. It lists package splits, dependencies, and sources for the niri-better suite. The sole remote source (`better-niri::git+https://github.com/fram446742/better-niri.git`) is pinned to a specific commit (`07e14ac...`), which provides immutability. Checksums are set to `SKIP`, which is normal for VCS sources and not a security concern. No obfuscated commands, dangerous operations, or unexpected network destinations are present. The file contains only declarative metadata—no executable code, no data exfiltration, and no attempt to bypass the integrity of the package build. The fork nature (`fram446742/better-niri` instead of the upstream `YaLTeR/niri`) and the custom version string are unconventional but not malicious; they reflect the package maintainer's own fork and versioning, which is a legitimate AUR practice.
</details>
<evidence></evidence>
<summary>Standard declarative metadata; no malicious content found.</summary>
</security_assessment>

[2/5] Reviewing PKGBUILD, better-desktop.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard declarative metadata; no malicious content found.
[2/5] Reviewing PKGBUILD, better-desktop.install, better-settings.desktop...
LLM auditresponse for better-settings.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.desktop` file that provides an application launcher entry for a settings GUI. It specifies the executable `better-settings`, an icon, and categorization metadata. There are no embedded commands, network requests, or obfuscated content. The file follows the freedesktop.org specification and contains no malicious or suspicious behavior.
</details>
<evidence></evidence>
<summary>Standard desktop entry file, no security concerns.</summary>
</security_assessment>

[3/5] Reviewing PKGBUILD, better-desktop.install...
+ Reviewed better-settings.desktop. Status: SAFE -- Standard desktop entry file, no security concerns.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard split package for the &quot;Better Niri&quot; Wayland compositor and its companion applications. It fetches the source from a pinned commit on the project&#39;s own GitHub repository, uses `cargo fetch --locked` and `cargo build --frozen --release` for reproducible Rust builds, and installs binaries, configuration files, systemd units, and documentation into the package directory. No obfuscated commands, unexpected network requests, data exfiltration, or backdoors are present. The use of `SKIP` for checksums is normal for VCS sources with a pinned commit, and all other operations (running the built binary to generate shell completions, templating with `sed`, etc.) are routine packaging steps. There is no evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Legitimate split PKGBUILD with no malicious content.</summary>
</security_assessment>

[4/5] Reviewing better-desktop.install...
+ Reviewed PKGBUILD. Status: SAFE -- Legitimate split PKGBUILD with no malicious content.
LLM auditresponse for better-desktop.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a simple post-install script (`.install`) that only outputs an informational message to the user via a `cat` heredoc. No commands are executed beyond printing text. There are no network requests, no file operations, no dangerous shell constructs (eval, base64, curl, wget), and no obfuscation. The message describes normal user steps and optional systemd user services. This is standard packaging practice and does not contain any malicious behavior.
</details>
<evidence></evidence>
<summary>Post-install message only, no malicious code.</summary>
</security_assessment>

[5/5] Reviewing ...
+ Reviewed better-desktop.install. Status: SAFE -- Post-install message only, no malicious code.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 27,442
  Completion Tokens: 2,961
  Total Tokens: 30,403
  Total Cost: $0.003003
  Execution Time: 103.60 seconds

Final Status: SAFE


No issues found.
