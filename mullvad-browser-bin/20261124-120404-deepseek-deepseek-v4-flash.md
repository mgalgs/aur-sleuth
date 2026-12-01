---
package: mullvad-browser-bin
pkgver: 16.0.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 54092
completion_tokens: 2844
total_tokens: 56936
cost: 0.00538020
execution_time: 26.08
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-24T12:04:04Z
file_verdicts:
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no malicious indicators.
  - file: .hooks
    status: safe
    summary: Standard changelog extraction helper, no malicious behavior.
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata only; no malicious content detected.
  - file: mullvad-browser.desktop
    status: safe
    summary: Standard .desktop file; no malicious content.
  - file: mullvad-browser.sh
    status: safe
    summary: Clean launcher wrapper; no malicious content.
  - file: mullvad-browser.changelog
    status: safe
    summary: Changelog file with no executable or suspicious content.
---

Materializing mullvad-browser-bin from local mirror...
Materialized mullvad-browser-bin
Analyzing mullvad-browser-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's top-level scope contains only variable definitions (pkgname, pkgver, source, sha256sums, validpgpkeys, etc.) and the definition of the `package()` function. No command substitutions, subprocess calls, `eval`, or network operations are present in the global scope. `makepkg --printsrcinfo` sources the PKGBUILD but does not execute any of the function bodies (`package()`, `prepare()`, `build()`, `pkgver()`). Therefore, running this command poses no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>Sourcing top-level scope is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Sourcing top-level scope is safe.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://dist.torproject.org/mullvadbrowser/16.0.3/mullvad-browser-linux-x86_64-16.0.3.tar.xz.asc
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, PKGBUILD...
[0/6] Reviewing .SRCINFO, PKGBUILD, .hooks...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a binary browser package. Sources are fetched from the official Tor Project mirror (dist.torproject.org) with a pinned SHA‑256 checksum for the main archive and a PGP signing key verification. The `.asc` file has `SKIP` as its checksum, which is normal for detached signature files and is not a red flag. The helper scripts (`mullvad-browser.sh` and `mullvad-browser.desktop`) also have pinned checksums.

The build/package functions contain only routine operations: extracting the archive, adjusting permissions, installing files into `$pkgdir`, creating configuration files (`distribution.ini`, `vendor.js`), and setting up icons, desktop file, and search provider. There are no instances of network requests during build, no execution of externally fetched code, no obfuscation, and no attempts to exfiltrate or modify system files outside the package’s own directory. All commands (`install`, `cp`, `chmod`, `find`, `sed`, `ln`) are standard for packaging.

No evidence of supply‑chain attack or malicious behavior was found.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[0/6] Reviewing .SRCINFO, PKGBUILD, .hooks, mullvad-browser.changelog...
[1/6] Reviewing .SRCINFO, .hooks, mullvad-browser.changelog...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no malicious indicators.
LLM auditresponse for .hooks:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a simple helper to extract a changelog from the upstream tarball. It sources the PKGBUILD to get the version, then extracts a specific file from the archive using `tar`. No network requests, no obfuscated code, no system modifications beyond the package's own working directory. This is a standard packaging convenience script.
</details>
<evidence></evidence>
<summary>Standard changelog extraction helper, no malicious behavior.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, .hooks, mullvad-browser.changelog, mullvad-browser.desktop...
[2/6] Reviewing .SRCINFO, mullvad-browser.changelog, mullvad-browser.desktop...
+ Reviewed .hooks. Status: SAFE -- Standard changelog extraction helper, no malicious behavior.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This .SRCINFO file is purely declarative metadata for the AUR package. It defines package name, version, dependencies, source URLs, and checksums. All sources point to the official Tor Project distribution server (dist.torproject.org), which is the expected upstream for Mullvad Browser. There are no executable commands, no obfuscated code, no suspicious network requests, and no deviations from standard AUR packaging practices. The SHA256 checksums are present and the only SKIP is on the detached signature file, which is normal. Nothing in this file suggests a supply-chain attack or malicious behavior.
</details>
<evidence></evidence>
<summary>Declarative metadata only; no malicious content detected.</summary>
</security_assessment>

[3/6] Reviewing mullvad-browser.changelog, mullvad-browser.desktop...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata only; no malicious content detected.
[3/6] Reviewing mullvad-browser.changelog, mullvad-browser.desktop, mullvad-browser.sh...
LLM auditresponse for mullvad-browser.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard freedesktop.org `.desktop` file for the Mullvad Browser package. It defines menu entries, supported MIME types, localized names/keywords, and desktop actions (new window, private window, profile manager). All `Exec` lines invoke the `mullvad-browser` binary with standard flags (`%u`, `--new-window`, `--private-window`, `--ProfileManager`). No obfuscation, network requests, suspicious commands, or non-standard operations are present. The file is a packaging artifact with no evidence of malicious intent.
</details>
<evidence></evidence>
<summary>Standard .desktop file; no malicious content.</summary>
</security_assessment>

[4/6] Reviewing mullvad-browser.changelog, mullvad-browser.sh...
+ Reviewed mullvad-browser.desktop. Status: SAFE -- Standard .desktop file; no malicious content.
LLM auditresponse for mullvad-browser.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard launcher wrapper for Mullvad Browser. It reads optional user flags from a config file, sets environment variables for custom fonts and to disable NVIDIA shader cache, and then executes the main browser binary. There are no network requests, obfuscated commands, unexpected system modifications, or any behavior deviating from normal packaging practices. The script is clean and contains no supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Clean launcher wrapper; no malicious content.</summary>
</security_assessment>

[5/6] Reviewing mullvad-browser.changelog...
+ Reviewed mullvad-browser.sh. Status: SAFE -- Clean launcher wrapper; no malicious content.
LLM auditresponse for mullvad-browser.changelog:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `mullvad-browser.changelog` is a standard changelog documenting version history, bug fixes, and upstream updates for the Mullvad Browser. It contains no executable code, no suspicious network requests, no obfuscated commands, and no system-modifying instructions. The content is purely human-readable text describing software changes. No patterns matching `curl`, `wget`, `eval`, `base64`, `exec`, or other dangerous commands were found in the file. The truncated sections continue the same changelog format. There is no evidence of malicious or supply-chain attack behavior.</details>
<evidence></evidence>
<summary>Changelog file with no executable or suspicious content.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed mullvad-browser.changelog. Status: SAFE -- Changelog file with no executable or suspicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 54,092
  Completion Tokens: 2,844
  Total Tokens: 56,936
  Total Cost: $0.005380
  Execution Time: 26.08 seconds

Final Status: SAFE


No issues found.
