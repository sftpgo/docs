---
description: "Use Azure Blob Storage as a backend in open-source SFTPGo with shared key, SAS token, or default Azure credential (Managed Identity) authentication."
---

# Azure Blob Storage backend

To connect SFTPGo to Azure Blob Storage, you need to specify the access credentials. Azure Blob Storage has different options for credentials, we support:

1. Providing an account name and account key.
2. Providing a shared access signature (SAS).

If you authenticate using account and key you also need to specify a container. The endpoint can generally be left blank, the default is `blob.core.windows.net`.

If you provide a SAS URL the container is optional and if given it must match the one inside the shared access signature.

If you want to connect to an emulator such as [Azurite](https://github.com/Azure/Azurite){:target="_blank"} you need to provide the account name/key pair and an endpoint prefixed with the protocol, for example `http://127.0.0.1:10000`.

Specifying a different `key_prefix`, you can assign different "folders" of the same container to different users. This is similar to a chroot directory for local filesystem. Each SFTPGo user can only access the assigned folder and its contents. The folder identified by `key_prefix` does not need to be pre-created.

For multipart uploads you can customize the parts size and the upload concurrency. Please note that if the upload bandwidth between the client and SFTPGo is greater than the upload bandwidth between SFTPGo and the Azure Blob service then the client should wait for the last parts to be uploaded to Azure after finishing uploading the file to SFTPGo, and it may time out. Keep this in mind if you customize these parameters.

The configured container must exist.

Uploads, removals, copies and renames are conditional: an upload fails if, while it is in progress, another session or another SFTPGo instance creates, replaces or removes the target file, a removal fails if the file was replaced in the meantime, a copy or a rename fails if the target was created or replaced in the meantime. The file is then left as the other change made it.

This backend is very similar to the [S3](s3.md) backend, and it has similar limitations.
