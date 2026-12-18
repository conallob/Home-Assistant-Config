# Vector add-on

Config: `vector.yaml` (logs, live), `apps.yaml.disabled` (other add-ons' logs, staged until the add-on has journal access) and `metrics.yaml.disabled` (metrics, not loaded yet), in `/config/vector/`.
Design: [`conallob/homelab` ADR 005](https://github.com/conallob/homelab/blob/main/docs/decisions/005-observability.md).

Writes to GCP project `observability-494609` as `ha-otel-writer`
(`infrastructure-as-code/gcp`): logs to bucket `taku-obs-logs` under `ha/` and
to Cloud Logging, metrics to the Telemetry API. `unix-logs-storage` is no
longer used.

## Add-on mode

The Vector add-on (`conallob/hassio-addons`, `vector/`) must run with
`config_mode: directory` and `config_dir: /config/vector`. In the default
`embedded` mode it regenerates `/config/vector/vector.yaml` from its own
`vector_config` option on every start and would overwrite this file.

In directory mode Vector loads every `*.yaml`, `*.yml`, `*.toml` and `*.json`
file directly inside `/config/vector`, and only those. That is why
`metrics.yaml.disabled` is not loaded, and why secrets live in the
`secrets/` and `gcp/` subdirectories: a `secrets.json` next to `vector.yaml`
would be parsed as Vector config and stop it starting.

Vector's state (journald checkpoints and the sinks' disk buffers) lives in `data_dir: /data`,
the add-on's persistent directory. Without it Vector uses `/var/lib/vector` inside the
container, which an add-on restart or update wipes: the journal is then re-read from the
start of the boot (duplicate objects in GCS) and anything buffered during an outage is
lost. Changing `data_dir` needs an add-on restart, not just a config reload.

## Files that are not in git

| File | Contents |
| --- | --- |
| `vector/gcp/credentials.json` | Service account key for `ha-otel-writer`. Create it by hand, store it in 1Password, and revoke the old `home-assistant-taku` key once this is live. |
| `vector/secrets/secrets.json` | (metrics only, once enabled) `{"ha_token": "<long-lived access token>"}`, for scraping `/api/prometheus`. |

Both are in `.gitignore`.

`prometheus:` in `configuration.yaml` has no `filter:`, so `/api/prometheus`
exports every entity. Add `include_domains` / `exclude_entity_globs` there
before enabling the metrics leg, or GMP ingestion cost scales with your entity
count.

## Metrics

Metrics are collected by the Alloy add-on, not by Vector: see `alloy/README.md`. `metrics.yaml.disabled` stays as the Vector version for when its `opentelemetry` sink can authenticate to Google ([conallob/homelab#70](https://github.com/conallob/homelab/issues/70)). Do not enable both.

## Open

* The Telemetry API wants an OAuth access token, which a service account key
  does not give Vector directly. The metrics sink is left unresolved until that
  is settled; logs do not depend on it.
* Whether natively scraped metrics encode as OTLP at all is unproven (the
  `opentelemetry` sink is beta). Fallback: Grafana Alloy for the metrics leg.
