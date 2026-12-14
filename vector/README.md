# Vector add-on

Config: `vector.yaml` (logs, live) and `metrics.yaml.disabled` (metrics, not loaded yet), in `/config/vector/`.
Design: [`conallob/homelab` ADR 005](https://github.com/conallob/homelab/blob/main/docs/decisions/005-observability.md).

Writes to GCP project `observability-494609` as `ha-otel-writer`
(`infrastructure-as-code/gcp`): logs to bucket `taku-obs-logs` under `ha/` and
to Cloud Logging, metrics to the Telemetry API. `unix-logs-storage` is no
longer used.

## Files that are not in git

| File | Contents |
| --- | --- |
| `vector/gcp/credentials.json` | Service account key for `ha-otel-writer`. Create it by hand, store it in 1Password, and revoke the old `home-assistant-taku` key once this is live. |
| `vector/secrets.json` | (metrics only, once enabled) `{"ha_token": "<long-lived access token>"}`, for scraping `/api/prometheus`. |

Both are in `.gitignore`.

## Open

* The Telemetry API wants an OAuth access token, which a service account key
  does not give Vector directly. The metrics sink is left unresolved until that
  is settled; logs do not depend on it.
* Whether natively scraped metrics encode as OTLP at all is unproven (the
  `opentelemetry` sink is beta). Fallback: Grafana Alloy for the metrics leg.
