---
description: "Reference for the open-source SFTPGo configuration file: all settings for SFTP, FTP/S, WebDAV, HTTP, storage backends, rate limiting, and more."
---

# Configuration file

The default configuration file is [sftpgo.json](https://github.com/drakkan/sftpgo/blob/main/sftpgo.json){:target="_blank"}. It is divided into the following sections.

## Common

Configuration parameters for the `common` section.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `idle_timeout` | integer | `15` | Time in minutes after which an idle client is disconnected. A session is also closed after the time-based access restrictions of its account no longer allow it. The minimum is `1`: `0` or a negative value is replaced with the default, `15`. |
| `upload_mode` | integer | `0` | Upload behavior flags. Can be combined (see below). The atomic modes `1` and `2` apply to local storage, the encrypted filesystem and the SFTP backend without buffering. |
| `setstat_mode` | integer | `0` | `0`: normal mode (permission/owner/time change requests are executed). `1`: ignore mode (requests are silently ignored). `2`: ignore if not supported (permission/owner changes are silently ignored for cloud filesystems, executed for local/SFTP). |
| `rename_mode` | integer | `0` | `0`: renaming non-empty directories is not allowed for cloud storage providers (S3, GCS, Azure Blob). `1`: enable recursive renames for these providers. Recursive renames may be slow and are not atomic; partial renames and incorrect quota updates are possible on error. At `1` the entries of a renamed directory are authorized individually, so a rename stops after moving part of the tree when one of them is refused. |
| `symlink_mode` | integer | `0` | Read for compatibility, without effect: clients cannot create symbolic links. A value other than `0` logs a warning at startup. See [Symbolic links and permissions](#symbolic-links-and-permissions). |
| `resume_max_size` | integer | `0` | Maximum file size in bytes for which upload resume is allowed on S3 and Azure Blob, whose objects cannot be modified: SFTPGo rewrites the entire file on resume. `0` means resume is disabled. Google Cloud Storage always supports resume. |
| `proxy_protocol` | integer | `0` | [HAProxy PROXY protocol](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt){:target="_blank"} support. Supported for SSH/SFTP, FTP/S and the HTTP and WebDAV bindings that set `proxy_mode` to `1`. See modes below. |
| `proxy_allowed` | list of strings | empty | IP addresses and ranges allowed to send the proxy header. If `proxy_protocol` is `1`, connections from unlisted IPs are accepted but the header is ignored. If `proxy_protocol` is `2`, connections from unlisted IPs are rejected, except those in `proxy_skipped`. |
| `proxy_skipped` | list of strings | empty | IP addresses and ranges for which the proxy header is not read. |
| `startup_hook` | string | empty | Absolute path to a program or an HTTP URL to invoke (via GET) when SFTPGo starts. Services may not yet be available when this hook runs. |
| `post_connect_hook` | string | empty | Absolute path to a command or HTTP URL to notify. See [Post-connect hook](post-connect-hook.md) for details. |
| `post_disconnect_hook` | string | empty | Absolute path to a command or HTTP URL to notify. See [Post-disconnect hook](post-disconnect-hook.md) for details. |
| `max_total_connections` | integer | `0` | Maximum number of concurrent client connections. `0` means unlimited. |
| `max_per_host_connections` | integer | `20` | Maximum concurrent client connections from the same IP. If the defender is enabled, exceeding this limit generates `score_limit_exceeded` events, and repeat offenders can be automatically banned. The same value limits the concurrent sessions of a single SSH connection and the directories that SFTP clients from the same IP keep open at once. `0` means unlimited. |
| `allowlist_status` | integer | `0` | Set to `1` to enable the allow list. When enabled, only listed IPs/networks can access configured services; all other connections are dropped before authentication. Populate the list (via WebAdmin or REST API) before enabling. |
| `allow_self_connections` | integer | `0` | Allow users on this instance to use other users/virtual folders on the same instance as a storage backend. Set to `1` to enable. Only enable if you understand the implications. |
| `umask` | string | empty | File mode creation mask (e.g., `002`). Leave blank to use the system default. Supported on *NIX platforms only. |
| `server_version` | string | empty | Customize the advertised software version. `short` hides the version number; any other value falls back to the default. |
| `tz` | string | empty | Time zone for the EventManager scheduler and time-based access restrictions. Set to `local` for server local time; otherwise UTC is used. |

:information_source: The per-user `max_sessions` limit and the per-host and total connection caps are checked and applied without atomic coordination. Under bursts of near-simultaneous connections, the active count can briefly exceed the configured limit by a small number of connections before the rejection logic catches up. The window is narrow (no I/O between check and increment), so this is a hard cap only on average — not a strict hard cap on instantaneous peaks. If you need a strict atomic cap (e.g. to protect a downstream resource sized exactly to the limit), set the value below your target peak to leave headroom.

#### How per-directory permissions apply

A path gets the permissions of the deepest configured directory that matches it, falling back to `/`. Wildcards are supported, `/incoming/*` matches any directory within `/incoming`, and a path without wildcards takes precedence over wildcard paths at the same depth. When more than one wildcard path matches a directory at the same depth, the longest one applies, and between paths of the same length the first in byte order, where uppercase letters sort before lowercase ones: `/customers/*-archive` applies to `/customers/acme-archive`, not `/customers/*`. Length does not measure how specific a path is, `/data/[a-z]*` is longer than `/data/a*`: prefer wildcard paths that do not overlap.

A rename consults the rename permissions of the parent directory of both paths: `rename`, or `rename_files` and `rename_dirs` according to what the renamed path holds. A rename onto an existing file requires `overwrite`, and a rename onto an existing directory is refused. Moving an entry is what the rename permissions govern and creating one is what `upload` and `create_dirs` govern, so `rename` on a directory lets content be moved into it and out of it. A moved entry is then governed by the permissions of its destination: grant `rename` in a directory only where its entries may leave it.

Three permission pairs are selected by what the path holds: `rename_files` and `rename_dirs` by what the renamed path holds, `delete_files` and `delete_dirs` the same way, and `upload` and `overwrite` by whether the target name is already taken. Granting `rename` or `delete` covers both kinds and removes the distinction; granting a pair unevenly is most predictable when nothing the account can do in those paths creates an entry of the other kind.

SFTPGo completes or undoes an upload by name: a refused upload is removed or, if it continued an existing file, can be truncated to the previous size, and with the atomic [`upload_mode`](#upload_mode-flags) flags a temporary file is renamed to the requested name. These operations act on the file that has that name at that time. This is part of the `upload` permission and does not require `delete` or `rename`. A server-side copy writes directly to the destination name, whatever the `upload_mode`: if it fails, the partial file is removed in the same way. A WebDAV `COPY` is handled as an upload.

For a directory that only receives files, `list` and `upload` are enough, and the existing files stay in place. Add `overwrite` only if clients must replace files or resume uploads. With `upload_mode` set to `1`, an upload that replaces a file leaves the existing one in place until it completes, while an upload that continues a file, such as a resume, works on the file itself: see the [`upload_mode` flags](#upload_mode-flags) for what is kept if it fails. Some clients upload to a temporary name, such as `.filepart`, and rename the file at the end: disable this behavior in the client or, if that is not possible, add `rename` only in the directory that receives the uploads and keep the other files elsewhere. For example:

- `/`: `list`
- `/incoming`: `list`, `upload`, and `rename` only if the client needs it
- `/reports`: `list`, `download`

Renaming a directory carries the entries it holds, so they are authorized against both paths. When a per-directory permission that restricts renaming applies inside either tree, or a file pattern filter governs one of the two paths and not the other, the entries are authorized one at a time: the backends that move the contents individually (S3, Google Cloud Storage and Azure Blob with `rename_mode: 1`) check each entry as it moves, and the backends that carry the whole tree in a single operation, the local filesystem included, refuse the rename. Move the contents, or configure the same permissions and filters on both paths, and the directory is renamed in one operation.

On the cloud storage backends directories are derived from the object keys and the names of missing parent directories are not matched against the file pattern filters: an allowed upload, directory creation or server-side copy can bring into existence a parent directory whose name is denied.

Per-directory permissions, path-based filters and every other setting keyed on a path are evaluated when the operation is processed, against the state observed at that time; concurrent operations on the same path are not serialized. An operation made of several steps, such as an upload, a server-side copy or a rename performed as a copy followed by a delete, refers to its files by name at each step: if another operation changes what a name holds in the meantime, the remaining steps apply to what has that name at that time.

#### Names that reach the same entry

A storage can resolve several spellings of a name to one file or directory. On Windows and macOS, by default, names that differ only in letter case reach the same entry. Windows also resolves the short names a volume generates and names followed by dots or spaces, macOS the different Unicode normalizations of a name. Remote servers, network shares and object storage services follow naming rules of their own.

On local storage on Windows and macOS, encrypted variant included, per-directory permissions and file pattern filters are looked up as follows:

- a name that differs from a configured path only in the letter case of ASCII letters gets the settings of that path: those configured for `/private` apply to `/PRIVATE` and `/Private/sub`;
- a name and a configured path that differ otherwise are compared through the identity the storage reports for the two entries, on Windows when both have letters outside ASCII, on macOS when at least one has. Those configured for `/étude` apply to `/ÉTUDE` when the storage resolves it to that directory;
- on Windows, short names in their usual form, with a `~`, and names ending with a dot or a space are refused for every operation: a short name is reported as missing, a name ending with a dot or a space as not allowed.

Pairs in which only one of the two has letters outside ASCII are not compared on Windows: a storage that resolves a name outside ASCII to an entry whose name has only ASCII letters, or the reverse, lets that name reach the entry with its own settings. NTFS and ReFS volumes keep such names apart; for other volumes and for network shares see [Local filesystem](localfs.md).

Wildcard paths in per-directory permissions are compared with their ASCII letters in lowercase on the same storage, so write ranges with letters of one case (`[a-z]` or `[A-Z]`); letters outside ASCII are compared as written in the component that holds the wildcard and in those after it: for a directory whose settings must hold for every spelling of its name, use a path without wildcards. Two wildcard paths that do not overlap elsewhere can overlap there: `/Data/*` and `/da*a/x` both match `/Data/x`, and `/Data/*` applies. File pattern filters are stored in lowercase and compared with the name in lowercase on every platform and storage. Both are comparisons of text: a spelling that the storage resolves to the same entry while its lowercase form differs, such as another Unicode normalization of a name, is not matched by them. To keep files out of a user's reach, place them where the user has no access, with per-directory permissions or virtual folders, rather than relying on a pattern.

:warning: File pattern filters match names, not content: a rule that denies `*.exe` matches the name only, and the same content uploaded as `*.txt` is allowed. Use them to control names, and a synchronous [custom action](custom-actions.md) or [Event Manager](eventmanager.md) action on uploads to inspect content.

On any other storage, local storage on Linux included, per-directory permissions and the paths of file pattern filters are matched against the requested path as written, and the storage decides which spellings reach the same entry. A storage that ignores letter case, such as a Linux directory with case folding enabled, a network share mounted on Linux, a remote server running on Windows or an object storage service that keeps its keys on such a file system, lets another spelling of a restricted directory reach it with the settings of the path as written. To make restrictions independent of the storage's naming rules, map each area that needs different settings to its own [virtual folder](virtual-folders.md): a folder is reached only through its exact mount path.

On local storage on Windows and macOS, keep the configuration unambiguous:

- Use one spelling per directory in permissions, file pattern filters and mount paths, across user and group settings too. Permissions and file pattern filters are each mapped onto the spellings written in them, so a permission on `/Contracts` and a file pattern filter on `/contracts` both apply to every spelling. Within one of them a request is mapped onto one spelling of the directory, and the paths written under another spelling are not reached: with `/Contracts` and `/contracts/sub` in the permissions, `/CONTRACTS/sub` gets the permissions of `/Contracts`, not those of `/contracts/sub`. Group settings are combined with those of the user as written, so a group and a user that spell a directory differently in the same setting are in this case.
- Write each configured path with long names, in the spelling the storage holds: configured paths are compared as written, so a path written with a short name or through a link is a different path.
- A spelling of a virtual folder's mount path other than the configured one names a directory of the parent storage, not the folder. When settings are defined for the mount path or for a path below it, such a spelling is refused.
- Renaming a directory to a name that can only be compared through the storage with the per-directory permissions and file pattern filters configured in the target directory is refused, since the target does not exist before the rename. Create the directory and move the contents into it.
- Every directory named by a configured path must be readable by the account SFTPGo runs as: when one of them cannot be read, the other names compared with it through the storage are refused.
- A directory or a volume set to distinguish letter case, such as a case-sensitive APFS volume or a Windows directory configured with `fsutil file setCaseSensitiveInfo`, is treated like the default: a name that differs from a configured path only in the case of ASCII letters gets that path's settings. Give directories that need different settings distinct names.
- On Windows, a short name is recognized by its form: up to eight characters with an optional extension of up to three, containing a `~` followed by a letter or a digit. Do not assign short names in another form, and keep short-name generation disabled on volumes that generate them without `~`.
- A configured path with letters outside ASCII can be compared through the storage only once its directory exists: an operation authorized while the directory is missing runs with the settings of the parent.

#### Copy and move onto the same entry

A copy, a move or an Event Manager action that would overwrite or replace its own source is refused. Whether the target is another name of the source is decided as follows:

- local storage, on every platform: from the identity the storage reports for each file and directory;
- SFTP and HTTP storage: by the path as written;
- S3, Google Cloud Storage and Azure Blob: by the object key as written, and two folders are the same storage only when they name the same bucket or container.

On local storage where the two names reach the same entry, a rename that only changes the letter case of a name, such as `report.txt` to `Report.txt`, renames the entry in place: it needs no `overwrite` permission.

A copy into a directory inside its own source under another name stops with an error when it reaches the target, keeping what was copied until then; on storage that cannot tell, it stops at the maximum directory depth instead. On local storage, a directory moved into a virtual folder mapped inside the directory itself stops with an error, and the entries moved until then stay inside the source tree. Storage that does not report a unique, persistent identity for each file, such as some network shares, cannot tell two names of one file apart: a copy of a file onto another name of itself is then not refused and empties the file. The checks run before the operation, so an entry another session creates or replaces in the meantime is not seen. Keep the source and the target of copies, moves and actions in separate directories, and do not map two virtual folders onto overlapping locations of the same storage.

#### When account changes take effect

Account settings are read when a session starts: the account is loaded from the data provider, the settings of the [groups](groups.md) it belongs to are merged, and the result governs that session. A change to a user, to an administrator, or to a group they belong to, is applied the next time the account is loaded. A session already established keeps the settings it started with, for as long as it lasts, and an operation already authorized is not authorized again while it runs. A login still in progress when the change is made, for example an SSH client that has not yet completed authentication, can complete with the settings loaded when it started: once established, it is listed among the active sessions and can be closed. How long a session lasts depends on the protocol and on the client: an SFTP or FTP connection can remain open long after a change. An OIDC session reloads the account when it is renewed with the Identity Provider, at the expiration of the IdP token.

Deleting a user through the WebAdmin or the REST API closes the sessions it has open at once. An account that is disabled, deleted or past its expiration date loses its open sessions within a few minutes, whatever made the change, an [inactivity rule](eventmanager.md) or another instance of a cluster included. Other updates leave the sessions open unless the update asks otherwise: the WebAdmin user page offers **Disconnect the user after the update**, and the REST API accepts `PUT /users/{username}?disconnect=1`. Changing a group has no equivalent option. Active sessions can be closed at any time from the Connections page or through the REST API, and [`token_validation`](#http-server) governs whether a Web Client, WebAdmin or REST API token issued before a change remains usable. In a cluster, a session served by another instance is closed through a request to that [instance](#node). For SFTP, SCP and SSH commands, closing a session closes the SSH connection that carries it, with all its channels.

Deleting a user removes the account, not its files: they stay on the storage, and a new user with the same home directory or the same storage settings finds them. The home directory generated from `users_base_dir` is the same also for usernames that the storage treats as the same name, for example `Bob` and `bob` on Windows and macOS, see [Local filesystem](localfs.md). Before assigning such a username to another person, move or delete the files.

To apply a change to what is already connected, change the account and then close its sessions.

#### Symbolic links and permissions

Symbolic links exist on the local filesystem and SFTP backends; cloud object storage (S3, Azure Blob, Google Cloud Storage) has no symbolic links, so this section applies to those two backends. Clients cannot create symbolic links: SFTPGo serves the links present on the storage as part of the layout the administrator provides, whether placed there on the host, by a tool working on the storage directly or by clients of earlier versions. Most file operations **dereference** a symbolic link: reading, writing, and metadata changes act on the link's *target*, not on the link node. Deleting or renaming a link, by contrast, acts on the link node itself, not on its target. Per-directory permissions are evaluated at the path the client requests, so a link placed in one directory that points into another runs operations under the permissions of the link's directory while acting on the target. A link stored with a relative target resolves from the directory that holds it: renaming the link, or a directory that contains it, changes where it leads. Keep links out of the trees whose directories carry different per-directory permissions.

A [sub-path mount](virtual-folders.md#sub-path-mounts) on the local backend is opened inside its folder: links on the sub-path are followed while they stay inside the folder, and a sub-path leading outside it reports an error on every operation of that mount while the rest of the account keeps working. The home directory and the mapped path of a folder are served from wherever their path leads, links included, so keep the directories that lead to them under administrative control, see [Local filesystem](localfs.md). On the [SFTP backend](sftpfs.md#path-confinement) a sub-path is resolved from the folder's prefix, when other than `/`.

`symlink_mode` and the `create_symlinks` permission are read for compatibility and have no effect, so existing configurations and backups load unchanged; a `symlink_mode` other than `0` logs a warning at startup. To give users a directory outside their home, or to share one between users, map it as a [virtual folder](virtual-folders.md); a [sub-path](virtual-folders.md#sub-path-mounts) serves part of a folder.

The links clients created with earlier versions remain on the storage: list them, for example with `find /srv/sftpgo -type l`, or `dir /AL /S` on Windows, which also lists junctions, and remove the ones that are not intended, in particular inside home directories, below the mapped paths of virtual folders and on the remote accounts of SFTP users and folders.

:information_source: On the local filesystem, including its encrypted variant, paths are resolved within the accessible area as part of each operation, one component at a time: a symbolic link resolving outside of it makes the operation fail, and a link with an absolute target is never followed, wherever it points. On the SFTP backend the path is validated and then operated on in separate steps; see [Path confinement](sftpfs.md#path-confinement) for the residual limits that apply there.

:warning: Per-directory permissions and path-based filters configure how a single user moves through its own home: different areas of one tree can carry different access. They enforce as configured on a trusted layout, evaluated against the path the client requests. A redirection placed beneath the root — a symbolic link, an alias or a mount on the storage — is followed under the requesting path's permissions, so a more restricted area can be reached through a more permissive path. Where such a restriction must hold, keep the layout free of these redirections and provision the tree so its structure reflects the boundaries intended.

:information_source: More generally, SFTPGo trusts the storage. What the storage reports — the structure it presents, the names it returns, the file types and the metadata it declares — is taken as authoritative, and the restrictions above are layered on top of it. Content written to the storage outside SFTPGo, by another tool or directly on the filesystem, is served as it is reported. A requested path uses both `/` and `\` as directory separators, on every protocol, and restrictions apply to the path as read, so the names SFTPGo creates never contain `\`. An entry whose name contains `\` is left out of directory listings, since a request reads `\` as a separator: removing the directory that holds it deletes the rest of its contents and keeps the directory. Rename or delete such an entry directly on the storage.

:information_source: A public share exposes the shared paths as a boundary of the same kind as the path-based restrictions above: it is evaluated on the virtual path requested through the share link. A symbolic link beneath a shared path is dereferenced, so its target is served through the share even when it sits elsewhere in the owner's tree.

#### `upload_mode` flags

| Flag | Description |
| ------ | ------------- |
| `0` | **Standard**: files are uploaded directly to the requested path. |
| `1` | **Atomic**: files are uploaded to a temporary path and renamed on success. On error, the temporary file is deleted. Avoids serving partial files. An upload that replaces an existing file is written to a new temporary file: the existing file stays available, unchanged, until the upload completes and is kept if it fails. An upload that continues an existing file, a resume or a write that keeps its content such as an OpenSSH `scp` upload, starts from that file, which is moved to the temporary path: if the upload fails, the whole file is deleted. Use `2` to keep it. |
| `2` | **Atomic with resume**: same as atomic, but on error the temporary file is renamed to the requested path (not deleted), allowing clients to resume; the partial file replaces the previous version of the file. On the encrypted filesystem errors are handled as with `1`, since an incomplete encrypted file is unreadable. If both `1` and `2` are provided, `2` takes precedence. |
| `4` | Store partial files for the S3 backend: an interrupted upload stores the data received at the final path, replacing the existing file, so the client can resume it. Without this flag an interrupted upload stores nothing. |
| `8` | Same as `4`, for the Google Cloud Storage backend. |
| `16` | Same as `4`, for the Azure Blob backend. |

:information_source: Flags add up, for example `2` + `4` = `6`. To resume interrupted uploads on S3, Google Cloud Storage and Azure Blob set the flag of the backend.

#### `proxy_protocol` modes

| Mode | Description |
| ------ | ------------- |
| `0` | Disabled. |
| `1` | :warning: Deprecated, it will be removed in a future version: use `2` and list the clients that connect directly in `proxy_skipped`. The proxy header is optional. The server reads the first bytes of each connection to look for it, so a client that waits for the server to speak first, as FTP clients do, receives the welcome message after up to 10 seconds. Headers from IP addresses outside `proxy_allowed` are ignored. Connections from the IP addresses and networks in `proxy_skipped` are served without reading the header. |
| `2` | Recommended. Connections from the IP addresses in `proxy_allowed` must send the proxy header. Connections from the IP addresses and networks in `proxy_skipped` are served without reading the header: list there the clients that connect directly. Connections from any other IP address are rejected. |

#### `actions`

External action hooks for file operations. See [Custom Actions](custom-actions.md) for details.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `execute_on` | list of strings | empty | Trigger conditions. Valid values: `pre-download`, `download`, `first-download`, `pre-upload`, `upload`, `first-upload`, `pre-delete`, `delete`, `rename`, `mkdir`, `rmdir`, `ssh_cmd`, `copy`. Leave empty to disable actions. |
| `execute_sync` | list of strings | empty | Actions from `execute_on` to execute synchronously. The `pre-*` actions are always synchronous. Synchronous execution means SFTPGo will not return a result to the client until the hook completes. |
| `hook` | string | empty | Absolute path to a command or HTTP URL to invoke. |

#### `metadata`

Configuration for Cloud Storage backend metadata.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `read` | integer | `0` | Set to `1` to read metadata before downloading files from Cloud Storage backends and make it available in notification events. |

#### `defender`

Defender configuration for automatic banning of misbehaving clients. See [Defender](defender.md) for details.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `enabled` | boolean | `false` | Enable the defender. |
| `driver` | string | `memory` | `memory` or `provider`. The `provider` driver stores events in the data provider (supported for MySQL, PostgreSQL, and CockroachDB), allowing shared state across multiple SFTPGo instances. For a single instance, `memory` is much faster. |
| `ban_time` | integer | `30` | Ban duration in minutes. |
| `ban_time_increment` | integer | `50` | Percentage of `ban_time` added to the ban of a host at each connection it opens while banned, and at each of its HTTP and WebDAV requests; the extension is at least one minute. Minimum value `1`. |
| `threshold` | integer | `15` | Score at which a host is banned. |
| `score_invalid` | integer | `2` | Score for invalid login attempts (e.g., non-existent user accounts). |
| `score_valid` | integer | `1` | Score for valid login attempts (e.g., existing user accounts with wrong password). |
| `score_limit_exceeded` | integer | `3` | Score for hosts that exceeded rate limits or per-host connection limits. |
| `score_no_auth` | integer | `0` | Score for SSH and FTP connections closed before a login attempt. |
| `observation_time` | integer | `30` | Time window in minutes for tracking client errors. A host is banned when its score reaches the threshold within this period. |
| `entries_soft_limit` | integer | `100` | Ignored for the `provider` driver. |
| `entries_hard_limit` | integer | `150` | For the `memory` driver, the number of banned IPs and host scores kept in memory varies between the soft and hard limits. For the `provider` driver, this limits the number of entries returned when listing all defender hosts. |

#### `defender.login_delay`

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `success` | integer | `0` | Milliseconds to pause before allowing a successful login. `0` means disabled. |
| `password_failed` | integer | `1000` | Milliseconds to pause before reporting a failed password, interactive or public key login. `0` means disabled. |

#### `rate_limiters`

List of rate limiter configurations. See [Rate Limiting](rate-limiting.md) for details.

Each entry in the list has the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `average` | integer | `0` | Maximum allowed rate. `0` means disabled. |
| `period` | integer | `1000` | Period in milliseconds. The effective rate is `average / period`. |
| `burst` | integer | `1` | Maximum number of requests allowed in an arbitrarily small time window. |
| `type` | integer | `2` | `1`: global rate limiter (independent of source host). `2`: per-IP rate limiter. |
| `protocols` | list of strings | all | Protocols to apply the limiter to. Available: `SSH`, `FTP`, `DAV`, `HTTP`. |
| `generate_defender_events` | boolean | `false` | If `true` and the defender is enabled and this is a per-IP limiter, a defender event is generated each time the limit is exceeded. |
| `entries_soft_limit` | integer | `100` | Soft limit for per-IP rate limiters kept in memory. |
| `entries_hard_limit` | integer | `150` | Hard limit. The number of per-IP rate limiters in memory varies between the soft and hard limits. |

#### `event_manager`

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `enabled_commands` | list of strings | empty | Absolute paths to system commands that can be executed through the EventManager. :warning: The list limits which programs an action can start, not the arguments and environment variables the action passes to them: an enabled program that uses its arguments or environment to run other programs or load code (shells, interpreters, scripts, dynamically linked executables, tools such as `find`, `tar` or `rsync`) lets administrators with the `*` permission run arbitrary code as the SFTPGo service account. Enable only programs designed to run with arguments and environment variables chosen by these administrators, or trust them with the service account. |

## ACME

Automatic Certificate Management Environment (ACME) protocol configuration. To obtain certificates for the first time, configure the ACME protocol and run the `sftpgo acme run` command or use the WebAdmin UI. The SFTPGo service handles automatic renewal of certificates for the configured domains.

Configuration parameters for the `acme` section:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `domains` | list of strings | empty | Domains for which to obtain certificates. To have a single certificate valid for multiple domains, separate names with commas or spaces (e.g., `example.com,www.example.com`). An empty list disables the ACME protocol. |
| `email` | string | empty | Email used for registration and recovery contact. |
| `key_type` | string | `4096` | Key type for private keys. Supported values: `2048` (RSA 2048), `3072` (RSA 3072), `4096` (RSA 4096), `8192` (RSA 8192), `P256` (EC 256), `P384` (EC 384). |
| `certs_path` | string | `certs` | Directory for storing certificates and related data. Can be absolute or relative to the configuration directory. |
| `ca_endpoint` | string | `https://acme-v02.api.letsencrypt.org/directory` | ACME Certificate Authority endpoint URL. |
| `renew_days` | integer | `30` | Number of days before expiration at which to renew the certificate. |

#### `http01_challenge`

Configuration for the `HTTP-01` challenge type.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `80` | Port for the HTTP-01 challenge. This challenge is expected to run on port 80. If you use a different port, you must proxy the path `/.well-known/acme-challenge` from port 80 to the configured port. |
| `proxy_header` | string | empty | HTTP header to validate against when solving HTTP-based challenges behind a reverse proxy. Empty means `Host`. |
| `webroot` | string | empty | Absolute path to a webroot folder for HTTP-based challenges. When set, the built-in server is disabled (`port` is ignored) and the directory must be publicly served on port 80 with access to `.well-known/acme-challenge`. If both `webroot` is empty and `port` is `0`, the HTTP-01 challenge is disabled. |

#### `tls_alpn01_challenge`

Configuration for the `TLS-ALPN-01` challenge type.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `0` | Port for the TLS-ALPN-01 challenge. This challenge is expected to run on port 443. `0` disables TLS-ALPN-01. |

## SSH/SFTP server

Configuration parameters for the `sftpd` section:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `max_auth_tries` | integer | `0` | Maximum number of authentication attempts per connection. If set to a negative number, the number of attempts is unlimited. If set to zero, the number of attempts is limited to 6. |
| `host_keys` | list of strings | empty | Daemon's private host key paths (absolute or relative to the config directory). If empty, the daemon searches for or generates `id_rsa`, `id_ecdsa`, and `id_ed25519` keys inside the configuration directory. If you configure absolute paths to files named `id_rsa`, `id_ecdsa`, and/or `id_ed25519`, SFTPGo will try to generate these keys using default settings. |
| `host_certificates` | list of strings | empty | Public host certificate paths (absolute or relative to the config directory). A certificate's public key must match a private host key; otherwise it is silently ignored. |
| `host_key_algorithms` | list of strings | `rsa-sha2-256`, `rsa-sha2-512`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `ssh-ed25519`, `ssh-mldsa-44`, `ssh-mldsa-65`, `ssh-mldsa-87` | Public key algorithms the server accepts for host key authentication. Supported values: `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-rsa`, `ssh-ed25519`, `ssh-mldsa-44`, `ssh-mldsa-65`, `ssh-mldsa-87`. A host certificate is offered with the certificate algorithms that match the enabled algorithms of its key. |
| `kex_algorithms` | list of strings | `mlkem768x25519-sha256`, `curve25519-sha256`, `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group14-sha256`, `diffie-hellman-group-exchange-sha256` | KEX (Key Exchange) algorithms in preference order. Leave empty for defaults. Supported values: `mlkem768x25519-sha256`, `curve25519-sha256` (also enables alias `curve25519-sha256@libssh.org`), `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group14-sha256`, `diffie-hellman-group16-sha512`, `diffie-hellman-group14-sha1`, `diffie-hellman-group1-sha1`, `diffie-hellman-group-exchange-sha256`, `diffie-hellman-group-exchange-sha1`. SHA-512 based KEXs are disabled by default because they are slow. |
| `ciphers` | list of strings | `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`, `chacha20-poly1305@openssh.com`, `aes128-ctr`, `aes192-ctr`, `aes256-ctr` | Allowed ciphers in preference order. Leave empty for defaults. Supported values: `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`, `chacha20-poly1305@openssh.com`, `aes128-ctr`, `aes192-ctr`, `aes256-ctr`, `aes128-cbc`, `aes192-cbc`, `aes256-cbc`, `3des-cbc`, `arcfour256`, `arcfour128`, `arcfour`. :warning: Ciphers disabled by default are insecure; an active attacker can recover plaintext if you enable them. |
| `macs` | list of strings | `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-256` | MAC (Message Authentication Code) algorithms in preference order. Leave empty for defaults. Supported values: `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512-etm@openssh.com`, `hmac-sha2-512`, `hmac-sha1`, `hmac-sha1-96`. |
| `public_key_algorithms` | list of strings | `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-ed25519`, `sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`, `ssh-mldsa-44`, `ssh-mldsa-65`, `ssh-mldsa-87` | Public key algorithms the server accepts for client authentication. Supported values: `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-rsa`, `ssh-ed25519`, `sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`, `ssh-mldsa-44`, `ssh-mldsa-65`, `ssh-mldsa-87`. |
| `trusted_user_ca_keys` | list of strings | empty | Paths to public keys of certificate authorities trusted to sign user certificates for authentication. Paths can be absolute or relative to the configuration directory. A certificate grants access to the account named by the login name when the login name is one of its principals. The login name is matched against the usernames after the naming rules are applied and, with MySQL and MariaDB, according to the database collation, see `naming_rules` in the [data provider](#data-provider) section. A trusted certificate authority decides who can log in as each account: it must sign a principal only for the owner of the account with that name, and never sign for another person a principal equivalent to it under these rules. |
| `revoked_user_certs_file` | string | empty | Path to a JSON file containing revoked user certificate fingerprints (absolute or relative to the config directory). Example: `["SHA256:bsBRHC/xgiqBJdSuvSTNpJNLTISP/G356jNMCRYC5Es","SHA256:119+8cL/HH+NLMawRsJx6CzPF1I3xC+jpM60bQHXGE8"]`. The list can be reloaded on demand via `SIGHUP` on Unix or a `paramchange` request on Windows. |
| `opkssh_path` | string | empty | Absolute path to the `opkssh` binary for [OpenPubkey SSH](https://github.com/openpubkey/opkssh){:target="_blank"} integration. Ensure the SFTPGo service user has permissions to access the binary and its configuration files. Mutually exclusive with `trusted_user_ca_keys`. |
| `opkssh_checksum` | string | empty | Expected SHA256 checksum of the `opkssh` binary, verified at application startup. |
| `login_banner_file` | string | empty | Path to a login banner file (absolute or relative to the config directory). Contents are sent to the remote user before authentication. Leave empty to disable. |
| `enabled_ssh_commands` | list of strings | `md5sum`, `sha1sum`, `sha256sum`, `cd`, `pwd`, `scp` | List of enabled SSH commands. `*` enables all supported commands. [More information](ssh.md#ssh-commands). |
| `keyboard_interactive_authentication` | boolean | `true` | Whether keyboard interactive authentication is allowed. If no keyboard interactive hook or auth plugin is defined, the default behavior prompts for the user password followed by the one-time authentication code, if defined. |
| `keyboard_interactive_auth_hook` | string | empty | Absolute path to an external program or an HTTP URL to invoke for keyboard interactive authentication. See [Keyboard Interactive Authentication](keyboard-interactive.md) for details. |
| `password_authentication` | boolean | `true` | Set to `false` to disable password authentication. This also disables multi-step authentication (public key + password). Useful for public-key-only configurations when managing older clients that skip public key auth if password login is advertised. |

#### `bindings`

List of listener bindings for the SSH/SFTP server. Each entry supports the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `2022` | Port for serving SFTP requests. `0` disables the binding. |
| `address` | string | empty | Listen address. Leave blank to listen on all available network interfaces. |
| `apply_proxy_config` | boolean | `true` | If enabled, the common proxy configuration is applied to this binding. |

## FTP server

Configuration parameters for the `ftpd` section:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `banner_file` | string | empty | Path to a banner file (absolute or relative to the config directory). Contents are displayed when a client connects. Leave empty to disable. |
| `active_transfers_port_non_20` | boolean | `true` | Do not require port 20 for active data transfers. Enabling this allows running SFTPGo with fewer privileges. |
| `passive_port_range` | struct | `start: 50000`, `end: 50100` | Port range for passive data connections (keys: `start`, `end`). Random if not specified. |
| `passive_port_multiplexing` | boolean | `false` | Set to `true` to share the ports of `passive_port_range` among clients, routing each data connection to its client by source IP address. Passive mode then works with only a few exposed ports. Enable it only if you cannot expose a port range wide enough for your passive transfers. Requires a single FTP binding. See [Passive port multiplexing](ftp.md#passive-port-multiplexing). |
| `disable_active_mode` | boolean | `false` | Set to `true` to disable active FTP mode. |
| `enable_site` | boolean | `false` | Set to `true` to enable the FTP `SITE` command for `chmod`. |
| `hash_support` | integer | `0` | Set to `1` to enable FTP hash commands: `HASH`, `XCRC`, `MD5/XMD5`, `XSHA/XSHA1`, `XSHA256`, `XSHA512`. :warning: Calculating a hash requires reading the entire file. For remote backends this means downloading the file; for encrypted backends this means decrypting it. The read requires the `download` permission and is authorized by the `pre-download` action, if configured, but it does not count against the data transfer limits and it does not trigger the `download` and `first-download` events. The commands other than `HASH` also accept a byte range, and the hash of a few bytes reveals them: hash commands are meant for users who can download the file. Leave `hash_support` disabled if the data transfer quota or the download events must cover every read. |
| `certificate_file` | string | empty | TLS certificate for FTPS (absolute or relative to the config directory). |
| `certificate_key_file` | string | empty | Private key matching the above certificate (absolute or relative to the config directory). Both a certificate and key are required to enable explicit and implicit TLS. Files can be reloaded via `SIGHUP` on Unix or `paramchange` on Windows. Certificates are also polled for changes every 8 hours. |
| `ca_certificates` | list of strings | empty | Root certificate authorities used to verify client certificates. Each listed certificate is trusted as is: a client certificate chain that ends at a listed intermediate CA is not checked against the revocation lists of the CAs above it. To stop trusting a CA, remove it from this list and restart. |
| `ca_revocation_lists` | list of strings | empty | Revocation lists (one per root CA) used to check if a client certificate has been revoked. Can be reloaded via `SIGHUP` on Unix or `paramchange` on Windows. |

#### `bindings`

List of listener bindings for the FTP server. Each entry supports the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `0` | Port for serving FTP requests. `0` disables the binding. |
| `address` | string | empty | Listen address. Leave blank to listen on all available network interfaces. |
| `apply_proxy_config` | boolean | `true` | If enabled, the common proxy configuration is applied. :warning: The proxy header is expected on both control and data connections. |
| `tls_mode` | integer | `0` | TLS mode. `0`: accept both cleartext and encrypted sessions. `1`: TLS required for both control and data connections. `2`: implicit TLS. Ensure a proper TLS configuration is in place when setting a value other than `0`. |
| `certificate_file` | string | empty | Binding-specific TLS certificate (absolute or relative to the config directory). |
| `certificate_key_file` | string | empty | Binding-specific private key matching the above certificate (absolute or relative to the config directory). If not set, the global certificate and key are used, if any. |
| `min_tls_version` | integer | `12` | Minimum TLS version. `12`: TLS 1.2+, `13`: TLS 1.3, `10`: TLS 1.0, `11`: TLS 1.1. |
| `force_passive_ip` | string | empty | External IPv4 address for passive connections. Leave empty to auto-detect. Must be a valid IPv4 address if set. |
| `passive_host` | string | empty | Hostname for passive connections. Resolved on each passive connection request, which may introduce noticeable latency depending on DNS configuration. Enable only if you have a dynamic IP address. |
| `client_auth_type` | integer | `0` | Client certificate requirements. `0`: no client certificate required. `1`: require and verify a client certificate. `2`: request a client certificate and verify it if provided; the client may omit the certificate. At least one CA must be defined to verify client certificates: without one, client certificates are refused, so `1` rejects every client connecting over TLS and `2` accepts only TLS clients that send no certificate. |
| `tls_cipher_suites` | list of strings | empty | Cipher suites for TLS 1.2 and below. If empty, a default list of secure ciphers is used with hardware-performance-based preference order. TLS 1.3 cipher suites are not configurable. See supported [cipher suite names](https://github.com/golang/go/blob/master/src/crypto/tls/cipher_suites.go#L53){:target="_blank"}. Invalid names are silently ignored. Order matters: ciphers listed first are preferred. |
| `passive_connections_security` | integer | `0` | Security checks for passive data connections. `0`: require matching peer IP addresses for control and data connections. `1`: disable checks. :warning: When running FTP behind a proxy, you must enable the proxy protocol for both control and data connections. |
| `active_connections_security` | integer | `0` | Security checks for active data connections (same values as `passive_connections_security`). :warning: Disabling security checks makes the FTP service vulnerable to bounce attacks on active data connections. Change the default only on trusted/internal networks. |
| `debug` | boolean | `false` | If enabled, every FTP command is logged. :warning: This generates a large volume of logs. Enable only for investigating client compatibility issues; do not leave enabled in production. |

#### `passive_ip_overrides`

Nested within each binding. Allows returning a different passive IP based on the client IP address. Each entry has the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `networks` | list of strings | — | Networks in CIDR notation (e.g., `192.168.1.0/24`). |
| `ip` | string | empty | Passive IP to return if the client IP belongs to the defined networks. Empty means auto-detect. |

## WebDAV Server

Configuration parameters for the `webdavd` section:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `certificate_file` | string | empty | TLS certificate for WebDAV over HTTPS (absolute or relative to the config directory). |
| `certificate_key_file` | string | empty | Private key matching the above certificate (absolute or relative to the config directory). Both are required to enable HTTPS. Files can be reloaded via `SIGHUP` on Unix or `paramchange` on Windows. |
| `ca_certificates` | list of strings | empty | Root certificate authorities used to verify client certificates. Each listed certificate is trusted as is: a client certificate chain that ends at a listed intermediate CA is not checked against the revocation lists of the CAs above it. To stop trusting a CA, remove it from this list and restart. |
| `ca_revocation_lists` | list of strings | empty | Revocation lists (one per root CA) used to check if a client certificate has been revoked. Can be reloaded via `SIGHUP` on Unix or `paramchange` on Windows. Certificates are also polled for changes every 8 hours. |

#### `bindings`

List of listener bindings for the WebDAV server. Each entry supports the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `0` | Port for serving WebDAV requests. `0` disables the binding. |
| `address` | string | empty | Listen address. Leave blank to listen on all available network interfaces. |
| `enable_https` | boolean | `false` | Set to `true` and provide a certificate and key file to enable HTTPS for this binding. |
| `certificate_file` | string | empty | Binding-specific TLS certificate (absolute or relative to the config directory). |
| `certificate_key_file` | string | empty | Binding-specific private key matching the above certificate (absolute or relative to the config directory). If not set, the global certificate and key are used, if any. |
| `min_tls_version` | integer | `12` | Minimum TLS version. `12`: TLS 1.2+, `13`: TLS 1.3, `10`: TLS 1.0, `11`: TLS 1.1. |
| `client_auth_type` | integer | `0` | Client certificate requirements. `0`: no client certificate required. `1`: require and verify a client certificate. `2`: request a client certificate and verify it if provided; the client may omit the certificate. At least one CA must be defined to verify client certificates: without one, client certificates are refused, so `1` rejects every client connecting over TLS and `2` accepts only TLS clients that send no certificate. |
| `tls_cipher_suites` | list of strings | empty | Cipher suites for TLS 1.2 and below. If empty, a default list of secure ciphers is used with hardware-performance-based preference order. TLS 1.3 cipher suites are not configurable. See supported [cipher suite names](https://github.com/golang/go/blob/master/src/crypto/tls/cipher_suites.go#L53){:target="_blank"}. Invalid names are silently ignored. Order matters: ciphers listed first are preferred. |
| `tls_protocols` | list of strings | `http/1.1`, `h2` | HTTPS protocols in preference order. Supported values: `http/1.1`, `h2`. |
| `prefix` | string | empty | Prefix for WebDAV resources. If empty, resources are available at `/`. If defined, it must be an absolute URI (e.g., `/dav`). |
| `proxy_mode` | integer | `0` | Set to `1` to use the proxy protocol configuration from the `common` section instead of the proxy header configuration. |
| `proxy_allowed` | list of strings | empty | IP addresses and ranges allowed to set the client IP proxy header (e.g., `X-Forwarded-For`). Proxy headers from connections not in this list are silently ignored. |
| `client_ip_proxy_header` | string | empty | Client IP proxy header to trust (e.g., `X-Forwarded-For`, `X-Real-IP`). The header is read only from connections whose address is listed in `proxy_allowed`; otherwise the connection address is used. |
| `client_ip_header_depth` | integer | `0` | Position to trust in multi-value client IP headers (e.g., `X-Forwarded-For`), counting from the right. For `10.0.0.1,11.0.0.1,12.0.0.1,13.0.0.1`: depth `0` uses `13.0.0.1`, depth `1` uses `12.0.0.1`. Set to `-1` to trust the leftmost IP address. :warning: Using `-1` may have security implications and should only be used if your proxy has appropriate controls to prevent spoofed IP headers. |
| `disable_www_auth_header` | boolean | `false` | Set to `true` to omit the `WWW-Authenticate` header after an authentication failure; only the `401` status code will be sent. |

#### `cors`

CORS (Cross-Origin Resource Sharing) configuration. SFTPGo uses [Go CORS handler](https://github.com/rs/cors){:target="_blank"}; refer to upstream documentation for detailed field semantics and default values.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `enabled` | boolean | `false` | Set to `true` to enable CORS. |
| `allowed_origins` | list of strings | empty | Origins allowed to make cross-origin requests. |
| `allowed_methods` | list of strings | empty | HTTP methods allowed for cross-origin requests. |
| `allowed_headers` | list of strings | empty | Headers allowed in cross-origin requests. |
| `exposed_headers` | list of strings | empty | Headers exposed to the browser in cross-origin responses. |
| `allow_credentials` | boolean | `false` | Whether credentials (cookies, authorization headers) are allowed. |
| `max_age` | integer | `0` | Maximum time (in seconds) the preflight response can be cached. |
| `options_passthrough` | boolean | `false` | Whether OPTIONS requests are passed through to the application. |
| `options_success_status` | integer | `0` | HTTP status code for successful OPTIONS requests. |
| `allow_private_network` | boolean | `false` | Whether to allow private network access in CORS requests. |

#### `cache`

Cache configuration for the WebDAV server.

##### `cache.users`

Cache configuration for authenticated users.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `expiration_time` | integer | `0` | Expiration time in minutes for cached users. `0` means unlimited. |
| `max_size` | integer | `50` | Maximum number of users to cache. `0` means unlimited. |

##### `cache.mime_types`

MIME types configuration. The MIME type of a file is determined from its extension, using the custom mappings and then the MIME types known by the system. Files with an extension that is not mapped are reported as `application/octet-stream`.

##### `cache.mime_types.custom_mappings`

Additional MIME type mappings. This provides a platform-independent way to add a small number of extra mappings. For large lists, use your operating system's native method. Each entry has the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ext` | string | — | File extension including the dot (e.g., `.json`). |
| `mime` | string | — | MIME type (e.g., `application/json`). |

## Data provider

Supported configuration parameters for the `data_provider` section:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `driver` | string | `sqlite` | Supported drivers are `sqlite`, `mysql`, `postgresql`, `cockroachdb`, `bolt`, `memory`. |
| `name` | string | `sftpgo.db` | Database name. For `sqlite`, this can be a database name relative to the config dir or an absolute path to the SQLite database. For `memory`, this is the optional path (relative to the config dir or absolute) to a provider dump obtained via the `dumpdata` REST API. The dump is loaded at startup and can be reloaded on demand by sending a `SIGHUP` signal on Unix-based systems or a `paramchange` request to the running service on Windows. The `memory` provider does not modify the provided file, so quota usage and last login are not persisted. If you plan to use a SQLite database over a `cifs` network share (not recommended), you must use the `nobrl` mount option to avoid the `database is locked` error. Some users have reported that the `bolt` provider works fine over `cifs` shares. |
| `host` | string | empty | Database host. For `postgresql` and `cockroachdb` drivers, you can specify multiple hosts separated by commas. Leave empty for `sqlite`, `bolt`, and `memory`. |
| `port` | integer | `0` | Database port. Leave empty for `sqlite`, `bolt`, and `memory`. |
| `username` | string | empty | Database user. Leave empty for `sqlite`, `bolt`, and `memory`. |
| `password` | string | empty | Database password. Leave empty for `sqlite`, `bolt`, and `memory`. |
| `password_file` | string | empty | Path to a file containing the database password. Can be absolute or relative to the config dir. If not empty, takes precedence over `password`. |
| `sslmode` | integer | `0` | Used for `mysql` and `postgresql` drivers. `0` disables TLS. `1` requires TLS. `2` sets TLS mode to `verify-ca` (postgresql) or `skip-verify` (mysql). `3` sets TLS mode to `verify-full` (postgresql) or `preferred` (mysql). `4` sets TLS mode to `prefer` (postgresql only). `5` sets TLS mode to `allow` (postgresql only). |
| `root_cert` | string | empty | Path to the root certificate authority used to verify that the server certificate was signed by a trusted CA. |
| `disable_sni` | boolean | `false` | Allows opting out of Server Name Indication (SNI) for TLS connections. |
| `target_session_attrs` | string | empty | PostgreSQL and CockroachDB specific. Determines whether the session must have certain properties to be acceptable. Typically used with multiple host names to select the first acceptable alternative. Supported values: `any`, `read-write`, `read-only`, `primary`, `standby`, `prefer-standby`. If empty, `any` is assumed. If you explicitly set `any`, connections are randomly distributed among the specified hosts. |
| `client_cert` | string | empty | Path to the client certificate for two-way TLS authentication. |
| `client_key` | string | empty | Path to the client key for two-way TLS authentication. |
| `connection_string` | string | empty | Custom database connection string. If not empty, this is used instead of building one from the previous parameters. Leave empty for `bolt` and `memory`. |
| `sql_tables_prefix` | string | empty | Prefix for SQL tables. |
| `track_quota` | integer | `2` | Preferred mode to track user quota: `0` disables quota tracking (quota scan REST API does nothing). `1` updates quota on every upload or delete, even for users without quota restrictions. `2` updates quota on every upload or delete, but only for users with quota restrictions and for virtual folders (quota scan REST API can still be used for other users/folders). An upload is admitted against the usage recorded when it starts and is capped at the space left at that moment, so uploads running at the same time each see the same free space. A periodic check, about once a minute, stops the transfers that together exceed the quota, so a burst of concurrent uploads can momentarily exceed it by roughly what the client moves within that window. Once the usage is above the quota every further upload is refused. Allow a small margin when sizing tight quotas for clients that upload in parallel. The same applies to server-side copies, which are checked when they start and are not covered by the periodic check. The limits are checked against counters that [follow the storage approximately](eventmanager.md): schedule periodic quota resets to keep them aligned. If you need an exact limit on local storage, also use the quotas of the file system, for example XFS project quotas. |
| `delayed_quota_update` | integer | `0` | Number of seconds to accumulate quota updates. Accumulating updates can reduce data provider queries when uploads are frequent. A scheduled quota update is recommended regardless: quota is accounting kept by SFTPGo in software and is not enforced by the kernel or by the storage, so the stored counters are approximate by construction — for example a process killed mid-transfer, concurrent operations on the same files or directories, pre-actions or event actions that change files, files changed outside SFTPGo, or a bug in the accounting leave them off. Use the [event manager](eventmanager.md) to schedule periodic quota updates, preferably when the accounts are idle. The accumulated updates are stored at a graceful shutdown. `0` means immediate quota update. |
| `pool_size` | integer | `0` | Maximum number of open connections for `mysql` and `postgresql` drivers. `0` means unlimited. |
| `users_base_dir` | string | empty | Default base directory for users. If no home directory is defined when adding a new user, and this value is a valid absolute path, the user home directory is automatically set to `users_base_dir/<username>`. |
| `external_auth_hook` | string | empty | Absolute path to an external program or an HTTP URL to invoke for user authentication. See [External Authentication](external-auth.md) for details. Leave empty to disable. |
| `external_auth_scope` | integer | `0` | `0` means all supported scopes (passwords, public keys, and keyboard interactive). `1` passwords only. `2` public keys only. `4` keyboard interactive only. `8` TLS certificate. Flags can be combined (e.g., `6` means public keys and keyboard interactive). |
| `pre_login_hook` | string | empty | Absolute path to an external program or an HTTP URL to invoke to modify user details just before login. See [Dynamic user modification](dynamic-user-mod.md) for details. Leave empty to disable. |
| `post_login_hook` | string | empty | Absolute path to an external program or an HTTP URL to invoke to notify on login. See [Post-login hook](post-login-hook.md) for details. Leave empty to disable. |
| `post_login_scope` | integer | `0` | Scope for the post-login hook. `0` notifies on both failed and successful logins. `1` failed logins only. `2` successful logins only. |
| `check_password_hook` | string | empty | Absolute path to an external program or an HTTP URL to invoke to check user-provided passwords. See [Check password hook](check-password-hook.md) for details. Leave empty to disable. |
| `check_password_scope` | integer | `0` | Scope for the check password hook. `0` means all protocols. `1` SSH. `2` FTP. `4` WebDAV. Flags can be combined (e.g., `6` means FTP and WebDAV). |
| `password_caching` | boolean | `true` | Enables in-memory password caching. Verifying argon2id and bcrypt passwords is computationally expensive; caching reduces this cost. |
| `update_mode` | integer | `0` | Defines how the database is initialized/updated. `0` means automatically. `1` means manually using the `initprovider` sub-command. |
| `create_default_admin` | boolean | `false` | Automatically create the first admin account using the environment variables `SFTPGO_DEFAULT_ADMIN_USERNAME` and `SFTPGO_DEFAULT_ADMIN_PASSWORD`. You can also create the first admin by loading initial data. Has no effect if an admin account already exists. |
| `naming_rules` | integer | `5` | Naming rules for usernames, folders, groups, roles, and object names. `0` no rules. `1` allows any UTF-8 character (names are used in URIs for REST API and WebAdmin; without this, only unreserved URI characters are allowed: `ALPHA / DIGIT / - . _ ~`). `2` converts names to lowercase before saving/matching (enables case-insensitive matching), following the Unicode case mapping, which also maps a few non-ASCII letters to ASCII ones, such as the Kelvin sign `K` to `k`. `4` trims trailing and leading whitespace, Unicode spaces included, before saving/matching (required for WebAdmin to work properly). Flags can be combined (e.g., `3` means lowercase + any UTF-8). :warning: Enabling these options on existing installations may be backward incompatible; ensure all existing users respect the defined rules. Control characters, `/`, and `\` are never permitted. These rules govern the names of SFTPGo objects; the file and directory names on the storage backends are outside their scope. With MySQL and MariaDB, names are compared according to the database collation: the default collations ignore letter case and accents, so names that differ only in case or accents, such as `Alice`, `alice` and `Àlice`, reach the same user, admin, group, folder or other object, while SQLite, PostgreSQL and CockroachDB compare names exactly. Enable the lowercase rule (`2`, for example `7`) to make case handling consistent across providers. When names come from an external issuer, such as an SSH certificate authority, OpenID Connect or external authentication, a name equivalent to an account name under these rules and the database collation reaches that account, on every data provider: make sure the issuer never assigns equivalent names to different people. On MySQL/MariaDB, a database created with a case- and accent-sensitive collation such as `utf8mb4_bin` limits the equivalence to the naming rules. |
| `is_shared` | integer | `0` | Set to `1` if the data provider is shared across multiple SFTPGo instances. Only `MySQL`, `PostgreSQL`, and `CockroachDB` can be shared; this setting is ignored for other providers. When shared, active transfers are persisted in the database so disk-space and data-transfer quotas are enforced across all instances, and password reset requests and OIDC tokens/states are also persisted. Cross-instance quota enforcement is eventually consistent: each node publishes its in-flight transfer sizes to the database about once a minute and then stops transfers that would breach a quota, so concurrent uploads spread across nodes can momentarily exceed a quota by roughly the volume one node moves within that window. Allow a small margin when sizing tight quotas for multi-node workloads. |
| `backups_path` | string | `backups` | Path to the backup directory. Can be absolute or relative to the config dir. Arbitrary paths are not allowed for security reasons. |

#### actions

Configuration for commands or HTTP notifications triggered by provider events. See [Custom Actions](custom-actions.md) for details.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `execute_on` | list of strings | empty | Valid values: `add`, `update`, `delete`. The `update` action is not fired for internal updates such as last login or quota fields. |
| `execute_for` | list of strings | empty | Provider objects that trigger the action. Valid values: `user`, `folder`, `group`, `admin`, `api_key`, `share`, `event_action`, `event_rule`, `role`, `ip_list_entry`, `configs`. |
| `hook` | string | empty | Absolute path to the command to execute or HTTP URL to notify. |

#### password_hashing

Configuration for password hash generation. SFTPGo can verify passwords in several formats and uses `bcrypt` by default to hash plain-text passwords before storing them.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `algo` | string | `bcrypt` | Algorithm for hashing passwords. Available: `argon2id`, `bcrypt`. For bcrypt, the `$2a$` prefix is used. |

**argon2_options** -- Options for the argon2id hashing algorithm. Higher `memory` and `iterations` values increase security but also computational cost. On multi-core machines, increasing `parallelism` can reduce runtime without reducing cost.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `memory` | unsigned integer | `65536` | Amount of memory used by the algorithm (in kibibytes). |
| `iterations` | unsigned integer | `1` | Number of iterations over the memory. |
| `parallelism` | unsigned 8-bit integer | `2` | Number of threads (or lanes) used by the algorithm. |

**bcrypt_options** -- Options for the bcrypt hashing algorithm.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `cost` | integer | `10` | Cost parameter (valid range: 4--31). |

#### password_validation

Password validation rules. Any value set to `0` disables the corresponding check.

The `admins` and `users` sub-sections behave differently:

- **`admins`** — minimum password entropy enforced for admin accounts. Admin accounts have no per-admin password fields, so this value is always enforced.
- **`users`** — fallback minimum entropy for protocol-user passwords, used when neither the user nor the primary group defines a `password_strength`.

**admins** -- Minimum password rules enforced for SFTPGo admin accounts. There is no way to override this value per admin.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `min_entropy` | float | `0` | Minimum password entropy. [More details](https://github.com/wagslane/go-password-validator#what-entropy-value-should-i-use){:target="_blank"}. `0` means disabled (any password accepted). |

**users** -- Default password rules for SFTPGo protocol users.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `min_entropy` | float | `0` | Default minimum password entropy when the user and primary group do not set `password_strength`. |

#### node

Node-specific configuration for inter-node communication. If your provider is shared across multiple nodes, nodes can exchange information to present a uniform view for node-specific data (e.g., active connections from all nodes). Nodes connect to each other using the REST API.

:information_source: Inter-node communication provides a uniform *view* of the cluster; it does not pool *enforcement*. Resource and concurrency limits — such as per-user `max_sessions`, bandwidth limits, the per-host and total connection caps, and rate limits — are scoped to a single node: each node enforces them independently against the traffic it serves and does not coordinate them with other nodes, unless a setting is explicitly documented as cluster-wide. Plan capacity accordingly: a per-node limit of N can allow up to N times the number of nodes across the cluster.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `host` | string | empty | IP address or hostname that other nodes can use to connect to this node via REST API. Empty means inter-node communication is disabled. |
| `port` | integer | `0` | Port that other nodes can use to connect to this node via REST API. |
| `proto` | string | `http` | Supported values: `http`, `https`. For `https`, the HTTP client configuration is used (e.g., mutual TLS authentication). |

---

## HTTP server

Supported configuration parameters for the `httpd` section (REST API, WebAdmin, WebClient):

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `templates_path` | string | `templates` | Path to the HTML web templates. Can be absolute or relative to the config dir. |
| `static_files_path` | string | `static` | Path to the static files for the web interface. Can be absolute or relative to the config dir. If both `templates_path` and `static_files_path` are empty, the built-in web interface is disabled. |
| `openapi_path` | string | `openapi` | Path to the directory containing the OpenAPI schema and default renderer. Can be absolute or relative to the config dir. If empty, the OpenAPI schema and renderer are not served regardless of the `render_openapi` directive. |
| `web_root` | string | empty | Base URL for the web admin and client interfaces. If empty, resources are available at the root (`/`) URI. Must be an absolute URI or it will be ignored. |
| `certificate_file` | string | empty | Certificate for HTTPS. Can be absolute or relative to the config dir. |
| `certificate_key_file` | string | empty | Private key matching the above certificate. Can be absolute or relative to the config dir. If both certificate and key are provided, HTTPS can be enabled for the configured bindings. Certificate and key files can be reloaded on demand by sending a `SIGHUP` signal on Unix-based systems or a `paramchange` request to the running service on Windows. Certificates are also polled for changes every 8 hours. |
| `ca_certificates` | list of strings | empty | Root certificate authorities used to verify client certificates. Each listed certificate is trusted as is: a client certificate chain that ends at a listed intermediate CA is not checked against the revocation lists of the CAs above it. To stop trusting a CA, remove it from this list and restart. |
| `ca_revocation_lists` | list of strings | empty | Revocation lists (one per root CA) to check if a client certificate has been revoked. Can be reloaded on demand via `SIGHUP` (Unix) or `paramchange` (Windows). |
| `signing_passphrase` | string | empty | Passphrase used to derive the signing key for JWT and CSRF tokens. If empty, a random signing key is generated each time SFTPGo starts. Consider rotating it periodically for added security. |
| `signing_passphrase_file` | string | empty | Path to a file containing the signing passphrase. Can be absolute or relative to the config dir. If not empty, takes precedence over `signing_passphrase`. |
| `token_validation` | integer | `0` | Defines how JWT tokens and cookies are validated. By default (`0`) every token and cookie, including public share cookies and CSRF tokens, must be presented from the same IP address it was issued for; `1` removes this IP-match requirement. `2` also re-validates admin and user tokens/cookies against the account's last-update time, so any change to an admin or user account invalidates the tokens and cookies issued before it; this check applies to admin and user sessions, OIDC sessions included, not to public share cookies. An account rewritten at every login, for example by an IdP account check that updates it, ends its other sessions at each login. Flags can be combined (for example `3`). |
| `cookie_lifetime` | integer | `20` | Duration in minutes for WebAdmin and WebClient cookies. Cookies are automatically refreshed on user activity (maximum duration: 12 hours). OIDC sessions follow the expiration of the token issued by the Identity Provider (IdP); a token issued without an expiration is renewed with the IdP after this duration. Maximum allowed value: `720`. |
| `share_cookie_lifetime` | integer | `120` | Duration in minutes for public sharing cookies. A browser session for a share remains valid for this duration even after the share password changes; delete the share to revoke access immediately. Maximum allowed value: `720`. |
| `jwt_lifetime` | integer | `20` | Duration in minutes for REST API tokens. Maximum allowed value: `720`. |
| `max_upload_file_size` | integer | `0` | Maximum request body size, in bytes, for Web Client/API HTTP upload requests. `0` means no limit. |
| `hide_support_link` | boolean | `false` | If set, the link to the [sponsors section](https://github.com/drakkan/sftpgo?tab=readme-ov-file#sponsors){:target="_blank"} is not displayed on the setup screen. |

#### bindings

Each binding is a struct with the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `port` | integer | `8080` | Port used for serving HTTP requests. |
| `address` | string | empty | Leave blank to listen on all available network interfaces. On *NIX systems, you can specify an absolute path to listen on a Unix-domain socket. |
| `enable_web_admin` | boolean | `true` | Set to `false` to disable the built-in web admin for this binding. Requires `templates_path` and `static_files_path` to be defined. |
| `enable_web_client` | boolean | `true` | Set to `false` to disable the built-in web client for this binding. Requires `templates_path` and `static_files_path` to be defined. |
| `enable_rest_api` | boolean | `true` | Set to `false` to disable the REST API for this binding. |
| `enabled_login_methods` | integer | `0` | :warning: DEPRECATED: use `disabled_login_methods`. Defines available login methods for the WebAdmin and WebClient UIs. `0` means any configured method (username/password and OIDC if enabled). `1` OIDC for WebAdmin. `2` OIDC for WebClient. `4` login form for WebAdmin. `8` login form for WebClient. Flags can be combined. |
| `disabled_login_methods` | integer | `0` | Defines disabled login methods. `0` means all methods are enabled. `1` OIDC for WebAdmin. `2` OIDC for WebClient. `4` login form for WebAdmin. `8` login form for WebClient. `16` admin token endpoint for REST API. `32` user token endpoint for REST API. `64` admin API key login. `128` user API key login. Flags can be combined (e.g., `252` allows only OIDC login for both WebClient and WebAdmin). |
| `enable_https` | boolean | `false` | Set to `true` and provide both a certificate and a key file to enable HTTPS for this binding. |
| `certificate_file` | string | empty | Binding-specific TLS certificate. Can be absolute or relative to the config dir. |
| `certificate_key_file` | string | empty | Binding-specific private key matching the above certificate. Can be absolute or relative to the config dir. If not set, the global ones are used (if any). |
| `min_tls_version` | integer | `12` | Minimum TLS version. `10` TLS 1.0, `11` TLS 1.1, `12` TLS 1.2, `13` TLS 1.3. |
| `client_auth_type` | integer | `0` | Set to `1` to require client certificate authentication in addition to JWT/Web authentication. At least one certificate authority must be defined. |
| `tls_cipher_suites` | list of strings | empty | Supported cipher suites for TLS 1.2 and below. If empty, a default list of secure cipher suites is used. TLS 1.3 cipher suites are not configurable. See supported [cipher suite names](https://github.com/golang/go/blob/master/src/crypto/tls/cipher_suites.go#L53){:target="_blank"}. Invalid names are silently ignored. Order matters (listed first = preferred). |
| `tls_protocols` | list of strings | `http/1.1`, `h2` | HTTPS protocols in preference order. Supported values: `http/1.1`, `h2`. |
| `proxy_mode` | integer | `0` | Set to `1` to use the proxy protocol configuration defined in the `common` section instead of the proxy header configuration. |
| `proxy_allowed` | list of strings | empty | IP addresses and ranges allowed to set client IP proxy headers (`X-Forwarded-For`, `X-Real-IP`, etc.) and `X-Forwarded-Proto`. A request from these addresses carrying `X-Forwarded-Proto: https` is treated as HTTPS. Headers set by connections from addresses not in this list are silently ignored. |
| `client_ip_proxy_header` | string | empty | Allowed client IP proxy header (e.g., `X-Forwarded-For`, `X-Real-IP`). The header is read only from connections whose address is listed in `proxy_allowed`; otherwise the connection address is used. |
| `client_ip_header_depth` | integer | `0` | For multi-value headers like `X-Forwarded-For`, defines which IP to trust counting from the right. `0` uses the rightmost IP, `1` uses the second from right, etc. Set to `-1` to trust the leftmost IP. :warning: Using `-1` may have security implications and should only be used if your proxy has appropriate controls to prevent spoofed headers. |
| `hide_login_url` | integer | `0` | Controls the cross-link between admin and client login pages. `0` shows both links. `1` hides the web client link on the admin login page. `2` hides the web admin link on the client login page. Flags can be combined (e.g., `3` hides both). |
| `render_openapi` | boolean | `true` | Set to `false` to disable serving of the OpenAPI schema and renderer. |
| `base_url` | string | empty | External base URL for generating public links (e.g., share access links), bypassing the default browser-based detection. |
| `languages` | list of strings | `en` | Supported values: `en`, `it`, `de`, `fr`, `es`, `zh-CN`. |
| `oidc` | struct | | OpenID Connect settings for this binding, see [oidc](#oidc). |
| `security` | struct | | Security headers and host restrictions for this binding, see [security](#security). |

#### oidc

OpenID Connect configuration, set inside each entry of `bindings`. OIDC integration allows you to map your identity provider users to SFTPGo users, enabling login to the WebClient and WebAdmin interfaces via your identity provider.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `config_url` | string | empty | Service identifier. If defined, SFTPGo appends `/.well-known/openid-configuration` to this URL and attempts to retrieve the provider configuration on startup. SFTPGo refuses to start if the URL is unreachable. |
| `client_id` | string | empty | Application ID. |
| `client_secret` | string | empty | Application secret. |
| `client_secret_file` | string | empty | Path to a file containing the application secret. Can be absolute or relative to the config dir. If not empty, takes precedence over `client_secret`. |
| `redirect_base_url` | string | empty | Base URL to redirect to after OpenID authentication. The suffix `/web/oidc/redirect` is appended automatically (including `web_root` if configured). |
| `username_field` | string | empty | ID token claims field to map to the SFTPGo username. |
| `scopes` | list of strings | `openid`, `profile`, `email` | OAuth scopes to request. The `openid` scope is mandatory. |
| `role_field` | string | empty | Optional ID token claim used to determine the SFTPGo role. If the claim value is `admin`, the authenticated user is mapped to the SFTPGo admin role. Dot notation can be used for nested claims. Only required if you want to use OpenID for the WebAdmin UI. |
| `implicit_roles` | boolean | `false` | If set, `role_field` is ignored and the SFTPGo role is inferred from the login link used. |
| `custom_fields` | list of strings | empty | Custom token claim fields to pass to the pre-login hook. |
| `query_userinfo` | boolean | `false` | If set, SFTPGo queries the provider's UserInfo endpoint after each authentication and reads the claims from both sources. Non-empty ID token claims take precedence over UserInfo claims with the same name and the UserInfo subject must match the ID token subject, see [UserInfo claims](oidc.md#userinfo-claims). SFTPGo refuses to start if the provider does not advertise a UserInfo endpoint. |
| `require_verified_email` | boolean | `false` | If set, only identities whose email address is verified by the provider are accepted: the `email_verified` claim must be set to `true` in the ID token or, with `query_userinfo` enabled, in the UserInfo response, see [Verified email](oidc.md#verified-email). |
| `insecure_skip_signature_check` | boolean | `false` | :warning: Skips JWT signature validation. Intended for special cases where providers (e.g., Azure) use the `none` algorithm. Skipping validation can cause security issues. |
| `debug` | boolean | `false` | If set, received ID tokens are logged at debug level. |

#### security

Security headers added to HTTP responses and host restriction settings, set inside each entry of `bindings`.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `enabled` | boolean | `false` | Set to `true` to enable security configurations. |
| `allowed_hosts` | list of strings | empty | Fully qualified domain names that are allowed. An empty list allows all host names. |
| `allowed_hosts_are_regex` | boolean | `false` | Whether the provided allowed hosts contain valid regular expressions. |
| `hosts_proxy_headers` | list of strings | empty | Header keys that may hold a proxied hostname value (e.g., `X-Forwarded-Host`). |
| `https_redirect` | boolean | `false` | Set to `true` to redirect HTTP requests to HTTPS. If redirecting from port `80` and using built-in ACME with `HTTP-01` challenge, use the webroot method and set the ACME web root to a path writable by SFTPGo. |
| `https_host` | string | empty | Host name used for HTTPS redirects. If blank, the same host is used. For example, with `https_host` set to `www.example.com`, a request for `http://127.0.0.1/web/client/login` redirects to `https://www.example.com/web/client/login`. |
| `https_proxy_headers` | list of structs | empty | Each struct has `key` and `value` fields (e.g., `key`: `X-Forwarded-Proto`, `value`: `https`). A request carrying one of these headers with the given value receives the `Strict-Transport-Security` header configured by `sts_seconds`. Cookies, redirects and generated URLs follow `X-Forwarded-Proto` from the addresses in the binding's `proxy_allowed`. |
| `sts_seconds` | integer | `0` | Max-age of the `Strict-Transport-Security` header. Included for HTTPS responses or HTTP requests with a defined HTTPS proxy header. `0` means the header is not included. |
| `sts_include_subdomains` | boolean | `false` | Appends `includeSubdomains` to the `Strict-Transport-Security` header. |
| `sts_preload` | boolean | `false` | Appends `preload` to the `Strict-Transport-Security` header. |
| `content_type_nosniff` | boolean | `false` | Adds the `X-Content-Type-Options` header with value `nosniff`. |
| `content_security_policy` | string | empty | Value for the `Content-Security-Policy` header. |
| `permissions_policy` | string | empty | Value for the `Permissions-Policy` header. |
| `cross_origin_opener_policy` | string | empty | Value for the `Cross-Origin-Opener-Policy` header. |
| `cross_origin_resource_policy` | string | empty | Value for the `Cross-Origin-Resource-Policy` header. |
| `cross_origin_embedder_policy` | string | empty | Value for the `Cross-Origin-Embedder-Policy` header. |
| `referrer_policy` | string | empty | Value for the `Referrer-Policy` header. |
| `cache_control` | string | empty | Value for the `Cache-Control` header. Set to `private` to disable caching for dynamic pages. |

#### branding

Customizations to suit your brand. Contains `web_admin` and `web_client` sub-structs that define customizations for the WebAdmin and WebClient UIs respectively. Each sub-struct has the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `name` | string | empty | UI name. |
| `short_name` | string | empty | Short name displayed next to the logo image and on the login page. |
| `favicon_path` | string | empty | Path to the favicon relative to `static_files_path` (e.g., `/branding/favicon.png`). |
| `logo_path` | string | empty | Path to your logo relative to `static_files_path`. Preferred image size: 256x256 pixels. |
| `disclaimer_name` | string | empty | Name for your optional disclaimer. |
| `disclaimer_path` | string | empty | Path to the HTML disclaimer page relative to `static_files_path`, or an absolute URL (http or https). |
| `default_css` | list of strings | empty | Paths to custom CSS files (relative to `static_files_path`) that replace the default CSS. |
| `extra_css` | list of strings | empty | Paths to additional CSS files (relative to `static_files_path`). |

#### cors

CORS configuration. SFTPGo uses [Go CORS handler](https://github.com/rs/cors){:target="_blank"}; refer to upstream documentation for field semantics and default values.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `enabled` | boolean | `false` | Set to `true` to enable CORS. |
| `allowed_origins` | list of strings | empty | Allowed origins. |
| `allowed_methods` | list of strings | empty | Allowed HTTP methods. |
| `allowed_headers` | list of strings | empty | Allowed request headers. |
| `exposed_headers` | list of strings | empty | Headers exposed to the browser. |
| `allow_credentials` | boolean | `false` | Whether credentials (cookies, authorization headers) are allowed. |
| `max_age` | integer | `0` | Max age (in seconds) for preflight request caching. |
| `options_passthrough` | boolean | `false` | Whether OPTIONS requests are passed through to the handler. |
| `options_success_status` | integer | `0` | HTTP status code for successful OPTIONS requests. |
| `allow_private_network` | boolean | `false` | Whether private network access is allowed. |

#### setup

Configuration for the initial setup screen.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `installation_code` | string | empty | If set, this code is required when creating the first admin account. Read at SFTPGo startup, not at runtime. :warning: This is not a license key; it prevents unauthorized users from creating an admin account via the setup screen. |
| `installation_code_hint` | string | `Installation code` | Description for the installation code input field. |

## Telemetry

Configuration parameters for the `telemetry` section.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `bind_port` | integer | `0` | The port used for serving HTTP requests. Set to `0` to disable the HTTP server. |
| `bind_address` | string | `127.0.0.1` | Leave blank to listen on all available network interfaces. On *NIX systems you can specify an absolute path to listen on a Unix-domain socket. |
| `enable_profiler` | boolean | `false` | Enable the built-in profiler. |
| `auth_user_file` | string | empty | Path to a file used to store usernames and passwords for basic authentication. Can be absolute or relative to the config dir. The file format must conform to the one generated by the Apache `htpasswd` tool. Supported password formats are bcrypt (`$2y$` prefix) and md5 crypt (`$apr1$` prefix). If empty, HTTP authentication is disabled. Authentication is always disabled for the `/healthz` endpoint. |
| `certificate_file` | string | empty | Certificate for HTTPS. Can be absolute or relative to the config dir. |
| `certificate_key_file` | string | empty | Private key matching the above certificate. Can be absolute or relative to the config dir. If both the certificate and the private key are provided, the server will expect HTTPS connections. Certificate and key files can be reloaded on demand by sending a `SIGHUP` signal on Unix-based systems and a `paramchange` request to the running service on Windows. |
| `min_tls_version` | integer | `12` | Minimum TLS version to enable. `10` = TLS 1.0, `11` = TLS 1.1, `12` = TLS 1.2, `13` = TLS 1.3. |
| `tls_cipher_suites` | list of strings | empty | Supported cipher suites for TLS 1.2 and below. If empty, a default list of secure cipher suites is used, with preference order based on hardware performance. TLS 1.3 cipher suites are not configurable. See supported [cipher suite names](https://github.com/golang/go/blob/master/src/crypto/tls/cipher_suites.go#L53){:target="_blank"}. Invalid names are silently ignored. Order matters: ciphers listed first are preferred. |
| `tls_protocols` | list of strings | `http/1.1`, `h2` | HTTPS protocols in preference order. Supported values: `http/1.1`, `h2`. |

The telemetry server exposes the following endpoints:

- `/healthz` — health information (for health checks)
- `/metrics` — Prometheus metrics
- `/debug/pprof` — profiling (when `enable_profiler` is enabled), [more details](profiling.md)

## HTTP clients

HTTP clients are used for executing hooks. Some hooks use a retryable HTTP client; for these you can configure the time between retries and the number of retries. Check the hook-specific documentation to understand which hooks use a retryable HTTP client.

Configuration parameters for the `http` section.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `timeout` | float | `20` | Time limit in seconds for requests. For retryable requests, this is the timeout for a single attempt. |
| `retry_wait_min` | integer | `2` | Minimum waiting time between retry attempts, in seconds. |
| `retry_wait_max` | integer | `30` | Maximum waiting time between retry attempts, in seconds. The backoff algorithm performs exponential backoff based on the attempt number, bounded by the minimum and maximum durations. |
| `retry_max` | integer | `3` | Maximum number of retries if the first request fails. |
| `ca_certificates` | list of strings | empty | Paths to extra CA certificates to trust. Paths can be absolute or relative to the config dir. This is a convenient way to use self-signed certificates without disabling TLS verification. |
| `certificates` | list of structs | empty | Client certificates for mutual TLS. See [certificates](#http-client-certificates) below. |
| `skip_tls_verify` | boolean | `false` | If enabled, the HTTP client accepts any TLS certificate presented by the server and any host name in that certificate. :warning: In this mode, TLS is susceptible to man-in-the-middle attacks. Use only for testing. |
| `headers` | list of structs | empty | HTTP headers to add to each hook request. See [headers](#http-client-headers) below. |

#### HTTP client certificates

Each entry in the `certificates` list is a struct with the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `cert` | string | empty | Path to the certificate file. Can be absolute or relative to the config dir. |
| `key` | string | empty | Path to the key file. Can be absolute or relative to the config dir. |

#### HTTP client headers

Each entry in the `headers` list is a struct with the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `key` | string | empty | Header name. The header is silently ignored if `key` or `value` are empty. |
| `value` | string | empty | Header value. The header is silently ignored if `key` or `value` are empty. |
| `url` | string | empty | Optional. If not empty, the header is added only when the request URL starts with this value. |

## Commands

External commands are used for executing hooks.

Configuration parameters for the `command` section.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `timeout` | integer | `30` | Time limit in seconds for executing external commands. Valid range: `1`–`300`. |
| `env` | list of strings | empty | Environment variables to pass to all external commands. Global environment variables are cleared for security reasons; you must explicitly set any needed variables such as `PATH`. Each entry uses the format `key=value`. Do not use variables prefixed with `SFTPGO_` to avoid conflicts with environment variables that SFTPGo hooks can set. |
| `commands` | list of structs | empty | Per-command configuration overrides. See [command overrides](#command-overrides) below. |

#### Command overrides

Each entry in the `commands` list is a struct with the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `path` | string | empty | Command path as defined in the hook configuration. |
| `timeout` | integer | — | Overrides the global timeout for this command, if set. |
| `env` | list of strings | empty | Additional environment variables appended to the global ones defined for all commands. |
| `args` | list of strings | empty | Arguments to pass to the command identified by `path`. |
| `hook` | string | empty | If not empty, this configuration applies only to the specified hook name. Supported hook names: `fs_actions`, `provider_actions`, `startup`, `post_connect`, `post_disconnect`, `check_password`, `pre_login`, `post_login`, `external_auth`, `keyboard_interactive`. |

## KMS

Configuration parameters for the `kms` section.

#### secrets

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `url` | string | empty | URI to the KMS service. |
| `master_key` | string | empty | Master encryption key as a string. |
| `master_key_path` | string | empty | Absolute path to a file containing the master encryption key. If not empty, takes precedence over `master_key`. |

Setting a master key is recommended. The master key is key material: supply a high-entropy value generated by a cryptographically secure random generator, not a memorable passphrase. See [Key Management Services](kms.md).

## Multi-factor authentication

Configuration parameters for the `mfa` section.

#### TOTP

The `totp` field is a list of structs that define settings for time-based one-time passwords (RFC 6238). Each struct has the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `name` | string | `Default` | Unique configuration name. This name should not be changed if there are users or admins using the configuration. The name is not visible to authentication apps. |
| `issuer` | string | `SFTPGo` | Name of the issuing organization/company. |
| `algo` | string | `sha1` | Algorithm to use for HMAC. Supported algorithms: `sha1`, `sha256`, `sha512`. :information_source: Google Authenticator on iPhone currently appears to support only `sha1` — check compatibility with your target apps/devices before choosing a different algorithm. You can define multiple configurations (e.g., one with `sha256` or `sha512` and another with `sha1`) and instruct users to pick the appropriate one. The algorithm should not be changed if there are users or admins using the configuration. |

## SMTP

SMTP configuration enables SFTPGo email sending capabilities.

Configuration parameters for the `smtp` section.

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `host` | string | empty | SMTP server hostname. Leave empty to disable email sending capabilities. |
| `port` | integer | `587` | SMTP server port. |
| `from` | string | empty | From address, for example `SFTPGo <sftpgo@example.com>`. Many SMTP servers reject emails without a `From` header; if not set, SFTPGo will try to use the username as a fallback, which may or may not be appropriate. |
| `user` | string | empty | SMTP username. |
| `password` | string | empty | SMTP password. Leaving both username and password empty disables SMTP authentication. |
| `auth_type` | integer | `0` | Authentication type. `0` = Plain, `1` = Login, `2` = CRAM-MD5, `3` = XOAUTH2. |
| `encryption` | integer | `0` | Encryption mode. `0` = none, `1` = TLS, `2` = STARTTLS. |
| `domain` | string | empty | Domain to use for the `HELO` command. If empty, `localhost` is used. |
| `templates_path` | string | `templates` | Path to email templates. Can be absolute or relative to the config dir. Templates are searched within a subdirectory named `email` in the specified path. You can customize email templates by specifying an alternate path and placing your custom templates there. |
| `debug` | integer | `0` | Set to `1` to enable SMTP debug logging. |
| `oauth2` | struct | — | OAuth2-related configuration. See [SMTP OAuth2](#smtp-oauth2) below. |

#### SMTP OAuth2

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `provider` | integer | `0` | OAuth2 provider. `0` = Google, `1` = Microsoft. |
| `tenant` | string | empty | Azure Active Directory tenant for the Microsoft provider. Typical values are `common`, `organizations`, `consumers`, or a tenant identifier. If empty, `common` is used. |
| `client_id` | string | empty | OAuth2 client ID. |
| `client_secret` | string | empty | OAuth2 client secret. |
| `refresh_token` | string | empty | OAuth2 refresh token. |

## Plugins

:warning: The plugin system is experimental. Configuration parameters and interfaces may change in a backward-incompatible way in future releases.

The `plugins` section defines a list of external plugins. The default value is an empty list (no plugins enabled). Each plugin is configured using a struct with the following fields:

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `type` | string | — | Plugin type. Supported types: `notifier`, `kms`, `auth`, `eventsearcher`, `ipfilter`. |
| `notifier_options` | struct | — | Options for notifier plugins. See [notifier options](#notifier-options) below. |
| `kms_options` | struct | — | Options for KMS plugins. See [KMS options](#kms-plugin-options) below. |
| `auth_options` | struct | — | Options for auth plugins. See [auth options](#auth-plugin-options) below. |
| `cmd` | string | — | Path to the plugin executable. |
| `args` | list of strings | empty | Optional arguments to pass to the plugin executable. |
| `sha256sum` | string | empty | SHA256 checksum for the plugin executable. If not empty, it is used to verify the integrity of the executable. |
| `auto_mtls` | boolean | `false` | If enabled, the client and server automatically negotiate mutual TLS for transport authentication. This ensures that only the original client is allowed to connect to the server (all other connections are rejected), and the client refuses to connect to any server that is not the original instance started by the client. |
| `env_prefix` | string | empty | Prefix for environment variables to pass from the SFTPGo process environment to the plugin. Set to `none` to pass no environment variables, or `*` to pass all. If empty, the prefix is derived from the plugin name in uppercase with `-` replaced by `_` and a trailing `_`. For example, if the plugin name is `sftpgo-plugin-eventsearch`, the prefix will be `SFTPGO_PLUGIN_EVENTSEARCH_`. |
| `env_vars` | list of strings | empty | Additional environment variable names to pass from the SFTPGo process environment to the plugin. |

#### Notifier options

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `fs_events` | list of strings | empty | Filesystem events to notify. Supported values: `download`, `upload`, `first-upload`, `first-download`, `delete`, `rename`, `mkdir`, `rmdir`, `copy`, `ssh_cmd`. |
| `provider_events` | list of strings | empty | Provider events to notify. Supported values: `add`, `update`, `delete`. |
| `provider_objects` | list of strings | empty | Provider objects to notify. Supported values: `user`, `folder`, `group`, `admin`, `api_key`, `share`, `event_action`, `event_rule`, `role`, `ip_list_entry`, `configs`. |
| `log_events` | list of integers | empty | Log events to notify. `1` = Login failed, `2` = Login with non-existent user, `3` = No login tried, `4` = Algorithm negotiation failed, `5` = Login succeeded. |
| `retry_max_time` | integer | `0` | Maximum number of seconds an event can be late. SFTPGo timestamps each event and queues any events that the plugin fails to handle. Events older than this limit are discarded. SFTPGo retries queued events every 30 seconds. `0` means no retry. |
| `retry_queue_max_size` | integer | `0` | Maximum number of events the internal queue can hold. Once the queue is full, events that cannot be sent to the plugin are discarded. `0` means no limit. |

#### KMS plugin options

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `scheme` | string | empty | KMS scheme. Supported schemes: `awskms`, `gcpkms`, `hashivault`, `azurekeyvault`. |
| `encrypted_status` | string | empty | Encrypted status for a KMS secret. Supported statuses: `AWS`, `GCP`, `VaultTransit`, `AzureKeyVault`. |

#### Auth plugin options

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `scope` | integer | — | Authentication scope. `1` = passwords only, `2` = public keys only, `4` = keyboard interactive only, `8` = TLS certificate. Flags can be combined (e.g., `6` = public keys and keyboard interactive). :warning: The scope must be explicit; `0` is not a valid option. |
