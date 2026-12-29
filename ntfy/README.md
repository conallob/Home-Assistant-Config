# ntfy add-on (push notifications)

Config: `server.yml`, loaded by the ntfy add-on (`conallob/hassio-addons`, `ntfy/`) through its `extra_config_path`.

Public URL: `https://ntfy.taku.ie`, served by the `homeassistant-taku` Cloudflare tunnel to `http://4f8920b1-ntfy:2586` (defined in `conallob/infrastructure-as-code`, `cloudflare/zero_trust.tf`). The Home Assistant sidebar (ingress) view doesn't work: ntfy can't be served under a sub-path.

## Add-on options

```yaml
domain: ntfy.taku.ie
extra_config_path: ntfy/server.yml
```

The add-on only reads the file at start, so restart it after a change is deployed. If `extra_config_path` isn't offered in the add-on's configuration, rebuild the add-on first.

## What goes where

The add-on refuses to start if `server.yml` sets a key it manages itself: `base-url`, `listen-http`, `listen-https`, `cert-file`, `key-file`, `behind-proxy`, `cache-file`, `cache-duration`, `auth-file`, `attachment-cache-dir`, `auth-default-access`, `upstream-base-url`, `log-level`, `log-format`, `keepalive-interval`. Change those through the add-on options. Everything else belongs in `server.yml`.

Don't commit passwords or access tokens (including `auth-users` hashes and `auth-tokens`).

## Access

With `auth_default_access: read-write`, anyone on the internet can publish to and read any topic. To require a login, create a user in ntfy first, then set the option to `deny-all`.
