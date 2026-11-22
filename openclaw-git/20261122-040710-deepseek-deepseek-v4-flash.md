---
package: openclaw-git
pkgver: 2026.9.6.r100853.gd9bc2066b623
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 52228
completion_tokens: 5457
total_tokens: 57685
cost: 0.00568278
execution_time: 33.7
files_reviewed: 10
files_skipped: 1
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T04:07:09Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata; no malicious content detected.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore; no malicious content.
  - file: README.md
    status: safe
    summary: Documentation file, no executable or malicious content.
  - file: openclaw-agent-bwrap
    status: safe
    summary: Legitimate bubblewrap sandbox wrapper; no malicious content.
  - file: PKGBUILD
    status: safe
    summary: No malicious code; standard packaging.
  - file: openclaw-commit-382fe80
    status: skipped
    summary: "Skipping binary file: openclaw-commit-382fe80"
  - file: openclaw-bwrap-install-as-systemd-user-service
    status: safe
    summary: Standard systemd user service installer, no malicious content.
  - file: openclaw-bwrap
    status: safe
    summary: Benign bubblewrap wrapper for sandboxing openclaw.
  - file: openclaw.install
    status: safe
    summary: Informational install script with no malicious operations.
  - file: openclaw-patch.sh
    status: safe
    summary: Standard build patch script, no malicious behavior.
  - file: openclaw-restart.hook
    status: safe
    summary: Standard hook to restart user services after upgrade.
---

Materializing openclaw-git from local mirror...
Materialized openclaw-git
Analyzing openclaw-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable definitions (pkgname, pkgver, pkgrel, arch, depends, source, sha256sums, etc.) and function definitions (pkgver, prepare, build, package). No command substitutions, backtick expressions, or other code execution constructs are present in the global/top-level scope that would execute when sourcing the file. Since `makepkg --printsrcinfo` only sources the PKGBUILD and does not invoke any functions, there is no risk of malicious code execution at this step. All potentially concerning operations reside within the function bodies (prepare/build/package), which are out of scope for this narrow gate.
</details>
<evidence></evidence>
<summary>No global-scope code execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global-scope code execution risk.
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .gitignore...
[0/11] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard AUR metadata file defining package name, version, dependencies, sources, and checksums. The git source uses `SKIP` for checksums, which is normal for VCS packages. All other sources have explicit sha256 hashes. There are no executable scripts, obfuscated content, or unexpected network destinations. The file does nothing more than describe the package for the AUR build system.
</details>
<evidence></evidence>
<summary>Standard AUR metadata; no malicious content detected.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .gitignore, PKGBUILD, README.md...
[1/11] Reviewing .gitignore, PKGBUILD, README.md...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata; no malicious content detected.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file contains standard patterns to exclude build artifacts (`src/`, `pkg/`, `openclaw/`, `fs-safe/`) and the generated package tarballs (`openclaw-git-*.pkg.tar*`) from version control. No commands, network requests, obfuscated code, or system modifications are present. This is a routine file with no security implications.
</details>
<evidence></evidence>
<summary>Standard .gitignore; no malicious content.</summary>
</security_assessment>

[1/11] Reviewing .gitignore, PKGBUILD, README.md, openclaw-agent-bwrap...
[2/11] Reviewing PKGBUILD, README.md, openclaw-agent-bwrap...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore; no malicious content.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a documentation file (README.md) that describes the OpenClaw Arch Linux packaging, patching process, and experimental bubblewrap sandboxing wrapper. It contains no executable code, no network requests, no obfuscation, and no system modifications. It only explains the purpose and usage of the package and its helper scripts. There is no evidence of malicious or dangerous behavior.
</details>
<evidence></evidence>
<summary>Documentation file, no executable or malicious content.</summary>
</security_assessment>

[3/11] Reviewing PKGBUILD, openclaw-agent-bwrap...
+ Reviewed README.md. Status: SAFE -- Documentation file, no executable or malicious content.
[3/11] Reviewing PKGBUILD, openclaw-agent-bwrap, openclaw-bwrap...
LLM auditresponse for openclaw-agent-bwrap:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a legitimate bubblewrap sandbox wrapper for the `openclaw` agent. It isolates the application by unsharing namespaces, mounting the host root read-only, and overlaying writable directories for the application&#39;s own configuration and data. The use of `OPENCLAW_AGENT_BWRAP_EXTRA_ARGS` is a deliberate flexibility mechanism, not an injection vector, and the final `exec` invokes the package&#39;s own binary with user-provided arguments. There is no evidence of data exfiltration, unauthorized downloads, obfuscated code, or any other supply-chain attack indicators. Standard packaging hygiene is maintained.
</details>
<evidence></evidence>
<summary>Legitimate bubblewrap sandbox wrapper; no malicious content.</summary>
</security_assessment>

