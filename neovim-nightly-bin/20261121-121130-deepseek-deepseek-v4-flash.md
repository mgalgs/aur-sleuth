---
package: neovim-nightly-bin
pkgver: 0.13.0+dev+2152+gf2f87f5fc5
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 17601
completion_tokens: 2432
total_tokens: 20033
cost: 0.00202185
execution_time: 18.66
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-21T12:11:29Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: A benign .gitignore for AUR packaging.
  - file: .SRCINFO
    status: safe
    summary: AUR metadata file with no malicious content.
  - file: neovim-nightly-bin-archlinux.vim
    status: safe
    summary: "Safe: standard Vim runtimepath configuration line."
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD for Neovim nightly binary.
  - file: neovim-nightly-bin-sysinit.vim
    status: safe
    summary: Standard Arch Linux Neovim sysinit file, no security issues.
  - file: neovim-nightly-bin.install
    status: safe
    summary: No malicious content; only informational messages.
---

Materializing neovim-nightly-bin from local mirror...
Materialized neovim-nightly-bin
Analyzing neovim-nightly-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope contains only standard variable definitions (package metadata, source URLs, checksums) and an innocuous command substitution `$(date -u +%Y%m%d)`. There are no network requests, downloads, or execution of untrusted payloads at top level. Function bodies (`pkgver()`, `prepare()`, `check()`, `package()`) are defined but not executed during `makepkg --printsrcinfo`. No malicious code is present that would trigger during sourcing.
</details>
<evidence></evidence>
<summary>Global scope is safe for parsing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Global scope is safe for parsing.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: neovim-20261121.tar.gz::https://github.com/neovim/neovim/releases/download/nightly/nvim-linux-x86_64.tar.gz
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.gitignore` file that ignores all files except those explicitly whitelisted (PKGBUILD, *.install, .SRCINFO, and some .vim helper files). Such patterns are routine in AUR repositories to keep the repository clean of build artifacts and generated files. There is no code, no network requests, no obfuscation, and no system modification. The content is purely declarative and poses no security threat.
</details>
<evidence></evidence>
<summary>A benign .gitignore for AUR packaging.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- A benign .gitignore for AUR packaging.
[1/6] Reviewing .SRCINFO, PKGBUILD, neovim-nightly-bin-archlinux.vim...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.SRCINFO` metadata file for an AUR package. It declares a prebuilt binary nightly build from the official Neovim GitHub releases, along with two `.vim` configuration files. All fields are normal: standard dependencies, optdepends, provides, conflicts, and backup. The `b2sums` include one SKIP (for the tarball, which is common for nightly/rolling releases) and two explicit hashes for the `.vim` files. There are no commands, no network requests beyond the declared upstream source, no obfuscation, and no unexpected modifications. The file contains only static declarations and poses no security risk.
</details>
<evidence>
</evidence>
<summary>AUR metadata file with no malicious content.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, PKGBUILD, neovim-nightly-bin-archlinux.vim, neovim-nightly-bin-sysinit.vim...
[2/6] Reviewing PKGBUILD, neovim-nightly-bin-archlinux.vim, neovim-nightly-bin-sysinit.vim...
+ Reviewed .SRCINFO. Status: SAFE -- AUR metadata file with no malicious content.
LLM auditresponse for neovim-nightly-bin-archlinux.vim:
<security_assessment>
<decision>SAFE</decision>
<details>
The file contains a single Vim command that appends `/usr/share/vim/vimfiles` to Vim's `runtimepath`. This is a standard, non-malicious configuration line used to include system-wide Vim plugin directories. There are no network operations, obfuscated code, dangerous commands, or any indication of a supply-chain attack. The line is purely adding a filesystem path to Vim's search path, which is ordinary packaging practice for packages that provide Vim integration files.
</details>
<evidence>
</evidence>
<summary>Safe: standard Vim runtimepath configuration line.</summary>
</security_assessment>

[2/6] Reviewing PKGBUILD, neovim-nightly-bin-archlinux.vim, neovim-nightly-bin-sysinit.vim, neovim-nightly-bin.install...
[3/6] Reviewing PKGBUILD, neovim-nightly-bin-sysinit.vim, neovim-nightly-bin.install...
+ Reviewed neovim-nightly-bin-archlinux.vim. Status: SAFE -- Safe: standard Vim runtimepath configuration line.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Arch User Repository (AUR) package for the nightly binary build of Neovim. It downloads a precompiled tarball from the official Neovim GitHub releases (``https://github.com/neovim/neovim/releases/download/nightly/``) using HTTPS, which is the expected upstream source. The file includes optional checksum verification via the `CHECKSUM` environment variable, which uses the GitHub API to retrieve the expected SHA-256 digest. This is a user-controlled opt-in mechanism, not a hidden fetch of untrusted content.

All operations in `prepare()`, `check()`, and `package()` are standard: extracting the binary, running version checks, and installing files into the package directory. No obfuscated commands, dangerous network calls (e.g., `curl|bash`), or exfiltration of data are present. The `SKIP` checksum for the tarball is typical for binary packages where checksums are not pinned, and it does not indicate malice. The file follows standard AUR packaging practices for a prebuilt binary package.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD for Neovim nightly binary.</summary>
</security_assessment>

[4/6] Reviewing neovim-nightly-bin-sysinit.vim, neovim-nightly-bin.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD for Neovim nightly binary.
LLM auditresponse for neovim-nightly-bin-sysinit.vim:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a minimal Vim script that sources `/usr/share/nvim/archlinux.vim`, a standard Arch Linux configuration file installed by the `neovim` package from the official repositories. There is no obfuscation, no network requests, no execution of arbitrary code, and no deviation from normal packaging practices. The comment explains its purpose clearly. This file is safe.
</details>
<evidence></evidence>
<summary>Standard Arch Linux Neovim sysinit file, no security issues.</summary>
</security_assessment>

[5/6] Reviewing neovim-nightly-bin.install...
+ Reviewed neovim-nightly-bin-sysinit.vim. Status: SAFE -- Standard Arch Linux Neovim sysinit file, no security issues.
LLM auditresponse for neovim-nightly-bin.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script (`.install` file) for the `neovim-nightly-bin` package. It contains only two functions: `post_install()` and `post_upgrade()`, each of which prints informational messages to the user about the Neovim executable and documentation links. There are no network requests, file operations, system modifications, obfuscated code, or any other potentially dangerous actions. The content is entirely benign and follows normal packaging conventions.
</details>
<evidence></evidence>
<summary>No malicious content; only informational messages.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed neovim-nightly-bin.install. Status: SAFE -- No malicious content; only informational messages.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 17,601
  Completion Tokens: 2,432
  Total Tokens: 20,033
  Total Cost: $0.002022
  Execution Time: 18.66 seconds

Final Status: SAFE


No issues found.
