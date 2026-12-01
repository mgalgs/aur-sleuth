---
package: vim-classic
pkgver: 8.3.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 30627
completion_tokens: 4287
total_tokens: 34914
cost: 0.00352809
execution_time: 36.36
files_reviewed: 10
files_skipped: 1
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-23T20:09:03Z
file_verdicts:
  - file: .nvchecker.toml
    status: safe
    summary: Benign nvchecker config file for version checking.
  - file: LICENSE
    status: safe
    summary: Standard license text, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard package metadata, no malicious indicators.
  - file: LICENSE
    status: safe
    summary: Standard license file; no security issues.
  - file: 0001-ruby-fix.patch
    status: safe
    summary: Patch contains harmless code deletion for Ruby 3.0 stubs.
  - file: REUSE.toml
    status: safe
    summary: Standard metadata file, no security issues.
  - file: keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
    status: skipped
    summary: "Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc"
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no security issues found.
  - file: archlinux.vim
    status: safe
    summary: Standard global vimrc, no security issues.
  - file: vimrc
    status: safe
    summary: Standard vimrc file, no security issues.
  - file: vimdoc.hook
    status: safe
    summary: Benign pacman hook for updating Vim help tags.
---

Materializing vim-classic from local mirror...
Materialized vim-classic
Analyzing vim-classic AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global scope consists solely of variable definitions, arrays, and function declarations. No command substitutions, backtick executions, or other active code is present at the top level. While `pkgver` is interpolated into URLs in the `source` array, this is standard string expansion and not an execution of those URLs. The functions `prepare()`, `build()`, and `package_*()` are defined but not invoked during `makepkg --printsrcinfo`. There is no risk of malicious code executing during this step.
</details>
<evidence></evidence>
<summary>No dangerous top-level code present.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code present.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://git.sr.ht/~sircmpwn/vim-classic/refs/download/v8.3.1/vim-classic-v8.3.1.tar.gz.sig
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .nvchecker.toml...
[0/11] Reviewing .SRCINFO, .nvchecker.toml, 0001-ruby-fix.patch...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This `.nvchecker.toml` file is a configuration for nvchecker, a tool that checks for new upstream versions. It defines a single source named "vim" that checks the git repository at `https://git.sr.ht/~sircmpwn/vim-classic`, uses a tag prefix of "v", and instructs nvchecker to use the maximum tag. This is standard, benign behavior for a version-checking tool. There is no code execution, no network requests beyond the expected upstream, and no obfuscation. No security issues detected.
</details>
<evidence></evidence>
<summary>Benign nvchecker config file for version checking.</summary>
</security_assessment>

