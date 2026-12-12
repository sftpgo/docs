---
description: "SFTPGo Event Manager: automate file transfer workflows with rules triggered by uploads, downloads, schedules, and provider changes."
---

# Event Manager

The Event Manager allows administrators to define automated responses to events occurring within SFTPGo — file uploads, user creation, scheduled tasks, and more. It is composed of two elements: **rules** and **actions**.

- A **rule** defines *when* something should happen: it specifies which events to react to, optional filters to narrow the scope, and which actions to execute.
- An **action** defines *what* to do: send a notification, run a command, scan a file, copy it to another location, and so on.

Actions support dynamic **placeholders** — variables like `{{.Name}}`, `{{.VirtualPath}}`, or `{{.FileSize}}` that are replaced at runtime with contextual data from the triggering event. **Helper functions** for formatting and transforming values inside templates are also available. See the [Placeholders & Templates](placeholders.md) reference for the full list.

:bulb: The Tutorials section contains end-to-end Event Manager examples. Start with [the Event Manager tutorial overview](tutorials/eventmanager.md) and the topic-specific walkthroughs that follow:

- [Daily Backups](tutorials/eventmanager-backup.md)
- [Automatic Folder Structure](tutorials/eventmanager-auto-dirs.md)
- [Upload Notifications & Webhooks](tutorials/eventmanager-notifications.md) — Slack, Microsoft Teams, Discord, Google Chat, Mattermost
- [Auto Provisioning via IdP](tutorials/eventmanager-idp.md)
- [Data Retention](tutorials/eventmanager-retention.md)
- [Copy & Archive Workflows](tutorials/eventmanager-copy.md)
- [Antivirus Scanning (ICAP)](tutorials/eventmanager-icap.md)
- [Upload Approval Workflow](tutorials/eventmanager-approval.md)
- [PGP Encryption & Decryption](tutorials/eventmanager-pgp.md)
- [Virtual Folders Integration](tutorials/eventmanager-folders.md)
- [Recycle Bin](tutorials/eventmanager-recycle-bin.md)

## Rules

A rule is built around a triggering event. When the event occurs and all conditions are met, the associated actions are executed. The following trigger types are supported:

