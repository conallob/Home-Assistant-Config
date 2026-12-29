# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Home Assistant configuration repository. Home Assistant uses YAML-based configuration files to define automations, integrations, sensors, templates, and more. The configuration follows a split-configuration pattern where different types of entities are organized into separate files and directories.

## Configuration Architecture

### Main Configuration Structure

The `configuration.yaml` file serves as the entry point and uses `!include` and `!include_dir_*` directives to load configuration from organized directories:

- **Automations**: Two types are used with a prototyping workflow
  - `automation ui: !include automations.yaml` - **Prototyping area** for automations being developed via the Home Assistant UI. These may deviate from git as they are works-in-progress.
  - `automation manual: !include_dir_named /config/automation` - **Production automations** stored as individual YAML files (one automation per file). Once an automation has been prototyped and tested via the UI, it should be moved here.
- **Templates**: `!include_dir_list /config/template` - Template entities loaded from individual YAML files
- **Sensors**: `!include_dir_list /config/sensor` - Sensor definitions loaded from individual YAML files
- **REST Commands**: `!include_dir_named /config/rest_command` - RESTful command definitions for external API calls
- **Scenes, Scripts, Groups**: Each has a dedicated YAML file (`scenes.yaml`, `scripts.yaml`, `groups.yaml`)

### Key Directories

- `automation/` - Production automations stored as individual YAML files (one per automation)
- `input_boolean/` - `input_boolean` helpers (manual toggles), one file per feature (`!include_dir_merge_named`)
- `input_number/` - `input_number` helpers, one file per feature (`!include_dir_merge_named`)
- `input_datetime/` - `input_datetime` helpers, one file per feature (`!include_dir_merge_named`)
- `utility_meter/` - `utility_meter` definitions, one file per feature (`!include_dir_merge_named`); electricity meters are split by day/peak/night tariff, with cost sensors in `template/electricity_cost.yaml`
- `custom_components/` - Custom integrations installed via HACS or manually (e.g., hacs, frigate, anker_solix, spook, mass, icloud3)
- `esphome/` - ESPHome device configurations for ESP32/ESP8266 devices (Bluetooth proxies, sensors, etc.)
  - `esphome/archive/` - Old/deprecated device configurations
  - `esphome/secrets.yaml` - ESPHome-specific secrets (WiFi credentials, API keys)
- `alloy/` - Config for the Grafana Alloy add-on (metrics -> Google Telemetry API); see `alloy/README.md`. Vector (`vector/`) keeps the logs
- `ntfy/` - Config for the ntfy add-on (push notifications, `https://ntfy.taku.ie`); see `ntfy/README.md`
- `appdaemon/` - AppDaemon apps (currently only watchman for monitoring missing entities)
- `blueprints/` - Automation and script blueprints from the community
- `rest_command/` - RESTful API command definitions (e.g., Megatron Redfish commands, PVOutput uploads)
- `sensor/` - Individual sensor YAML files (e.g., Solis solar inverter)
- `template/` - Template sensor/binary sensor definitions
- `themes/` - UI theme definitions
- `zigbee2mqtt/` - Zigbee2MQTT configuration and backups
- `diyhue/` - DIY Hue emulation bridge configuration

### Secrets Management

