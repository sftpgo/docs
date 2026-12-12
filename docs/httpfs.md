---
description: "Use a custom HTTP/S service as a storage backend in open-source SFTPGo via a simple REST API contract."
---

# HTTP/S storage backend

SFTPGo can use custom storage backend implementations compliant with the REST API documented [here](https://github.com/drakkan/sftpgo/blob/main/openapi/httpfs.yaml){:target="_blank"}.

:warning: HTTPFs is a work in progress and makes no API stability promises.

The only required parameter is the HTTP/S endpoint that SFTPGo must use to make API calls.
If you define `http://127.0.0.1:9999/api/v1` as endpoint, SFTPGo will add the API path, for example for the `stat` API it will invoke `http://127.0.0.1:9999/api/v1/stat/{name}`.

You can set a `username` and/or a `password` to instruct SFTPGo to use the basic authentication, or you can set an API key to instruct SFTPGo to add it to each API call in the `X-API-KEY` HTTP header.

The equality check mode defines when two HTTP/S configurations are the same storage, which allows renames between them: by default the endpoint and the username must match, with `1` on both configurations the endpoint alone.

Here is a mapping between HTTP response codes and protocol errors:

- `401`, `403` mean permission denied error
- `404`, means not found error
- `501`, means not supported error
- `200`, `201`, mean no error
- any other response code means a generic error

The response to the `create` API is read when the upload ends. An SFTP upload that truncates an existing file removes the size of that file from the used quota when the file is opened: if the API then refuses the upload, the file is kept but its size is missing from the used quota until the next [quota update](eventmanager.md).

HTTPFs can also connect to UNIX domain sockets. To use UNIX domain sockets you need to set an endpoint with the following conventions:

- the URL schema can be `http` or `https` as usual.
- The URL host must be `unix`.
- The socket path is mandatory and is set using the `socket_path` query parameter. The path must be query escaped.
- The optional API prefix can be set using the `api_prefix` query parameter. The prefix must be query escaped.

Here is an example endpoint for UNIX domain socket connections: `http://unix?socket_path=%2Ftmp%2Fsftpgofs.sock&api_prefix=%2Fapi%2Fv1`. In this case we are connecting using the `HTTP` protocol to the socket `/tmp/sftpgofs.sock` and we use the `/api/v1` prefix for API URLs.

Restrictions are matched against the requested path as written, and the implementation of the API decides which names reach the same file: implement it so that names that differ in any character name different files, see [Names that reach the same entry](config-file.md#names-that-reach-the-same-entry).
