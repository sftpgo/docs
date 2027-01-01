---
description: "Dynamically create or modify users in open-source SFTPGo before login using external programs or HTTP hooks for just-in-time provisioning."
---

# Dynamic user creation or modification

Dynamic user creation or modification is supported via an external program or an HTTP URL that can be invoked just before the user login.
To enable dynamic user modification, you must set the absolute path of your program or an HTTP URL using the `pre_login_hook` key in your configuration file.

:warning: This is an advanced feature, use it only if you know what you are doing. SFTPGo cannot foresee what the hook returns, nor correct it, and the combination with the other features can have consequences that are hard to predict or document. Test it with your configuration before using it in production.

The external program can read the following environment variables to get info about the user trying to login:

- `SFTPGO_LOGIND_USER`, it contains the user trying to login serialized as JSON. A JSON serialized user id equal to zero means the user does not exist inside SFTPGo
- `SFTPGO_LOGIND_METHOD`, possible values are: `password`, `publickey`, `keyboard-interactive`, `TLSCertificate`, `IDP` (external identity provider) or empty if the hook is executed after receiving the FTP `USER` command
- `SFTPGO_LOGIND_IP`, ip address of the user trying to login
- `SFTPGO_LOGIND_PROTOCOL`, possible values are `SSH`, `FTP`, `DAV`, `HTTP`, `OIDC` (OpenID Connect)

The program must write, on its standard output:

- an empty string (or no response at all) if the user should not be created/updated
- or the SFTPGo user, JSON serialized, if you want to create or update the given user

The response must carry the login username: it creates or updates that account and the login continues with it. Mapping several login names onto a single account is a feature of [external authentication](external-auth.md).

Any output of the program on its standard error will be recorded in the SFTPGo logs with sender `pre_login_hook` and level `warn`.

If the hook is an HTTP URL then it will be invoked as HTTP POST. The login method, the used protocol and the ip address of the user trying to login are added to the query string, for example `<http_url>?login_method=password&ip=1.2.3.4&protocol=SSH`.
The request body will contain the user trying to login serialized as JSON. If no modification is needed the HTTP response code must be 204, otherwise the response code must be 200 and the response body a valid SFTPGo user serialized as JSON.

The returned user replaces the stored one: changes made from the WebAdmin, the WebClient or the REST API that the hook does not return, including the ones made while it runs, are lost. Manage the accounts updated by the hook from the hook's source of truth.

SFTPGo keeps the two-factor configuration of the stored user, but a change saved while the hook runs can be lost too. If two-factor authentication is mandatory, always set `two_factor_protocols`, within `filters`, in the returned user: the files are not accessible with these protocols until two-factor authentication is configured.

The hook is executed before SFTPGo verifies the credentials, so a login with wrong credentials executes it too and the returned user can be stored. Return a user only if the received one has to be changed: an empty response leaves the stored user as it is. Enable the [defender](defender.md) to block the hosts that repeatedly fail to log in.

If the same user logs in several times at once, each login continues with the stored user, which can be the one returned for another login: the returned user should depend only on the account, not on the order of the executions, the IP address, the protocol or the login method.

Actions defined for user's updates will not be executed in this case and an already logged in user with the same username will not be disconnected, you have to handle these things yourself.

The program hook must finish within 30 seconds, the HTTP hook will use the global configuration for HTTP clients.

If an error happens while executing the hook then login will be denied.

:information_source: the pre-login hook is a trusted component, see [Trust model](external-auth.md#trust-model).

"Dynamic user creation or modification" and "External Authentication" are mutually exclusive, they are quite similar, the difference is that "External Authentication" returns an already authenticated user while using "Dynamic users modification" you simply create or update a user. The authentication will be checked inside SFTPGo.
In other words while using "External Authentication" the external program receives the credentials of the user trying to login (for example the cleartext password) and it needs to validate them. While using "Dynamic users modification" the pre-login program receives the user stored inside the dataprovider (it includes the hashed password if any) and it can modify it, after the modification SFTPGo will check the credentials of the user trying to login.

For SFTPGo users (not admins) authenticating using an external identity provider such as OpenID Connect, the pre-login hook will be executed after a successful authentication against the external IDP so that you can create/update the SFTPGo user matching the one authenticated against the identity provider. In this case where the pre-login hook is executed even if an external authentication hook is defined.

If you enable FTP and allow both encrypted and plain text sessions, the pre-login hook is executed after receiving the FTP `USER` command. If you return an SFTPGo user with `ftp_security` set to `1` and the FTP session is not encrypted, it will be terminated. In this case where the pre-login hook is executed even if an external authentication hook is defined.

You can disable the hook on a per-user basis.

The structure for SFTPGo users can be found within the [OpenAPI schema](https://github.com/drakkan/sftpgo/blob/main/openapi/openapi.yaml){:target="_blank"}.