- `secrets.yaml` - Contains sensitive credentials and API keys referenced throughout the configuration using the `!secret` directive
- Never commit `secrets.yaml` to version control (it's in `.gitignore`)
- When referencing secrets in YAML files, use: `password: !secret secret_key_name`

## Common Development Tasks

### Validating Configuration

There are multiple ways to validate Home Assistant configuration:

1. **CI/CD Pipeline**: A GitHub Actions workflow automatically validates configuration on pull requests
2. **Home Assistant UI**: Developer Tools → YAML → "Check Configuration"
3. **MCP Integration**: The live running Home Assistant system is accessible via MCP for real-time validation and interaction
4. Monitor `home-assistant.log` files for errors

### Automatic Deployment

Operating manual (setup, security, troubleshooting): [`docs/deploy-webhook.md`](docs/deploy-webhook.md). `conallob/Home-Assistant-Meadow-Close` has the same webhook, reached through a Cloudflare tunnel instead of Home Assistant Link.

Changes merged to the `main` branch are automatically deployed:
- A webhook syncs the live system when commits are merged to `main`. The deploy workflow POSTs `{"sha": "<commit>"}` and the live checkout fast-forwards to exactly that commit (it must already be on `origin/main`; it never resets or rolls back, so asking for an older commit is a no-op). A call with no `sha` falls back to a plain `git pull` of latest `main`; a `sha` that isn't a 40-character lowercase hex hash is refused. The webhook is reachable without authentication (the webhook id is the only secret), so the hash is validated both in `automation/git_pull_config.yaml` and in the `shell_command/git_pull_config.yaml` template before it reaches a shell.
- After syncing, the deploy checks with `shell_command.git_deploy_state` that the live checkout is really on `main` at the target commit (both sync commands check out `main` first). If it isn't, it notifies the phone ("Config deploy did not land") and stops before reloading. GitHub can't see this: the webhook always answers 200, so a green deploy run only means the webhook was delivered.
- `shell_command/` changes only load on a restart, and a deploy that changes them only sends a "restart needed" notification. Until HA restarts it keeps running the old commands from memory, even though the new files are on disk. From 21 Nov to 3 Dec 2026 that left the pre-`sh -c` `git_sync_config` in memory, so every deploy failed at the sync step and reloaded nothing. Restart promptly after any `shell_command/` change; if the sync commands themselves are broken, restart (and if needed sync `/config` to `main` by hand in the Terminal & SSH add-on).
- Valid configuration changes take effect within seconds
- The deploy workflow works out which config categories changed (automation, template, input_number, script, ...) and sends them in the same webhook body as the `sha`, e.g. `{"sha": "<commit>", "categories": ["automation"]}`. After syncing as described above, `Git Pull Configs from Github Actions` runs `homeassistant.check_config`, then reloads only those categories (a missing `categories` key means all; `[]` means sync only).
- Changes that can't be hot-reloaded (`configuration.yaml`, `sensor/`, `binary_sensor/`, `shell_command/`, `groups.yaml`, `custom_components/`) send a "restart needed" notification to the phone instead.
- Each deploy step records itself in `input_select.deploy_status`; if a step fails, `Config Deploy Watchdog` notifies the phone with the step it stopped at. A new category needs adding to the `reload_services` map in `automation/git_pull_config.yaml`, to `input_select/deploy_status.yaml` and to the workflow's path mapping.
- Manual targeted reload: `curl -X POST -H 'Content-Type: application/json' -d '{"categories": ["template"]}' "$HOME_ASSISTANT_WEBHOOK_URL"`

### Contribution Guidelines

**Use a Pull Request for:**
- Non-trivial refactors (restructuring files, changing configuration patterns)
- New features (new automations, sensors, integrations, etc.)
- Changes that affect multiple files or components
- Any changes you want reviewed before deployment

**Direct merge to main is acceptable for:**
- Small fixes to existing configurations
- Typo corrections
- Minor adjustments to thresholds, timings, or values
- Documentation updates
- Adding or editing annotations (comments, descriptions, aliases)
- Must pass CI/CD configuration validation checks before merging

### Working with ESPHome

ESPHome devices have their own configuration workflow:

**Validation** can be done locally or via GitHub Actions:
```bash
# Validate an ESPHome configuration locally
esphome config esphome/device-name.yaml
```

**Compiling and installing firmware** should be done via the ESPHome Add-on in Home Assistant, not locally. The add-on handles OTA updates to devices on the network:
1. Open the ESPHome Add-on in Home Assistant
2. Select the device configuration
3. Click "Install" to compile and upload OTA

ESPHome secrets are stored separately in `esphome/secrets.yaml`.

#### ESPHome CI validation scope

`.github/workflows/esphome-config-check.yaml` behaves differently depending on context:

- **Pull requests:** only the configs the PR changes (or that reference a changed shared file such as `esphome/packages/*.yaml`) are validated, and block merging. This stops an unrelated broken config from blocking unrelated work. All other configs are still validated *non-blocking*; failures appear as CI warnings and in the job summary.
- **Pushes to `main` (via `deploy.yml`):** **all** configs are validated, and any failure blocks deployment. The deploy webhook runs `git pull`, which brings in *every* change on `main`, not selected files, so a config that is broken on `main` holds up the deploy of everything else.

A green PR check therefore does **not** guarantee a green deploy. If a PR check shows a warning about a config the PR doesn't touch, fix that config (or pin/repair its upstream package) before or soon after merging, otherwise the next deploy is blocked.

### Custom Components

Custom components are typically installed and managed via HACS (Home Assistant Community Store). The `custom_components/` directory contains third-party integrations that extend Home Assistant's capabilities. Each component has its own structure with Python code, translations, and service definitions.

When modifying custom components, be aware that HACS updates will overwrite local changes unless the integration is removed from HACS management.

## Important Patterns and Conventions

### REST Commands for Redfish API

The configuration includes REST commands for managing server hardware via Redfish API (Dell server "Megatron"):
- Power control commands in `rest_command/megatron_redfish_*.yaml`
- Uses BMC credentials stored in `secrets.yaml`
- Fan control is currently disabled (`.yaml.disabled` extension)

### Heating Overview

The two zone controllers below (`automation/upstairs_heating_controller.yaml`, `automation/downstairs_heating_controller.yaml`) are the only heating automations for the TRVs and Nests. The older panhans "Advanced Heating Control" blueprint automation was removed so that generations of heating automation can't stomp on each other; don't add a second heating scheduler alongside them, extend the controllers instead.

### Upstairs Heating

`automation/upstairs_heating_controller.yaml` is the only writer for the Reuben, Genevieve, Bedroom and Landing TRVs and the upstairs Nest (`climate.nest_02aa01ac111507zc`, which is the zone/boiler call for all of upstairs). Both Nests are gen2 units no longer supported by Google: they run against NoLongerEvil locally and appear in HA as MQTT climate entities, so Google Home app settings and the Google Nest integration don't apply. Its tunables live in `input_number/upstairs_heating_controller.yaml` and `input_datetime/upstairs_heating_controller.yaml`.
- Decisions use each room's own temperature sensor, not the TRV's (it sits on the radiator and reads high) or the Nest's (it reads ~1.5C above Reuben's room). The Nest is driven as a demand switch (heat at 22C when calling, idling at heat 16C as a failsafe floor otherwise), not as a thermostat.
- Don't write those three TRVs' setpoints from other automations: two writers fight. Change the controller's targets instead.
- `automation/reuben_room_minimum_temperature.yaml` only alerts; the floor itself is applied by the controller, only between `input_datetime.reuben_room_floor_start` and `_end` (20:00-08:00).
- Preheat lead time uses each room's warm-up rate as learned over the last 7 days by `template/upstairs_heating_<room>_learned_warmup_rate.yaml` (median of heating episodes, recorded from the controller's `upstairs_heating_room_call` events). The `input_number` warm-up rates are only the fallback until a room has 3 episodes.
- The landing (held at setback, `calls: false` in the controller's room list) and the bathroom (no TRV) deliberately never call for heat.
- `automation/heating_nightly_reset.yaml` sets every climate entity labelled `heating` to 14C at 04:00. It is house-wide for now and is meant to become per-zone. Don't label the controller's TRVs `heating`.

### Downstairs Heating

`automation/downstairs_heating_controller.yaml` is the only writer for the Kitchen, Sitting Room, Family Room and Hall TRVs and the downstairs Nest (`climate.nest_02aa01ac331404h0`, in the hall; the zone/boiler call for downstairs). It works the same way as the upstairs controller (room sensors, hysteresis, TRV boost, Nest heat 22C when calling / idle 16C), but on fixed windows with no learned preheat. Tunables are in `input_number/`, `input_datetime/`, `input_boolean/` and `timer/` under `downstairs_heating_controller.yaml`.
- Unless `switch.taku_holiday_mode` is on: school days (`binary_sensor.school_day`) kitchen 17C 07:00-09:00 and sitting room 19C 18:30-23:00; weekends/non-school days sitting room 19C 07:00-09:00 and 18:30-23:00; family room 19C while `binary_sensor.family_room_occupied` (Aqara FP2, debounced in `template/binary_sensor_family_room_occupied.yaml`) is on. Setback 16C otherwise.
- `input_boolean.sitting_room_laundry_drying` keeps the sitting room radiator heating (up to 22C, regardless of schedule or holiday mode) for a few hours, timed by `automation/sitting_room_laundry_drying_override.yaml`.
- The hall TRV is held at setback (`calls: false` in the controller's room list) and never calls for heat. Don't write the controller's TRVs' setpoints from other automations.
- Every TRV now belongs to one of the two controllers, so none of them should carry the `heating` label used by `automation/heating_nightly_reset.yaml`.

### Energy Monitoring and Solar Integration

The system tracks electricity usage with tariff-based utility meters:
- Three tariffs: day, peak, night
- Integration with Solis solar inverter via custom component
- PVOutput.org integration for solar generation data upload
- Powercalc integration for virtual power sensors with tariff support

### Automation Workflow

Automations follow a two-stage workflow:

1. **Prototyping Stage** (`automations.yaml`)
   - New automations are created and tested via the Home Assistant UI
   - The UI writes to `automations.yaml` which may diverge from the git repository
   - This allows rapid iteration without git commits for every tweak
   - Automations here are considered works-in-progress

2. **Production Stage** (`automation/` directory)
   - Once an automation is stable and tested, move it to `automation/` as its own file
   - Use descriptive filenames with lowercase and underscores: `my_automation_name.yaml`
   - Each file contains a single automation definition
   - These files are version-controlled and deployed via git

**Moving an automation from prototype to production:**
1. Copy the automation from `automations.yaml`
2. Create a new file in `automation/` (e.g., `automation/my_new_automation.yaml`)
3. Paste the automation content (remove the leading `- ` since it's no longer a list item)
4. Delete the automation from `automations.yaml` via the Home Assistant UI
5. Commit and push the new file

### Automation Patterns

Automations use a mix of:
- Device-based triggers (specific device IDs)
- State-based triggers (entity state changes)
- Time-based triggers (time patterns, specific times)

When creating automations:
- Add a descriptive `alias` field
- Include a `description` field for complex automations
- Use `mode: single` to prevent concurrent executions (most common)

### Template Sensors

Template sensors in the `template/` directory calculate derived values:
- Net power/energy calculations (solar generation - consumption)
- Binary sensors for custom logic (e.g., school day detection)
- Tariff-related calculations for electricity pricing

### Include Directory File Structure

When using `!include_dir_list` (for `sensor/` and `template/` directories), each YAML file must contain exactly **one** sensor/entity definition. Do not put multiple sensors in the same file - this will cause validation errors like "expected a dictionary, got list".

**Correct** - One sensor per file as a dictionary (no leading dash):
```yaml
# sensor/my_sensor.yaml
platform: history_stats
name: "My Sensor"
entity_id: binary_sensor.something
state: "on"
type: time
start: "{{ now().replace(month=1, day=1, hour=0, minute=0, second=0, microsecond=0) }}"
end: "{{ now() }}"
```

**Incorrect** - Using list syntax (with dash) will fail:
```yaml
# sensor/my_sensor.yaml - THIS WILL FAIL
- platform: history_stats
  name: "My Sensor"
  ...
```

If you need multiple related sensors, create separate files (e.g., `conall_wfh_annual_days.yaml` and `ciara_wfh_annual_days.yaml`).

### Fractional Configs and `configuration.yaml` Churn

`configuration.yaml` should stay a thin index of `!include` / `!include_dir_*` directives, not a place where feature-specific settings accumulate. When a change needs new config for a domain that's still inline in `configuration.yaml` (e.g. `input_number`, `input_datetime`, `input_boolean`, `input_text`, `input_select`, `counter`, `timer`), prefer converting that domain to a directory of fractional configs over adding another inline entry:

- Create a directory named after the domain (e.g. `input_number/`, `input_datetime/`), matching the existing `automation/`, `sensor/`, `template/`, `rest_command/` pattern.
- Point `configuration.yaml` at it with `!include_dir_merge_named <dir>` (each file is a dict of `entity_key: {options}`, merged into the domain) — this is the right loader for domains like `input_number`/`input_datetime`/`input_boolean` where the top-level YAML is itself a mapping of entity keys (see `frontend: themes: !include_dir_merge_named themes` for existing precedent). Use `!include_dir_list` instead only for domains whose files are standalone entity dicts appended to a list (as `sensor/` and `template/` already do).
- **Name the file to convey its relationship to what it configures.** If a helper exists to parametrize a specific automation, name the file after that automation (e.g. `automation/huck_blanket_temperature_control.yaml` pairs with `input_number/huck_blanket_temperature_control.yaml` and `input_datetime/huck_blanket_temperature_control.yaml`). If several helpers belong to one feature or device instead, name the file after the feature (e.g. `input_number/cpap.yaml`).
- Once a domain has been converted to a directory, add new entries there, not back in `configuration.yaml` — this keeps future changes to that domain from touching `configuration.yaml` at all.
- Don't convert a domain preemptively if it only has one unrelated entry and no new config is being added to it right now — do the conversion when you're already touching that domain, not as a drive-by refactor.

## Configuration Best Practices

1. **Organize by Function**: Keep related entities in their respective directories (`sensor/`, `template/`, `rest_command/`)
2. **Use Includes**: Split large configurations using `!include_dir_*` directives for maintainability
3. **Secrets Management**: Always use `!secret` for credentials, API keys, and IP addresses that should remain private
4. **Descriptive Naming**: Use clear, descriptive names for entities (e.g., `binary_sensor.schoolday` instead of `binary_sensor.bs1`)
5. **Archive Old Configs**: Move deprecated configurations to `archive/` subdirectories rather than deleting them

## Integration-Specific Notes

### ESPHome Bluetooth Proxies

Multiple ESP32-based Bluetooth proxy devices extend Bluetooth range throughout the home. Configuration pattern:
- Uses ESP-IDF framework for ESP32-C6 boards
- IPv6 enabled for modern network compatibility
- Secrets referenced from `esphome/secrets.yaml`
- OTA updates enabled with password protection

### Zigbee2MQTT

Zigbee devices are managed via Zigbee2MQTT (separate from Home Assistant core):
- Configuration in `zigbee2mqtt/configuration.yaml`
- Backup configurations are automatically created (`configuration_backup_v*.yaml`)
- Database stored in `zigbee.db` (not version controlled)

### Go2RTC

External video streaming service integration at `http://ratchet.int.taku.ie:1984` for camera feeds.

### E-Ink Info Displays

ESPHome e-ink displays (e.g. `esphome/e-ink-frame-downstairs.yaml`) use bordered "info bubbles" (TRMNL/bubble-UI style) for glanceable data - not just the header row (time, date, weather), but every related-info block on the display (utilities, account balances, bus departures, open doors/windows, etc). Plain text lists/headers were repeatedly found hard to read from across the room, so **any new info block added to these displays should be its own bordered bubble** (`it.rectangle(...)` around it) rather than a bare label + underline or an unbordered list, matching whatever bubbles are already on that display.

Keep the top header row to **at most 4 bubbles** - beyond that, bubble width drops too low for legible text on these panels. If a new piece of glanceable info is needed there, either replace/consolidate an existing bubble or place it elsewhere in the layout (e.g. as its own bubble further down the display) rather than adding a 5th header bubble. Bubbles below the header row aren't subject to that same 4-bubble cap, but should still be sized generously enough to keep their text legible at a distance - split a bubble's content across multiple lines, or make it double-width, rather than shrinking the font to fit everything on one line.

## File Naming Conventions

- Use lowercase with underscores: `my_sensor_name.yaml`
- Disabled configurations use `.disabled` extension: `automation.yaml.disabled`
- Archived configurations go in `archive/` subdirectories
- Backup files use `.bak` extension: `fitbit.bak`
