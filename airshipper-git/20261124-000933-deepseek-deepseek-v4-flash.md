---
package: airshipper-git
pkgver: 0.17.0.r4.7e43bae
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 14770
completion_tokens: 2226
total_tokens: 16996
cost: 0.00172998
execution_time: 17.57
files_reviewed: 5
files_skipped: 1
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T00:09:33Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard gitignore pattern; no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO metadata; no security concerns.
  - file: airshipper.desktop
    status: safe
    summary: Standard desktop entry, no security concerns.
  - file: veloren.png
    status: skipped
    summary: "Skipping binary file: veloren.png"
  - file: PKGBUILD
    status: safe
    summary: Clean standard AUR git package, no malicious indicators.
  - file: airshipper.install
    status: safe
    summary: Legitimate capability setting for network functionality.
---

Materializing airshipper-git from local mirror...
Materialized airshipper-git
Analyzing airshipper-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
Running `makepkg --printsrcinfo` sources only the top-level of this PKGBUILD. The global scope contains standard packaging metadata: variable assignments, `source` array entries, `sha512sums`, and an `export GIT_LFS_SKIP_SMUDGE=1` environment variable. No top-level command substitution, network fetch, `eval`, `curl`, `wget`, or encoded payload execution is present.

The `pkgver()`, `prepare()`, `build()`, and `package()` functions contain more active operations, but they are not executed by `makepkg --printsrcinfo`. Their content is out of scope for this narrow gate and should be reviewed in the full PKGBUILD audit. The `SKIP` checksum for the VCS source is also not relevant here because no sources are downloaded or verified during this command.
</details>
<evidence>
</evidence>
<summary>
Top-level PKGBUILD scope is benign; printsrcinfo execution is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level PKGBUILD scope is benign; printsrcinfo execution is safe.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, .gitignore...
[0/6] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.gitignore` contains a single pattern `*.sh`, which tells git to ignore all shell script files (`.sh`) in the repository. This is a standard and benign gitignore entry, commonly used in AUR packages to avoid committing helper scripts or other temporary shell files. There is no malicious, obfuscated, or suspicious content. No network requests, file operations, or code execution are present.
</details>
<evidence></evidence>
<summary>Standard gitignore pattern; no security issues.</summary>
</security_assessment>

[0/6] Reviewing .SRCINFO, .gitignore, PKGBUILD, airshipper.desktop...
[1/6] Reviewing .SRCINFO, PKGBUILD, airshipper.desktop...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore pattern; no security issues.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is a standard Arch User Repository metadata file for the airshipper-git package. It declares the upstream source (a Git repository from gitlab.com/veloren/airshipper.git), along with other resource files (desktop entry, install script, icon). Checksums are provided for the non-VCS sources, and the VCS source correctly uses `SKIP`. There are no embedded commands, no obfuscation, no unexpected network requests, and no indicators of supply-chain compromise. The file follows normal packaging conventions.
</details>
<evidence></evidence>
<summary>Standard .SRCINFO metadata; no security concerns.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, PKGBUILD, airshipper.desktop, airshipper.install...
[2/6] Reviewing PKGBUILD, airshipper.desktop, airshipper.install...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO metadata; no security concerns.
LLM auditresponse for airshipper.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file (`.desktop`). It defines metadata for the application launcher, such as the name, comment, categories, and the executable command (`airshipper`). There are no embedded commands, network requests, obfuscated code, or unusual operations. The file follows the freedesktop.org specification and is typical for packaging GUI applications. No security issues are present.
</details>
<evidence></evidence>
<summary>Standard desktop entry, no security concerns.</summary>
</security_assessment>

[2/6] Reviewing PKGBUILD, airshipper.desktop, airshipper.install, veloren.png...
[3/6] Reviewing PKGBUILD, airshipper.install, veloren.png...
+ Reviewed airshipper.desktop. Status: SAFE -- Standard desktop entry, no security concerns.
[4/6] Reviewing PKGBUILD, airshipper.install...
! Reviewed veloren.png. Status: SKIPPED -- Skipping binary file: veloren.png
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging for a VCS (git) package. The source fetches the code from the project's official upstream repository (`https://gitlab.com/veloren/airshipper.git`). The `prepare()` function disables the `GIT_LFS_SKIP_SMUDGE` flag and performs Git LFS operations (install, fetch, checkout) on the same upstream repository — this is expected behavior for a project that uses Git LFS for assets. The build uses `cargo build` and installs the binary, icon, and desktop file to standard locations. No suspicious network requests, data exfiltration, obfuscated code, or unexpected system modifications are present. All non-VCS source files have SHA-512 checksums verified. The only checksum set to `SKIP` is for the VCS source, which is standard practice for `-git` packages and not a security concern.
</details>
<evidence></evidence>
<summary>Clean standard AUR git package, no malicious indicators.</summary>
</security_assessment>

[5/6] Reviewing airshipper.install...
+ Reviewed PKGBUILD. Status: SAFE -- Clean standard AUR git package, no malicious indicators.
LLM auditresponse for airshipper.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard Arch Linux package install script that sets a POSIX capability (`cap_net_raw`) on the airshipper binary using `setcap`. This capability is required for the application to perform network operations like ping (as stated in the comment). No malicious behavior is present: no data exfiltration, no network connections, no execution of untrusted code, and no obfuscation. The operation is confined to the package's own binary and is a well-documented requirement for applications that need raw network access.
</details>
<evidence></evidence>
<summary>Legitimate capability setting for network functionality.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed airshipper.install. Status: SAFE -- Legitimate capability setting for network functionality.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: veloren.png)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 14,770
  Completion Tokens: 2,226
  Total Tokens: 16,996
  Total Cost: $0.001730
  Execution Time: 17.57 seconds

Final Status: SAFE


No issues found.


Audit Skips:

veloren.png: [SKIPPED] Skipping binary file: veloren.png
