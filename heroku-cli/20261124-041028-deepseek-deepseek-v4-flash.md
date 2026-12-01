---
package: heroku-cli
pkgver: 11.14.0
pkgrel: 1
result: safe
model: deepseek/deepseek-v4-flash
provider: custom
aur_sleuth_rev: 48bb78819ef708de1067f28dd4b611a071d07c21
prompt_tokens: 10199
completion_tokens: 1531
total_tokens: 11730
cost: 0.00119349
execution_time: 37.38
files_reviewed: 3
files_skipped: 0
maintainer_files: 3
source_fetch: not_attempted
upstream_files: 0
upstream_named_files: 0
unpinned_sources: 0
injection_attempts: 0
date: 2026-11-24T04:10:28Z
file_verdicts:
  - file: .gitignore
    status: safe
    summary: "Standard gitignore file: no security concerns."
  - file: .SRCINFO
    status: safe
    summary: Standard AUR metadata, no security issues.
  - file: PKGBUILD
    status: safe
    summary: Standard PKGBUILD with no malicious behavior found.
---

Materializing heroku-cli from local mirror...
Materialized heroku-cli
Analyzing heroku-cli AUR package with deepseek/deepseek-v4-flash
Performing initial audit of PKGBUILD to ensure that we can safely run `makepkg`
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD contains only standard top-level variable assignments (pkgname, pkgver, source, checksums, etc.) and function definitions (prepare, package). No command substitutions, backticks, or calls to dangerous commands (curl, wget, eval) exist at the global scope. Since `makepkg --printsrcinfo` only sources the top-level code and does not execute the function bodies, there is no risk of malicious execution during this step. The content is consistent with a legitimate AUR PKGBUILD for the Heroku CLI.
</details>
<evidence></evidence>
<summary>No top-level execution; safe to parse.</summary>
</security_assessment>

+ Initial PKGBUILD audit complete -- No top-level execution; safe to parse.
Reviewing the 3 file(s) in the AUR repository.
Reviewing the AUR repository's files...
[0/3] Reviewing .SRCINFO...
[0/3] Reviewing .SRCINFO, .gitignore...
[0/3] Reviewing .SRCINFO, .gitignore, PKGBUILD...
LLM auditresponse for .gitignore:
<security_assessment>
<decision>SAFE</decision>
<details>
The file is a standard `.gitignore` used to exclude build artifacts (`src/`, `pkg`, `*.pkg.tar*`, `/v*.*.*.tar.gz`, `cli/`) from version control. It contains no executable code, network requests, obfuscation, or any operations that could be malicious. This is a routine packaging file with no security implications.
</details>
<evidence>
</evidence>
<summary>Standard gitignore file: no security concerns.</summary>
</security_assessment>

[1/3] Reviewing .SRCINFO, PKGBUILD...
+ Reviewed .gitignore. Status: SAFE -- Standard gitignore file: no security concerns.
LLM auditresponse for .SRCINFO:
<security_assessment>
<decision>SAFE</decision>
<details>
The .SRCINFO file is standard AUR metadata describing the heroku-cli package. It specifies a pinned source from GitHub (commit tag v11.14.0), includes checksums, and declares normal dependencies. There are no embedded scripts, no network calls, no obfuscated content, and no deviation from expected packaging practices. The description "with forced auto-update removed" is merely a note about upstream behavior and does not indicate malicious intent. The file is safe.
</details>
<evidence></evidence>
<summary>Standard AUR metadata, no security issues.</summary>
</security_assessment>

[2/3] Reviewing PKGBUILD...
+ Reviewed .SRCINFO. Status: SAFE -- Standard AUR metadata, no security issues.
LLM auditresponse for PKGBUILD:
<security_assessment>
<decision>SAFE</decision>
<details>
The PKGBUILD follows standard Arch packaging practices for a Node.js application. The source is pinned to a specific commit from the official Heroku CLI GitHub repository with verified checksums. The `prepare()` function performs routine operations: disabling the auto-update plugin (as stated in the package description), installing npm dependencies, building, and pruning. The `package()` function copies the built artifacts into the package directory and installs shell completions. No suspicious network requests, obfuscated code, dangerous commands, or unexpected file manipulations are present. The build process (`npm install`, `npm run build`) is normal for a Node.js package and downloads dependencies from npm, which is expected.
</details>
<evidence></evidence>
<summary>Standard PKGBUILD with no malicious behavior found.</summary>
</security_assessment>

[3/3] Reviewing ...
+ Reviewed PKGBUILD. Status: SAFE -- Standard PKGBUILD with no malicious behavior found.
Reviewed all the AUR repository's files.
Audit complete! Result: No issues found
API Usage Summary
  Models: deepseek/deepseek-v4-flash
  Prompt Tokens: 10,199
  Completion Tokens: 1,531
  Total Tokens: 11,730
  Total Cost: $0.001193
  Execution Time: 37.38 seconds

Final Status: SAFE


No issues found.
