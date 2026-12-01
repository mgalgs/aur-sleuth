---
package: hermes-agent
pkgver: 0.23.4
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 42917
completion_tokens: 6286
total_tokens: 49203
cost: 0.00499401
execution_time: 41.95
files_reviewed: 11
files_skipped: 0
maintainer_files: 11
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T12:08:41Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard license file, no security issues.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file with no security issues.
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security issues.
  - file: REUSE.toml
    status: safe
    summary: Declarative metadata file with no code.
  - file: hermes_agent_env.py
    status: safe
    summary: "Safe: benign environment variable configuration script."
  - file: PKGBUILD
    status: safe
    summary: Standard AUR package, no malicious behavior.
  - file: keep-venv-interpreter.patch
    status: safe
    summary: Legitimate Arch packaging patch, no malicious behavior.
  - file: release-date-from-stamp.patch
    status: safe
    summary: Legitimate upstream patch to derive release date from install stamp.
  - file: requirements.md
    status: safe
    summary: Static dependency documentation with no executable or malicious content.
  - file: system-browser-fallback.patch
    status: safe
    summary: Benign patch for system browser fallback behavior.
  - file: system-tools.py
    status: safe
    summary: Safe build helper; no network, eval, or exfiltration.
---

Materializing hermes-agent from local mirror...
Materialized hermes-agent
Analyzing hermes-agent AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only defines variables and functions at the top level. No command substitutions, backticks, `eval`, or external commands (e.g., `curl`, `wget`) are executed during sourcing. All operations such as patching, building, and installation are confined to `prepare()`, `build()`, `check()`, and `package()`, which are not run during `makepkg --printsrcinfo`. Therefore, no malicious code executes at this stage.
</details>
<evidence>
</evidence>
<summary>Safe top-level definitions; no runtime payload.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Safe top-level definitions; no runtime payload.
Reviewing the 11 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/11] Reviewing .SRCINFO...
[0/11] Reviewing .SRCINFO, .gitignore...
[0/11] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a plain-text BSD Zero Clause License. It contains no executable code, no network requests, no file operations, and no obfuscation. There is no evidence of any malicious activity or deviation from standard packaging practices. This is a standard open-source license file and poses no security risk.
</details>
<evidence></evidence>
<summary>Standard license file, no security issues.</summary>
</security_assessment>

