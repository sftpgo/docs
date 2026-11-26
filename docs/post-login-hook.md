---
description: "Run a custom action after a successful or failed login in SFTPGo. Use for audit logging, notifications, or adaptive security."
---

# Post-login hook

This hook is executed after a login, and after an SSH or FTP connection closed before a login attempt. Defining an appropriate `post_login_scope` you can get notifications for failed logins, successful logins or both.

The `post-login-hook` can be defined as the absolute path of your program or an HTTP URL.

If the hook defines an external program it can read the following environment variables:

- `SFTPGO_LOGIND_USERNAME`, the username. It is empty for a connection closed before a login attempt
- `SFTPGO_LOGIND_USER`, it contains the user serialized as JSON. The username is empty for a connection closed before a login attempt. It is empty if the user exceeds the environment size limits of the operating system and the program cannot be started with it
- `SFTPGO_LOGIND_IP`
- `SFTPGO_LOGIND_METHOD`, possible values are `publickey`, `password`, `keyboard-interactive`, `publickey+password`, `publickey+keyboard-interactive`, `password+publickey`, `keyboard-interactive+publickey`, `TLSCertificate`, `TLSCertificate+password` or `no_auth_tried`, `IDP` (external identity provider)
- `SFTPGO_LOGIND_STATUS`, 1 means login OK, 0 login KO
- `SFTPGO_LOGIND_PROTOCOL`, possible values are `SSH`, `FTP`, `DAV`, `HTTP`, `OIDC` (OpenID Connect)

Global environment variables are cleared, for security reasons, when the script is called. You can set additional environment variables in the "command" configuration section.
The program must finish within 20 seconds.

If the hook is an HTTP URL then it will be invoked as HTTP POST. The login method, the used protocol, the ip address and the status of the user are added to the query string, for example `<http_url>?login_method=password&ip=1.2.3.4&protocol=SSH&status=1`.
The request body will contain the user serialized as JSON.

The structure for SFTPGo users can be found within the [OpenAPI schema](https://sftpgo.com/rest-api){:target="_blank"}.

The HTTP hook will use the global configuration for HTTP clients and will respect the retry, TLS and headers configurations. See the HTTP Clients (`http`) section of the [config reference](config-file.md#http-clients).

The `post_login_scope` supports the following configuration values:

- `0` means notify both failed and successful logins
- `1` means notify failed logins. Connections closed before a login attempt are notified as failed logins, with an empty username
- `2` means notify successful logins
