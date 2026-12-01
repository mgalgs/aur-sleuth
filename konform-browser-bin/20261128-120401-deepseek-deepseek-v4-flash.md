---
package: konform-browser-bin
pkgver: 153.8.0_100
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23933
completion_tokens: 3646
total_tokens: 27579
cost: 0.00281025
execution_time: 18.99
files_reviewed: 5
files_skipped: 2
maintainer_files: 7
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 2
injection_attempts: 0
date: 2026-11-28T12:04:00Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD, no malicious code found.
  - file: default192x192.png
    status: skipped
    summary: "Skipping binary file: default192x192.png"
  - file: .gitignore
    status: safe
    summary: Standard .gitignore with no security concerns.
  - file: konform-cb-release.asc
    status: skipped
    summary: "Skipping binary file: konform-cb-release.asc"
  - file: entrypoint.sh
    status: safe
    summary: Benign launcher; no malicious indicators.
  - file: konform.desktop
    status: safe
    summary: Standard desktop entry, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no malicious content.
---

Materializing konform-browser-bin from local mirror...
Cloning https://aur.archlinux.org/konform-browser-bin.git...
Cloned konform-browser-bin
Analyzing konform-browser-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only variable and array definitions at global scope, plus a `package()` function. No command substitutions, `eval`, backticks, or other top-level code execution exists. `makepkg --printsrcinfo` will safely source this file and emit metadata without performing any dangerous operations.</details>
<evidence></evidence>
<summary>No malicious top-level execution present.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious top-level execution present.
Note: 2 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://codeberg.org/api/packages/konform-browser/generic/konform-browser/153.8.0-100/konform-browser-153.8.0-100-linux-x86_64-package.tar.xz.sig, https://codeberg.org/api/packages/konform-browser/generic/konform-browser/153.8.0-100/konform-browser-153.8.0-100-linux-arm64-package.tar.xz.sig
Reviewing the 7 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/7] Reviewing .SRCINFO...
[0/7] Reviewing .SRCINFO, .gitignore...
[0/7] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD follows standard AUR packaging practices for a prebuilt binary package of the Konform Browser, a Firefox fork. All source URLs point to the project&#39;s own upstream repository on codeberg.org, both for the source code (pinned to a tagged version) and the prebuilt binary tarballs. Checksums are provided for the binary archives; the `.sig` files have `SKIP` checksums, which is normal for signature verification files. The `package()` function performs routine installation tasks: copying files, creating configuration files with heredocs, installing icons and desktop files, and creating symlinks. There is no evidence of obfuscated code, encoded commands, unexpected network requests, data exfiltration, or any behavior that deviates from the stated purpose of packaging the upstream application. The use of `git+https` for the source with a fixed tag is appropriate. Overall, this file does not exhibit any supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD, no malicious code found.</summary>
</security_assessment>

[1/7] Reviewing .SRCINFO, .gitignore...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD, no malicious code found.
[1/7] Reviewing .SRCINFO, .gitignore, default192x192.png...
[1/7] Reviewing .SRCINFO, .gitignore, default192x192.png, entrypoint.sh...
[2/7] Reviewing .SRCINFO, .gitignore, entrypoint.sh...
! Reviewed default192x192.png. Status: SKIPPED -- Skipping binary file: default192x192.png
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.gitignore` for an AUR package. It ignores common build artifacts such as the upstream source tarballs (`*-*-linux-*-package.tar.xz` and its signature), the generated binary package (`*.pkg.tar.zst`), and the default `makepkg` working directories (`source/`, `pkg/`, `src/`). There is no executable code, no network requests, no obfuscation, and no file operations that deviate from normal packaging practices. The content is entirely benign and serves only to prevent committing transient build output.
</details>
<evidence></evidence>
<summary>Standard .gitignore with no security concerns.</summary>
</security_assessment>

[2/7] Reviewing .SRCINFO, .gitignore, entrypoint.sh, konform-cb-release.asc...
[3/7] Reviewing .SRCINFO, entrypoint.sh, konform-cb-release.asc...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore with no security concerns.
[3/7] Reviewing .SRCINFO, entrypoint.sh, konform-cb-release.asc, konform.desktop...
[4/7] Reviewing .SRCINFO, entrypoint.sh, konform.desktop...
! Reviewed konform-cb-release.asc. Status: SKIPPED -- Skipping binary file: konform-cb-release.asc
LLM auditresponse for entrypoint.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard launcher for the konform-bin application. It resolves its own path, creates a temporary cache directory to work around known Mozilla bugs (Bug 1553771 / 1742671), sets environment variables (TMPDIR, TEMP, etc.) to that directory, and then executes the `konform-bin` binary. No network requests, no obfuscated code, no eval, and no unexpected file operations. The trap cleanup is routine. All operations serve the application’s stated purpose and do not evidence supply-chain compromise.
</details>
<evidence></evidence>
<summary>Benign launcher; no malicious indicators.</summary>
</security_assessment>

[5/7] Reviewing .SRCINFO, konform.desktop...
+ Reviewed entrypoint.sh. Status: SAFE -- Benign launcher; no malicious indicators.
LLM auditresponse for konform.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org <code>.desktop</code> entry file for the Konform web browser. It defines the application name, generic name, comments, categories, MIME types, and desktop actions in the usual declarative format. All <code>Exec</code> lines reference <code>/usr/lib/konform/konform</code> with standard browser arguments (<code>%u</code>, <code>--new-window</code>, <code>--private-window</code>, <code>--ProfileManager</code>). There are no network requests, no encoded or obfuscated content, no system-modification commands, and no dynamic code execution. Despite some localised strings being verbatim copies from Firefox (e.g. the Arabic name still reads "Firefox"), this is a packaging oversight rather than a security concern.
</details>
<evidence></evidence>
<summary>Standard desktop entry, no malicious content.</summary>
</security_assessment>

[6/7] Reviewing .SRCINFO...
+ Reviewed konform.desktop. Status: SAFE -- Standard desktop entry, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard AUR `.SRCINFO` metadata file for the `konform-browser-bin` package. It defines package metadata, dependencies, and source locations. All source URLs point to the project's own upstream repository on Codeberg (a trusted forge) and to Codeberg's generic package registry, which is expected for a binary release. Checksums are provided for all non-signature files; the `.sig` files correctly use `SKIP`. The git source is pinned to a tag rather than a commit hash, which is a hygiene concern but not evidence of malice—it is the project's own repository. No obfuscated commands, suspicious network requests, or executable code are present. The file contains only static declarative metadata and poses no supply-chain risk.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no malicious content.</summary>
</security_assessment>

[7/7] Reviewing ...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 2 files: default192x192.png, konform-cb-release.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,933
  Completion Tokens: 3,646
  Total Tokens: 27,579
  Total Cost: $0.002810
  Execution Time: 18.99 seconds

Final Status: SAFE


No issues found.


Audit Skips:

default192x192.png: [SKIPPED] Skipping binary file: default192x192.png

konform-cb-release.asc: [SKIPPED] Skipping binary file: konform-cb-release.asc
