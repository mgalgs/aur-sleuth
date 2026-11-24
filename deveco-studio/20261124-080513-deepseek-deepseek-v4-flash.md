---
package: deveco-studio
pkgver: 26.0.0.865
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 69820
completion_tokens: 11028
total_tokens: 80848
cost: 0.00826884
execution_time: 154.31
files_reviewed: 17
files_skipped: 0
maintainer_files: 17
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T08:05:13Z
file_verdicts:
  - file: LICENSE
    status: safe
    summary: Standard open-source license file, no malicious content.
  - file: .gitignore
    status: safe
    summary: Standard .gitignore file, no security concern.
  - file: LICENSE.huawei
    status: safe
    summary: Safe license file with no malicious code.
  - file: .SRCINFO
    status: safe
    summary: No malicious content; standard AUR metadata.
  - file: append.vmoptions
    status: safe
    summary: Standard JVM options, no malicious content.
  - file: devecostudio.desktop
    status: safe
    summary: Standard desktop entry file, no security issues.
  - file: README.md
    status: safe
    summary: Standard README, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard packaging PKGBUILD, no malicious behavior found.
  - file: devecostudio.install
    status: safe
    summary: Legitimate post-install hook for SDK patching.
  - file: install-extra-sdk.sh
    status: safe
    summary: Standard SDK install helper, no malicious behavior.
  - file: devecostudio.sh
    status: safe
    summary: Safe wrapper script for runtime setup.
  - file: emulator-wrapper-patch.sh
    status: safe
    summary: Standard license acceptance wrapper for emulator.
  - file: patch-emulator-list.py
    status: safe
    summary: "Safe: local bytecode patch, no malicious behavior detected."
  - file: patch-extra-sdk.sh
    status: safe
    summary: Legitimate IDE patching script; no malicious behavior.
  - file: postinstall.sh
    status: safe
    summary: Standard post-install script, no malicious behavior.
  - file: python3-wrapper
    status: safe
    summary: Wrapper to remove pip flags; benign.
  - file: patch-previewer.py
    status: safe
    summary: Legitimate patch script, no security concerns.
---

Materializing deveco-studio from local mirror...
Cloning https://aur.archlinux.org/deveco-studio.git...
Cloned deveco-studio
Analyzing deveco-studio AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
Running `makepkg --printsrcinfo` sources the PKGBUILD, executing only its top-level scope. In this file the top-level scope consists solely of variable definitions, array definitions (`source`, `sha256sums`, `depends`, etc.), a function definition (`_cli_dir`), and comments. No top-level command substitutions, network fetches, `eval`, `base64`, `curl`, `wget`, or file-modifying operations are present. The `_cli_dir()` function is only defined, not invoked, during sourcing. The potentially build-time activities (extraction, patching, copying, downloading via the `source` array) occur only inside `prepare()`/`package()` or through `makepkg`'s own source handling, which are out of scope for this narrow `--printsrcinfo` gate.

The `sha256sums` array includes no `SKIP` for any listed source, and the hand-provided `devecostudio-mac.zip` is intentionally not listed in `source=()` at all, so there is no unresolved-checksum concern that could execute at this step. The build logic is extensive but consistent with normal AUR packaging practices for repackaging an existing IDE distribution.
</details>
<evidence>
</evidence>
<summary>
Top-level PKGBUILD scope is benign; only definitions exist, no execution risk.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level PKGBUILD scope is benign; only definitions exist, no execution risk.
Reviewing the 17 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/17] Reviewing .SRCINFO...
[0/17] Reviewing .SRCINFO, .gitignore...
[0/17] Reviewing .SRCINFO, .gitignore, LICENSE...
LLM auditresponse for LICENSE:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard BSD 2-Clause License, containing only static legal text. No executable code, network requests, file operations, or any other dynamic behavior is present. It poses no security risk.
</details>
<evidence></evidence>
<summary>Standard open-source license file, no malicious content.</summary>
</security_assessment>

