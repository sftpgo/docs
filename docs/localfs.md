---
description: "Configure the local filesystem storage backend in open-source SFTPGo with per-user home directories, cross-device rename support, and path confinement."
---

# Local filesystem

SFTPGo allow to restrict users to a specified directory on local filesystem, their "Home Dir".

To add a mapping for a directory outside the Home Dir you have to create a virtual folder, symbolic links outside the home directory are not allowed. Renaming between the home directory and a virtual folder, or between two virtual folders, is performed as a copy followed by a delete even when both are on local storage, see [Virtual folders](virtual-folders.md) for the details.

Clients cannot create symbolic links. The links present on the storage are followed as long as their target resolves inside the home directory; a link pointing outside it is rejected rather than followed. A link with an absolute target is not followed and cannot be read back, even when the target is inside the home directory: store links relative to the directory containing them. Because operations dereference a link to its target, a link can cross directories governed by different per-directory permissions, and renaming a relative link, or a directory holding it, changes where it leads. See [Symbolic links and permissions](config-file.md#symbolic-links-and-permissions) for how this interacts with per-directory permissions.

For environments with strict isolation requirements, provision each user from an empty directory that contains no symbolic links. A link cannot escape the home directory, but as described above it can cross areas of the same tree governed by different per-directory permissions.

:warning: The home directory is reached by resolving its path, so the directories that lead to it decide where a session lands. A redirection placed on that path — a symbolic link, a Windows junction, a bind mount — is followed, and the session is served from wherever it leads, with the privileges of the account SFTPGo runs under. Keep the home directory and every directory above it under administrative control and writable only by trusted accounts: provision them under a base directory reserved for them, as `users_base_dir` does, and give clients write access below their home rather than around it. This matters most where clients also hold local accounts on the host. The same applies to the mapped path of a [virtual folder](virtual-folders.md): a mapped path inside a home directory sits below directories that user can rename, so map folders outside the users' home directories.

:information_source: Path confinement operates on path resolution: it constrains where symbolic links may lead, not what the filesystem itself presents beneath the home directory. A mount point — including a Linux bind mount or a special filesystem such as `/proc` — is traversed transparently, like the ordinary directory it appears as, and special files created directly on the filesystem (device nodes, named pipes) are accessed as such. A client cannot create any of these through SFTPGo; they only appear when placed there with administrative privileges on the host, and whatever is mounted or placed inside a user's home is then reachable under that home's permissions. Keep mount points, special filesystems and device files out of the provisioned tree unless you intend to expose their contents.

:information_source: On Windows, a client cannot create directory junctions (or other mount-point reparse points) through SFTPGo. During path resolution a junction created directly on the filesystem (for example with `mklink /J`) is treated like a symbolic link and, since a junction stores an absolute target, access through it is expected to fail rather than be followed. This handling comes from the underlying runtime, not from SFTPGo itself: do not rely on it as an isolation boundary and avoid creating junctions inside a user's home directory.

:information_source: Hard links are not symbolic links: a client cannot create one through SFTPGo, and because a hard link is a second name for the same file rather than a pointer to a path, there is nothing for SFTPGo to resolve or confine. A hard link created directly on the filesystem inside a user's home exposes the linked file's contents under the home's permissions, regardless of the per-directory permissions configured for the file's original location. Do not create hard links inside a user's home that reference files you restrict elsewhere.

A home directory generated from `users_base_dir` is named after the username, so two usernames that the storage treats as the same name share it, for example `Bob` and `bob` on Windows and macOS. When usernames are not chosen by an administrator, as with [external authentication](external-auth.md) or [OpenID Connect](oidc.md), set [`naming_rules`](config-file.md#data-provider) to `6`, which allows only ASCII usernames and stores them in lowercase, or set the home directory of each account explicitly. An account whose username contains `~` needs an explicit home directory: on Windows `~` marks short names, which can reach another directory.

On Linux, per-directory permissions are matched against the path as written, and the server of a network share decides which names reach the same file. For per-directory settings on a network share, use a share that keeps names distinct, such as an NFS export of a file system that distinguishes letter case or a Samba share with `case sensitive = yes` and `mangled names = no`, or map each area to its own [virtual folder](virtual-folders.md). On an SMB/CIFS mount of a share that ignores letter case, the Linux client can report different identifiers for two spellings of one file: keep the default `serverino` mount option, even when the kernel log suggests `noserverino`.

On Windows and macOS, SFTPGo applies the settings configured for a path to the spellings the storage resolves to it, and on Windows refuses short names with a `~` and names ending with a dot or a space, as described in [Names that reach the same entry](config-file.md#names-that-reach-the-same-entry). To tell spellings apart it relies on what the storage reports: before relying on per-directory settings on a volume or an SMB share, verify that it reports a unique identifier for each file, on Windows keeps names with letters outside ASCII apart from ASCII ones, and generates short names only in the form with `~`, or not at all. On shares served by Samba, set `mangled names = no`: with the default value, `illegal`, and with `yes`, Samba resolves a short name for every long name.

Windows stores file names in UTF-16: a byte that is not part of a valid UTF-8 sequence is stored as the replacement character (U+FFFD), so names that differ only in such bytes name the same file. Clients that send file names in UTF-8 are not affected.

## Atomic uploads

With atomic uploads (`upload_mode` set to `1` or `2`) an upload that replaces an existing file is written to a new file, and the existing file is served unchanged until the rename replaces it. As a consequence:

- while the upload runs both files use disk space;
- the new file gets the default permissions and the configured uid/gid: the permissions, ACLs and extended attributes of the replaced file are not preserved;
- other hard links to the replaced file keep the previous content.

An upload that continues the existing file, such as a resume or an OpenSSH `scp` upload, keeps the file, its permissions and its hard links, but moves it to the temporary path: until the upload completes the file is not available at its path.
