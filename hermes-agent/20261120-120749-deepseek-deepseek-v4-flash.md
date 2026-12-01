---
package: hermes-agent
pkgver: 0.23.3
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 43284
completion_tokens: 13535
total_tokens: 56819
cost: 0.00633186
execution_time: 78.63
files_reviewed: 11
files_skipped: 0
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T12:07:49Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security concerns.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file, no security issues.
  - file: REUSE.toml
    status: safe
    summary: Benign REUSE metadata file, no security concerns.
  - file: hermes_agent_env.py
    status: safe
    summary: Benign environment variable configuration script.
  - file: PKGBUILD
    status: safe
    summary: Standard AUR PKGBUILD with no malicious behavior found.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file, no security issues.
  - file: keep-venv-interpreter.patch
    status: safe
    summary: Legitimate packaging patch, no malicious behavior
  - file: requirements.md
    status: safe
    summary: Documentation file with no executable or suspicious content.
  - file: release-date-from-stamp.patch
    status: safe
    summary: Legitimate patch for dynamic release date; no security issues.
  - file: system-browser-fallback.patch
    status: safe
    summary: Legitimate patch adding system browser fallback logic.
  - file: system-tools.py
    status: safe
    summary: Legitimate build script for Hermes system tools store.
---

Materializing hermes-agent from local mirror...
Materialized hermes-agent
Analyzing hermes-agent AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD's global (top-level) scope consists entirely of declarative statements: variable and array assignments (e.g., `pkgname`, `_commit`, `source`, `sha256sums`) and function definitions (`_extract_dir()`, `_pnpm_env()`, `prepare()`, `build()`, `package()`, `check()`).  
No command substitutions (`$(...)`), backtick evaluations, network requests (`curl`, `wget`), `eval` invocations, or other executable side-effects are present in the global scope. All code that performs downloads, patching, builds, or system modifications is confined to the bodies of `prepare()`, `build()`, `check()`, and `package()`—none of which are executed by `makepkg --printsrcinfo`.  
Therefore, sourcing this file to parse its metadata is not dangerous.
</details>
<evidence></evidence>
<summary>No top-level code execution.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level code execution.
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .gitignore...
[0/11] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard open source license (BSD Zero Clause License) containing only plain text. There is no executable code, no network operations, no file manipulation, and no obfuscated commands. It presents no security risks.
</details>
<evidence>
</evidence>
<summary>Standard license file, no security concerns.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .gitignore, LICENSE, PKGBUILD...
[1/11] Reviewing .SRCINFO, .gitignore, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security concerns.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` used in AUR packaging. It ignores build artifacts such as compressed archives (`*.tar.gz`, `*.tar.zst`, `*.pkg.tar.zst`) and the `src/` and `pkg/` directories. No executable instructions, network requests, or any potentially malicious content are present. This file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .gitignore file, no security issues.</summary>
</security_assessment>

[2/11] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file, no security issues.
[2/11] Reviewing .SRCINFO, PKGBUILD, REUSE.toml...
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>The file is a REUSE TOML metadata file that declares licensing and copyright annotations for specific files in the package. It contains no executable code, no network requests, no file operations, and no system modifications. There is no obfuscation, no encoded commands, and no deviation from standard packaging metadata practices. This file poses no security risk.</details>
<evidence></evidence>
<summary>Benign REUSE metadata file, no security concerns.</summary>
</security_assessment>

[2/11] Reviewing .SRCINFO, PKGBUILD, REUSE.toml, hermes_agent_env.py...
[3/11] Reviewing .SRCINFO, PKGBUILD, hermes_agent_env.py...
+ Reviewed REUSE.toml. Status: SAFE -- Benign REUSE metadata file, no security concerns.
LLM auditresponse for hermes_agent_env.py:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `hermes_agent_env.py` sets environment defaults for the Hermes Agent Python package. It uses standard Python operations (`import os`, `os.environ.setdefault`) to configure paths for lazy installs and the webapp distribution directory. All paths are either derived from the user&#39;s XDG data home or a system path under `/opt/hermes-agent/`, which is consistent with the package&#39;s declared purpose. There are no network requests, obfuscated code, dangerous commands, or attempts to exfiltrate data. The file does what a normal environment configuration script should do.
</details>
<evidence></evidence>
<summary>Benign environment variable configuration script.</summary>
</security_assessment>

[4/11] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed hermes_agent_env.py. Status: SAFE -- Benign environment variable configuration script.
[4/11] Reviewing .SRCINFO, PKGBUILD, keep-venv-interpreter.patch...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices for the hermes-agent application. It fetches source from the official upstream GitHub repository and patches from the AUR source array. All downloads (source tarball, pnpm packages) come from legitimate, expected origins (GitHub and npmjs.org). The build process uses pinned dependency versions and frozen lockfiles, which improves reproducibility. No obfuscated code, unexpected network requests, or attempts to exfiltrate data are present. The only inline Python code modifies a JSON stamp file to set distribution metadata, which is a normal packaging step. The system-browser-fallback patch and other patches are local modifications needed to adapt the application for Arch Linux packaging—they are not malicious. There is no evidence of injected backdoors, credential theft, or supply-chain attack mechanisms.
</details>
<evidence></evidence>
<summary>Standard AUR PKGBUILD with no malicious behavior found.</summary>
</security_assessment>

[5/11] Reviewing .SRCINFO, keep-venv-interpreter.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR PKGBUILD with no malicious behavior found.
[5/11] Reviewing .SRCINFO, keep-venv-interpreter.patch, release-date-from-stamp.patch...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.SRCINFO` file is a standard, auto-generated metadata file for an AUR package (`hermes-agent`). It contains **no executable code**—only declarative key-value pairs describing the package version, dependencies, build options, sources, and their checksums.