[1/11] Reviewing .SRCINFO, 0001-ruby-fix.patch...
+ Reviewed .nvchecker.toml. Status: SAFE -- Benign nvchecker config file for version checking.
[1/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard ISC license (commonly used by Arch Linux contributors). It contains only legal text granting permission to use, copy, modify, and distribute the software. There is no code, no network operations, no obfuscation, and no system modifications. The content is benign and poses no security risk.
</details>
<evidence>

</evidence>
<summary>Standard license text, no security concerns.</summary>
</security_assessment>

[1/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE, LICENSE...
[2/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE...
+ Reviewed LICENSE. Status: SAFE -- Standard license text, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a metadata file that describes the vim-classic package. It contains source URLs, checksums (including SKIP for the signature file, which is standard), dependencies, and conflicts. All sources point to the project's legitimate upstream (git.sr.ht/~sircmpwn). There are no executable commands, no obfuscated code, no unexpected network destinations, and no signs of injection or backdoor. The file follows normal AUR packaging conventions.
</details>
<evidence>
</evidence>
<summary>Standard package metadata, no malicious indicators.</summary>
</security_assessment>

[2/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE, PKGBUILD...
[3/11] Reviewing 0001-ruby-fix.patch, LICENSE, PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard package metadata, no malicious indicators.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a plain ISC-style license text. It contains no executable code, no network requests, no obfuscation, and no system modification commands. It is a standard open-source license file and presents no security risk.
</details>
<evidence>
</evidence>
<summary>Standard license file; no security issues.</summary>
</security_assessment>

[3/11] Reviewing 0001-ruby-fix.patch, LICENSE, PKGBUILD, REUSE.toml...
[4/11] Reviewing 0001-ruby-fix.patch, PKGBUILD, REUSE.toml...
+ Reviewed LICENSE. Status: SAFE -- Standard license file; no security issues.
LLM auditresponse for 0001-ruby-fix.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch is a simple source code modification that removes stub functions (`rb_check_type_stub` and `rb_num2uint_stub`) previously conditionally compiled for Ruby 3.0. The change is straightforward, consisting only of deletions of C function definitions and a preprocessor conditional. There is no obfuscated code, no network requests, no file operations, no execution of untrusted commands, and no deviation from standard packaging practices. The patch serves an ordinary upstream engineering purpose (removing compatibility stubs that are no longer needed). No evidence of a supply-chain attack or malicious intent.
</details>
<evidence>
</evidence>
<summary>Patch contains harmless code deletion for Ruby 3.0 stubs.</summary>
</security_assessment>

[5/11] Reviewing PKGBUILD, REUSE.toml...
+ Reviewed 0001-ruby-fix.patch. Status: SAFE -- Patch contains harmless code deletion for Ruby 3.0 stubs.
[5/11] Reviewing PKGBUILD, REUSE.toml, archlinux.vim...
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `REUSE.toml` is a standard configuration file for the REUSE tool, which helps manage and declare copyright and licensing metadata for files in a project. It contains only a list of file paths and their associated SPDX copyright and license identifiers. There is no executable code, no network requests, no obfuscation, and no system modifications. This file is purely declarative and poses no security risk.
</details>
<evidence>
</evidence>
<summary>Standard metadata file, no security issues.</summary>
</security_assessment>

[6/11] Reviewing PKGBUILD, archlinux.vim...
+ Reviewed REUSE.toml. Status: SAFE -- Standard metadata file, no security issues.
[6/11] Reviewing PKGBUILD, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc...
[6/11] Reviewing PKGBUILD, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc, vimdoc.hook...
[7/11] Reviewing PKGBUILD, archlinux.vim, vimdoc.hook...
! Reviewed keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc. Status: SKIPPED -- Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a Vim fork. All source files are fetched from the official upstream (git.sr.ht/~sircmpwn/vim-classic) with a PGP signature from the project maintainer. The build process uses standard ./configure and make commands. No obfuscated code, unexpected network requests, or data exfiltration mechanisms are present. The only security-relevant note is that the signature file has a SKIP checksum, but that is normal for detached signature files and does not indicate malice.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no security issues found.</summary>
</security_assessment>

[7/11] Reviewing PKGBUILD, archlinux.vim, vimdoc.hook, vimrc...
[8/11] Reviewing archlinux.vim, vimdoc.hook, vimrc...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no security issues found.
LLM auditresponse for archlinux.vim:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is the standard Arch Linux global vimrc (vim-classic). It sets `nocompatible`, configures backspace, ruler, and file suffixes. It safely relocates swap, backup, and undo directories to `$XDG_CACHE_HOME/vim/` or `~/.cache/vim/` with restrictive permissions (0700) to address CVE-2017-1000382. It also provides a GUI-only key mapping. There are no network operations, obfuscation, or unexpected system modifications. The file follows best security practices for Vim temporary files.
</details>
<evidence>
</evidence>
<summary>Standard global vimrc, no security issues.</summary>
</security_assessment>

[9/11] Reviewing vimdoc.hook, vimrc...
+ Reviewed archlinux.vim. Status: SAFE -- Standard global vimrc, no security issues.
LLM auditresponse for vimrc:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard system-wide vimrc configuration for Arch Linux. It contains only comments and a single active command that sources the distribution-specific runtime file `archlinux.vim`. There are no network requests, obfuscated code, dangerous commands, or any operations that deviate from normal packaging practices. The file performs no exfiltration, downloads, or execution of untrusted content.</details>
<evidence></evidence>
<summary>Standard vimrc file, no security issues.</summary>
</security_assessment>

[10/11] Reviewing vimdoc.hook...
+ Reviewed vimrc. Status: SAFE -- Standard vimrc file, no security issues.
LLM auditresponse for vimdoc.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard pacman hook for maintaining Vim help tags. It triggers on package install, upgrade, or removal that affects files under `/usr/share/vim/vimfiles/doc/` and runs `vim -es --cmd ":helptags /usr/share/vim/vimfiles/doc" --cmd ":q"`. This is expected behavior for Vim-related packages and contains no network access, obfuscation, dangerous command substitutions, or data exfiltration. The hook performs only its stated purpose of updating Vim's help tag database.
</details>
<evidence></evidence>
<summary>Benign pacman hook for updating Vim help tags.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed vimdoc.hook. Status: SAFE -- Benign pacman hook for updating Vim help tags.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 30,627
  Completion Tokens: 4,287
  Total Tokens: 34,914
  Total Cost: $0.003528
  Execution Time: 36.36 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc: [SKIPPED] Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