[0/17] Reviewing .SRCINFO, .gitignore, LICENSE, LICENSE.huawei...
[1/17] Reviewing .SRCINFO, .gitignore, LICENSE.huawei...
+ Reviewed LICENSE. Status: SAFE -- Standard open-source license file, no malicious content.
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` for a Git repository, used by AUR package maintainers to prevent build artifacts and other generated files from being tracked by version control. The patterns listed (e.g., `pkg/`, `src/`, `*.pkg.tar.zst`, `*.log`) are typical for Arch packaging workflows. There is no code, no network operations, no file modifications, and no obfuscation. The file poses no security risk.
</details>
<evidence></evidence>
<summary>Standard .gitignore file, no security concern.</summary>
</security_assessment>

[1/17] Reviewing .SRCINFO, .gitignore, LICENSE.huawei, PKGBUILD...
[2/17] Reviewing .SRCINFO, LICENSE.huawei, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore file, no security concern.
LLM auditresponse for LICENSE.huawei:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a plain license statement for DevEco Studio. It contains only static text referencing Huawei's official terms pages. No executable code, network requests, obfuscation, or commands are present. It is a standard distribution file and does not pose any supply-chain risk.
</details>
<evidence>
</evidence>
<summary>Safe license file with no malicious code.</summary>
</security_assessment>

[3/17] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed LICENSE.huawei. Status: SAFE -- Safe license file with no malicious code.
[3/17] Reviewing .SRCINFO, PKGBUILD, README.md...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a standard `.SRCINFO` metadata file for an AUR package. It defines package metadata, dependencies, and source URLs with pinned checksums. All sources point to legitimate upstream hosts: JetBrains for the IntelliJ IDEA base and JBR runtime, a local `.desktop` file, and GitHub releases from `astral-sh` (the official Python build standalone project). No malicious code, obfuscation, or unexpected network destinations are present. The file contains only declarative metadata and poses no security risk.
</details>
<evidence></evidence>
<summary>No malicious content; standard AUR metadata.</summary>
</security_assessment>

[3/17] Reviewing .SRCINFO, PKGBUILD, README.md, append.vmoptions...
[4/17] Reviewing PKGBUILD, README.md, append.vmoptions...
+ Reviewed .SRCINFO. Status: SAFE -- No malicious content; standard AUR metadata.
LLM auditresponse for append.vmoptions:
<security_assessment>
<decision>SAFE</decision>
<details>
The file "append.vmoptions" contains only three standard Java Virtual Machine system property flags: `-Dawt.lock.fair=true`, `-Dsun.tools.attach.tmp.only=true`, and `-Dglfw.im.module=fcitx`. These are typical configuration options used by JetBrains-based IDEs (like DevEco Studio) for AWT threading, the Attach API, and GLFW input method modules respectively. There is no executable code, no network requests, no obfuscation, and no file operations. The content is purely declarative and serves the stated application purpose. No supply-chain attack indicators are present.
</details>
<evidence></evidence>
<summary>Standard JVM options, no malicious content.</summary>
</security_assessment>

[4/17] Reviewing PKGBUILD, README.md, append.vmoptions, devecostudio.desktop...
[5/17] Reviewing PKGBUILD, README.md, devecostudio.desktop...
+ Reviewed append.vmoptions. Status: SAFE -- Standard JVM options, no malicious content.
LLM auditresponse for devecostudio.desktop:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Linux desktop entry file for DevEco Studio, a HarmonyOS development IDE. It defines metadata such as the application name, icon, executable path, and categories for the menu system. There is no code execution, network activity, or any deviation from normal packaging practices. The paths are contained within `/opt/devecostudio/`, which is the expected installation directory for the package. No security concerns are present.
</details>
<evidence>
</evidence>
<summary>Standard desktop entry file, no security issues.</summary>
</security_assessment>

[5/17] Reviewing PKGBUILD, README.md, devecostudio.desktop, devecostudio.install...
[6/17] Reviewing PKGBUILD, README.md, devecostudio.install...
+ Reviewed devecostudio.desktop. Status: SAFE -- Standard desktop entry file, no security issues.
LLM auditresponse for README.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a README.md for the deveco-studio AUR package. It contains only documentation describing how to build and install the package, including instructions to download DevEco Studio from Huawei's official website and run `makepkg -si`. There are no executable commands, obfuscated code, suspicious network requests, or attempts to exfiltrate data. The document even advises users to verify the PKGBUILD themselves before use. This is standard AUR documentation with no evidence of malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard README, no security issues.</summary>
</security_assessment>

[6/17] Reviewing PKGBUILD, README.md, devecostudio.install, devecostudio.sh...
[7/17] Reviewing PKGBUILD, devecostudio.install, devecostudio.sh...
+ Reviewed README.md. Status: SAFE -- Standard README, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for a complex repackaged application. It downloads sources from official JetBrains and GitHub release URLs with pinned checksums, and expects a manually-provided Mac distribution zip (not in the source array, so no checksum applies). All shell operations are transparent: file extraction, copying, patching with `sed`, `patchelf`, and local Python scripts (included in the package's own repository). There are no calls to `curl`, `wget`, `eval`, base64 decoding, or any obfuscated code. No data exfiltration, backdoors, or unexpected network connections are present. The build process is fully defined and consistent with the stated purpose of assembling a Linux IDE from cross-platform components.
</details>
<evidence></evidence>
<summary>Standard packaging PKGBUILD, no malicious behavior found.</summary>
</security_assessment>

[7/17] Reviewing PKGBUILD, devecostudio.install, devecostudio.sh, emulator-wrapper-patch.sh...
[8/17] Reviewing devecostudio.install, devecostudio.sh, emulator-wrapper-patch.sh...
+ Reviewed PKGBUILD. Status: SAFE -- Standard packaging PKGBUILD, no malicious behavior found.
LLM auditresponse for devecostudio.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The `devecostudio.install` file defines a post-install/upgrade hook that runs `/opt/devecostudio/bin/patch-extra-sdk.sh --auto` if the script exists. The purpose, as stated in the comments, is to automatically re-apply SDK patches after the package restores pristine files, which is a necessary step when extra SDKs are installed. The script is executed from the package&#x27;s own installed path, not from an external or untrusted source. There is no network activity, obfuscation, or suspicious file manipulation. The behavior is consistent with legitimate post-install automation for this specific package.
</details>
<evidence></evidence>
<summary>Legitimate post-install hook for SDK patching.</summary>
</security_assessment>

[8/17] Reviewing devecostudio.install, devecostudio.sh, emulator-wrapper-patch.sh, install-extra-sdk.sh...
[9/17] Reviewing devecostudio.sh, emulator-wrapper-patch.sh, install-extra-sdk.sh...
+ Reviewed devecostudio.install. Status: SAFE -- Legitimate post-install hook for SDK patching.
LLM auditresponse for install-extra-sdk.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script installs an additional HarmonyOS SDK from a local Huawei command-line tools zip file into the system SDK directory. It performs standard operations: extracting archive contents with `bsdtar` or `unzip`, parsing a JSON metadata file, copying files with `sudo cp`, and invoking a companion patcher script (`patch-extra-sdk.sh`) from the same package. No network requests, obfuscation, data exfiltration, or unexpected system modifications are present. All operations are within the scope of SDK installation and are consistent with normal AUR packaging practices. The calling of `patch-extra-sdk.sh` is expected as part of the SDK setup workflow and does not by itself introduce risk.
</details>
<evidence></evidence>
<summary>Standard SDK install helper, no malicious behavior.</summary>
</security_assessment>

[9/17] Reviewing devecostudio.sh, emulator-wrapper-patch.sh, install-extra-sdk.sh, patch-emulator-list.py...
[10/17] Reviewing devecostudio.sh, emulator-wrapper-patch.sh, patch-emulator-list.py...
+ Reviewed install-extra-sdk.sh. Status: SAFE -- Standard SDK install helper, no malicious behavior.
LLM auditresponse for devecostudio.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard environment launcher script for DevEco Studio. It performs routine setup: setting environment variables, handling HiDPI scaling via system tools (wlr-randr), creating application-local configuration directories and symlinks (within `~/.config/Huawei`, `~/.cache/Huawei`, `~/.Huawei/`, `~/Library/Huawei/`), and extracting a small JSON configuration from a bundled jar to patch a dependency version (torchvision downgrade) as a workaround for a non‑Linux‑specific conflict. The embedded inline Python script modifies only the application’s own cache file. All commands and file operations are confined to the application’s own scope and are consistent with upstream packaging needs. No exfiltration, no unexpected network access, no obfuscation.
</details>
<evidence></evidence>
<summary>Safe wrapper script for runtime setup.</summary>
</security_assessment>

[11/17] Reviewing emulator-wrapper-patch.sh, patch-emulator-list.py...
+ Reviewed devecostudio.sh. Status: SAFE -- Safe wrapper script for runtime setup.
[11/17] Reviewing emulator-wrapper-patch.sh, patch-emulator-list.py, patch-extra-sdk.sh...
LLM auditresponse for emulator-wrapper-patch.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a standard emulator license agreement acceptance wrapper. It creates a symlink from `~/Library/Huawei/Sdk` to `~/.Huawei/Sdk`, which is a common convention for managing SDK paths. If the license acceptance marker file does not exist, it runs the emulator binary with `-license accept` to automatically accept the agreements. This behavior is consistent with the package's purpose and does not exhibit any signs of malicious activity such as data exfiltration, unexpected network requests, obfuscation, or execution of untrusted code. All operations are confined to the user&#39;s home directory and the package&#39;s own installed files.
</details>
<evidence>
</evidence>
<summary>Standard license acceptance wrapper for emulator.</summary>
</security_assessment>

[11/17] Reviewing emulator-wrapper-patch.sh, patch-emulator-list.py, patch-extra-sdk.sh, patch-previewer.py...
[12/17] Reviewing patch-emulator-list.py, patch-extra-sdk.sh, patch-previewer.py...
+ Reviewed emulator-wrapper-patch.sh. Status: SAFE -- Standard license acceptance wrapper for emulator.
LLM auditresponse for patch-emulator-list.py:
<security_assessment>
<decision>SAFE</decision>
<details>
The script `patch-emulator-list.py` is a helper that modifies a specific Java class inside a DevEco Studio JAR to change the reported OS type from "linux" to "windows". Its purpose is to work around an upstream issue where the remote SDK manager returns no emulator images for Linux. The modification is local, transparent, and only affects the application's own files. No network requests, obfuscation, data exfiltration, or execution of untrusted code occurs. While patching a binary is unconventional, it does not constitute a supply-chain attack; it is a functional patch with clear intent.
</details>
<evidence>
</evidence>
<summary>Safe: local bytecode patch, no malicious behavior detected.</summary>
</security_assessment>

[12/17] Reviewing patch-emulator-list.py, patch-extra-sdk.sh, patch-previewer.py, postinstall.sh...
[13/17] Reviewing patch-extra-sdk.sh, patch-previewer.py, postinstall.sh...
+ Reviewed patch-emulator-list.py. Status: SAFE -- Safe: local bytecode patch, no malicious behavior detected.
LLM auditresponse for patch-extra-sdk.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
This script patches hvigor and IDE files under `/opt/devecostudio` to allow using SDK versions other than the bundled one. It performs local file modifications only (text replacements in JavaScript files and a bytecode patch in a JAR). No network requests, exfiltration, obfuscation, or execution of fetched code occur. The script re‑executes with `sudo` when needed, which is expected for writing to `/opt`. All operations are confined to the package's own installation directory and serve the stated purpose of enabling extra SDK support. There is no evidence of a supply‑chain attack; the behavior is consistent with an AUR maintainer helper.
</details>
<evidence></evidence>
<summary>Legitimate IDE patching script; no malicious behavior.
</summary>
</security_assessment>

[14/17] Reviewing patch-previewer.py, postinstall.sh...
+ Reviewed patch-extra-sdk.sh. Status: SAFE -- Legitimate IDE patching script; no malicious behavior.
[14/17] Reviewing patch-previewer.py, postinstall.sh, python3-wrapper...
LLM auditresponse for postinstall.sh:
<security_assessment>
<decision>SAFE</decision>
<details>
The postinstall.sh script performs two standard post-installation tasks: updating the desktop-file database (if `update-desktop-database` is available) and conditionally executing a helper script (`patch-extra-sdk.sh`) that is part of the package itself at `/opt/devecostudio/bin/`. Both actions are routine for desktop application packages and do not involve any network requests, obfuscation, or access to sensitive system files. The script does not deviate from expected packaging behavior.
</details>
<evidence>
</evidence>
<summary>Standard post-install script, no malicious behavior.</summary>
</security_assessment>

[15/17] Reviewing patch-previewer.py, python3-wrapper...
+ Reviewed postinstall.sh. Status: SAFE -- Standard post-install script, no malicious behavior.
LLM auditresponse for python3-wrapper:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a wrapper designed to strip the `--no-deps` and `--no-index` arguments from the command line before passing them to the real Python interpreter. This is likely necessary because Huawei's pip flow uses these flags by default, which would prevent dependency installation. The script does not perform any network requests, does not execute or download code from external sources, and does not contain obfuscation. The only command executed is the package's own Python binary from an expected path (`/opt/devecostudio/plugins/app-analyzer/lib/python/bin/python3.12`). This is a standard packaging practice to adjust the behavior of upstream tools without modifying them.
</details>
<evidence>
</evidence>
<summary>
Wrapper to remove pip flags; benign.
</summary>
</security_assessment>

[16/17] Reviewing patch-previewer.py...
+ Reviewed python3-wrapper. Status: SAFE -- Wrapper to remove pip flags; benign.
LLM auditresponse for patch-previewer.py:
<security_assessment>
<decision>SAFE</decision>
<details>
This script is a legitimate maintenance patch for the `deveco-studio` package's upstream `previewer.js` file. It performs exact string substitutions to add failure handling (child exit, spawn failure, stderr forwarding, timeout, detection of a “Linux is not supported” stub) and make the test runner fail fast instead of hanging. All operations are local file reads/writes with no network access, no encoded/obfuscated code, no execution of external commands, and no exfiltration of data. The modifications are fully documented in the docstring and inline comments. The behaviour is consistent with ordinary AUR patching practices; no malicious or supply‑chain risk indicators are present.
</details>
<evidence>
</evidence>
<summary>Legitimate patch script, no security concerns.</summary>
</security_assessment>

[17/17] Reviewing ...
+ Reviewed patch-previewer.py. Status: SAFE -- Legitimate patch script, no security concerns.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 69,820
  Completion Tokens: 11,028
  Total Tokens: 80,848
  Total Cost: $0.008269
  Execution Time: 154.31 seconds

Final Status: SAFE


No issues found.
