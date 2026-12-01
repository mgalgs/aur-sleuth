---
package: comfyui
pkgver: 0.46.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 25749
completion_tokens: 4242
total_tokens: 29991
cost: 0.00308097
execution_time: 20.83
files_reviewed: 9
files_skipped: 0
maintainer_files: 9
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-28T20:11:11Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Declarative metadata file, no executable or suspicious content.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore with no malicious content.
  - file: PKGBUILD
    status: safe
    summary: No malicious code found; standard AUR PKGBUILD.
  - file: README.md
    status: safe
    summary: Documentation file with no executable code; standard packaging instructions.
  - file: comfyui.service
    status: safe
    summary: Standard systemd service unit, no security concerns.
  - file: comfyui.sh
    status: safe
    summary: Standard launcher script with no malicious behavior.
  - file: comfyui.sysusers
    status: safe
    summary: Standard sysusers file, no security concerns.
  - file: comfyui.install
    status: safe
    summary: Standard install script; no malicious behavior detected.
  - file: comfyui.tmpfiles
    status: safe
    summary: Standard tmpfiles config for application state directories
---

Materializing comfyui from local mirror...
Materialized comfyui
Analyzing comfyui AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard variable declarations (pkgname, pkgver, source, etc.) and function definitions (build(), package()). There are no top-level command substitutions, no immediate execution of external commands, and no encoded or obfuscated code in the global scope. The `sha256sums` include 'SKIP' entries, but that is irrelevant for `makepkg --printsrcinfo` as no sources are downloaded or verified. Running this command will not execute any malicious code.
</details>
<evidence>
</evidence>
<summary>No global malicious code; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No global malicious code; safe to parse.
Reviewing the 9 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/9] Reviewing .SRCINFO...
[0/9] Reviewing .SRCINFO, .gitignore...
[0/9] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `.SRCINFO` is a metadata file for the Arch User Repository package `comfyui`. It contains only declarative fields such as package name, version, dependencies, sources, and checksums. No executable code, obfuscated strings, or suspicious commands are present. The checksums are `SKIP` for several local helper files (install script, shell script, service file, sysusers, tmpfiles), which is a common and acceptable practice for AUR packages—these files are maintained locally and not subject to verification from upstream. The primary upstream source tarball has a valid SHA-256 checksum. There is no evidence of malicious behavior, data exfiltration, or unexpected network requests. The file is consistent with standard AUR packaging practices.
</details>
<evidence></evidence>
<summary>Declarative metadata file, no executable or suspicious content.</summary>
</security_assessment>

