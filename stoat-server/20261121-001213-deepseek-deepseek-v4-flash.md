---
package: stoat-server
pkgver: 0.16.5
pkgrel: 2
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 43767
completion_tokens: 10002
total_tokens: 53769
cost: 0.00573939
execution_time: 49.44
files_reviewed: 16
files_skipped: 0
maintainer_files: 16
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-21T00:12:13Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR .SRCINFO file with no malicious content.
  - file: redis-rs-never-type.patch
    status: safe
    summary: Routine code cleanup patch; no security concerns.
  - file: README.arch.md
    status: safe
    summary: A standard README with no malicious code.
  - file: stoat-Revolt.toml
    status: safe
    summary: Benign configuration template with placeholders; no malicious code.
  - file: stoat-crond.service
    status: safe
    summary: Standard systemd unit, no malicious behavior.
  - file: stoat-api.service
    status: safe
    summary: Standard systemd service unit with no suspicious operations; SAFE.
  - file: PKGBUILD
    status: safe
    summary: Standard Rust PKGBUILD, no security issues found.
  - file: stoat-events.service
    status: safe
    summary: Clean systemd service file with no malicious indicators.
  - file: stoat-proxy.service
    status: safe
    summary: Standard systemd service file, no security issues.
  - file: stoat-gifbox.service
    status: safe
    summary: Standard service unit with no malicious content.
  - file: stoat-file-server.service
    status: safe
    summary: Standard systemd service file, no malicious code.
  - file: stoat-wait-api
    status: safe
    summary: Benign local readiness check; no malicious behavior or injected code found.
  - file: stoat-pushd.service
    status: safe
    summary: Standard systemd service unit, no malicious content.
  - file: stoat-voice-ingress.service
    status: safe
    summary: Standard systemd unit, no malicious content.
  - file: stoat.tmpfiles
    status: safe
    summary: Declarative tmpfiles config; no malicious content.
  - file: stoat.conf
    status: safe
    summary: Standard daemon user definition; no malicious content.
---

Materializing stoat-server from local mirror...
Materialized stoat-server
Analyzing stoat-server AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD only contains static variable definitions, array assignments, and function declarations (prepare, build, package) at the top level. There are no command substitutions (`$()` or backticks), no `eval`, no `curl`/`wget` calls, or any other executable operations that would run during sourcing. `makepkg --printsrcinfo` sources the file and executes only the global scope, which here is purely declarative. No dangerous code is present in that scope, so running this command is safe.
</details>
<evidence></evidence>
<summary>Top-level PKGBUILD scope is declarative and safe.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- Top-level PKGBUILD scope is declarative and safe.
Reviewing the 16 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/16] Reviewing .SRCINFO...
[0/16] Reviewing .SRCINFO, README.arch.md...
[0/16] Reviewing .SRCINFO, README.arch.md, PKGBUILD...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard .SRCINFO metadata file for the AUR package stoat-server. It defines package metadata, dependencies, sources, and checksums. No executable code or malicious patterns are present. The use of `sha256sums = SKIP` for the VCS source is normal for AUR packages tracking a tag. All other sources have pinned checksums. There are no suspicious network requests, obfuscated commands, or unexpected file operations. The file is safe.
</details>
<evidence>
</evidence>
<summary>Standard AUR .SRCINFO file with no malicious content.</summary>
</security_assessment>

[0/16] Reviewing .SRCINFO, README.arch.md, PKGBUILD, redis-rs-never-type.patch...
[1/16] Reviewing README.arch.md, PKGBUILD, redis-rs-never-type.patch...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR .SRCINFO file with no malicious content.
LLM auditresponse for redis-rs-never-type.patch:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a patch (diff) for a Rust library source file (`src/script.rs`). The change explicitly assigns the result of `self.load_cmd().query(con)?` to a typed variable (`let _: String`), suppressing compiler warnings about unused return values. No network requests, obfuscation, system modifications, or any other suspicious activity is present. The patch represents a routine code cleanup and is consistent with standard development practices.
</details>
<evidence>
</evidence>
<summary>
Routine code cleanup patch; no security concerns.
</summary>
</security_assessment>