[4/11] Reviewing PKGBUILD, openclaw-bwrap...
+ Reviewed openclaw-agent-bwrap. Status: SAFE -- Legitimate bubblewrap sandbox wrapper; no malicious content.
[4/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a well-structured package for building the OpenClaw personal AI assistant from the official GitHub repository. All source files are either fetched via `git+https` (with `SKIP` checksum, standard for VCS), or are local files with pinned SHA-256 checksums. The `prepare()` and `build()` functions run the project's own build scripts (`bun install`, `node scripts/…`), which is normal for a Node.js-based package. The `package()` function contains aggressive `node_modules` pruning and linking logic to reduce package size and resolve workspace dependencies—this is legitimate packaging optimization, not malicious behavior. The only conditional execution is a revert of a specific commit when the user explicitly sets the environment variable `OPENCLAW_REVERT_382fe80`; the patch file is checksummed and the action is opt-in. There are no network requests to untrusted hosts, no obfuscated code, no data exfiltration, and no system tampering beyond the package's own installation paths. The file is safe.
</details>
<evidence>
</evidence>
<summary>No malicious code; standard packaging.</summary>
</security_assessment>

[4/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service, openclaw-commit-382fe80...
[5/11] Reviewing openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service, openclaw-commit-382fe80...
+ Reviewed PKGBUILD. Status: SAFE -- No malicious code; standard packaging.
[5/11] Reviewing openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service, openclaw-commit-382fe80, openclaw-patch.sh...
[6/11] Reviewing openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service, openclaw-patch.sh...
! Reviewed openclaw-commit-382fe80. Status: SKIPPED -- Skipping binary file: openclaw-commit-382fe80
LLM auditresponse for openclaw-bwrap-install-as-systemd-user-service:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward helper that installs or removes a systemd user service for the OpenClaw gateway. It only writes a unit file to `$HOME/.config/systemd/user/`, runs `systemctl --user` commands, and parses command-line arguments. There is no network access, no obfuscated code, no suspicious file operations outside the user's designated systemd directory, and no execution of untrusted content. The script follows normal packaging practices for user services and contains no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard systemd user service installer, no malicious content.</summary>
</security_assessment>

[7/11] Reviewing openclaw-bwrap, openclaw-patch.sh...
+ Reviewed openclaw-bwrap-install-as-systemd-user-service. Status: SAFE -- Standard systemd user service installer, no malicious content.
[7/11] Reviewing openclaw-bwrap, openclaw-patch.sh, openclaw-restart.hook...
LLM auditresponse for openclaw-bwrap:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `openclaw-bwrap` is a bubblewrap wrapper script for the openclaw application. It creates a sandbox with shared networking, read-only host root, and writable bind mounts for configuration and data directories under `$HOME`. The script accepts an optional `--exec` argument to specify an alternative binary and respects an `OPENCLAW_BWRAP_EXTRA_ARGS` environment variable for additional bubblewrap flags. No malicious behavior is present: there are no network requests, no obfuscated code, no attempts to exfiltrate data, and no installation of backdoors. The sandboxing setup is standard for isolating an application, and the script follows typical AUR helper patterns. All modifications are confined to the user's home directory and the sandbox environment. The use of environment variables for extra arguments is a design choice for flexibility, not an attack vector, as it relies on user-controlled environment. Overall, the file is safe and does not contain any injected malicious code.
</details>
<evidence></evidence>
<summary>Benign bubblewrap wrapper for sandboxing openclaw.</summary>
</security_assessment>

[7/11] Reviewing openclaw-bwrap, openclaw-patch.sh, openclaw-restart.hook, openclaw.install...
[8/11] Reviewing openclaw-patch.sh, openclaw-restart.hook, openclaw.install...
+ Reviewed openclaw-bwrap. Status: SAFE -- Benign bubblewrap wrapper for sandboxing openclaw.
LLM auditresponse for openclaw.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `openclaw.install` contains only a post-installation message displayed to the user. It uses `cat` with a heredoc to print a security warning, usage instructions, and references to documentation. There are no network requests, file modifications, code execution, or any operations beyond echoing text. The `file://` URIs are local paths meant for user reference, not active downloads or remote access. The behavior is typical for informational install scripts and presents no supply-chain or security risk.
</details>
<evidence></evidence>
<summary>Informational install script with no malicious operations.</summary>
</security_assessment>

[9/11] Reviewing openclaw-patch.sh, openclaw-restart.hook...
+ Reviewed openclaw.install. Status: SAFE -- Informational install script with no malicious operations.
LLM auditresponse for openclaw-patch.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a build-time patch script for the OpenClaw Arch package. It applies idempotent modifications to the source tree to ensure compatibility with Bun and Arch Linux. All operations are confined to the cloned repository and standard npm dependency installation. There are no signs of malicious behavior such as data exfiltration, unauthorized network requests, or code injection from untrusted sources. The modifications to plugin discovery and template loading are part of the application's intended functionality. The script follows standard AUR packaging practices for adapting upstream projects.
</details>
<evidence></evidence>
<summary>Standard build patch script, no malicious behavior.</summary>
</security_assessment>

[10/11] Reviewing openclaw-restart.hook...
+ Reviewed openclaw-patch.sh. Status: SAFE -- Standard build patch script, no malicious behavior.
LLM auditresponse for openclaw-restart.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard pacman hook (`.hook` file) that restarts user systemd services for `openclaw-gateway.service` and `openclaw-node.service` after an install or upgrade of files in `/usr/lib/openclaw/`. The hook iterates over logged-in users via `loginctl`, then attempts to restart the services using either `runuser` (with proper `XDG_RUNTIME_DIR`) or `systemctl -M`. Stderr is silenced and failures are ignored with `|| true`. There is no network access, no downloading of code, no obfuscation, no file exfiltration, and no modification of files outside the package&apos;s own services. The commands only affect the package&apos;s declared services under the user&apos;s systemd instance—this is normal and expected behavior for a package managing per-user daemons.
</details>
<evidence></evidence>
<summary>Standard hook to restart user services after upgrade.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed openclaw-restart.hook. Status: SAFE -- Standard hook to restart user services after upgrade.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: openclaw-commit-382fe80)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 52,228
  Completion Tokens: 5,457
  Total Tokens: 57,685
  Total Cost: $0.005683
  Execution Time: 33.70 seconds

Final Status: SAFE


No issues found.


Audit Skips:

openclaw-commit-382fe80: [SKIPPED] Skipping binary file: openclaw-commit-382fe80
