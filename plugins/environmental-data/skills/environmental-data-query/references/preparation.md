# Prepare environmental-data and continue the query

Expected CLI: environmental-data 0.9.7. This package's installation.json pins the exact archive, installer and SHA256 for each platform. Native plugin installation installs instructions, not necessarily a binary.

1. Discover the command with command -v environmental-data (POSIX) or Get-Command environmental-data (PowerShell). Also consider the normal per-user entry: $HOME/.local/bin/environmental-data or $env:LOCALAPPDATA/Programs/EnvironmentalData/bin/environmental-data.exe.
2. Before executing an existing entry, establish ownership from the managed versioned manifest, binary SHA256 and source/publisher scope. Never execute an unknown same-name program to identify it. Preserve unrelated entries; use independent install/bin directories and the verified absolute path when ownership is unknown.
3. If missing/outdated, read installation.json; select this OS/architecture and download the pinned installer into a new empty directory. Use a separate installation root for a legacy aggregate program. Verify its full SHA256 using shasum -a 256 / sha256sum or Get-FileHash -Algorithm SHA256. Read the verified script before execution. From outside the download directory run sh <absolute-script-path> or powershell.exe -NoProfile -File <absolute-script-path>. Do not pipe downloads into a shell or change execution policy. An available verified native archive can be installed manually only within host permissions, retaining manifest, LICENSE, NOTICE and bin together.
4. Use the host's existing permissions; request only a genuinely necessary approval. Do not change global profiles, credentials or another application's settings. Use the same trusted absolute path throughout, or add only its verified directory to this session's PATH. Execute version and info --json and compare the program/version/scope to installation.json; then read search --help and lookup --help.
5. Complete authentication below when required, then continue the pending original request. Do not substitute a webpage factor for a failed CLI query.

## Sign in and resume the query

Run environmental-data whoami --json to check the signed-in account and delegation. Doctor uses the same live identity endpoint. An API key takes priority; unset QUERYING_LCA_DATASETS_API_KEY for device authorization.

For a person run environmental-data login. For delegated offline access run environmental-data login --agent. Login waits for approval or expiry and prints the URL and user code on stderr without opening a browser. Show the clickable URL and code only to the account owner in this conversation, then collect the original process result, verify the identity and resume the query. If denied or expired, stop and report the result.

Sign in again after an old SSO session. The CLI rotates credentials in ~/.config/querying-lca-datasets/credentials.json (0600), or under an absolute XDG_CONFIG_HOME. environmental-data logout revokes the device grant before removing the file. Restricted data indicates a permissions decision, not a request to sign in again.