[1/16] Reviewing README.arch.md, PKGBUILD, redis-rs-never-type.patch, stoat-Revolt.toml...
[2/16] Reviewing README.arch.md, PKGBUILD, stoat-Revolt.toml...
+ Reviewed redis-rs-never-type.patch. Status: SAFE -- Routine code cleanup patch; no security concerns.
LLM auditresponse for README.arch.md:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is documentation (README.arch.md) for the stoat-server AUR package. It contains only descriptive text about installation, upgrade notes, configuration, and maintenance procedures. No executable code, obfuscated content, or suspicious operations are present. All mentioned commands (`makepkg`, `systemctl`, `systemd-tmpfiles`, etc.) are standard Arch Linux tools used for package building and service management, described in a documentation context. The file does not perform any network requests, data exfiltration, or system modifications on its own. The security note about Git tags and SKIP checksums is an honesty/hygiene observation, not malicious behavior.
</details>
<evidence></evidence>
<summary>A standard README with no malicious code.</summary>
</security_assessment>

[2/16] Reviewing README.arch.md, PKGBUILD, stoat-Revolt.toml, stoat-api.service...
[3/16] Reviewing PKGBUILD, stoat-Revolt.toml, stoat-api.service...
+ Reviewed README.arch.md. Status: SAFE -- A standard README with no malicious code.
LLM auditresponse for stoat-Revolt.toml:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard TOML configuration template for a Stoat server (a Revolt chat server variant). It contains placeholder values for database connections, RabbitMQ credentials, S3 endpoints, and domain names. No executable code, no obfuscation, no network requests, and no system modifications are present. The comments clearly indicate it is a template that requires manual configuration and is not intended for production use as-is. There are no signs of malicious activity or supply-chain attack vectors.</details>
<evidence></evidence>
<summary>Benign configuration template with placeholders; no malicious code.</summary>
</security_assessment>

[3/16] Reviewing PKGBUILD, stoat-Revolt.toml, stoat-api.service, stoat-crond.service...
[4/16] Reviewing PKGBUILD, stoat-api.service, stoat-crond.service...
+ Reviewed stoat-Revolt.toml. Status: SAFE -- Benign configuration template with placeholders; no malicious code.
LLM auditresponse for stoat-crond.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the stoat-server package. It defines a service that runs the `revolt-crond` binary with proper security hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`). There are no suspicious network requests, obfuscated code, or dangerous operations. The `ExecStartPre` runs a local helper script `/usr/lib/stoat/wait-api`, which is a normal packaging pattern. The service uses the `stoat` user and group, and sets a reasonable restart policy. No red flags are present.
</details>
<evidence>
</evidence>
<summary>Standard systemd unit, no malicious behavior.</summary>
</security_assessment>

[4/16] Reviewing PKGBUILD, stoat-api.service, stoat-crond.service, stoat-events.service...
[5/16] Reviewing PKGBUILD, stoat-api.service, stoat-events.service...
+ Reviewed stoat-crond.service. Status: SAFE -- Standard systemd unit, no malicious behavior.
LLM auditresponse for stoat-api.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd unit file for the stoat-api service. It declares a normal service lifecycle: it starts `/usr/bin/revolt-delta` as the main process and runs a local helper script `/usr/lib/stoat/wait-api` after startup. No network downloads, encoded payloads, file exfiltration, or unexpected system modifications are present. The file only contains service metadata, environment settings, and standard hardening directives (ProtectSystem, PrivateTmp, MemoryDenyWriteExecute, NoNewPrivileges, UMask=0077), all of which are consistent with legitimate packaged services.

The helper script referenced by `ExecStartPost` is not included in this file, so no judgment can be made about its contents. Based solely on the provided unit file, there is no evidence of malicious behavior or supply-chain tampering.
</details>
<evidence>
</evidence>
<summary>
Standard systemd service unit with no suspicious operations; SAFE.</summary>
</security_assessment>

[6/16] Reviewing PKGBUILD, stoat-events.service...
+ Reviewed stoat-api.service. Status: SAFE -- Standard systemd service unit with no suspicious operations; SAFE.
[6/16] Reviewing PKGBUILD, stoat-events.service, stoat-file-server.service...
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD is a standard Rust application build script for the AUR. It fetches the official upstream source from `github.com/stoatchat/stoatchat.git` at a pinned tag, fetches Rust dependencies with `cargo fetch --locked`, and compiles the project with `cargo build --frozen`.  

The only non-trivial operation is patching a pinned revision of the `redis-rs` git dependency to fix a Rust compiler compatibility issue (&quot;patch old redis-rs for newer Rust&quot;).  The script defensively verifies that the file to be patched matches the expected content before applying the patch and fails the build if the content does not match either the pre-patch or already-patched form.  This is a security-conscious practice that prevents silent application of the patch to an unexpected or altered upstream version.  

All file operations are scoped to `$srcdir` and `$pkgdir`, there are no network requests beyond the declared upstream source and standard Cargo registries, no obfuscated code, no unauthorized system modifications, and no execution of untrusted downloaded code.  The package is clearly SAFE.
</details>
<evidence></evidence>
<summary>Standard Rust PKGBUILD, no security issues found.</summary>
</security_assessment>

[7/16] Reviewing stoat-events.service, stoat-file-server.service...
+ Reviewed PKGBUILD. Status: SAFE -- Standard Rust PKGBUILD, no security issues found.
[7/16] Reviewing stoat-events.service, stoat-file-server.service, stoat-gifbox.service...
LLM auditresponse for stoat-events.service:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `stoat-events.service` is a standard systemd service unit file for the Stoat.chat events component. It defines a service that runs `/usr/bin/revolt-bonfire` with appropriate user/group isolation (`User=stoat`, `Group=stoat`) and standard hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`). The `ExecStartPre` runs `/usr/lib/stoat/wait-api`, a likely legitimate helper script within the package. There is no evidence of malicious commands, obfuscated code, network requests, or exfiltration attempts. The file follows normal packaging practices for a systemd service.
</details>
<evidence></evidence>
<summary>Clean systemd service file with no malicious indicators.</summary>
</security_assessment>

