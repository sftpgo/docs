---
description: "Open-source SFTPGo WebDAV server configuration: HTTPS, CORS, file locking, and client compatibility (Windows, macOS, Linux)."
---

# WebDAV

The `WebDAV` support can be enabled by configuring one or more `bindings` inside the `webdavd` configuration section.

Each user can access their home directory using the path `http/s://<SFTPGo ip>:<WevDAVPORT>/<prefix>`. By default `prefix` is empty. If you define a prefix it must be an absolute URI, for example `/dav`.

WebDAV is quite a different protocol than SFTP/FTP, there is no session concept, each command is a separate HTTP request and must be authenticated, to improve performance SFTPGo caches authenticated users. This way SFTPGo don't need to do a dataprovider query and a password check for each request.

The user caching configuration allows to set:

- `expiration_time` in minutes. If a user is cached for more than the specified minutes it will be removed from the cache and a new dataprovider query will be performed. Please note that the `last_login` field will not be updated and `external_auth_hook`, `pre_login_hook` and `check_password_hook` will not be executed if the user is obtained from the cache.
- `max_size`. Maximum number of users to cache. When this limit is reached the user with the oldest expiration date will be removed from the cache. 0 means no limit however the cache size cannot exceed the number of users so if you have a small number of users you can set this value to 0.

Users are automatically removed from the cache after an update/delete.

WebDAV protocol requires the MIME type for each file. SFTPGo determines it from the file extension: first the custom mappings defined in `cache.mime_types.custom_mappings`, then the MIME types known by the system (`/etc/mime.types` on Linux, the registry on Windows). Files with an extension that is not mapped are reported as `application/octet-stream`, their content is never read to detect the MIME type. To report a specific MIME type for an extension, add a custom mapping or add the extension to the system MIME types.

WebDAV should work as expected for most use cases but there are some minor issues and some missing features.

If you use WebDAV behind a reverse proxy ensure to preserve the `Host` header or `COPY`/`MOVE` operations will fail. For example for apache you have to set `ProxyPreserveHost On`.

A WebDAV `COPY` is handled as a download of the source followed by an upload to the destination, a `MOVE` as a rename, and the permissions checked are the ones of those operations: for example, a `COPY` needs `download` on the source and `upload` on the destination. The `copy` permission is not checked for WebDAV. It is required, in addition to `download` and `upload`, by the other ways to copy files: the REST API, the WebClient and the `sftpgo-copy` SSH command. The content of a `COPY` is not sent to the client, so it does not count against the data transfer limits.

Known issues:

- removing a directory tree on Cloud Storage backends could generate a `not found` error when removing the last (virtual) directory. This happens if the client cycles the directories tree itself and removes files and directories one by one instead of issuing a single remove command
- to be able to properly list a directory you need to grant both `list` and `download` permissions and to be able to upload files you need to grant both `list` and `upload` permissions
- a `COPY` or a `MOVE` whose destination overlaps the source is refused: the destination is the source, one of its parent directories or a path inside it, also through another name on local storage, see [Copy and move onto the same entry](config-file.md#copy-and-move-onto-the-same-entry). On local storage on Windows and macOS this includes a `MOVE` that changes only the letter case of a name: use SFTP, FTP, the WebClient or the REST API for such a rename
- a `COPY` of a directory skips the symbolic links and special files it holds, and a `COPY` whose source is one of them is refused, as with the other protocols
- if a file or a directory cannot be accessed, for example due to OS permissions issues or because a mapped path for a virtual folder is a missing, it will be omitted from the directory listing. If there is a different error then the whole directory listing will fail. This behavior is different from SFTP/FTP where you will be able to see the problematic file/directory in the directory listing, you will only get an error if you try to access it
- if you use the native Windows client please check its usage and pay particular attention to the [registry settings](https://docs.microsoft.com/en-us/iis/publish/using-webdav/using-the-webdav-redirector#webdav-redirector-registry-settings){:target="_blank"}. The default file size limit is 50MB and if you don't configure SFTPGo to use HTTPS you have to set `BasicAuthLevel` to `2`

SFTPGo has a minimal implementation for [Dead Properties](https://tools.ietf.org/html/rfc4918#section-3){:target="_blank"}. We support setting the last modification time and we return the value in the "live" properties, so basically we don't store anything.

To properly support dead properties we need a design decision, probably the best solution is to write a plugin and store them inside a supported data provider.

SFTPGo also supports setting the modification time using the `X-OC-Mtime` header. Nextcloud compatible clients set this header.
