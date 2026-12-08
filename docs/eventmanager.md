---
description: "Open-source SFTPGo Event Manager: automate file transfer workflows with rules triggered by uploads, downloads, schedules, and provider changes."
---

# Event Manager

The Event Manager allows an administrator to configure HTTP notifications, commands execution, email notifications and carry out certain server operations based on server events or schedules.

The following actions are supported:

- `HTTP notification`. You can notify an HTTP/S endpoing via GET, POST, PUT, DELETE methods. You can define custom headers, query parameters and a body for POST and PUT request. Placeholders are supported for username, body, header and query parameter values. In the body and in the multipart parts, placeholder values are escaped according to the `Content-Type`: JSON escaped for media types containing `json`, such as `application/json`, `application/x-ndjson` and types ending in `+json`, XML escaped for XML types (`application/xml`, `text/xml` and types ending in `+xml`), HTML escaped for `text/html`, URL encoded for `application/x-www-form-urlencoded`, and inserted as they are for any other type. Since the values are already escaped, do not place placeholders inside XML CDATA sections.
- `Command execution`. You can launch custom commands passing parameters via environment variables. Placeholders are supported for environment variable values. :warning: Commands are disabled by default and only the ones listed in [`enabled_commands`](config-file.md#event_manager) can be executed. The list does not restrict the arguments and environment variables an action sets: an enabled program that uses them to run other programs or load code lets administrators with the `*` permission run arbitrary code as the SFTPGo service account. Placeholder values, such as file names, come from the users who trigger the event: commands must handle them as untrusted input. The operating system limits the size of environment variables, 128 KiB per variable on Linux: a command whose environment exceeds it is not started, so do not pass values that can grow large, such as `{{.ObjectData}}`, to commands and use an HTTP notification for them.
- `Email notification`. Placeholders are supported in subject and body. The email will be sent as plain text. For this action to work you have to configure an SMTP server in the SFTPGo configuration file.
- `Backup`. A backup will be saved in the configured backup directory. The backup will contain the week day and the hour in the file name.
- `Rotate log file`. If file logging is enabled, the log file will be rotated regardless of its size.
- `User quota reset`. The quota used by users will be updated based on current usage.
- `Folder quota reset`. The quota used by virtual folders will be updated based on current usage.
- `Transfer quota reset`. The transfer quota values will be reset to `0`.
- `Data retention check`. You can define per-folder retention policies.
- `Password expiration check`. You can send an email notification to users whose password is about to expire.
- `User expiration check`. You can receive notifications with expired users.
- `User inactivity check`. Allow to disable or delete inactive users.
- `Identity Provider account check`. You can create/update accounts for users/admins logging in using an Identity Provider.
- `Filesystem`. These actions run with the access described below. Supported actions:
  - `Rename`. You can rename one or more files or directories.
  - `Delete`. You can delete one or more files and directories.
  - `Create directories`. You can create one or more directories including sub-directories.
  - `Path exists`. Check if the specified path exists.
  - `Copy`. You can copy one or more files or directories.
  - `Compress paths`. You can compress (currently as zip) ore or more files and directories.

:warning: In the templates of the `Identity Provider account check` action, set the username to `{{.Name}}`, the name the login maps to. The action looks up the account by that name and writes the account the template names: a template that renders another value, such as an `{{.IDPField<fieldname>}}` placeholder, updates a different account with the credentials of the account looked up, and an admin login receives the permissions of that other account.

A filesystem action is started by SFTPGo to carry out the rule, it is not requested by the account, so it runs with the access the action needs rather than with the access the account has: inside the filesystem it operates on, the per-directory permissions of the user are raised to full access, the file pattern filters are not applied, and the bandwidth limits and the data transfer quota of the user do not bound it. Paths resolve inside the home directory and the virtual folders mapped for that user. The authorization decision belongs to the rule: its conditions select the users and the events the action runs for.

On local storage on Windows and macOS, a data retention path also applies to its directory stored with ASCII letters in another case, `/inbound` to `Inbound`, within the same mount; letters outside ASCII are compared as written.

:information_source: Disk quota and data transfer usage are tracked by SFTPGo in software, not by the kernel or by the storage: the counters are accounting kept by the application, the limits are checked against them, and they follow the storage approximately by construction. For example a process killed mid-transfer, concurrent operations on the same files or directories, pre-actions or event actions that change files, files changed outside SFTPGo, or a bug in the accounting itself leave them off. Recalculation is part of the model: schedule the quota reset actions to rebuild the counters from the actual content, preferably when the accounts are idle; quota scans are also available via the REST API. [Atomic uploads](config-file.md#upload_mode-flags) reduce the drift caused by concurrent uploads.

The following placeholders are supported:

- `{{.Name}}`. Username, virtual folder name, admin username for provider events, domain name for TLS certificate events.
- `{{.Event}}`. Event name, for example `upload`, `download` for filesystem events or `add`, `update` for provider events.
- `{{.Status}}`. Status for filesystem events. 1 means no error, 2 means a generic error occurred, 3 means quota exceeded error.
- `{{.StatusString}}`. Status as string. Possible values "OK", "KO".
- `{{.ErrorString}}`. Error details. Replaced with an empty string if no errors occur.
- `{{.VirtualPath}}`. Path seen by SFTPGo users, for example `/adir/afile.txt`.
- `{{.VirtualPathBase64}}`. VirtualPath base64 encoded. Names that are not valid UTF-8 are preserved, while in JSON and XML bodies the other path placeholders replace the invalid bytes with U+FFFD.
- `{{.VirtualDirPath}}`. Parent directory for VirtualPath, for example if VirtualPath is "/adir/afile.txt", VirtualDirPath is "/adir".
- `{{.FsPath}}`. Full filesystem path, for example `/user/homedir/adir/afile.txt` or `C:/data/user/homedir/adir/afile.txt` on Windows.
- `{{.ObjectName}}`. File/directory name, for example `afile.txt` or provider object name.
- `{{.ObjectType}}`. Object type for provider events: `user`, `group`, `admin`, etc.
- `{{.Ext}}`. File extension, for example `.txt` if the filename is `afile.txt`.
- `{{.VirtualTargetPath}}`. Virtual target path for rename and copy operations.
- `{{.VirtualTargetPathBase64}}`. VirtualTargetPath base64 encoded.
- `{{.VirtualTargetDirPath}}`. Parent directory for VirtualTargetPath.
- `{{.TargetName}}`. Target object name for rename and copy operations.
- `{{.FsTargetPath}}`. Full filesystem target path for rename and copy operations.
- `{{.FileSize}}`. File size.
- `{{.Elapsed}}`. Elapsed time as milliseconds for filesystem events.
- `{{.Protocol}}`. Used protocol, for example `SFTP`, `FTP`.
- `{{.IP}}`. Client IP address.
- `{{.Role}}`. User or admin role.
- `{{.Timestamp}}`. Event timestamp as nanoseconds since epoch.
- `{{.DateTime}}`. Event timestamp formatted as YYYY-MM-DDTHH:MM:SS.ZZZ.
- `{{.Email}}`. For filesystem events, this is the email associated with the user performing the action. For the provider events, this is the email associated with the affected user or admin. Blank in all other cases.
- `{{.ObjectData}}`. Provider object data serialized as JSON with sensitive fields removed.
- `{{.ObjectDataString}}`. Provider object data as JSON escaped string with sensitive fields removed.
- `{{.RetentionReports}}`. Data retention reports as zip compressed CSV files. Supported as email attachment, file path for multipart HTTP request and as single parameter for HTTP requests body. Data retention reports contain details on the number of files deleted and the total size deleted for each configured folder and for each folder where files were deleted or that could not be checked. At most 10000 folders are included for each rule execution, the configured folders are always included and marked if the report is truncated.
- `{{.IDPField<fieldname>}}`. Identity Provider custom fields containing a string.
- `{{.Metadata}}`. Cloud storage metadata for the downloaded file serialized as JSON.
- `{{.MetadataString}}`. Cloud storage metadata for the downloaded file as JSON escaped string.
- `{{.UID}}`. Unique ID.

Event rules are based on the premise that an event occours. To each rule you can associate one or more actions.
The following trigger events are supported:

- `Filesystem events`, for example `upload`, `download` etc.
- `Provider events`, for example `add`, `update`, `delete` user or other resources.
- `Schedules`. The scheduler uses UTC time.
- `IP Blocked`, this event can be generated if you enable the [defender](./defender.md).
- `Certificate`, this event is generated when a certificate is renewed using the built-in ACME protocol. Both successful and failed renewals are notified.
- `On demand`, this trigger is generated manually using the WebAdmin or the REST API.
- `Identity Provider login`, this trigger is generated when a user/admin logs in using an external Identity Provider.

You can further restrict a rule by specifying additional conditions that must be met before the rule’s actions are taken. For example you can react to uploads only if they are performed by a particular user or using a specified protocol.

Path conditions are a comparison of text. For files on local storage on Windows and macOS, pattern and path are compared with their ASCII letters in lowercase: `/incoming/*.txt` matches `/INCOMING/A.TXT`, and an inverse pattern excludes every case of what it names. Write ranges with letters of one case (`[a-z]` or `[A-Z]`). Letters outside ASCII are compared as written, so `/études/*` does not match `/ÉTUDES/a.txt`. On any other storage a pattern is matched as written, letter case included.

Actions such as user quota reset, transfer quota reset, data retention check, folder quota reset and filesystem events are executed for all matching users if the trigger is a schedule or for the affected user if the trigger is a provider event or a filesystem action.

Actions are executed in a sequential order except for sync actions that are executed before the others. For each action associated to a rule you can define the following settings:

- `Stop on failure`, the next action will not be executed if the current one fails.
- `Failure action`, this action will be executed only if at least another one fails. :warning: Please note that a failure action isn't executed if the event fails, for example if a download fails the main action is executed. The failure action is executed only if one of the non-failure actions associated to a rule fails.
- `Execute sync`, for upload events, you can execute the action(s) synchronously. Executing an action synchronously means that SFTPGo will not return a result code to the client (which is waiting for it) until your action have completed its execution. If your acion takes a long time to complete this could cause a timeout on the client side, which wouldn't receive the server response in a timely manner and eventually drop the connection. For pre-* events at least a sync action is required. If pre-delete,pre-upload, pre-download sync action(s) completes successfully, SFTPGo will allow the operation, otherwise the client will get a permission denied error.

If you are running multiple SFTPGo instances connected to the same data provider, you can choose whether to allow simultaneous execution for scheduled actions.

Some actions are not supported for some triggers, rules containing incompatible actions are skipped at runtime:

- `Filesystem events`, folder quota reset cannot be executed, we don't have a direct way to get the affected folder.
- `Provider events`, user quota reset, transfer quota reset, data retention check and filesystem actions can be executed only if  a user is updated. They will be executed for the affected user. Folder quota reset can be executed only for folders. Filesystem actions are not executed for `delete` user events because the actions is executed after the user deletion.
- `IP Blocked`, user quota reset, folder quota reset, transfer quota reset, data retention check and filesystem actions cannot be executed, we only have an IP.
- `Certificate`, user quota reset, folder quota reset, transfer quota reset, data retention check and filesystem actions cannot be executed.
- `Email with attachments` are supported for filesystem events and provider events if a user is added/updated. We need a user to get the files to attach.
- `HTTP multipart requests with files as attachments` are supported for filesystem events and provider events if a user is added/updated. We need a user to get the files to attach.
