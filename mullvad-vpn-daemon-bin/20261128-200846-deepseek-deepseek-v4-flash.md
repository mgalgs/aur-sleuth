---
package: mullvad-vpn-daemon-bin
pkgbase: mullvad-vpn-bin
pkgver: 2026.6
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 23340
completion_tokens: 3259
total_tokens: 26599
cost: 0.00268722
execution_time: 27.49
files_reviewed: 8
files_skipped: 1
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 2
injection_attempts: 0
date: 2026-11-28T20:08:45Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore for AUR repository.
  - file: .nvchecker.toml
    status: safe
    summary: Standard nvchecker config, no security concerns.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no security concerns.
  - file: keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc
    status: skipped
    summary: "Skipping binary file: A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc"
  - file: LICENSE
    status: safe
    summary: Plain license text, no malicious content.
  - file: mullvad-vpn.install
    status: safe
    summary: Standard packaging script, no malicious behavior found.
  - file: mullvad-vpn-daemon.install
    status: safe
    summary: Standard install script, no signs of malicious code.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD for Mullvad VPN binary package.
  - file: mullvad-vpn.sh
    status: safe
    summary: Simple launcher script, no issues.
---

mullvad-vpn-daemon-bin is built from mullvad-vpn-bin
Materializing mullvad-vpn-daemon-bin from local mirror...
Materialized mullvad-vpn-daemon-bin
Analyzing mullvad-vpn-daemon-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only global variable declarations and function definitions. There are no top-level command substitutions, backtick executions, or any other code that would execute during `makepkg --printsrcinfo`. The `prepare()`, `package_mullvad-vpn-bin()`, and `package_mullvad-vpn-daemon-bin()` functions are defined but not invoked; they are only called during later build/package steps. Sourcing this file for metadata extraction poses no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No dangerous top-level code; sourcing is safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code; sourcing is safe.
Note: 2 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://github.com/mullvad/mullvadvpn-app/releases/download/2026.6/MullvadVPN-2026.6_amd64.deb.asc, https://github.com/mullvad/mullvadvpn-app/releases/download/2026.6/MullvadVPN-2026.6_arm64.deb.asc
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, .gitignore...
[0/9] Reviewing .SRCINFO, .gitignore, .nvchecker.toml...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file used in an AUR package git repository. It ignores all files by default and then selectively un-ignores specific files that are part of the package (PKGBUILD, .SRCINFO, license, installation scripts, PGP keys, etc.). There is no code execution, no network requests, no data exfiltration, and no hidden commands. The file is purely declarative and serves the legitimate purpose of version control hygiene.
</details>
<evidence>
</evidence>
<summary>Standard .gitignore for AUR repository.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, .gitignore, .nvchecker.toml, LICENSE...
[1/9] Reviewing .SRCINFO, .nvchecker.toml, LICENSE...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore for AUR repository.
LLM auditresponse for .nvchecker.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard configuration for nvchecker, a tool used to automatically check for new upstream releases. It specifies the GitHub repository `mullvad/mullvadvpn-app` and filters out pre-release versions (alpha, beta, rc). The file contains no executable code, no network requests of its own, and no obfuscation. It is a passive configuration file and does not introduce any supply-chain risk.
</details>
<evidence></evidence>
<summary>Standard nvchecker config, no security concerns.</summary>
</security_assessment>

[1/9] Reviewing .SRCINFO, .nvchecker.toml, LICENSE, PKGBUILD...
[2/9] Reviewing .SRCINFO, LICENSE, PKGBUILD...
+ Reviewed .nvchecker.toml. Status: SAFE -- Standard nvchecker config, no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .SRCINFO metadata file for an AUR package. All sources point to the official Mullvad VPN GitHub releases using HTTPS. The package provides a valid PGP key for verification, and the checksum for the .deb binary is pinned; the .asc signature file has SKIP, which is normal practice. No obfuscated code, suspicious network destinations, or unexpected commands are present. The file only declares package metadata and does not perform any operations.</details>
<evidence></evidence>
<summary>Standard AUR metadata; no security concerns.</summary>
</security_assessment>

