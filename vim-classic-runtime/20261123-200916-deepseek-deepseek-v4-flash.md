---
package: vim-classic-runtime
pkgbase: vim-classic
pkgver: 8.3.1
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 30728
completion_tokens: 3845
total_tokens: 34573
cost: 0.00345762
execution_time: 46.5
files_reviewed: 10
files_skipped: 1
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-23T20:09:16Z
file_verdicts:
  - file: 0001-ruby-fix.patch
    status: safe
    summary: Standard upstream compatibility patch; no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no executable code.
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: LICENSE
    status: safe
    summary: Standard ISC license file, no security issues.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config, no malicious content
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no malicious behavior.
  - file: keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
    status: skipped
    summary: "Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc"
  - file: REUSE.toml
    status: safe
    summary: Declarative metadata file; no security issues found.
  - file: vimrc
    status: safe
    summary: Standard Vim configuration file, no security issues.
  - file: vimdoc.hook
    status: safe
    summary: Standard pacman hook regenerating Vim help tags; no security concerns found.
  - file: archlinux.vim
    status: safe
    summary: Standard vimrc configuration, no security issues.
---

vim-classic-runtime is built from vim-classic
Materializing vim-classic-runtime from local mirror...
Materialized vim-classic-runtime
Analyzing vim-classic-runtime AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable assignments, arrays, and function definitions in its global scope. There are no command substitutions, backtick commands, or executed function calls that would run during `makepkg --printsrcinfo`. All potentially dangerous operations (patching, building, installing) reside within `prepare()`, `build()`, and `package_*()` functions, which are not invoked by the `--printsrcinfo` operation. No obfuscated code, network requests, or data exfiltration attempts are present in the top-level scope.
</details>
<evidence></evidence>
<summary>No malicious code at global scope.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code at global scope.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://git.sr.ht/~sircmpwn/vim-classic/refs/download/v8.3.1/vim-classic-v8.3.1.tar.gz.sig
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .nvchecker.toml...
[0/11] Reviewing .SRCINFO, .nvchecker.toml, 0001-ruby-fix.patch...
LLM auditresponse for 0001-ruby-fix.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies the Vim source file `src/if_ruby.c` by removing stub functions `rb_check_type_stub` and `rb_num2uint_stub` that were conditional on Ruby version &gt;= 30. This is a routine upstream compatibility fix, likely to adjust to API changes in Ruby. There is no obfuscation, no suspicious network activity, no system file tampering, and no code execution outside of normal build operations. The file is solely a diff that removes lines; it contains no executable or harmful content.
</details>
<evidence></evidence>
<summary>Standard upstream compatibility patch; no security issues.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .nvchecker.toml, 0001-ruby-fix.patch, LICENSE...
[1/11] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
+ Reviewed 0001-ruby-fix.patch. Status: SAFE -- Standard upstream compatibility patch; no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a metadata file used by the Arch User Repository to describe the package. It contains only declarative fields such as package name, version, dependencies, source URLs, and checksums. No executable code, scripts, network requests, file operations, or obfuscated content is present. The source URLs point to the project’s own upstream repository (git.sr.ht), and the PGP key is provided for signature verification. The `sha256sums` entry with `SKIP` for the `.sig` file is standard practice. There is no evidence of malicious behavior; this file is purely informational and follows normal AUR packaging conventions.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata, no executable code.</summary>
</security_assessment>

[1/11] Reviewing .SRCINFO, .nvchecker.toml, LICENSE, LICENSE...
[2/11] Reviewing .nvchecker.toml, LICENSE, LICENSE...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no executable code.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard ISC-style license file. It contains only legal text granting permission to use, copy, modify, and distribute the software, along with a disclaimer of warranties. There are no executable commands, network requests, file operations, or any other content that could pose a security risk. It is a normal and expected file in any package.
</details>
<evidence></evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[2/11] Reviewing .nvchecker.toml, LICENSE, LICENSE, PKGBUILD...
[3/11] Reviewing .nvchecker.toml, LICENSE, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard ISC license text, commonly used in open-source projects. It contains no code, no instructions, no network requests, no obfuscation, and no system modifications. There is no evidence of any malicious behavior or supply-chain attack. The content is purely a legal notice.
</details>
<evidence></evidence>
<summary>Standard ISC license file, no security issues.</summary>
</security_assessment>

[4/11] Reviewing .nvchecker.toml, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard ISC license file, no security issues.
[4/11] Reviewing .nvchecker.toml, PKGBUILD, REUSE.toml...
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.nvchecker.toml` is a standard configuration file for the `nvchecker` tool, used to automatically check for new upstream releases. It defines a source named `vim` that uses git to fetch from the official upstream repository (`https://git.sr.ht/~sircmpwn/vim-classic`), with a version prefix of `v` and `use_max_tag = true` to track the latest tag. There is no executable code, no obfuscation, no network requests to unexpected hosts, and no indication of malicious intent. This is a normal and expected file for an AUR package that uses `nvchecker` for version updates.
</details>
<evidence>

