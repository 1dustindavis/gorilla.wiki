### Configuration

The configuration file should either be in the default location (`C:\ProgramData\gorilla\config.yaml`) or passed to the binary like this `--config C:\path\to\config.yaml`.

```yaml
---
url: https://YourWebServer/gorilla/
manifest: example
catalog: production
cachepath: C:/gorilla/cache
auth_user: GorillaRepoUser
auth_pass: pizzaisyummy
tls_auth: true
tls_client_cert: c:/certs/client.pem
tls_client_key: c:/certs/client.key
tls_server_cert: c:/certs/server.pem
```

### Required Keys
* `url` is the path on your server that contains the directories for manifests, catalogs, and packages.
* `manifest` is the primary manifest that is assigned to this machine.
* `catalog` is the catalog that is assigned to this machine.

### Optional Keys
* `cachepath` is Gorilla's working directory, and may store copies of manifests, catalogs, or packages. If `cachepath` is not provided, it will default to `%ProgramData%/gorilla/cache`.

Basic Auth
* `auth_user` is an optional username for http basic auth.
* `auth_pass` is an option password for http basic auth.

TLS Auth
* `tls_auth` must be true if you are using TLS mutual authentication.
* `tls_client_cert` is the absolute path to your client certificate in PEM format.
* `tls_client_key` is the absolute path to your client private key in PEM format.
* `tls_server_cert` is the absolute path to your server's CA cert in PEM format.