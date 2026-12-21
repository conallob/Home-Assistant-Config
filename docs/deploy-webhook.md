# Deploy webhook (Home Assistant Link)

Every push to `main` deploys itself: GitHub Actions validates the config (and ESPHome configs), then calls a webhook on the live Home Assistant. The webhook fast-forwards `/config` to that exact commit, runs `homeassistant.check_config`, and reloads only the categories that changed.

`conallob/Home-Assistant-Meadow-Close` has the same design (`docs/deploy-webhook.md` there); the only difference is how GitHub reaches Home Assistant. Here it is the public webhook URL that Home Assistant Link provides for the automation; there it is a Cloudflare tunnel.

```
push to main
  -> deploy.yml: config + ESPHome checks, work out categories
  -> POST <HOME_ASSISTANT_WEBHOOK_URL>   (public URL from Home Assistant Link)
       {"sha": "<commit>", "categories": ["automation"]}
  -> automation/git_pull_config.yaml: sync, verify, check_config, reload
```

The full behaviour (sha handling, verification, restart-needed categories, the `shell_command` restart trap) is in [`CLAUDE.md`](../CLAUDE.md#automatic-deployment). This page is the operating manual.

## Files

| File | Role |
| --- | --- |
| `.github/workflows/deploy.yml` | On push to `main`: checks, then POST to the webhook. Maps changed paths to reload categories. |
| `automation/git_pull_config.yaml` | The webhook automation ("Git Pull Configs from Github Actions"), webhook id `github_git_pull_config`. |
| `automation/config_deploy_watchdog.yaml` | Notifies the phone if a deploy stops part way. |
| `shell_command/git_pull_config.yaml` | `git_sync_config` (to a sha), `git_pull_config` (latest main), `git_deploy_state`. |
| `input_select/deploy_status.yaml` | Records the step a deploy is on, so the watchdog can say where it died. |

## Request body

JSON, `POST` or `PUT`:

| Key | Meaning |
| --- | --- |
| `sha` | 40-character lowercase hex commit. `/config` fast-forwards to exactly it; it must already be on `origin/main`. Missing: pull latest `main`. Present but malformed: refused. Never resets or rolls back, so an older commit is a no-op. |
| `categories` | What to reload: `automation`, `script`, `scene`, `template`, `rest`, `rest_command`, `input_boolean`, `input_select`, `input_text`, `input_number`, `input_datetime`, `timer`, `themes`. Missing = all, `[]` = sync only, `restart` = send a "restart needed" notification. |

## Security

The webhook is reachable without authentication (`local_only: false`); the URL is the only secret. The id `github_git_pull_config` is in git, so it protects nothing on its own: the unguessable part is whatever Home Assistant Link puts in the public webhook URL. Treat `HOME_ASSISTANT_WEBHOOK_URL` as a credential and re-create the webhook if it leaks. Whatever reaches it can only fast-forward to a commit already on `origin/main`, and the sha is validated twice before it reaches a shell.

(Meadow Close keeps its id in `secrets.yaml` instead, because a Cloudflare tunnel URL is just `<hostname>/api/webhook/<id>`.)

## One-time setup

1. `/config` is a git checkout with `origin` set and `main` checked out, able to `git fetch` without prompting.
2. Home Assistant Link exposes the `github_git_pull_config` webhook publicly.
3. GitHub repo secret `HOME_ASSISTANT_WEBHOOK_URL` is the public URL it gives you.
4. After any `shell_command/` change, restart Home Assistant.

## Testing and manual use

```bash
# Sync only, no reloads.
curl -X POST -H 'Content-Type: application/json' \
  -d '{"sha": "<40-char sha>", "categories": []}' "$HOME_ASSISTANT_WEBHOOK_URL"

# Reload one category from latest main.
curl -X POST -H 'Content-Type: application/json' \
  -d '{"categories": ["template"]}' "$HOME_ASSISTANT_WEBHOOK_URL"
```

The webhook answers 200 regardless, so look at the trace of "Git Pull Configs from Github Actions" or `input_select.deploy_status` (a stuck value names the failed step). The watchdog notifies the phone after two minutes.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| "Config deploy did not land" | `/config` is on another branch, has diverged from `origin/main`, or has local changes the merge would overwrite. Fix in the Terminal & SSH add-on. |
| "Config deploy failed", stuck at `pulling` | `git fetch` failed, or `shell_command/` was changed and Home Assistant has not been restarted (it keeps the old commands in memory). |
| Stuck at `checking` | `check_config` rejected the config; the trace has the error. The checkout is already updated, so fix forward. |
| Stuck at `reload_<category>` | That reload service failed; see the trace. |
