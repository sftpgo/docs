---
description: "Migrate SFTPGo Event Manager rules to the new Go template syntax introduced in v2.7.20250726."
---

# Migration from Previous Versions

Starting with version `v2.7.20250726`, SFTPGo introduced a new templating system for the Event Manager.

If you are upgrading from a version **prior to `v2.7.20250726`** or from the **open-source edition**, you need to manually migrate your existing actions to the new templating syntax.

## What changed

In earlier versions, event actions relied on simple placeholder replacement and attempted to automatically determine the output format (plain text or JSON) based on headers like `Content-Type`. This approach was limited and sometimes unreliable.

The new system uses Go's full [template engine](https://pkg.go.dev/text/template){:target="_blank"}, giving you explicit control over formatting with functions like `toJson`, `stringJoin`, and `pathDir`. You must now be explicit about how values are formatted — for example, using `toJson` to ensure correct quoting and escaping in JSON output.

See the [Placeholders & Templates](placeholders.md) reference for the complete list of available placeholders and helper functions.

## Removed placeholders

The following placeholders have been removed. Each entry shows the old syntax and the recommended replacement.

### `{{.StatusString}}`

Create a lookup map and use `mapToString`:

```json
{{- $statusMap := createDict 1 "OK" 2 "KO" 3 "Quota exceeded" -}}
{{ mapToString .Status $statusMap }}
```

This approach also lets you customize the status labels.

### `{{.ErrorString}}`

Use `{{.Errors}}` (a list) with `stringJoin`:

```json
{{ stringJoin .Errors ", " }}
```

### `{{.EscapedVirtualPath}}`

Use `urlEscape` — it works on any placeholder:

```json
{{ urlEscape .VirtualPath }}
```

### `{{.VirtualDirPath}}` and `{{.VirtualTargetDirPath}}`

Use `pathDir`:

```json
{{ pathDir .VirtualPath }}
{{ pathDir .VirtualTargetPath }}
```

### `{{.Ext}}`

Use `pathExt` — it works on any path:

```json
{{ pathExt .VirtualPath }}
```

### `{{.TargetName}}`

Use `pathBase`:

```json
{{ pathBase .VirtualTargetPath }}
```

### `{{.DateTime}}`, `{{.Year}}`, `{{.Month}}`, `{{.Day}}`, `{{.Hour}}`, `{{.Minute}}`

All replaced by the single `{{.Timestamp}}` time object. Format it as needed:

```json
{{ .Timestamp.UTC.Format "2006-01-02T15:04:05.000" }}
{{ .Timestamp.Year }}
{{ .Timestamp.Hour }}
```

See the [Timestamp section](placeholders.md#timestamp) for all available methods.

### `{{.ObjectData}}` and `{{.ObjectDataString}}`

Replaced by `{{.Object}}`:

- `{{.Object.JSON}}` — equivalent to the old `{{.ObjectData}}`
- `{{.Object.JSON | toJson}}` — equivalent to the old `{{.ObjectDataString}}`

### `{{.Metadata}}` and `{{.MetadataString}}`

`{{.Metadata}}` is now an object (map of strings):

- `{{ toJson .Metadata }}` — equivalent to the old `{{.Metadata}}`
- `{{ toJson .Metadata | toJson }}` — equivalent to the old `{{.MetadataString}}`

### `{{.IDPField<fieldname>}}`

Individual field placeholders have been replaced by the generic `{{.IDPFields}}` object:

```json
{{ .IDPFields.fieldname }}
```

Previously only string fields were available. Now all fields are propagated with their original types as defined in your Identity Provider.

## Symbolic link creation

Clients cannot create symbolic links. A workflow that created links over SFTP or with the FTP `SITE SYMLINK` command receives an unsupported-operation error. The [`symlink_mode`](config-file.md#symbolic-links-and-permissions) setting is read for compatibility and has no effect, a value other than `0` logs a warning at startup, and the `create_symlinks` permission is accepted without effect, so existing configurations and backups load unchanged.

To give users a directory outside their home, or to share one between users, map it as a [virtual folder](virtual-folders.md): a [sub-path](virtual-folders.md#sub-path) serves part of a folder, and [exposed sub-paths](virtual-folders.md#exposed-sub-paths) serve several of its directories in one mapping. Per-directory permissions and file pattern filters apply to each mount path.

Symbolic links already present on the storage continue to be followed, confined to the user's accessible area. A sub-path is resolved inside its folder: a sub-path that reaches outside the folder through a link reports an error, map its target as a folder of its own. The links clients created with earlier versions remain on the storage: list them, for example with `find /srv/sftpgo -type l`, or `dir /AL /S` on Windows, which also lists junctions, and remove the ones that are not intended, in particular inside home directories, below the mapped paths of virtual folders and on the remote accounts of SFTP users and folders. See [Symbolic links and permissions](config-file.md#symbolic-links-and-permissions) for the full model.

## Need help?

If you need assistance migrating your actions, please don't hesitate to [contact us](https://sftpgo.com){:target="_blank"}.
