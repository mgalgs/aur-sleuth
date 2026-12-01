---
package: openclaw-git
pkgver: 2026.9.6.r100853.gd9bc2066b623
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 52228
completion_tokens: 7016
total_tokens: 59244
cost: 0.00596340
execution_time: 36.2
files_reviewed: 10
files_skipped: 1
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-22T08:09:21Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata file, no security issues.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file, no security concerns.
  - file: README.md
    status: safe
    summary: Documentation only; no malicious content.
  - file: openclaw-agent-bwrap
    status: safe
    summary: Standard bwrap sandbox wrapper for OpenClaw agent.
  - file: openclaw-bwrap-install-as-systemd-user-service
    status: safe
    summary: Standard systemd user service helper, no malicious behavior.
  - file: openclaw-commit-382fe80
    status: skipped
    summary: "Skipping binary file: openclaw-commit-382fe80"
  - file: PKGBUILD
    status: safe
    summary: Complex but legitimate packaging, no injected malice.
  - file: openclaw-bwrap
    status: safe
    summary: Legitimate sandbox wrapper; no malicious content.
  - file: openclaw-restart.hook
    status: safe
    summary: Standard pacman hook for restarting user services after upgrades.
  - file: openclaw.install
    status: safe
    summary: Informational post-install message, no malicious content.
  - file: openclaw-patch.sh
    status: safe
    summary: Build preparation script, no malicious content.
---

