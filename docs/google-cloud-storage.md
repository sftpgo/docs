---
description: "Use Google Cloud Storage as a backend in open-source SFTPGo with service account credentials or automatic authentication."
---

# Google Cloud Storage backend

To connect SFTPGo to Google Cloud Storage you can use use the Application Default Credentials (ADC) strategy to try to find your application's credentials automatically or you can explicitly provide a JSON credentials file that you can obtain from the Google Cloud Console. Take a look [here](https://cloud.google.com/docs/authentication/production#providing_credentials_to_your_application){:target="_blank"} for details.

Specifying a different `key_prefix`, you can assign different "folders" of the same bucket to different users. This is similar to a chroot directory for local filesystem. Each SFTP/SCP user can only access the assigned folder and its contents. The folder identified by `key_prefix` does not need to be pre-created.

You can optionally specify a [storage class](https://cloud.google.com/storage/docs/storage-classes){:target="_blank"} too. Leave it blank to use the default storage class.

The configured bucket must exist.

Uploads, removals, copies and renames are conditional: an upload fails if, while it is in progress, another session or another SFTPGo instance creates, replaces or removes the target file, a removal fails if the file was replaced or removed in the meantime, a copy or a rename fails if the target was created or replaced in the meantime. This also allows failed requests to be retried safely.

This backend is very similar to the [S3](s3.md) backend, and it has similar limitations, except that upload resume is always supported.
