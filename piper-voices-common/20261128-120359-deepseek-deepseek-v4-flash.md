---
package: piper-voices-common
pkgver: 1.0.1
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 16897
completion_tokens: 6283
total_tokens: 23180
cost: 0.00265167
execution_time: 17.97
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 1
injection_attempts: 0
date: 2026-11-28T12:03:59Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: Standard .gitignore patterns, no malicious content.
  - file: .SRCINFO
    status: safe
    summary: Standard .SRCINFO with no malicious content.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious indicators.
  - file: piper-tts-generic.conf
    status: safe
    summary: Configuration file for speech dispatcher, safe.
  - file: piper-dispatcher
    status: safe
    summary: Conventional packaging wrapper; no malicious content.
  - file: piper-voices-common.install
    status: safe
    summary: Standard install script for speech-dispatcher integration.
---

Materializing piper-voices-common from local mirror...
Materialized piper-voices-common
Analyzing piper-voices-common AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only static variable assignments, function definitions (package()), and no top-level command substitutions or code execution. The global scope defines standard packaging metadata (pkgver, pkgdesc, source, etc.) and a single `package()` function that is not invoked during `makepkg --printsrcinfo`. No dangerous commands (eval, curl|bash, base64 decode, etc.) appear anywhere in the file. The source array references the legitimate upstream Hugging Face repository, which is expected for this project. While the first source has a SKIP checksum, that does not affect the safety of sourcing the PKGBUILD itself. There is no code that would exfiltrate data, download unknown payloads, or modify the system during the sourcing step.
</details>
<evidence></evidence>
<summary>No malicious code executed during sourcing.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No malicious code executed during sourcing.
Note: 1 remote source(s) have no checksum (sha256sums=SKIP), so the bytes are not verifiable: https://huggingface.co/rhasspy/piper-voices/resolve/main/voices.json
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .gitignore...
[0/6] Reviewing .gitignore, .SRCINFO...
[0/6] Reviewing .gitignore, .SRCINFO, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The `.gitignore` file contains standard ignore patterns for an Arch Linux package build environment: it excludes built package files (`*.pkg.tar*`) and a data file (`voices.json`). There is no executable code, network requests, obfuscation, or any behavior that could indicate a supply chain attack. This file is purely a configuration file for version control.
</details>
<evidence></evidence>
<summary>Standard .gitignore patterns, no malicious content.</summary>
</security_assessment>

[0/6] Reviewing .gitignore, .SRCINFO, PKGBUILD, piper-dispatcher...
[1/6] Reviewing .SRCINFO, PKGBUILD, piper-dispatcher...
+ Reviewed .gitignore. Status: SAFE -- Standard .gitignore patterns, no malicious content.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard `.SRCINFO` file for an AUR package. It only declares metadata such as package name, version, dependencies, source URLs, and checksums. There are no executable commands, obfuscated code, or suspicious network destinations. The sources are from the official upstream (huggingface.co/rhasspy) and two local files (`piper-tts-generic.conf`, `piper-dispatcher`). The first source uses `b2sums = SKIP`, which is a valid (though unpinned) practice and is not malicious by itself. No evidence of supply-chain attack or malicious behavior.
</details>
<evidence>
</evidence>
<summary>Standard .SRCINFO with no malicious content.</summary>
</security_assessment>

[1/6] Reviewing .SRCINFO, PKGBUILD, piper-dispatcher, piper-tts-generic.conf...
[2/6] Reviewing PKGBUILD, piper-dispatcher, piper-tts-generic.conf...
+ Reviewed .SRCINFO. Status: SAFE -- Standard .SRCINFO with no malicious content.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD is a straightforward packaging file for Piper TTS voice configuration. It downloads `voices.json` from the official upstream Hugging Face repository, and includes two local files (`piper-tts-generic.conf` and `piper-dispatcher`) with checksums for integrity. The `package()` function performs standard installation operations into expected system directories (`/usr/share`, `/etc`, `/usr/bin`). There are no suspicious commands, obfuscated code, unexpected network requests, or attempts to exfiltrate data or execute code from untrusted sources. The use of `SKIP` for `voices.json` checksum is a common (though not ideal) practice for remote files and does not indicate malice—it is a trust/hygiene concern only. No signs of a supply-chain attack are present in this file. The referenced `.install` script (`piper-voices-common.install`) is not visible here but is a normal AUR mechanism; its contents would need separate review but are not indicative of a problem in this PKGBUILD.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious indicators.</summary>
</security_assessment>

[2/6] Reviewing PKGBUILD, piper-dispatcher, piper-tts-generic.conf, piper-voices-common.install...
[3/6] Reviewing piper-dispatcher, piper-tts-generic.conf, piper-voices-common.install...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious indicators.
LLM auditresponse for piper-tts-generic.conf:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a configuration file for a speech synthesis system (likely used with the `speech-dispatcher` or similar framework). It defines punctuation handling options and a command to execute a synthesis dispatcher. The only executable command is `env DATA=&quot;$DATA&quot; VOICE=&quot;$VOICE&quot; /usr/bin/piper-dispatcher`, which invokes a standard system binary (`piper-dispatcher`) with environment variables. There is no obfuscation, no network requests, no unexpected file operations, and no supply-chain attack indicators. The commented-out alternative line is also a standard pipeline using `piper-tts` and `pw-play`. The file is entirely benign.
</details>
<evidence></evidence>
<summary>Configuration file for speech dispatcher, safe.</summary>
</security_assessment>

[4/6] Reviewing piper-dispatcher, piper-voices-common.install...
+ Reviewed piper-tts-generic.conf. Status: SAFE -- Configuration file for speech dispatcher, safe.
LLM auditresponse for piper-dispatcher:
<security_assessment>
<decision>SAFE</decision>
<details>
The script is a straightforward dispatcher for `piper-tts`, a text-to-speech engine. It reads text from the `$DATA` environment variable, passes it to `piper-tts` with a voice model selected via `$VOICE`, and pipes the audio output to a system player (`pw-play` or `aplay`). Aside from these environment variables for user configuration, the script contains no network operations, no downloads, no encoded or obfuscated commands, and no modifications to system files beyond running the intended application pipeline. The use of `$VOICE` in a file path is limited to selecting a model from the package's data directory and does not constitute a supply-chain attack. All operations are consistent with the package's stated purpose.
</details>
<evidence></evidence>
<summary>Conventional packaging wrapper; no malicious content.</summary>
</security_assessment>

[5/6] Reviewing piper-voices-common.install...
+ Reviewed piper-dispatcher. Status: SAFE -- Conventional packaging wrapper; no malicious content.
LLM auditresponse for piper-voices-common.install:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `piper-voices-common.install` is a standard Arch package install script that manages the configuration of speech-dispatcher to integrate the piper-tts module. It defines functions to add or remove lines in `/etc/speech-dispatcher/speechd.conf` (the DefaultModule and AddModule directives for piper-tts). The script uses only built-in shell commands (grep, sed, head, cut) with hardcoded strings; no network access, code download, obfuscation, or execution of untrusted content. There are no indications of malicious intent or supply-chain attack within this file. The operations are limited to modifying the application's own configuration file and printing usage information, which is expected behavior for a package that integrates piper-tts with speech-dispatcher.
</details>
<evidence>
</evidence>
<summary>Standard install script for speech-dispatcher integration.</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed piper-voices-common.install. Status: SAFE -- Standard install script for speech-dispatcher integration.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 16,897
  Completion Tokens: 6,283
  Total Tokens: 23,180
  Total Cost: $0.002652
  Execution Time: 17.97 seconds

Final Status: SAFE


No issues found.