[7/16] Reviewing stoat-events.service, stoat-file-server.service, stoat-gifbox.service, stoat-proxy.service...
[8/16] Reviewing stoat-file-server.service, stoat-gifbox.service, stoat-proxy.service...
+ Reviewed stoat-events.service. Status: SAFE -- Clean systemd service file with no malicious indicators.
LLM auditresponse for stoat-proxy.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the stoat-proxy service. It defines the service executable as `/usr/bin/revolt-january`, sets environment variables, restart behavior, and applies common hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`). No unexpected commands, network operations, file manipulations, or obfuscated code are present. The file contains only declarative configuration and does not exhibit any signs of malicious activity.
</details>
<evidence>
</evidence>
<summary>Standard systemd service file, no security issues.</summary>
</security_assessment>

[8/16] Reviewing stoat-file-server.service, stoat-gifbox.service, stoat-proxy.service, stoat-pushd.service...
[9/16] Reviewing stoat-file-server.service, stoat-gifbox.service, stoat-pushd.service...
+ Reviewed stoat-proxy.service. Status: SAFE -- Standard systemd service file, no security issues.
LLM auditresponse for stoat-gifbox.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the `stoat-gifbox` component of the stoat-server package. It defines a simple service that runs a binary (`/usr/bin/revolt-gifbox`) with a pre‑execution script (`/usr/lib/stoat/wait-api`). The file includes conventional hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`) and standard restart logic. There are no signs of malicious code such as obfuscated commands, unexpected network requests, data exfiltration, or execution of untrusted content. The behavior is entirely consistent with normal packaging and intended application functionality.
</details>
<evidence>
</evidence>
<summary>Standard service unit with no malicious content.</summary>
</security_assessment>

[10/16] Reviewing stoat-file-server.service, stoat-pushd.service...
+ Reviewed stoat-gifbox.service. Status: SAFE -- Standard service unit with no malicious content.
[10/16] Reviewing stoat-file-server.service, stoat-pushd.service, stoat-voice-ingress.service...
LLM auditresponse for stoat-file-server.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the stoat-server package. It defines a service that runs the `revolt-autumn` binary as a dedicated user/group with appropriate hardening options (ProtectSystem, PrivateTmp, MemoryDenyWriteExecute, NoNewPrivileges). There are no network requests, obfuscated code, dangerous commands (eval, curl, wget, etc.), or any operations beyond defining service execution parameters. The file follows normal packaging practices and contains no evidence of malicious behavior.
</details>
<evidence></evidence>
<summary>Standard systemd service file, no malicious code.</summary>
</security_assessment>

[11/16] Reviewing stoat-pushd.service, stoat-voice-ingress.service...
+ Reviewed stoat-file-server.service. Status: SAFE -- Standard systemd service file, no malicious code.
[11/16] Reviewing stoat-pushd.service, stoat-voice-ingress.service, stoat-wait-api...
LLM auditresponse for stoat-wait-api:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a simple readiness-check script. It waits for a local HTTP endpoint (127.0.0.1:14702) using curl with `--noproxy '*'`, a bounded timeout, and a user-configurable wait duration. The script performs no downloads, no code execution from remote sources, no system modification, no data exfiltration, and no obfuscation. It only polls a local service and exits based on the result.
</details>
<evidence>
</evidence>
<summary>
Benign local readiness check; no malicious behavior or injected code found.
</summary>
</security_assessment>

