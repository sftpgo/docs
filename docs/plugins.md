---
description: "Open-source SFTPGo plugin system: extend functionality with notifiers, KMS providers, authentication, event search, and IP filtering plugins."
---

# Plugin system

SFTPGo's plugins are completely separate, standalone applications that SFTPGo executes and communicates with over RPC. This means the plugin process does not share the same memory space as SFTPGo and therefore can only access the interfaces and arguments given to it. This also means a crash in a plugin can not crash the entirety of SFTPGo.

:information_source: plugins are trusted components and their responses are applied as given, see [Trust model](external-auth.md#trust-model).

## Configuration

The plugins are configured via the `plugins` section in the main SFTPGo configuration file. You basically have to set the path to your plugin, the plugin type and any plugin specific configuration parameters. If you set the SHA256 checksum for the plugin executable, SFTPGo will verify the plugin integrity before starting it.

For added security you can enable the automatic TLS. In this way, the client and the server automatically negotiate mutual TLS for transport authentication. This ensures that only the original client will be allowed to connect to the server, and all other connections will be rejected. The client will also refuse to connect to any server that isn't the original instance started by the client.

The following plugin types are supported:

- `auth`, allows to authenticate users.
- `notifier`, allows to receive notifications for supported filesystem events such as file uploads, downloads etc. and provider events such as objects add, update, delete.
- `kms`, allows to support additional KMS providers.
- `ipfilter`, allows to allow/deny access based on client IP.

An `auth` plugin response must carry the login username: it creates or updates that account and the login continues with it. Mapping several login names onto a single account is a feature of [external authentication](external-auth.md).

Full configuration details can be found [here](config-file.md).

:warning: Please note that the plugin system is experimental, the configuration parameters and interfaces may change in a backward incompatible way in future.

## Available plugins

Some "official" supported plugins can be found [here](https://github.com/sftpgo/){:target="_blank"}.

## Plugin Development

:warning: Advanced topic! Plugin development is a highly advanced topic in SFTPGo, and is not required knowledge for day-to-day usage. If you don't plan on writing any plugins, we recommend not reading this section of the documentation.

Because SFTPGo communicates to plugins over a RPC interface, you can build and distribute a plugin for SFTPGo without having to rebuild SFTPGo itself.

In theory, because the plugin interface is HTTP, you could even develop a plugin using a completely different programming language! (Disclaimer, you would also have to re-implement the plugin API which is not a trivial amount of work).

Developing a plugin is simple. The only knowledge necessary to write a plugin is basic command-line skills and basic knowledge of the [Go programming language](https://go.dev/){:target="_blank"}.

Your plugin implementation needs to satisfy the interface for the plugin type you want to build. You can find these definitions in the [docs](https://pkg.go.dev/github.com/sftpgo/sdk/plugin#section-directories){:target="_blank"}.

A notifier plugin that refuses a provider event with the gRPC `ResourceExhausted` status code, for example because the message exceeds its maximum receive size, receives the event again without the object data. Do not use this status code for other errors.

The SFTPGo plugin system uses the HashiCorp [go-plugin](https://github.com/hashicorp/go-plugin){:target="_blank"} library. Please refer to its documentation for more in-depth information on writing plugins.