[0/11] Reviewing .SRCINFO, .gitignore, LICENSE, PKGBUILD...
[1/11] Reviewing .SRCINFO, .gitignore, PKGBUILD...
+ Reviewed LICENSE. Status: SAFE -- Standard license file, no security issues.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.gitignore` file commonly found in AUR git repositories. It ignores build artifacts such as compressed tarballs (`*.tar.gz`, `*.tar.zst`, `*.pkg.tar.zst`) and the `src/` and `pkg/` directories produced by `makepkg`. There are no commands, network requests, encoded data, or any other potentially malicious content. It is entirely passive and serves only to prevent accidental versioning of temporary build files.
</details>
<evidence></evidence>
<summary>Standard .gitignore file with no security issues.</summary>
</security_assessment>

[2/11] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file with no security issues.
[2/11] Reviewing .SRCINFO, PKGBUILD, REUSE.toml...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is standard metadata for an AUR package. It contains only declarative fields: package name, version, description, dependencies, sources, checksums, and build options. All source URLs point to legitimate upstream locations (GitHub for the main tarball and patches, npmjs.org for pnpm binaries). Checksums are provided for every source (none are set to SKIP). There are no executable commands, no obfuscation, no unexpected network destinations, and no references to potentially dangerous operations. The content is entirely benign and follows normal AUR packaging conventions.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata, no security issues.</summary>
</security_assessment>

[3/11] Reviewing PKGBUILD, REUSE.toml...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security issues.
[3/11] Reviewing PKGBUILD, REUSE.toml, hermes_agent_env.py...
LLM auditresponse for REUSE.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a configuration for the REUSE tool, which manages copyright and license metadata. It simply lists several file paths and assigns a copyright statement and an SPDX license identifier (0BSD). There is no executable code, no network requests, no file operations, and no obfuscation. It is a standard, declarative metadata file and presents no security risk.
</details>
<evidence></evidence>
<summary>Declarative metadata file with no code.</summary>
</security_assessment>

[4/11] Reviewing PKGBUILD, hermes_agent_env.py...
+ Reviewed REUSE.toml. Status: SAFE -- Declarative metadata file with no code.
[4/11] Reviewing PKGBUILD, hermes_agent_env.py, keep-venv-interpreter.patch...
LLM auditresponse for hermes_agent_env.py:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a straightforward Python script that sets environment variable defaults for the hermes-agent package. It uses `os.environ.setdefault` to configure behavior such as disabling lazy installs, disabling update checks, and pointing to a pre-bundled webapp distribution. There is no obfuscation, no network requests, no file manipulation beyond environment variable assignment, and no execution of external commands. All paths used (e.g., `/opt/hermes-agent/apps/desktop/dist-webapp`, `~/.local/share/hermes-agent/python`) are standard for the package's own installation and data directories. The code is consistent with legitimate packaging practices and contains no indicators of malicious behavior.</details>
<evidence></evidence>
<summary>Safe: benign environment variable configuration script.</summary>
</security_assessment>

[5/11] Reviewing PKGBUILD, keep-venv-interpreter.patch...
+ Reviewed hermes_agent_env.py. Status: SAFE -- Safe: benign environment variable configuration script.
[5/11] Reviewing PKGBUILD, keep-venv-interpreter.patch, release-date-from-stamp.patch...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard AUR packaging practices. It downloads the upstream source from the official GitHub repository (github.com/NousResearch/hermes-agent) and pnpm from the official npm registry. All sources have SHA256 checksums. The build process uses standard tools (pnpm, uv, python). There are no suspicious network requests, obfuscated code, or unexpected system modifications. The patches are local files included in the source array. The package is installed into /opt/hermes-agent with a wrapper script in /usr/bin. Everything appears legitimate.
</details>
<evidence></evidence>
<summary>Standard AUR package, no malicious behavior.</summary>
</security_assessment>

[6/11] Reviewing keep-venv-interpreter.patch, release-date-from-stamp.patch...
+ Reviewed PKGBUILD. Status: SAFE -- Standard AUR package, no malicious behavior.
[6/11] Reviewing keep-venv-interpreter.patch, release-date-from-stamp.patch, requirements.md...
LLM auditresponse for keep-venv-interpreter.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This patch is a standard distribution-specific adjustment for Arch Linux packaging. It checks an install stamp to determine if the package was installed via pacman, and if so, returns `None` early from a function that manages the venv interpreter. This prevents the packaged store from overwriting the venv's Python interpreter with the system Python, which is a legitimate packaging concern. There is no obfuscation, no network activity, no execution of external code, and no exfiltration of data. The code is clear, imports from the package's own module, and serves only to adjust behavior for the Arch Linux environment.
</details>
<evidence></evidence>
<summary>Legitimate Arch packaging patch, no malicious behavior.</summary>
</security_assessment>

[6/11] Reviewing keep-venv-interpreter.patch, release-date-from-stamp.patch, requirements.md, system-browser-fallback.patch...
[7/11] Reviewing release-date-from-stamp.patch, requirements.md, system-browser-fallback.patch...
+ Reviewed keep-venv-interpreter.patch. Status: SAFE -- Legitimate Arch packaging patch, no malicious behavior.
LLM auditresponse for release-date-from-stamp.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard upstream patch that changes how `__release_date__` is determined in the `hermes_cli` package. Instead of a hardcoded literal, the patch reads a commit timestamp from an `install-stamp.json` file (falling back to the old literal if the file is absent). All file operations are local (reading a stamp file from the package's own directory tree), and there are no network requests, obfuscated code, or suspicious commands. The patch references internal package modules (`pm.paths`, `hermes_cli.steward`) and follows the existing pattern for `__version__` lazy loading. This is normal upstream packaging improvement, not a supply-chain attack.

All code in the patch is Python source code for the application's own version banner logic. No attempt to exfiltrate data, download/execute external binaries, or modify unrelated system files.
</details>
<evidence></evidence>
<summary>Legitimate upstream patch to derive release date from install stamp.</summary>
</security_assessment>

[8/11] Reviewing requirements.md, system-browser-fallback.patch...
+ Reviewed release-date-from-stamp.patch. Status: SAFE -- Legitimate upstream patch to derive release date from install stamp.
[8/11] Reviewing requirements.md, system-browser-fallback.patch, system-tools.py...
LLM auditresponse for requirements.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a static Markdown document that consolidates dependency declarations from the upstream project's `requirements.txt` and `pyproject.toml` files. It contains no executable code, no network requests, no file operations, and no system modifications. All listed dependencies point to well-known public registries (PyPI) or GitHub repositories (e.g., `git+https://github.com/NousResearch/atropos.git`, `tinker`). The use of `&gt;` and `&lt;` in version specifiers is standard Markdown escaping for `>` and `<` characters and causes no harm. There is no obfuscation, encoded commands, or anything that deviates from normal dependency documentation. The file is purely informational and poses no supply-chain security risk.
</details>
<evidence></evidence>
<summary>Static dependency documentation with no executable or malicious content.</summary>
</security_assessment>

[9/11] Reviewing system-browser-fallback.patch, system-tools.py...
+ Reviewed requirements.md. Status: SAFE -- Static dependency documentation with no executable or malicious content.
LLM auditresponse for system-browser-fallback.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
The patch extends the browser detection logic in Hermes to support system-installed browsers (Google Chrome, Brave) when the package manager's lazy installs are disabled. This is a standard packaging adaptation for the Arch environment. The patch only modifies search paths for existing system executables and does not introduce any network calls, obfuscated code, or unusual system modifications. No supply-chain attack indicators are present.
</details>
<evidence>
</evidence>
<summary>Benign patch for system browser fallback behavior.</summary>
</security_assessment>

[10/11] Reviewing system-tools.py...
+ Reviewed system-browser-fallback.patch. Status: SAFE -- Benign patch for system browser fallback behavior.
LLM auditresponse for system-tools.py:
<security_assessment>
<decision>SAFE</decision>
<details>
This script creates a store of symlinks from system binaries (e.g., `/usr/bin/node`) into a package-manager store directory. It writes `facts.json` and `manifest.json` to record the layout. All operations are local file-system actions—no network requests, no execution of external code, no obfuscation, and no access to sensitive system files. The script imports from the package&#x27;s own `pm` module (found via `sys.path`), which is expected for a build helper in an AUR PKGBUILD. No malicious behavior is present.
</details>
<evidence></evidence>
<summary>Safe build helper; no network, eval, or exfiltration.</summary>
</security_assessment>

[11/11] Reviewing ...
+ Reviewed system-tools.py. Status: SAFE -- Safe build helper; no network, eval, or exfiltration.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 42,917
  Completion Tokens: 6,286
  Total Tokens: 49,203
  Total Cost: $0.004994
  Execution Time: 41.95 seconds

Final Status: SAFE


No issues found.
