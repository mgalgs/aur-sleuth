---
package: claude-desktop-extra
pkgver: 6.28899.6
pkgrel: 4
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 20650
completion_tokens: 2648
total_tokens: 23298
cost: 0.00233514
execution_time: 12.54
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-25T20:05:30Z
file_verdicts:
  - file: claude-desktop-extra.install
    status: safe
    summary: Legitimate AUR install hook with no malicious behavior.
  - file: .SRCINFO
    status: safe
    summary: Clean metadata; no malicious code or red flags found.
  - file: PKGBUILD
    status: safe
    summary: Clean PKGBUILD with pinned checksums, no malicious behavior found.
---

Materializing claude-desktop-extra from local mirror...
Materialized claude-desktop-extra
Analyzing claude-desktop-extra AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global/top-level scope contains only variable assignments (strings, arrays like `depends`, `optdepends`, `source_*`, `sha256sums_*`, `arch`, etc.) and a `package()` function definition. There are no command substitutions (`$()` or backtick expressions), no `eval`, no `curl`/`wget` invocations, and no code that would execute a network request or spawn a process during sourcing. The variable values that reference `${pkgver}` and `${pkgrel}` perform simple, safe parameter expansion against already-defined scalar variables.

The potentially sensitive operations (SUID chmod, file installation, etc.) reside inside the `package()` function, which is not executed by `makepkg --printsrcinfo`. Therefore, running this command poses no risk of executing malicious code.
</details>
<evidence></evidence>
<summary>No dangerous top-level code found.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No dangerous top-level code found.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, PKGBUILD...
[0/3] Reviewing .SRCINFO, PKGBUILD, claude-desktop-extra.install...
LLM auditresponse for claude-desktop-extra.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard pacman install hook that mirrors the official Claude Desktop .deb post-installation steps. It performs only expected packaging operations: setting SUID permissions on the Chromium sandbox binary, installing an AppArmor profile (standard for Chromium-based apps on modern distributions), and refreshing desktop/icon caches. Non-functional informational notes are printed about optional Cowork VM dependencies and a legacy repository rename.  

There is no obfuscation, unexpected network activity, data exfiltration, or execution of untrusted code. All file modifications are confined to paths under `/usr/lib/claude-desktop/` and `/etc/apparmor.d/`, which are within the package's own scope.
</details>
<evidence></evidence>
<summary>Legitimate AUR install hook with no malicious behavior.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed claude-desktop-extra.install. Status: SAFE -- Legitimate AUR install hook with no malicious behavior.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a package metadata descriptor for the AUR package `claude-desktop-extra`. It contains only declarative fields: package name, version, dependencies, source URLs, and optional dependencies. The sources are tarballs hosted on the official GitHub releases page of the project (`https://github.com/patrickjaja/claude-desktop-extra/releases/...`), and each source has a hardcoded SHA-256 checksum, providing integrity verification. There is no executable code, obfuscation, or suspicious network activity in this file. The optional dependencies (e.g., qemu, virtiofsd, ydotool) are reasonable for the application's stated features. The file does not contain any malicious or supply-chain attack indicators.
</details>
<evidence></evidence>
<summary>Clean metadata; no malicious code or red flags found.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Clean metadata; no malicious code or red flags found.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a well-structured, standard AUR package for distributing a modified version of Claude Desktop. The source tarball is fetched from the maintainer's own GitHub releases with pinned SHA256 checksums (not SKIP) for both architectures — this is a strong integrity guarantee. The `package()` function performs only routine file operations: copying files into `/usr/lib/claude-desktop`, setting SUID on `chrome-sandbox` (expected for Electron/Chromium sandboxing), writing a small metadata JSON file, and installing a launcher script, desktop entry, icons, MIME types, polkit policies, and license. All file operations are confined to standard system directories (`/usr/lib`, `/usr/share`, `/usr/bin`). There is no obfuscated code, no execution of fetched scripts, no network calls during build/package, no exfiltration of local data, and no tampering with system files outside the package scope. Input validation on `pkgver`/`pkgrel` format is used before writing the release stamp, and several presence checks guard against a broken tarball. The PKGBUILD itself contains no malicious behavior — it is a conventional repackaging with extra features, not a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>Clean PKGBUILD with pinned checksums, no malicious behavior found.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Clean PKGBUILD with pinned checksums, no malicious behavior found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 20,650
  Completion Tokens: 2,648
  Total Tokens: 23,298
  Total Cost: $0.002335
  Execution Time: 12.54 seconds

Final Status: SAFE


No issues found.
