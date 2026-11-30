---
description: "SFTPGo FTP/FTPS server configuration: explicit and implicit TLS, passive mode, client certificates, and TLS session reuse."
---

# FTP/FTPS

SFTPGo includes an FTP server implementation based on [RFC 959](https://datatracker.ietf.org/doc/html/rfc959){:target="_blank"}, with support for explicit and implicit TLS (FTPS).

## TLS modes

The FTP server supports four TLS modes, configured per-binding:

| Mode | Name | Description |
| ------ | ------ | ------------- |
| `0` | **Cleartext** | Plain FTP. Clients can optionally upgrade to TLS via the `AUTH TLS` command. |
| `1` | **Explicit TLS** | TLS required for both control and data connections. Clients connect in cleartext and must issue `AUTH TLS` to upgrade. |
| `2` | **Implicit TLS** | The connection is TLS-encrypted from the start (typically on port 990). |
| `3` | **Control-only TLS** | TLS required for the control connection. Encryption of the data connections is left to the client. |

Both a TLS certificate and private key must be configured to use explicit or implicit TLS. Certificates can be configured globally or per-binding, and support automatic renewal via [ACME](tutorials/lets-encrypt-certificate.md).

### TLS session reuse

TLS session reuse for data connections can be configured per-binding:

- `0` (default) — Not checked. Clients may or may not reuse sessions.
- `1` — Required for explicit FTPS. The client must reuse the control connection's TLS session for data connections (via session tickets; legacy session-ID reuse is not supported). Not supported with implicit TLS.
- `2` — Disabled (session tickets explicitly disabled). Not recommended for security reasons.

## Authentication

| Method | Description |
| -------- | ------------- |
| **Password** | Standard FTP password authentication. |
| **TLS certificate** | Mutual TLS authentication — the client certificate's Common Name (CN) is used as the username. Requires `client_auth_type` set to `1` (required) or `2` (optional) and at least one configured CA. |
| **Certificate + password** | Combined authentication — the client must present a valid certificate and provide the correct password. |

A client certificate that does not authenticate the account ends the session. The reason is written to the logs and the attempt is reported to the [defender](defender.md).

Per-user restrictions:

- **Denied login methods** — Restrict which authentication methods a user can use.
- **FTP security filter** — Require TLS for specific users, even when the binding allows cleartext connections.
- **Certificate pinning** — Restrict a user to specific client certificates via the TLS certificates filter.

Certificate revocation lists (CRLs) are supported and can be reloaded on demand via `SIGHUP` (Unix) or `paramchange` (Windows).

### FTP security filter

The per-user FTP security filter requires TLS for a single account, on bindings that allow cleartext sessions as well. It provides two distinct guarantees.

**The session requires TLS.** A cleartext session of a covered account is refused. This holds for every login and on every binding, including the accounts that a hook creates or modifies during the login.

**The password is stopped before it is sent.** SFTPGo closes a cleartext session as soon as it receives the username of a covered account, so the password stays on the client. This is a best effort: it applies when the account is known before the credentials are received, that is when it is stored in the data provider or a [pre-login hook](dynamic-user-mod.md) returns it for the username.

Deployments that create the account during the authentication — an authentication plugin, an external authentication hook, a pre-login hook that answers the authentication phase alone — know the account only after the password has been received, so the first login of such an account sends the password over a cleartext session and is then refused. Set the binding to explicit TLS (`tls_mode` `1`) to protect the credentials of every session regardless of how the accounts are provisioned.

A covered account logs in through a binding where TLS is available.

## Data connections

### Passive mode (PASV/EPSV)

In passive mode, the server opens a port for the client to connect to. Configuration options:

- **Port range** — Configurable range for passive data connections (default: 50000–50100). Each binding can set its own range.
- **Passive IP** — External IP address returned to clients. Options:
  - **Force passive IP** — Static IPv4 address.
  - **Passive host** — Hostname resolved on each connection (for dynamic IPs; adds DNS lookup latency).
  - **Passive IP overrides** — Return different IPs based on the client's network (useful for multi-homed servers or split-horizon setups).
- **IPv6** — Supported via the EPSV extension ([RFC 2428](https://tools.ietf.org/html/rfc2428){:target="_blank"}).

### Passive port multiplexing

Passive port multiplexing serves many concurrent passive transfers through a few ports, for networks where exposing a large port range is not possible, such as firewalls, load balancers or container platforms that publish a limited number of ports.

Without multiplexing, each passive transfer listens on its own port of the range, so the range must include a port for every passive transfer running at the same time. With `passive_port_multiplexing` set to `true` on a binding, the ports of the binding passive port range are shared among its clients, and each data connection is routed to its client by source IP address. Enable it only if you cannot expose a port for each concurrent passive transfer, otherwise keep the dedicated ports.

The passive port range of a binding is its own `passive_port_range`, or the global one if the binding does not set it.

**How many ports to expose.** A port is busy only from a PASV/EPSV until the data connection that follows it is established, not for the whole transfer. While it is busy, other clients with the same IP address cannot use it, clients with different IP addresses can. The range must therefore include a port for each PASV/EPSV sent at the same time to the binding by clients that share an IP address, such as parallel transfers or clients behind the same NAT. When every port is busy for an IP address, the client gets `425` and can retry.

Example with five exposed ports and explicit FTPS, which requires a [TLS certificate](#tls-modes):

```shell
SFTPGO_FTPD__BINDINGS__0__PORT=2121
SFTPGO_FTPD__BINDINGS__0__TLS_MODE=1
SFTPGO_FTPD__BINDINGS__0__TLS_SESSION_REUSE=1
SFTPGO_FTPD__BINDINGS__0__PASSIVE_PORT_RANGE__START=50000
SFTPGO_FTPD__BINDINGS__0__PASSIVE_PORT_RANGE__END=50004
SFTPGO_FTPD__BINDINGS__0__PASSIVE_PORT_MULTIPLEXING=true
```

- A binding with multiplexing requires `passive_connections_security` set to `0`, and its passive port range must not overlap the passive port range of any other binding. If any binding enables multiplexing, every FTP binding needs a passive port range, its own or the global one. The FTP service does not start otherwise.
- To use multiplexing on more bindings, for example explicit and implicit FTPS, give each binding its own part of the exposed ports, such as `50000-50002` and `50003-50004`. Each part must be sized for its binding.
- The ports of the range keep listening while the FTP service runs: set the range to the ports exposed for passive connections only.
- The [PROXY protocol](config-file.md#proxy_protocol-modes) is supported for the data connections too. Use mode `2`: with mode `1` a few dozen connections that send nothing can block a passive port for every client for up to 10 seconds.

**Security.** Use explicit FTPS with [`tls_session_reuse`](#tls-session-reuse) set to `1`, as in the example: a data connection that does not belong to the client is then rejected. Without it, clients that share an IP address, for example behind the same NAT, can receive each other's data connections: a client that connects first to the port reserved for another client with the same IP address gets its data connection, so it can read the files the other client downloads, or send the content of the files it uploads. This is a known FTP issue that also affects dedicated passive ports, but a small range makes the port easy to guess, so without TLS session reuse enable multiplexing only if your clients do not share IP addresses. TLS session reuse is not available with implicit FTPS (`tls_mode` `2`).

### Active mode (PORT/EPRT)

In active mode, the client opens a port and the server connects to it. Active mode is enabled by default and can be disabled via `disable_active_mode`.

By default, the server does not require port 20 for outbound connections (`active_transfers_port_non_20`), which allows running SFTPGo with fewer privileges.

### Connection security

Both active and passive modes enforce IP matching by default — the data connection must originate from (or go to) the same IP as the control connection. This prevents FTP bounce attacks. The check can be disabled per-mode if needed (e.g., on trusted internal networks).

:warning: Disabling IP matching for active connections makes the server vulnerable to bounce attacks. Only disable on trusted networks.

When running FTP behind a proxy, the PROXY protocol must be enabled for **both** control and data connections.

## Protocol extensions

### Standard extensions

| Extension | RFC | Description |
| ----------- | ----- | ------------- |
| AUTH / AUTH TLS | [2228](https://tools.ietf.org/html/rfc2228#page-6){:target="_blank"}, [4217](https://tools.ietf.org/html/rfc4217#section-4.1){:target="_blank"} | TLS session negotiation |
| PROT | [2228](https://tools.ietf.org/html/rfc2228#page-8){:target="_blank"} | Data channel encryption (PROT P = encrypted, PROT C = clear) |
| EPRT / EPSV | [2428](https://tools.ietf.org/html/rfc2428){:target="_blank"} | IPv6 support for active and passive mode |
| MDTM / MFMT | [3659](https://tools.ietf.org/html/rfc3659#page-8){:target="_blank"} | File modification time (query and set) |
| SIZE | [3659](https://tools.ietf.org/html/rfc3659#page-11){:target="_blank"} | Query file size |
| REST | [3659](https://tools.ietf.org/html/rfc3659#page-13){:target="_blank"} | Resume interrupted transfers |
| MLST / MLSD | [3659](https://tools.ietf.org/html/rfc3659#page-23){:target="_blank"} | Machine-readable file and directory listings |

### Optional extensions

These extensions are disabled by default and must be enabled in the [configuration](config-file.md):

| Extension | Config | Description |
| ----------- | -------- | ------------- |
| HASH, XCRC, MD5, XSHA* | `hash_support = 1` | File hash/checksum calculation. :warning: Reads the entire file — for remote backends this means downloading; for encrypted storage this means decrypting. |
| SITE (chmod) | `enable_site = true` | Enable the FTP SITE command for `chmod`. |
| AVLB | — | Query available space, respecting disk and transfer quotas. |

### Wildcard support

The `LIST` and `NLST` commands support shell-style wildcards (`*`, `?`, `[`, `]`, `^`) for filtering file names. Only single-level patterns are supported (e.g., `*.csv` works, `dir*/*.csv` does not).

## ASCII transfer mode

The FTP `TYPE` command is supported for both ASCII (`A`) and Binary (`I`) modes. By default, ASCII mode requests are honored. Set `ignore_ascii_transfer_type` to `1` to silently ignore ASCII mode requests — useful for environments with older/mainframe clients and EBCDIC files.