All source URLs point to the legitimate, expected locations for this package: the upstream GitHub repository (`github.com/NousResearch/hermes-agent`) and the official npmjs registry (`registry.npmjs.org`). Every source is accompanied by a pinned SHA256 checksum, which is a strong integrity measure and not a red flag.

The `&amp;gt;` / `&amp;lt;` character sequences in the dependency declarations (e.g., `python&amp;gt;=3.14`) are standard XML/INI escape sequences generated by `mksrcinfo` and are simply representing the greater-than / less-than symbols from the PKGBUILD. They are not obfuscated code or an attempt to hide behavior. There is no evidence of network exfiltration, malicious downloads, backdoors, or any deviation from standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Standard AUR metadata file, no security issues.</summary>
</security_assessment>

[5/11] Reviewing .SRCINFO, keep-venv-interpreter.patch, release-date-from-stamp.patch, requirements.md...
[6/11] Reviewing keep-venv-interpreter.patch, release-date-from-stamp.patch, requirements.md...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file, no security issues.
LLM auditresponse for keep-venv-interpreter.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch modifies `hermes_cli/_launchers.py` to detect when the distribution recorded in the install stamp is `"pacman"` and return `None` early from the (presumed) `_store_python` function. The comment explains that on Arch the venv runs on the system Python and the packaged store records the system Python only for `uv` resolution — not as the interpreter Hermes itself runs on — so the remainder of the function (which would set up a separate store‑specific Python) should be skipped. This is a benign packaging adaptation typical of AUR patches: it tailors upstream behavior to the distribution’s usage model. There is no obfuscation, no network access, no unexpected file operations, and no execution of untrusted code. The logic is simple, transparent, and consistent with the stated purpose of the package.
</details>
<evidence></evidence>
<summary>Legitimate packaging patch, no malicious behavior</summary>
</security_assessment>

[7/11] Reviewing release-date-from-stamp.patch, requirements.md...
+ Reviewed keep-venv-interpreter.patch. Status: SAFE -- Legitimate packaging patch, no malicious behavior
[7/11] Reviewing release-date-from-stamp.patch, requirements.md, system-browser-fallback.patch...
LLM auditresponse for requirements.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a markdown document summarizing Python dependencies for the Hermes Agent package. It contains only dependency names, version constraints, and comments. There are no executable instructions, obfuscated strings, network requests, file operations, or any code that could perform system modifications at build or runtime. The git dependencies listed point to public GitHub repositories that are likely part of the project's upstream ecosystem. The file is purely informational and does not introduce any supply-chain attack vectors. No security issues found.
</details>
<evidence></evidence>
<summary>Documentation file with no executable or suspicious content.</summary>
</security_assessment>

[7/11] Reviewing release-date-from-stamp.patch, requirements.md, system-browser-fallback.patch, system-tools.py...
[8/11] Reviewing release-date-from-stamp.patch, system-browser-fallback.patch, system-tools.py...
+ Reviewed requirements.md. Status: SAFE -- Documentation file with no executable or suspicious content.
LLM auditresponse for release-date-from-stamp.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch modifies `hermes_cli/__init__.py` to read the release date from an install stamp file (`install-stamp.json`) rather than using a hardcoded literal. This is a legitimate upstream improvement (referencing issue #135223) that makes the version banner reflect the actual build date. The patch only reads a local JSON file from within the package directory; it performs no network operations, obfuscation, or unexpected system modifications. There is no evidence of malicious behavior.
</details>
<evidence>
</evidence>
<summary>Legitimate patch for dynamic release date; no security issues.</summary>
</security_assessment>

[9/11] Reviewing system-browser-fallback.patch, system-tools.py...
+ Reviewed release-date-from-stamp.patch. Status: SAFE -- Legitimate patch for dynamic release date; no security issues.
LLM auditresponse for system-browser-fallback.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a patch that modifies the browser_runtime.py file in the Hermes agent to add a fallback to system-installed browsers (Google Chrome, Chromium, Brave) when the package is distributed without lazy installs (i.e., a distro-packaged version). The patch adds a new constant `_PACKAGED_SYSTEM_COMMANDS` and modifies the lookup logic to include these commands when `lazy_installs_off()` is true. It also updates the error hint message accordingly. There is no indication of malicious behavior: no obfuscated code, no network requests (beyond normal web browser execution which is the application's intended functionality), no file exfiltration, and no execution of external scripts. The change is consistent with standard packaging practices.
</details>
<evidence></evidence>
<summary>Legitimate patch adding system browser fallback logic.</summary>
</security_assessment>

[10/11] Reviewing system-tools.py...
+ Reviewed system-browser-fallback.patch. Status: SAFE -- Legitimate patch adding system browser fallback logic.
LLM auditresponse for system-tools.py:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a legitimate build helper that creates a pm store of symlinks to system binaries for the Hermes package manager. It does not download or execute any code from the network, contains no obfuscation, and only writes files within the specified store directory. All operations are standard for an AUR packaging script: symlink creation, JSON file writing, and basic validation against the package lockfile. No evidence of exfiltration, backdoors, or malicious intent.
</details>
<evidence></evidence>
<summary>Legitimate build script for Hermes system tools store.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed system-tools.py. Status: SAFE -- Legitimate build script for Hermes system tools store.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 43,284
  Completion Tokens: 13,535
  Total Tokens: 56,819
  Total Cost: $0.006332
  Execution Time: 78.63 seconds

Final Status: SAFE


No issues found.
