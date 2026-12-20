# Alloy add-on (metrics)

Config: `metrics.alloy`, loaded by the Grafana Alloy add-on (`conallob/hassio-addons`, `alloy/`) through its `extra_config_path`. It scrapes Home Assistant (`/api/prometheus`), the Cloudprober add-on and Alloy itself, keeps an allowlist, and writes OTLP to Google's Telemetry API in `observability-494609` as `ha-otel-writer`. Logs stay in Vector (`vector/`).
Design and why Alloy and not Vector: [`conallob/homelab` ADR 005](https://github.com/conallob/homelab/blob/main/docs/decisions/005-observability.md), D1. Moving the metrics into Vector later, once its `opentelemetry` sink can authenticate to Google: [conallob/homelab#70](https://github.com/conallob/homelab/issues/70).

## Add-on options

Needs the Alloy add-on at 1.23.0 or later (the `stability_level` and `google_credentials_path` options). In the add-on's configuration:

```yaml
collect_prometheus: false     # metrics.alloy does the scraping; the add-on's own would scrape a second time
collect_logs: false
extra_config_path: alloy
google_credentials_path: alloy/gcp/credentials.json
stability_level: public-preview   # otelcol.auth.google is public-preview
```

`extra_config_path` loads every `*.alloy` file directly in `/config/alloy`; the `gcp/` subdirectory is not read. The add-on only reads files at start, so restart it after a `git pull`.

## Files that are not in git

| File | Contents |
| --- | --- |
| `alloy/gcp/credentials.json` | Service account key for `ha-otel-writer`. Make a second key for this add-on instead of reusing Vector's (`vector/gcp/credentials.json`), so either can be revoked alone. Store it in 1Password. |

It is in `.gitignore`. Keys come from `gcloud iam service-accounts keys create` (or the console) for `ha-otel-writer@observability-494609.iam.gserviceaccount.com`; the account already holds `roles/monitoring.metricWriter` and `roles/telemetry.writer`.

## Checking it

After starting the add-on, look for errors in its log. Google reports one problem per request, so a fix can uncover the next one; the ones already known are listed at the top of `metrics.alloy`. Then query Google's Prometheus-compatible API (this works from anywhere with `gcloud`):

```bash
curl -s -G -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  --data-urlencode 'query=count by (job) (up{site="woodlands"})' \
  "https://monitoring.googleapis.com/v1/projects/observability-494609/location/global/prometheus/api/v1/query"
```

You should see `home_assistant`, `alloy` and, once that add-on is healthy, `cloudprober`.

## Tuning

`prometheus.relabel "google"` in `metrics.alloy` is an allowlist, because `/api/prometheus` exports every entity and Google bills by sample. The `homeassistant_*` names in it are the Prometheus integration's documented families, not yet checked against this instance: list the real names and trim or extend it. `prometheus:` in `configuration.yaml` also has no `filter:`; adding `include_domains` there would shrink the scrape, but needs a restart.

## CI

`alloy-config-check.yaml` runs `alloy validate` on `alloy/*.alloy` with the add-on's Alloy version. Keep `ALLOY_VERSION` equal to the version of the Alloy add-on in `conallob/hassio-addons` (`alloy/config.yaml`).