[12/16] Reviewing stoat-pushd.service, stoat-voice-ingress.service...
+ Reviewed stoat-wait-api. Status: SAFE -- Benign local readiness check; no malicious behavior or injected code found.
[12/16] Reviewing stoat-pushd.service, stoat-voice-ingress.service, stoat.conf...
LLM auditresponse for stoat-pushd.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the `stoat-pushd` component. It defines typical service configuration: dependencies (`network-online.target`, `stoat-api.service`), a pre-start script (`wait-api`), and the main binary (`revolt-pushd`). The file includes common hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`) that are recommended security practices. There is no obfuscated code, no network downloads, no unusual commands, and no file operations outside of expected systemd behavior. The unit is consistent with legitimate packaging for a service-based application.
</details>
<evidence></evidence>
<summary>Standard systemd service unit, no malicious content.</summary>
</security_assessment>

[12/16] Reviewing stoat-pushd.service, stoat-voice-ingress.service, stoat.conf, stoat.tmpfiles...
[13/16] Reviewing stoat-voice-ingress.service, stoat.conf, stoat.tmpfiles...
+ Reviewed stoat-pushd.service. Status: SAFE -- Standard systemd service unit, no malicious content.
LLM auditresponse for stoat-voice-ingress.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This file is a systemd service unit definition for the **stoat-voice-ingress** service. It contains no obfuscated code, no network-downloading commands, no dangerous operations, and no attempts to exfiltrate data or execute unexpected external code.  

The unit defines a standard service that runs `/usr/bin/revolt-voice-ingress` as the `stoat` user, with reasonable hardening options (`ProtectSystem=yes`, `PrivateTmp=true`, `MemoryDenyWriteExecute=true`, `NoNewPrivileges=true`). The `ExecStartPre` runs `/usr/lib/stoat/wait-api`, an internal helper that does not fetch anything from the network. All paths are within the package's own installed layout and pose no supply-chain risk.  

There are no encoded strings, no references to external hosts, and no commands that could be abused for privilege escalation or data theft. The file is a straightforward, well‑structured service unit consistent with ordinary packaging practices.
</details>
<evidence></evidence>
<summary>Standard systemd unit, no malicious content.</summary>
</security_assessment>

[14/16] Reviewing stoat.conf, stoat.tmpfiles...
+ Reviewed stoat-voice-ingress.service. Status: SAFE -- Standard systemd unit, no malicious content.
LLM auditresponse for stoat.tmpfiles:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard systemd-tmpfiles configuration snippet. It creates a directory `/etc/stoat` with restrictive permissions (0750, owner root, group stoat) and adjusts the permissions of a configuration file inside it. This is a common and expected packaging practice for services that require controlled access to their configuration. There is no executable code, no network activity, no obfuscation, and no deviation from standard packaging practices.
</details>
<evidence></evidence>
<summary>Declarative tmpfiles config; no malicious content.</summary>
</security_assessment>

[15/16] Reviewing stoat.conf...
+ Reviewed stoat.tmpfiles. Status: SAFE -- Declarative tmpfiles config; no malicious content.
LLM auditresponse for stoat.conf:
<security_assessment>
<decision>SAFE</decision>
<details>
The file `stoat.conf` contains a single line that defines a system user for the Stoat daemon using a standard user configuration format (commonly used by `sysusers.d` on systemd-based systems). The line `u stoat - &quot;Stoat daemons user&quot;` creates a system user named `stoat` with no UID specified and a description. This is a normal and expected practice for system services that need to run under a dedicated user account. There is no evidence of malicious behavior, obfuscation, or unexpected operations.
</details>
<evidence>
</evidence>
<summary>Standard daemon user definition; no malicious content.</summary>
</security_assessment>

[16/16] Reviewing ...
+ Reviewed stoat.conf. Status: SAFE -- Standard daemon user definition; no malicious content.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 43,767
  Completion Tokens: 10,002
  Total Tokens: 53,769
  Total Cost: $0.005739
  Execution Time: 49.44 seconds

Final Status: SAFE


No issues found.
