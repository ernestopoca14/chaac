# AGENTS.md

Chaac: open-source pH/EC monitoring and dosing for hydroponics (ESP8266 + ESPHome + Home Assistant). **Kind: ⚙️ infra / docs** (firmware, HA config, hardware docs). **Public repo.**

General rules: `~/code/agent-kit/rules/personal.md`. Contributor rules: `CONTRIBUTING.md` (read it first).

## Layout

| Path | What |
|---|---|
| `firmware/chaac.yaml` | ESPHome config; secrets only in git-ignored `firmware/secrets.yaml` |
| `homeassistant/` | dashboard and packages |
| `hardware/`, `docs/` | wiring, parts, calibration |

## Checks before a PR

- `gitleaks git . --log-opts=origin/main..HEAD` (public repo: no secrets, ever)
- Firmware change: `esphome config firmware/chaac.yaml` (with `secrets.yaml.example` copied to `secrets.yaml`), paste the result
- Hardware change: the matching doc in `docs/` changes in the same PR

## Don'ts

- Never commit Wi-Fi, MQTT, API keys or tunnel addresses; only edit `secrets.yaml.example`.
- Don't hard-code setpoints or calibration values.
- Never flash a device or change my live Home Assistant from here; say what to flash and I do it.
- Licences: code MIT, docs and hardware CC BY-SA 4.0.