[2/9] Reviewing .SRCINFO, LICENSE, PKGBUILD, keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc...
[3/9] Reviewing LICENSE, PKGBUILD, keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no security concerns.
[3/9] Reviewing LICENSE, PKGBUILD, keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc, mullvad-vpn-daemon.install...
[4/9] Reviewing LICENSE, PKGBUILD, mullvad-vpn-daemon.install...
! Reviewed keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc. Status: SKIPPED -- Skipping binary file: A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard permissive license text commonly found in open-source projects. It contains no code, no commands, no network requests, and no obfuscation. There is no evidence of any malicious behavior or supply-chain attack indicators.</details>
<evidence></evidence>
<summary>Plain license text, no malicious content.</summary>
</security_assessment>

[4/9] Reviewing LICENSE, PKGBUILD, mullvad-vpn-daemon.install, mullvad-vpn.install...
[5/9] Reviewing PKGBUILD, mullvad-vpn-daemon.install, mullvad-vpn.install...
+ Reviewed LICENSE. Status: SAFE -- Plain license text, no malicious content.
LLM auditresponse for mullvad-vpn.install:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Arch Linux .install file for the `mullvad-vpn` package. The `post_install()` function reloads the AppArmor profile for Mullvad VPN using `apparmor_parser` if it is present, and gracefully handles failure with an echo. The `post_remove()` function simply prints a reminder to optionally remove the user-level autostart file. No malicious code, network requests, obfuscation, or dangerous commands are present. The operations are expected and consistent with secure packaging practices.
</details>
<evidence></evidence>
<summary>Standard packaging script, no malicious behavior found.</summary>
</security_assessment>

[5/9] Reviewing PKGBUILD, mullvad-vpn-daemon.install, mullvad-vpn.install, mullvad-vpn.sh...
[6/9] Reviewing PKGBUILD, mullvad-vpn-daemon.install, mullvad-vpn.sh...
+ Reviewed mullvad-vpn.install. Status: SAFE -- Standard packaging script, no malicious behavior found.
LLM auditresponse for mullvad-vpn-daemon.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is an install script that performs standard package management operations: stopping/starting systemd services, copying logs, removing cache, setting a setuid bit on an application binary, and running the upstream `mullvad-setup` helper for firewall reset and device removal. All command destinations are local and within the package's own installation paths (`/opt/Mullvad VPN/resources/`, `/etc/mullvad-vpn/`, `/var/log/mullvad-vpn/`, etc.). There are no network requests, no encoded/obfuscated code, no attempts to access or exfiltrate system files outside the application's scope, and no execution of untrusted content. The script aligns with normal AUR packaging practices for a daemon package.
</details>
<evidence></evidence>
<summary>Standard install script, no signs of malicious code.</summary>
</security_assessment>

[7/9] Reviewing PKGBUILD, mullvad-vpn.sh...
+ Reviewed mullvad-vpn-daemon.install. Status: SAFE -- Standard install script, no signs of malicious code.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for a prebuilt binary package. It downloads the official Mullvad VPN .deb release from GitHub, verifies it via both PGP signature and SHA256 checksum, then extracts and installs the necessary files. No unusual network requests, obfuscated code, or dangerous commands are present. The use of `SKIP` for the `.asc` signature files is normal and expected. The split packaging separates the desktop app from the daemon/CLI, which is standard. There is no evidence of malicious or supply-chain attack behavior.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD for Mullvad VPN binary package.</summary>
</security_assessment>

[8/9] Reviewing mullvad-vpn.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD for Mullvad VPN binary package.
LLM auditresponse for mullvad-vpn.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a simple shell script that launches the Mullvad VPN application binary located at `/opt/Mullvad VPN/mullvad-vpn`. It contains no obfuscated code, no network requests, no file operations beyond executing the intended binary, and no deviation from standard packaging practices. The quoting of the path with a space is correct. There is no evidence of malicious or injected behavior; it is a straightforward wrapper script.
</details>
<evidence></evidence>
<summary>Simple launcher script, no issues.</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed mullvad-vpn.sh. Status: SAFE -- Simple launcher script, no issues.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 23,340
  Completion Tokens: 3,259
  Total Tokens: 26,599
  Total Cost: $0.002687
  Execution Time: 27.49 seconds

Final Status: SAFE


No issues found.


Audit Skips:

keys/pgp/A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc: [SKIPPED] Skipping binary file: A1198702FC3E0A09A9AE5B75D5A1D4F266DE8DDF.asc