</evidence>
<summary>Standard nvchecker config, no malicious content</summary>
</security_assessment>

[5/11] Reviewing PKGBUILD, REUSE.toml...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config, no malicious content
[5/11] Reviewing PKGBUILD, REUSE.toml, archlinux.vim...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard Arch packaging practices for a vim fork. It fetches source code from the project's own upstream repository (git.sr.ht) and verifies it with a PGP key. The build process involves standard configure/make steps, and the packaging functions correctly install files to the package directory. No suspicious network requests, obfuscated code, or unexpected system modifications are present. The SKIP checksum on the signature file is normal for PGP verification. All operations are confined to the package's own build and install scope.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no malicious behavior.</summary>
</security_assessment>

[5/11] Reviewing PKGBUILD, REUSE.toml, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc...
[6/11] Reviewing REUSE.toml, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no malicious behavior.
[6/11] Reviewing REUSE.toml, archlinux.vim, keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc, vimdoc.hook...
[7/11] Reviewing REUSE.toml, archlinux.vim, vimdoc.hook...
! Reviewed keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc. Status: SKIPPED -- Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a REUSE configuration file (REUSE.toml) that declares copyright and license annotations for other files in the repository. It contains only static TOML data: a version field and an annotations table listing file patterns along with SPDX copyright and license identifiers. There is no executable code, no network operations, no obfuscation, and no system modifications. It is a standard metadata file used for license compliance. No security concerns.
</details>
<evidence>
</evidence>
<summary>Declarative metadata file; no security issues found.</summary>
</security_assessment>

[7/11] Reviewing REUSE.toml, archlinux.vim, vimdoc.hook, vimrc...
[8/11] Reviewing archlinux.vim, vimdoc.hook, vimrc...
+ Reviewed REUSE.toml. Status: SAFE -- Declarative metadata file; no security issues found.
LLM auditresponse for vimrc:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard system-wide Vim configuration file (`/etc/vimrc`) for Arch Linux. It only sets runtime paths, sources the default `archlinux.vim` file, and contains commented-out instructions. There are no network requests, no dangerous commands (eval, curl, wget, base64, etc.), no file operations outside the normal Vim runtime loading, and no obfuscated or encoded content. The file is entirely benign and follows standard packaging practices for Vim configuration on Arch Linux.
</details>
<evidence>
</evidence>
<summary>Standard Vim configuration file, no security issues.</summary>
</security_assessment>

[9/11] Reviewing archlinux.vim, vimdoc.hook...
+ Reviewed vimrc. Status: SAFE -- Standard Vim configuration file, no security issues.
LLM auditresponse for vimdoc.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard pacman hook for the vim-classic-runtime package. It triggers on install, upgrade, and removal of files under `/usr/share/vim/vimfiles/doc/` and runs `/usr/bin/vim -es --cmd ":helptags /usr/share/vim/vimfiles/doc" --cmd ":q"` after the transaction. This is the normal, expected way to regenerate Vim help tags when documentation files are installed or removed. The command is limited to updating help tags in the package-managed Vim doc directory; it performs no network access, no obfuscated code, no data exfiltration, and no modification of files outside its intended scope. It is consistent with routine packaging practices.
</details>
<evidence>
</evidence>
<summary>
Standard pacman hook regenerating Vim help tags; no security concerns found.</summary>
</security_assessment>

[10/11] Reviewing archlinux.vim...
+ Reviewed vimdoc.hook. Status: SAFE -- Standard pacman hook regenerating Vim help tags; no security concerns found.
LLM auditresponse for archlinux.vim:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard Arch Linux Vim global configuration file. It sets common Vim options (nocompatible, backspace, ruler, suffixes) and configures temporary file directories (swap, backup, undo) under `$XDG_CACHE_HOME` (or `~/.cache`) with restrictive permissions (0700). The reference to CVE-2017-1000382 is legitimate — that CVE relates to Vim&#x27;s swap file location vulnerability. There is a small mapping for Shift-Insert in GUI mode, which is a normal usability enhancement. No network requests, no obfuscated code, no unexpected file operations, no execution of external commands, and no exfiltration of data. The file is purely a vimrc configuration and does not contain any malicious content.
</details>
<evidence>
</evidence>
<summary>Standard vimrc configuration, no security issues.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed archlinux.vim. Status: SAFE -- Standard vimrc configuration, no security issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 30,728
  Completion Tokens: 3,845
  Total Tokens: 34,573
  Total Cost: $0.003458
  Execution Time: 46.50 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc: [SKIPPED] Skipping binary file: 9FB5E737DC25B29D8EEC469142F3F1862E3CC4B8.asc
