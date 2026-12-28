# agentgateway add-on (MCP gateway and local inference)

Config: `config.yaml`, loaded by the agentgateway add-on (`conallob/hassio-addons`, `agentgateway/`) through its `extra_config_path`. One listener on `:3000`, two sections of routes told apart by URI:

| URI | Goes to | Section |
| --- | --- | --- |
| `/omnifocus` | `omnifocus-sync-mcp` add-on, `:8642/mcp` | MCP servers |
| `/obsidian` | `obsidian_headless` add-on, `:8420/` | MCP servers |
| `/inference/v1/...` | Ollama at `inference.int.taku.ie:11434` (OpenAI-compatible) | Local inference |

Every route is bound to two hostnames: `agentgateway.conall.dev` (the public name, served through Cloudflare Access and the `homeassistant-taku` tunnel, defined in `conallob/infrastructure-as-code`) and `4f8920b1-agentgateway` (the add-on's own name, for other add-ons on the Supervisor network). Any other `Host` gets a 404, so reaching port 3000 by IP or `homeassistant.local` doesn't work. To serve another name, add it to the `hostnames` list on the first route; the others share it.

Clients use the inference route as an OpenAI base URL: `https://<gateway>/inference/v1`. The gateway strips `/inference`, so Ollama sees `/v1/chat/completions`. Chat completions and embeddings are parsed and translated by the gateway; every other path (`/v1/models`, ...) is passed to Ollama unchanged. That's the `policies.ai.routes` map on the backend: without it the gateway parses every request as an LLM request, and a body-less `GET /v1/models` fails with `failed to parse Completions request: EOF while parsing a value`. Moving to the homelab k8s agent substrate later is a one-line change: `hostOverride` on the `ollama` backend.

## Add-on options

The add-on refuses an empty `agentgateway_config`, and appends the `extra_config_path` file to it without merging, so the two must not share a top-level key (`config`, `binds`, ...). Keep the option minimal and let this file own `binds`:

```yaml
agentgateway_config: |
  config: {}
extra_config_path: agentgateway/config.yaml
cloudflare_access_team_hostname: <team>.cloudflareaccess.com
cloudflare_access_aud: <AUD tag>
```

Set the two `cloudflare_access_*` options (see the add-on's DOCS.md): without them the gateway serves every tool and the inference route to anyone who can reach port 3000. They add a top-level `policies:` key, so don't define one in `config.yaml`.

The gateway injects no backend credentials, so the add-on's `secrets` option stays empty: callers authenticate once, with OAuth2 through Cloudflare Access. That needs the backends to accept it: the OmniFocus add-on runs with `auth_mode: none`, and the Obsidian add-on with `tunnel_mode: cloudflare`, a blank `mcp_auth_token` and the same `cloudflare_access_*` options, so it validates the Access JWT itself. Don't create files in `/data/secrets` by hand: the add-on deletes everything there at each start.

The add-on only reads files at start: restart it after a `git pull`.

## Adding an MCP server

Copy a route in section 1 of `config.yaml`: new URI, the add-on's hostname (`<repo hash>-<slug>`, underscores as hyphens, on its **Info** page), and its port and MCP path. If that backend needs a credential of its own, add `policies.backendAuth.key.file: /data/secrets/<name>` to the target and put `<name>` in the add-on's `secrets` option. `myfitnesspal-mcp` isn't wired in: it authenticates with OAuth rather than a static bearer token, so decide how the gateway should present itself before adding it.

## Things to check after the first start

- The add-on log should say `agentgateway_config is valid`, then start the gateway.
- Obsidian rejects requests whose `Host` header isn't in `mcp_allowed_hosts` (`Invalid Host header`, HTTP 421). If `/obsidian` returns that, add `4f8920b1-obsidian-headless:8420` to that add-on's `mcp_allowed_hosts`.
- Test the inference route from inside the network:

  ```bash
  curl -s http://<ha-host>:3000/inference/v1/models   # only if port 3000 is published
  ```

The add-on's hostnames come from the live system (`hassio__get_apps`); if an add-on is reinstalled from a different repository, its hash prefix changes and the `host:` entries need updating.
