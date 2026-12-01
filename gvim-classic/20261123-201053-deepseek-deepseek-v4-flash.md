---
package: gvim-classic
pkgbase: vim-classic
pkgver: 8.3.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 30706
completion_tokens: 3893
total_tokens: 34599
cost: 0.00346428
execution_time: 38.24
files_reviewed: 10
files_skipped: 1
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-23T20:10:53Z
file_verdicts:
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config, no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO with no malicious content.
  - file: 0001-ruby-fix.patch
    status: safe
    summary: Standard source patch removing Ruby stubs; no malicious behavior found.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: REUSE.toml
    status: safe
    summary: Standard REUSE license configuration file, no malicious content.
  - file: keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
    status: skipped
    summary: "Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc"
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious content.
  - file: vimdoc.hook
    status: safe
    summary: Legitimate pacman hook for Vim help tags.
  - file: vimrc
    status: safe
    summary: Standard vimrc file, no security concerns.
  - file: archlinux.vim
    status: safe
    summary: Standard Vim configuration file, no security issues.
---

gvim-classic is built from vim-classic
Materializing gvim-classic from local mirror...
Materialized gvim-classic
Analyzing gvim-classic AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable and array definitions at the top level. There are no command substitutions (`$(...)`) or backticks that could execute arbitrary code during sourcing. The source and checksum arrays use static variable expansion but do not invoke any external commands. All potentially risky operations (patching, building, installing) are confined to the `prepare()`, `build()`, and `package_*()` functions, which are not executed by `makepkg --printsrcinfo`. Therefore, running this command is safe.</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://git.sr.ht/~sircmpwn/vim-classic/refs/download/v8.3.1/vim-classic-v8.3.1.tar.gz.sig
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, 0001-ruby-fix.patch...
[0/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, .nvchecker.toml...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard nvchecker configuration file used by AUR maintainers to track upstream releases. It defines a VCS source (`source = "git"`) pointing to the official upstream repository (`https://git.sr.ht/~sircmpwn/vim-classic`), and instructs the checker to consider tags with a `v` prefix and to use the maximum tag as the latest version. There is no code execution, no network interaction beyond what is normal for version tracking, no obfuscation, and no deviation from expected packaging practices.
</details>
<evidence></evidence>
<summary>Standard nvchecker config, no security issues.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, .nvchecker.toml, LICENSE...
[1/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config, no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR `.SRCINFO` metadata file. It defines package metadata, sources, checksums, and dependencies for the `gvim-classic` package. All sources point to the legitimate upstream project at `git.sr.ht` (sourcehut). The checksums are provided for the tarball, configuration files, and patch; the signature file has `SKIP` (standard for detached signatures). No executable code, obfuscation, or suspicious network destinations are present. The file is consistent with normal AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO with no malicious content.</summary>
</security_assessment>

[1/11] Reviewing .SRCINFO, 0001-ruby-fix.patch, LICENSE, LICENSE...
[2/11] Reviewing 0001-ruby-fix.patch, LICENSE, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO with no malicious content.
LLM auditresponse for 0001-ruby-fix.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard patch diff that removes a small block of Ruby compatibility stub functions from `src/if_ruby.c`. It contains only unified diff context and code changes; there are no network operations, no downloaded or executed content, no obfuscated or encoded commands, no file system modifications outside the patch target, and no interaction with environment variables, credentials, or system configuration.

The patch is consistent with ordinary packaging practice for a Vim/GVim variant: it adjusts source code for compatibility with a specific Ruby version. The use of `&gt;=` in the diff is simply the escaped form of `>=` in the source text. There is no evidence of injected malicious behavior or supply-chain attack patterns.
</details>
<evidence>
</evidence>
<summary>
Standard source patch removing Ruby stubs; no malicious behavior found.
</summary>
</security_assessment>

[2/11] Reviewing 0001-ruby-fix.patch, LICENSE, LICENSE, PKGBUILD...
[3/11] Reviewing LICENSE, LICENSE, PKGBUILD...
+ Reviewed 0001-ruby-fix.patch. Status: SAFE -- Standard source patch removing Ruby stubs; no malicious behavior found.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a plain text license file (ISC-style permissive license). It contains no executable code, no network requests, no file operations, and no obfuscation. It is a standard packaging artifact and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[3/11] Reviewing LICENSE, LICENSE, PKGBUILD, REUSE.toml...
[4/11] Reviewing LICENSE, PKGBUILD, REUSE.toml...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard ISC-style license, commonly used by open source projects including Arch Linux contributors. It contains only legal text granting permission to use, copy, modify, and distribute the software with a disclaimer of liability. There is no executable code, no network requests, no obfuscation, and no evidence of malicious behavior. It is a normal part of a package distribution and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[4/11] Reviewing LICENSE, PKGBUILD, REUSE.toml, archlinux.vim...
[5/11] Reviewing PKGBUILD, REUSE.toml, archlinux.vim...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a REUSE configuration file (REUSE.toml) that declares SPDX license and copyright annotations for standard packaging files (PKGBUILD, README.md, .SRCINFO, install scripts, service files, etc.). It contains no executable code, no network requests, no obfuscation, and no file operations. The only content is declarative metadata for compliance with the REUSE specification. There is no malicious behavior or deviation from expected packaging practices.
</details>
<evidence></evidence>
<summary>Standard REUSE license configuration file, no malicious content.</summary>
</security_assessment>

[6/11] Reviewing PKGBUILD, archlinux.vim...
+ Reviewed REUSE.toml. Status: SAFE -- Standard REUSE license configuration file, no malicious content.
[6/11] Reviewing PKGBUILD, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc...
[6/11] Reviewing PKGBUILD, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc, vimdoc.hook...
[7/11] Reviewing PKGBUILD, archlinux.vim, vimdoc.hook...
! Reviewed keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc. Status: SKIPPED -- Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for fetching, building, and installing a Vim fork. All source URLs point to the official upstream project on git.sr.ht, which is expected. Checksums are provided for all non-signature source files; the `.sig` file has `SKIP`, which is ordinary and not a security issue. The `prepare()` stage applies a local patch and adjusts `feature.h` for system vimrc paths—both typical for packaging. `build()` and `package_*()` functions use standard `configure`/`make`/`install` commands and manipulate only expected paths under `$pkgdir`. There are no obfuscated commands, unexpected network fetches, file exfiltration, or backdoor mechanisms. The file is benign and consistent with legitimate AUR packaging.
</details>
<evidence/>
<summary>Standard PKGBUILD with no malicious content.</summary>
</security_assessment>

[7/11] Reviewing PKGBUILD, archlinux.vim, vimdoc.hook, vimrc...
[8/11] Reviewing archlinux.vim, vimdoc.hook, vimrc...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious content.
LLM auditresponse for vimdoc.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard pacman hook file for updating Vim help tags after package transactions that modify files under `/usr/share/vim/vimfiles/doc/`. The hook runs `/usr/bin/vim -es --cmd &quot;:helptags /usr/share/vim/vimfiles/doc&quot; --cmd &quot;:q&quot;`, which is a normal, expected operation for Vim's help system. There is no evidence of malicious behavior such as network requests, obfuscation, or exfiltration. The encoding of quotes is from the INI format required by pacman hooks and is not suspicious.
</details>
<evidence></evidence>
<summary>Legitimate pacman hook for Vim help tags.</summary>
</security_assessment>

[9/11] Reviewing archlinux.vim, vimrc...
+ Reviewed vimdoc.hook. Status: SAFE -- Legitimate pacman hook for Vim help tags.
LLM auditresponse for vimrc:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard system-wide vimrc configuration file for Arch Linux. It contains only comments and a single `runtime! archlinux.vim` directive to load system defaults. There are no network requests, obfuscated code, suspicious commands, or any operations beyond what is expected for a vim configuration file. The content is entirely benign and consistent with normal packaging practices.
</details>
<evidence></evidence>
<summary>Standard vimrc file, no security concerns.</summary>
</security_assessment>

[10/11] Reviewing archlinux.vim...
+ Reviewed vimrc. Status: SAFE -- Standard vimrc file, no security concerns.
LLM auditresponse for archlinux.vim:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `archlinux.vim` is the standard global vimrc shipped by the Arch Linux `gvim-classic` package. It sets harmless Vim options (nocompatible, backspace, ruler, suffixes) and configures secure directories for swap, backup, and undo files under `$XDG_CACHE_HOME` or `~/.cache`, creating them with restrictive permissions (0700). This is explicitly done to address CVE-2017-1000382, a known vulnerability in Vim's temporary file handling. There are no network requests, no obfuscated code, no dangerous commands (`eval`, `curl`, `wget`, etc.), and no signs of injected malicious logic. The content is entirely consistent with normal, expected Arch Linux packaging for Vim.
</details>
<evidence></evidence>
<summary>Standard Vim configuration file, no security issues.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed archlinux.vim. Status: SAFE -- Standard Vim configuration file, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 30,706
  Completion Tokens: 3,893
  Total Tokens: 34,599
  Total Cost: $0.003464
  Execution Time: 38.24 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc: [SKIPPED] Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