Materializing openclaw-git from local mirror...
Materialized openclaw-git
Analyzing openclaw-git AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable definitions (pkgname, pkgver, pkgrel, pkgdesc, arch, url, license, depends, makedepends, optdepends, provides, conflicts, source, sha256sums, options). No command substitutions, backtick executions, or other executable code is present in the global scope. All dangerous operations (network fetches, file manipulations, etc.) are confined to the `pkgver()`, `prepare()`, `build()`, and `package()` functions, which are **not executed** during `makepkg --printsrcinfo`. Therefore, sourcing this file to print metadata is safe.
</details>
<evidence></evidence>
<summary>No malicious code at global scope; safe to source.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code at global scope; safe to source.
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .gitignore...
[0/11] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a metadata file (`.SRCINFO`) describing the `openclaw-git` package. It contains standard fields such as package name, version, dependencies, sources, and checksums. The sources are from the project's official GitHub repository, which is expected. One checksum is `SKIP` for the VCS source (`git+https://...`), which is normal and required for VCS packages. No executable code, obfuscation, suspicious network requests, or any commands are present. All other checksums are valid SHA-256 hashes. There are no signs of supply-chain attack or malicious intent.
</details>
<evidence></evidence>
<summary>Declarative metadata file, no security issues.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .gitignore, PKGBUILD, README.md...
[1/11] Reviewing .gitignore, PKGBUILD, README.md...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata file, no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.gitignore` file for an AUR package. It lists patterns like `openclaw/`, `fs-safe/`, `src/`, `pkg/`, and `openclaw-git-*.pkg.tar*` which are typical build artifacts and working directories that should not be tracked by git. There is no executable code, no network requests, no obfuscation, and no deviation from normal packaging practices. No security issues detected.
</details>
<evidence></evidence>
<summary>Standard .gitignore file, no security concerns.</summary>
</security_assessment>

[1/11] Reviewing .gitignore, PKGBUILD, README.md, openclaw-agent-bwrap...
[2/11] Reviewing PKGBUILD, README.md, openclaw-agent-bwrap...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file, no security concerns.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard README.md document describing the OpenClaw Arch Linux packaging. It contains only markdown text with warnings, usage examples, and explanations of patches applied to the upstream source. There are no executable instructions, no obfuscated or encoded commands, no network requests, no file operations, and no system modifications. The content is purely informational and does not present any supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Documentation only; no malicious content.</summary>
</security_assessment>

[2/11] Reviewing PKGBUILD, README.md, openclaw-agent-bwrap, openclaw-bwrap...
[3/11] Reviewing PKGBUILD, openclaw-agent-bwrap, openclaw-bwrap...
+ Reviewed README.md. Status: SAFE -- Documentation only; no malicious content.
LLM auditresponse for openclaw-agent-bwrap:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a wrapper script that uses Bubblewrap (bwrap) to create a sandboxed environment for the OpenClaw agent. It performs standard filesystem isolation operations: unsharing namespaces, mounting the host root read-only, creating a writable tmpfs on /tmp, and binding specific configuration directories. There are no network requests, no obfuscated or encoded commands, no downloads of external code, and no operations that manipulate data outside the application&#x27;s own scope. The script follows a conventional pattern for running a program under bwrap. The optional Wayland support is commented out, and the environment variable `OPENCLAW_AGENT_BWRAP_EXTRA_ARGS` allows additional bwrap arguments, which is a standard flexibility mechanism. No malicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard bwrap sandbox wrapper for OpenClaw agent.</summary>
</security_assessment>

[3/11] Reviewing PKGBUILD, openclaw-agent-bwrap, openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service...
[4/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-bwrap-install-as-systemd-user-service...
+ Reviewed openclaw-agent-bwrap. Status: SAFE -- Standard bwrap sandbox wrapper for OpenClaw agent.
LLM auditresponse for openclaw-bwrap-install-as-systemd-user-service:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a standard helper for installing a systemd user service for the OpenClaw application. It creates a unit file in `~/.config/systemd/user/` and manages the service via `systemctl --user`. The script does not perform any network requests, download or execute external code, or use obfuscated commands. It relies on user-supplied arguments for the profile name and binary path; while there is no input sanitization, this is typical for user-facing helper scripts and does not constitute a supply-chain attack. The removal routine also follows expected patterns. No genuinely malicious behavior is present.
</details>
<evidence></evidence>
<summary>Standard systemd user service helper, no malicious behavior.</summary>
</security_assessment>

[5/11] Reviewing PKGBUILD, openclaw-bwrap...
+ Reviewed openclaw-bwrap-install-as-systemd-user-service. Status: SAFE -- Standard systemd user service helper, no malicious behavior.
[5/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-commit-382fe80...
[5/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-commit-382fe80, openclaw-patch.sh...
[6/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-patch.sh...
! Reviewed openclaw-commit-382fe80. Status: SKIPPED -- Skipping binary file: openclaw-commit-382fe80
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD for the openclaw-git AUR package is a thorough, well-documented build script for a Node.js-based personal AI assistant. The file performs standard AUR packaging operations: cloning the upstream git repository, verifying Node.js version constraints, running `bun install`, building with upstream build scripts (tsdown/rolldown), and then aggressively pruning `node_modules` and build artifacts to minimize package size. There are no unusual network requests, no obfuscated code, no exfiltration attempts, and no commands that download and execute code from untrusted sources. The optional reversion of commit `382fe80` (guarded by an environment variable) uses a checksum-verified patch file and is a maintainer choice, not a supply-chain attack. All node scripts run are from the upstream source tree. The file is consistent with legitimate packaging practices.
</details>
<evidence></evidence>
<summary>Complex but legitimate packaging, no injected malice.</summary>
</security_assessment>

[6/11] Reviewing PKGBUILD, openclaw-bwrap, openclaw-patch.sh, openclaw-restart.hook...
[7/11] Reviewing openclaw-bwrap, openclaw-patch.sh, openclaw-restart.hook...
+ Reviewed PKGBUILD. Status: SAFE -- Complex but legitimate packaging, no injected malice.
LLM auditresponse for openclaw-bwrap:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a bubblewrap sandbox launcher for the `openclaw` application. It creates the necessary directories in the user's home, constructs sandbox arguments that provide strong filesystem isolation (read-only bind of `/`, writable tmpfs for `/tmp`, and restricted mounts for `/dev`, `/sys`, `/proc`), and then executes the `openclaw` binary inside the sandbox. The script also supports overriding the binary path via `--exec` and adding extra bwrap arguments via the `OPENCLAW_BWRAP_EXTRA_ARGS` environment variable.

There is no obfuscated code, no network downloads, no file exfiltration, and no execution of untrusted content. All operations are confined to the application's own expected state directories (`~/.openclaw`, `~/.config/openclaw`). The use of bubblewrap for sandboxing is a security best practice, not a threat. The script is consistent with standard AUR packaging conventions for a helper utility and does not contain any injected malicious behavior.
</details>
<evidence></evidence>
<summary>Legitimate sandbox wrapper; no malicious content.</summary>
</security_assessment>

[8/11] Reviewing openclaw-patch.sh, openclaw-restart.hook...
+ Reviewed openclaw-bwrap. Status: SAFE -- Legitimate sandbox wrapper; no malicious content.
[8/11] Reviewing openclaw-patch.sh, openclaw-restart.hook, openclaw.install...
LLM auditresponse for openclaw-restart.hook:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard pacman hook that restarts user-scope systemd services (`openclaw-gateway.service` and `openclaw-node.service`) for all currently logged-in users after an install or upgrade of files under `/usr/lib/openclaw/`. The logic iterates over users reported by `loginctl`, retrieves their UID, and attempts to restart the services using either `runuser` or `systemctl --user -M`. This is a routine and expected packaging practice for software that runs per-user daemons – it ensures the services pick up updated library code. There is no network access, obfuscation, backdoor, exfiltration, or any behavior beyond legitimate post-install service management.
</details>
<evidence></evidence>
<summary>Standard pacman hook for restarting user services after upgrades.</summary>
</security_assessment>

[9/11] Reviewing openclaw-patch.sh, openclaw.install...
+ Reviewed openclaw-restart.hook. Status: SAFE -- Standard pacman hook for restarting user services after upgrades.
LLM auditresponse for openclaw.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `openclaw.install` contains only a post_install and post_upgrade hook that prints a security warning and usage notes to the user via a heredoc. There are no network requests, file operations, code execution beyond `cat`, or any other dangerous activities. The text is informational, warning about risks of the AI software and advising on sandboxing and plugin management. This is standard packaging practice for displaying post-install messages.
</details>
<evidence></evidence>
<summary>Informational post-install message, no malicious content.</summary>
</security_assessment>

[10/11] Reviewing openclaw-patch.sh...
+ Reviewed openclaw.install. Status: SAFE -- Informational post-install message, no malicious content.
LLM auditresponse for openclaw-patch.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a build preparation helper for the OpenClaw AUR package. It performs standard operations: resetting the source tree to pristine state, configuring Bun's package manager (creating bunfig.toml, modifying package.json for hoisting, workspaces, and trusted dependencies), running `bun install`, and patching a few source files to ensure compatibility with Arch Linux and the Bun runtime. All file modifications are confined to the project's source tree and its `node_modules`. There is no evidence of obfuscated code, data exfiltration, unexpected network requests (beyond `bun install` fetching from npm, which is expected for a JavaScript project), or any other malicious behavior. The script is consistent with typical AUR packaging practices for a complex JavaScript project.
</details>
<evidence>
</evidence>
<summary>Build preparation script, no malicious content.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed openclaw-patch.sh. Status: SAFE -- Build preparation script, no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
(Skipped 1 file: openclaw-commit-382fe80)

API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 52,228
  Completion Tokens: 7,016
  Total Tokens: 59,244
  Total Cost: $0.005963
  Execution Time: 36.20 seconds

Final Status: SAFE


No issues found.


Audit Skips:

openclaw-commit-382fe80: [SKIPPED] Skipping binary file: openclaw-commit-382fe80
