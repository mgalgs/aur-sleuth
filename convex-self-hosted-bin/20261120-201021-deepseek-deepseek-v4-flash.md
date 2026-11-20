---
package: convex-self-hosted-bin
pkgver: 20261116.g80befbc
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 17801
completion_tokens: 4296
total_tokens: 22097
cost: 0.00237537
execution_time: 28.82
files_reviewed: 6
files_skipped: 0
maintainer_files: 6
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-20T20:10:21Z
file_verdicts:
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata file with no security concerns.
  - file: convex-backend
    status: safe
    summary: Safe wrapper script with no malicious behavior.
  - file: convex-backend.service
    status: safe
    summary: Standard systemd service file, no malicious content.
  - file: convex-dashboard.Caddyfile
    status: safe
    summary: Standard local static file server config.
  - file: PKGBUILD
    status: safe
    summary: Standard prebuilt binary PKGBUILD with pinned hashes, no malicious behavior.
  - file: convex-dashboard.service
    status: safe
    summary: Standard systemd service unit for Convex dashboard
---

Materializing convex-self-hosted-bin from local mirror...
Materialized convex-self-hosted-bin
Analyzing convex-self-hosted-bin AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only top-level variable assignments (including array definitions for sources and checksums) and a single function definition `package() {}`. There are no command substitutions, backtick expressions, eval calls, or any other code constructs that would execute arbitrary commands at source time. The `source` array defines the package's upstream artifacts from the project's own GitHub releases; no unexpected remote hosts are involved. Running `makepkg --printsrcinfo` simply sources this file, which is safe.
</details>
<evidence></evidence>
<summary>No top-level dangerous code.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level dangerous code.
Reviewing the 6 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/6] Reviewing .SRCINFO...
[0/6] Reviewing .SRCINFO, PKGBUILD...
[0/6] Reviewing .SRCINFO, PKGBUILD, convex-backend...
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is a standard metadata file for an AUR package. It defines sources, checksums, and dependencies for the `convex-self-hosted-bin` package. All download URLs point to the official GitHub repository of the project (github.com/convex/convex-backend) over HTTPS, and each source has a corresponding SHA-256 checksum for integrity verification. There are no embedded commands, obfuscated data, or references to unexpected hosts. The file content is consistent with normal packaging practices and contains no evidence of malicious or dangerous behavior.
</details>
<evidence>
</evidence>
<summary>Standard AUR metadata file with no security concerns.</summary>
</security_assessment>

[1/6] Reviewing PKGBUILD, convex-backend...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata file with no security concerns.
[1/6] Reviewing PKGBUILD, convex-backend, convex-backend.service...
LLM auditresponse for convex-backend:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard wrapper script for the `convex-local-backend` binary. It reads an instance secret from a file (defaulting to `/etc/convex/instance-secret`), validates its format, and passes it to the backend as a command-line argument. The script requires the user to explicitly set `CONVEX_ALLOW_SECRET_IN_ARGV=yes` to proceed, which acknowledges the known risk of secrets in process arguments. There are no network requests, no downloads, no obfuscated code, and no unexpected file operations. The script only executes the official binary from `/usr/bin/convex-local-backend` with controlled flags. This is normal packaging practice for a service that needs a secret for authentication.
</details>
<evidence></evidence>
<summary>Safe wrapper script with no malicious behavior.</summary>
</security_assessment>

[1/6] Reviewing PKGBUILD, convex-backend, convex-backend.service, convex-dashboard.Caddyfile...
[2/6] Reviewing PKGBUILD, convex-backend.service, convex-dashboard.Caddyfile...
+ Reviewed convex-backend. Status: SAFE -- Safe wrapper script with no malicious behavior.
LLM auditresponse for convex-backend.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the convex-self-hosted backend. It defines a service that runs the `/usr/lib/convex/convex-backend` binary under a dynamic user, with restrictive umask, a dedicated state directory, and a credential file loaded from `/etc/convex/instance-secret`. No suspicious or malicious directives (such as `ExecStartPre`, `ExecStop`, network commands, or arbitrary shell execution) are present. The file follows typical packaging practices for a daemon service and does not exhibit any behavior indicative of a supply-chain attack.
</details>
<evidence>
</evidence>
<summary>Standard systemd service file, no malicious content.</summary>
</security_assessment>

[2/6] Reviewing PKGBUILD, convex-backend.service, convex-dashboard.Caddyfile, convex-dashboard.service...
LLM auditresponse for convex-dashboard.Caddyfile:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard Caddy configuration file for serving a local dashboard application. It binds to loopback interfaces (127.0.0.1 and localhost), disables the admin API and persistent config, and serves static files from a package directory (`/usr/share/convex/dashboard`). There are no network requests to external hosts, no code execution, no file operations beyond serving static content, and no obfuscation. This is entirely consistent with normal AUR packaging practices for a web-based application.
</details>
<evidence></evidence>
<summary>Standard local static file server config.</summary>
</security_assessment>

[3/6] Reviewing PKGBUILD, convex-dashboard.Caddyfile, convex-dashboard.service...
+ Reviewed convex-backend.service. Status: SAFE -- Standard systemd service file, no malicious content.
[4/6] Reviewing PKGBUILD, convex-dashboard.service...
+ Reviewed convex-dashboard.Caddyfile. Status: SAFE -- Standard local static file server config.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
This PKGBUILD packages prebuilt binaries from the official Convex backend GitHub releases (convex/convex-backend). It fetches the binaries, a dashboard zip, license file, systemd services, and a Caddyfile from the project's own upstream release assets. All downloads are integrity-checked with pinned SHA256 sums, ensuring that the exact expected content is used. The package() function simply installs the prebuilt binary into /usr/bin, additional support files into /usr/lib/convex and /usr/lib/systemd/system/, and extracts the dashboard zip into /usr/share/convex/dashboard using bsdtar. There is no code execution outside of the standard install commands, no network requests beyond the upstream release URLs declared in the source array, no obfuscated strings, no eval, no remote script execution, and no modification of system files unrelated to the package. The maintenance script (if any) is not present; the PKGBUILD itself contains only standard packaging operations. All practices observed are consistent with a normal, well-formed AUR PKGBUILD for a prebuilt binary package with integrity verification.
</details>
<evidence>
</evidence>
<summary>Standard prebuilt binary PKGBUILD with pinned hashes, no malicious behavior.</summary>
</security_assessment>

[5/6] Reviewing convex-dashboard.service...
+ Reviewed PKGBUILD. Status: SAFE -- Standard prebuilt binary PKGBUILD with pinned hashes, no malicious behavior.
LLM auditresponse for convex-dashboard.service:
<security_assessment>
<decision>SAFE</decision>
<details>
This is a standard systemd service unit file for the Convex self-hosted dashboard. It correctly declares dependencies (`Wants=` and `After=`), uses `DynamicUser=yes` for security isolation, sets a runtime directory and home directory, and launches Caddy with a configuration file from the package's own installation path. There are no suspicious commands, network requests, obfuscated code, or unexpected file operations. The file follows normal packaging practices for a service unit.
</details>
<evidence></evidence>
<summary>Standard systemd service unit for Convex dashboard</summary>
</security_assessment>

[6/6] Reviewing ...
+ Reviewed convex-dashboard.service. Status: SAFE -- Standard systemd service unit for Convex dashboard
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 17,801
  Completion Tokens: 4,296
  Total Tokens: 22,097
  Total Cost: $0.002375
  Execution Time: 28.82 seconds

Final Status: SAFE


No issues found.