| Trigger | Description |
| --------- | ------------- |
| **Filesystem events** | Reacts to file operations: `upload`, `download`, `delete`, `rename`, `mkdir`, `rmdir`, `copy`, `ssh_cmd`. |
| **Provider events** | Reacts to data provider changes: `add`, `update`, `delete` on users, admins, groups, folders, shares, and other resources. |
| **Schedules** | Runs on a cron schedule. The scheduler uses **UTC** time. |
| **IP blocked** | Fires when the [Defender](./defender.md) blocks an IP address. |
| **Certificate renewal** | Fires when a TLS certificate is renewed via the built-in ACME protocol (both success and failure). |
| **On demand** | Triggered manually from the WebAdmin or via the REST API, which can pass inputs to the action templates. See [Running on-demand rules](#running-on-demand-rules). |
| **Identity Provider logins** | Fires when a user or admin logs in through an external Identity Provider. |

### Running on-demand rules

An on-demand rule runs when an administrator starts it from the WebAdmin or through the REST API. A REST API request can pass inputs, string values that the action templates read as `{{.Inputs.<name>}}`:

```json
{"inputs": {"sender": "user1@example.com", "reason": "The file could not be verified"}}
```

An email action with `{{.Inputs.sender}}` as recipient and `{{.Inputs.reason}}` in its body lets an external system send notifications through the SMTP configuration of SFTPGo. Inputs are data: a value containing template syntax is rendered as plain text. The request body is limited to 64 KB.

A list is passed as a single string with a separator. A recipient field that renders to addresses separated by commas sends the email to each address, so `{"to": "user1@example.com,user2@example.com"}` with `{{.Inputs.to}}` as recipient reaches both users. Other templates split the value with [`stringSplit`](placeholders.md#string-operations), for example `{{range stringSplit .Inputs.files ","}}{{.}} {{end}}`.

Actions with "Synchronous execution" run before the request returns, and the response reports their outcome: success, or the error of the action that failed. A new request runs every action of the rule again, including the ones that succeeded: a rule meant to be retried keeps one synchronous action, or actions that tolerate a repeated run. With "Stop on failure" enabled on the synchronous actions, the other actions start only after the synchronous ones succeed, so a request retried until it succeeds runs them once. The other actions, failure actions included, run in the background, and a rule with no synchronous actions returns as soon as its actions are started.

### Conditions

You can narrow the scope of a rule by adding conditions. For example, you can react to uploads only from a specific user, or only when the file matches a path pattern.

Conditions are available for usernames, roles, groups, protocols, and file paths (shell-like glob patterns).

#### Inverse match

Each name, group, role, or path filter entry has an **Inverse match** toggle. When enabled, the pattern means "match everything *except* this". Use it to express exclusions without having to list every allowed value — for example, a rule that should run for everyone except internal users can be scoped with a single group filter for the `internal` group with inverse match enabled. Inverse match applies independently to each entry, so you can combine positive and negative patterns in the same filter.

#### Name, group, and role filters

For rules triggered by a schedule or by provider events — where SFTPGo must resolve the filters to the list of users the action applies to — prefer **exact values** over wildcard patterns when you can. With exact filters SFTPGo fetches only the matching users; with a wildcard pattern (`*`, `?`, `[...]`) it has to load every user and check them one by one, which gets expensive on instances with many users.

The wildcard penalty is the same on any of the three axes: a single wildcard anywhere in the rule conditions is enough to trigger the full scan. Exact values on names, groups, or roles are equivalent — pick the one that expresses the intent most clearly (e.g. a group name when the target set already maps to a group).

For small installations the difference is negligible. On instances with thousands of users, prefer exact names, groups, or roles whenever the target set is known up front, instead of patterns like `customer_*`.

Name, group and role patterns use the shell-like syntax and are matched as written, letter case included: `*` matches any sequence of characters except `/`, which matters for group names that contain `/`.

Filters on filesystem events (uploads, downloads, etc.) do not have this cost — the triggering user is already known, so the match is always a single in-memory check regardless of whether the filter is exact or a pattern.

#### Path filters

By default, path patterns match against the **virtual path** — the normalized, backend-independent path that clients see (e.g., `/uploads/file.txt`).

Each pattern can optionally be set to **match on filesystem path** instead. This matches against the storage path SFTPGo builds for the request: the root directory or key prefix of the storage joined with the virtual path, as in the table below. It is useful when you need to filter by root directory, key prefix, or Windows drive letter. It is the path as SFTPGo builds it, not the location a symbolic link or a mount on the storage leads to.

Filesystem paths are backend-dependent:

| Backend | Example filesystem path |
| --------- | ------------------------ |
| Local (Linux) | `/home/sftpgo/user1/uploads/file.txt` |
| Local (Windows) | `C:/Users/sftpgo/user1/uploads/file.txt` |
| UNC (Windows) | `//server/share/uploads/file.txt` |
| S3 | `prefix/uploads/file.txt` |
| Azure Blob | `prefix/uploads/file.txt` |
| GCS | `prefix/uploads/file.txt` |
| SFTPFs | `/remote/path/uploads/file.txt` |

:information_source: **Always use forward slashes** (`/`) in patterns, even for Windows paths. Backslashes are automatically converted to forward slashes when saving the pattern.

:information_source: **Letter case.** A path condition is a comparison of text: unlike [per-directory permissions written as literal paths](access-control.md#names-that-reach-the-same-entry), it never asks the storage which names reach the same file. On local storage on Windows, where names that differ only in letter case name the same file, the comparison ignores the letter case of ASCII letters, on the virtual and on the filesystem path alike: `/incoming/*.txt` matches `/INCOMING/A.TXT`, and an inverse pattern excludes every case of what it names. Pattern and path are compared with their ASCII letters in lowercase, so write ranges with letters of one case (`[a-z]` or `[A-Z]`). Letters outside ASCII are compared as written, so `/études/*` does not match `/ÉTUDES/a.txt`: write conditions with ASCII letters where a rule must hold for every spelling. On any other storage a pattern is matched exactly as written, letter case included. If that storage resolves other spellings to the same file, as a Linux directory with case folding enabled or a network share can, a rule fires only for the spellings its pattern describes: use character classes such as `[Dd]ata` for the letter case variants you expect.

Patterns that contain `**` use the extended syntax: `**` matches any number of directories, `{a,b}` matches either alternative and `[!...]` is a negated class. Other patterns use the shell-like syntax, where `*` does not cross a `/` and a negated class is written `[^...]`.

:warning: **Cloud storage paths have no leading slash**, so a pattern like `/**/*.exe` will not match them. Use `**/*.exe` instead.

You can mix virtual path and filesystem path patterns in the same rule. Each pattern is evaluated against its configured path type independently.

### Action execution order and options

Actions within a rule are executed **sequentially**, in the order they are listed. For each action, you can configure the following options:

- **Stop on failure** — If this action fails, skip all remaining actions in the rule; failure actions still run. Synchronous actions run before the others, so a failed synchronous action with this option skips every asynchronous action.
- **Failure action** — Mark an action so that it only executes when a previous (non-failure) action has failed. This is useful for error notifications. Note: a failure action runs when *another action in the rule* fails, not when the triggering event itself fails (e.g., a failed download still runs the main action, not the failure action).
- **Synchronous execution** — For upload events, execute the action synchronously: the client waits for the action to complete before receiving a response. Required for pre-events (pre-delete, pre-download, pre-upload). If pre-* sync actions succeed, the operation is allowed; otherwise the client receives a permission denied error. A `pre-delete` event also fires when a rename or a copy overwrites an existing file, and when a truncate request makes a file smaller. For on-demand rules, the run request waits for the synchronous actions and reports their outcome. Be mindful of client timeouts for long-running actions.
- **Execute before file publish** — For upload events with atomic uploads enabled, run the action on the temporary file *before* it is renamed to its final path. On failure, the temporary file is removed and the uploaded file never appears at its final path; when the upload replaces an existing file, the previous version stays in place. The temporary file is an ordinary file in the destination directory: a file pattern filter hiding `.sftpgo-upload*` keeps it out of the users' reach while the action runs. Useful for antivirus scanning (ICAP), content validation, or any processing that must complete before the file is published. Can be combined with "Synchronous execution" for client-side feedback. See [Execute Before File Publish](execute-before-file-publish.md) for details.

If you run multiple SFTPGo instances connected to the same data provider, you can choose whether to allow simultaneous execution for scheduled rules.

### Compatibility notes

Some actions are not available for certain trigger types. Rules containing incompatible actions are silently skipped at runtime:

- **Filesystem events** — Folder quota reset is not supported (there is no direct way to determine the affected folder).
- **Provider events** — User quota reset, transfer quota reset, data retention check, and filesystem actions are only supported when a user is updated (they execute for the affected user). Folder quota reset is only supported for folders. Filesystem actions are not executed on user deletion (the user no longer exists when actions run).
- **IP Blocked** / **Certificate** — User quota reset, folder quota reset, transfer quota reset, data retention check, and filesystem actions are not supported.
- **Email with attachments** — Supported for filesystem events and provider events involving a user add/update (a user context is needed to read attached files).
- **HTTP multipart with file attachments** — Same restriction as email with attachments.

## Actions

The following action types are available. Actions marked with details links have dedicated documentation pages.

### Notifications

| Action | Description |
| -------- | ------------- |
| **HTTP notification** | Send an HTTP/S request (GET, POST, PUT, DELETE) to an external endpoint. Supports custom headers, query parameters, and a request body. Placeholders are supported in the body, headers, and query parameter values. For POST/PUT, you can also send files as multipart attachments. |
| **Email notification** | Send a plain-text email. Placeholders are supported in recipients, subject, and body. File attachments from the user's filesystem are supported (up to 10 MB total). Requires SMTP configuration. |
| **Command execution** | Run a system command with parameters passed as environment variables. Placeholders are supported for environment variable values. :warning: Commands are disabled by default and only the ones listed in [`enabled_commands`](config-file.md#event_manager) can be executed. The list does not restrict the arguments and environment variables an action sets: an enabled program that uses them to run other programs or load code lets administrators with the `*` permission run arbitrary code as the SFTPGo service account. Placeholder values, such as file names, come from the users who trigger the event: commands must handle them as untrusted input. The operating system limits the size of environment variables, 128 KiB per variable on Linux: a command whose environment exceeds it is not started, so do not pass values that can grow large, such as `{{.Object.JSON}}`, to commands and use an HTTP notification for them. |

### Maintenance

| Action | Description |
| -------- | ------------- |
| **Backup** | Save a full data provider backup (users, folders, groups, admins, etc.) to the configured backup directory. The filename includes the day of the week, hour, and minute. Downstream actions in the same rule can attach the dump file to email or HTTP notifications, but cannot write to or delete files inside the backups directory. |
| **Rotate log file** | Rotate the current log file regardless of its size (only when file-based logging is enabled). |
| **User quota reset** | Recalculate the disk quota usage for matching users based on actual storage consumption. |
| **Folder quota reset** | Recalculate the disk quota usage for matching virtual folders. |
| **Transfer quota reset** | Reset the transfer quota counters to zero for matching users. |

:information_source: Quota counters follow the storage approximately, see [Quota and limits](users.md#quota-and-limits). Schedule the quota reset actions to rebuild them from the actual content, preferably when the accounts are idle: a reset started by an event of the account runs while the account can still change its files.

### Lifecycle checks

| Action | Description |
| -------- | ------------- |
| **Data retention check** | Apply per-folder retention policies. Files older than the configured threshold are automatically deleted or archived. Enable **Split reports** to generate an individual report per user, so a chained email action sends each user their own — see [per-user notifications](tutorials/eventmanager-retention.md#per-user-notifications). |
| **Password expiration check** | Send email notifications to users whose passwords are about to expire. |
| **User expiration check** | Generate notifications listing expired user accounts. |
| **User inactivity check** | Detect and optionally disable or delete users who have been inactive beyond a configured threshold. |
| **Share expiration check** | Manage the lifecycle of shares based on inactivity, expiration date, or maximum token usage. Supports configurable inactivity thresholds, advance notice periods (to trigger warnings before expiration), and grace periods (soft delete). Enable **Split events** to generate individual events per share — useful for sending 1-to-1 notifications. For group shares, warnings are sent to all members; the actual deletion event targets the share owner. |

### Filesystem actions

Filesystem actions let you manipulate files and directories as part of an event rule.

See the [Filesystem Actions](filesystem-actions.md) page for a complete reference with detailed options for each action type.

#### How an action is authorized

An action is started by the service to carry out the configuration, not requested by the account, so it runs with the access the action needs rather than with the access the account has. Inside the filesystem it operates on, the per-directory permissions of the user are raised to full access, the [file pattern filters](access-control.md#file-pattern-filters) are not applied, and the bandwidth limits and the data transfer quota of the user do not bound it. The authorization decision belongs to the rule: its conditions select the users and the events the action runs for.

What continues to apply:

- **The filesystem boundary of the user.** Every path resolves inside the home directory and the virtual folders mapped for that user. An action reaches other storage only through the source and target folders configured on it.
- **The storage quota**, so an action stops when the account is full.
- **The identity of system actions.** With [both folders set](#virtual-folders) the action runs as the system identity, and the synthetic user built for a backup chain carries `list` and `download` alone, so the chain can attach a dump and cannot write or delete inside the backups directory.

:information_source: Since the file pattern filters of the user do not apply to actions, an action that creates files, such as extracting an archive, fetching an IMAP attachment or decrypting a PGP file, writes them with the names its input carries, including names the user could not upload. Scope the rule with its conditions, and use a target folder when the output belongs where the user does not reach.

Available operations: **Rename**, **Delete** (with glob patterns), **Create directories**, **Path exists**, **Copy** (with source disposition, glob patterns, retries, and continue-on-error), **Compress** (ZIP), **Extract** (ZIP with security limits), **PGP** encryption/decryption with optional signing, per-entry source disposition, and glob patterns, **Metadata Check** (cloud backends), **IMAP** (fetch email attachments), **ICAP** (antivirus/DLP scanning).

### Integration and reporting

| Action | Description |
| -------- | ------------- |
| **Identity Provider account check** | Automatically create or update user/admin accounts when someone logs in through an external Identity Provider. |
| **Event report** | Query and aggregate stored filesystem events, grouped by user. Designed for scheduled rules that send periodic digest notifications. See the [Event Report](event-report.md) page for details. |

## Virtual folders

Virtual folders can be combined with filesystem actions to operate across storage backends or outside a user's security context. Two folder options are available on filesystem actions:

- **Source folder** — Overrides the filesystem used to read source files. By default, actions operate on the triggering user's filesystem. Specifying a source folder lets you read from a different location, which scheduled tasks need since no user context is available.
- **Target folder** — Overrides the filesystem used to write target files. This enables cross-backend operations such as copying uploads to a different S3 bucket, archiving files to an external SFTP server, or accessing restricted areas of the same storage backend.

Files written through a source or target folder are counted in the quota of that folder: give these folders a dedicated quota.

When **both** a source folder and a target folder are specified, the action runs as a **system action** — it executes once (not per-user) with a special system identity, regardless of how many users match the rule's conditions.

System actions describe shared resources, not real users — name, role, and group condition filters on the rule do not apply to them. If those filters are configured on a rule whose action runs in system context, the action is skipped with a "no ... executed" message. Use trigger and event-status filters to scope a system rule; reserve user/role/group filters for per-user rules.

See the [Virtual Folders tutorial](tutorials/eventmanager-folders.md) for practical examples of virtual folder integration.

## System-executed actions and chaining

Some actions run in a **system context** rather than on behalf of a specific user — for example a filesystem action with both source and target folders set, an admin-driven provider operation issued from another rule, a folder-scoped data retention check, or any action chained from a rule that triggered as system. To keep rule graphs predictable and avoid cascading triggers, SFTPGo does not chain rules off the events that these actions produce:

- **Provider events** generated by system-executed operations (user/group/admin/share add/update/delete performed from a rule, auto-disable from an IP-blocked rule, etc.) do not fire provider-event rules.
- **Filesystem operations** performed by event actions (Filesystem actions, PGP, Compress, Data retention deletes, etc.) do not fire filesystem-event rules.

If you need to perform multiple steps after a single trigger, list them as ordered actions on the **same** rule rather than relying on event chaining. Within a rule, actions execute in the configured order and pass shared context through placeholders.