[0/9] Reviewing .SRCINFO, .gitignore, PKGBUILD, README.md...
[1/9] Reviewing .gitignore, PKGBUILD, README.md...
+ Reviewed .SRCINFO. Status: SAFE -- Declarative metadata file, no executable or suspicious content.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` for an Arch Linux AUR package. It ignores common build artifacts (`*.pkg.tar.zst`, `*.tar.gz`, `src/`, `pkg/`), a backup install file, and manual archive versions. There is no executable code, network requests, obfuscation, or any suspicious content. It is a normal configuration file for version control hygiene.
</details>
<evidence></evidence>
<summary>Standard .gitignore with no malicious content.</summary>
</security_assessment>

[2/9] Reviewing PKGBUILD, README.md...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore with no malicious content.
[2/9] Reviewing PKGBUILD, README.md, comfyui.install...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a standard AUR package for ComfyUI. It downloads the source tarball from the official upstream GitHub release URL with a pinned checksum. All local helper files (install, sh, service, sysusers, tmpfiles) have SKIP checksums, which is normal for files not fetched from a remote archive. The build and package functions perform routine operations: substituting the install prefix into runtime files, copying the source tree, removing non-production directories, installing configuration files, the launcher script, systemd service, sysusers, and tmpfiles. There is no obfuscated code, no unexpected network requests, no exfiltration, no download-and-execute patterns, and no manipulation of files outside the application's scope. The package follows standard Arch packaging practices and does not contain any evidence of a supply-chain attack.
</details>
<evidence></evidence>
<summary>No malicious code found; standard AUR PKGBUILD.</summary>
</security_assessment>

[2/9] Reviewing PKGBUILD, README.md, comfyui.install, comfyui.service...
[3/9] Reviewing README.md, comfyui.install, comfyui.service...
+ Reviewed PKGBUILD. Status: SAFE -- No malicious code found; standard AUR PKGBUILD.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a README.md — pure documentation for the comfyui AUR package. It contains no executable code, no network requests, no obfuscated content, and no system manipulation commands. It describes standard installation procedures (GPU detection via `lspci`, environment variable overrides), configuration examples (YAML model paths), and usage instructions (running the binary, enabling the systemd service, uninstalling). All content is consistent with normal AUR packaging documentation.
</details>
<evidence></evidence>
<summary>Documentation file with no executable code; standard packaging instructions.</summary>
</security_assessment>

[4/9] Reviewing comfyui.install, comfyui.service...
+ Reviewed README.md. Status: SAFE -- Documentation file with no executable code; standard packaging instructions.
[4/9] Reviewing comfyui.install, comfyui.service, comfyui.sh...
LLM auditresponse for comfyui.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the ComfyUI application. It defines a service that runs the ComfyUI binary as the `comfy` user, listens only on localhost (127.0.0.1), and uses an optional environment file. There are no suspicious commands, network requests, file manipulations, or obfuscated content. The working directory placeholder `_PREFIX_` is a normal packaging substitution. The file contains no executable code or unexpected directives. It is safe.
</details>
<evidence>
</evidence>
<summary>Standard systemd service unit, no security concerns.</summary>
</security_assessment>

[4/9] Reviewing comfyui.install, comfyui.service, comfyui.sh, comfyui.sysusers...
[5/9] Reviewing comfyui.install, comfyui.sh, comfyui.sysusers...
+ Reviewed comfyui.service. Status: SAFE -- Standard systemd service unit, no security concerns.
LLM auditresponse for comfyui.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard launcher for ComfyUI. It validates that the Python virtual environment and PyTorch are present, then sources the venv activation script and runs the application’s main entry point. No network requests, obfuscated code, or suspicious system modifications are present. All paths are derived from the package prefix and environment variables, consistent with normal Arch packaging practices. The only operations are filesystem checks and execution of the intended application.
</details>
<evidence>
</evidence>
<summary>Standard launcher script with no malicious behavior.</summary>
</security_assessment>

[6/9] Reviewing comfyui.install, comfyui.sysusers...
+ Reviewed comfyui.sh. Status: SAFE -- Standard launcher script with no malicious behavior.
[6/9] Reviewing comfyui.install, comfyui.sysusers, comfyui.tmpfiles...
LLM auditresponse for comfyui.sysusers:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard systemd sysusers configuration file used to create a system user for the ComfyUI service. The line `u comfy - &quot;ComfyUI&quot; /var/lib/comfyui` creates a user named "comfy" with no explicit UID (system default), a description of "ComfyUI", and a home directory at `/var/lib/comfyui`. This is a routine packaging practice for services that need a dedicated system user. There is no evidence of malicious code, obfuscation, or unexpected behavior. The escaped HTML entities (`&quot;`) are simply the file's representation of double quotes in the sysusers format; they are not obfuscation.
</details>
<evidence></evidence>
<summary>Standard sysusers file, no security concerns.</summary>
</security_assessment>

[7/9] Reviewing comfyui.install, comfyui.tmpfiles...
+ Reviewed comfyui.sysusers. Status: SAFE -- Standard sysusers file, no security concerns.
LLM auditresponse for comfyui.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard Arch Linux `.install` file for the ComfyUI package. It performs routine tasks: detecting GPU via `lspci`, setting up a Python virtual environment, installing PyTorch from the official PyTorch repository (`download.pytorch.org`), and installing dependencies from a local `requirements.txt`. All network operations target official and expected hosts. There is no obfuscated code, no unexpected downloads, no data exfiltration, and no backdoors. The use of `pip install` with static arguments is normal. The script also creates a system user and manages directories via `systemd-sysusers` and `systemd-tmpfiles`, which are standard packaging practices. No evidence of supply-chain attack or malicious behavior is present.
</details>
<evidence>
</evidence>
<summary>Standard install script; no malicious behavior detected.</summary>
</security_assessment>

[8/9] Reviewing comfyui.tmpfiles...
+ Reviewed comfyui.install. Status: SAFE -- Standard install script; no malicious behavior detected.
LLM auditresponse for comfyui.tmpfiles:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd tmpfiles.d configuration file used to create persistent runtime directories for the ComfyUI application. It defines three directories under `/var/lib/comfyui` with appropriate ownership and permissions. There is no code execution, no network access, no obfuscation, and no deviation from expected packaging practices. The file is benign and serves its intended purpose of ensuring required state directories exist with correct permissions.
</details>
<evidence></evidence>
<summary>Standard tmpfiles config for application state directories</summary>
</security_assessment>

[9/9] Reviewing ...
+ Reviewed comfyui.tmpfiles. Status: SAFE -- Standard tmpfiles config for application state directories
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 25,749
  Completion Tokens: 4,242
  Total Tokens: 29,991
  Total Cost: $0.003081
  Execution Time: 20.83 seconds

Final Status: SAFE


No issues found.
