---
description: "Enable transparent data-at-rest encryption in open-source SFTPGo. Files are encrypted with AES-256-GCM before writing to disk and decrypted on read."
---

# Data At Rest Encryption (DARE)

SFTPGo supports data at-rest encryption via its `cryptfs` virtual file system, in this mode SFTPGo transparently encrypts and decrypts data (to/from the local disk) on-the-fly during uploads and/or downloads, making sure that the files at-rest on the server-side are always encrypted.

Data At Rest Encryption is supported for local filesystem, for cloud storage backends you can use their server side encryption feature.

So, because of the way it works, as described here above, when you set up an encrypted filesystem for a user you need to make sure it points to an empty path/directory (that has no files in it). Otherwise, it would try to decrypt existing files that are not encrypted in the first place and fail.

The SFTPGo's `cryptfs` is a tiny wrapper around [sio](https://github.com/minio/sio){:target="_blank"} therefore data is encrypted and authenticated using `AES-256-GCM` or `ChaCha20-Poly1305`. AES-GCM will be used if the CPU provides hardware support for it.

The only required configuration parameter is a `passphrase`, each file will be encrypted using an unique, randomly generated secret key derived from the given passphrase using the HMAC-based Extract-and-Expand Key Derivation Function (HKDF) as defined in [RFC 5869](http://tools.ietf.org/html/rfc5869){:target="_blank"}. It is important to note that the per-object encryption key is never stored anywhere: it is derived from your `passphrase` and a randomly generated initialization vector just before encryption/decryption. The initialization vector is stored with the file.

The passphrase is stored encrypted itself according to your [KMS configuration](kms.md) and is required to decrypt any file encrypted using an encryption key derived from it. Configuring a KMS master key is recommended, so the passphrase stays confidential even if a copy of the data provider leaks.

The encrypted filesystem has some limitations compared to the local, unencrypted, one:

- Resuming uploads is not supported.
- Opening a file for both reading and writing at the same time is not supported and so clients that require advanced filesystem-like features such as `sshfs` are not supported too.
- Truncate is not supported.
- System commands are not supported: they will store data unencrypted.
- Uploads and downloads are streamed through a temporary file, created in the user's root directory and removed as soon as it is created, which holds unencrypted data while the transfer is in progress. It cannot be reached through SFTPGo, but its data blocks may remain on the storage device after the transfer. If the storage device itself is not trusted, combine DARE with block-level encryption, for example LUKS.

DARE encrypts file contents only and is backed by the local filesystem, so symbolic-link handling and per-directory permissions follow the [local filesystem](localfs.md) model described in [Symbolic links and permissions](config-file.md#symbolic-links-and-permissions).
