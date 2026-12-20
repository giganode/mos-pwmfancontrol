# mos-pwmfancontrol

PWM fan control plugin for MOS, powered by [fan2go](https://github.com/markusressel/fan2go).

Controls fans via hardware PWM (hwmon) using custom temperature-to-PWM
curves, with a web UI inside MOS and persistent fan curve data.

## Features

- Hardware PWM fan control via hwmon (RPM and PWM channels)
- Custom fan curves: linear steps from temperature sensor to PWM percentage
- Automatic fan curve measurement on first start, stored persistently
- Web UI in MOS:
  - service status (running, version, PID)
  - YAML config editor with auto-reload of the running daemon
  - live fan and sensor data (RPM, PWM, temperatures), with rolling
    60-second history charts per fan and hover tooltips
  - tools: hardware detection and config validation
- Optional auto-start on boot
- Read-only REST API of fan2go for live data (localhost)
- MOS notification on manual start/stop (delivered to whatever notify
  providers are configured, e.g. Discord, Gotify or Email)

## How it works

- The plugin package installs a pinned fan2go binary (currently 0.16.0).
- MOS runs from RAM, so everything persistent lives on the USB stick:
  - config: `/boot/optional/plugins/pwmfancontrol/fan2go.yaml`
  - measured curve database: `/boot/optional/plugins/pwmfancontrol/fan2go.db`
- The daemon is managed by the wrapper `/usr/bin/plugins/fan2go_ctl`
  (`status`, `start`, `stop`, `restart`, `reload`, `detect`, `validate`,
  `state`, `version`).
- **First start:** fan2go measures the RPM curve of every configured fan
  (it sweeps the PWM range up and down; roughly one to two minutes per
  fan). The results are saved to the database and reused on all later
  starts, so the fans are controlled immediately after that.

## Installation

Install via the MOS Hub, or manually from a GitHub release:

```bash
dpkg -i mos-pwmfancontrol-<version>-1+mos-plugin_amd64.deb
```

Supported architecture: `amd64`.

## Configuration

Edit the YAML config in the plugin web UI (Configuration card). The
running daemon reloads automatically after saving. A commented example
config ships with the plugin at
`/usr/share/fan2go/fan2go.yaml.example`.

Fans and sensors are addressed by hwmon platform and channel; run the
built-in "Detect Hardware" tool to list what is available on your
system. See the [fan2go documentation](https://github.com/markusressel/fan2go)
for all configuration options.

## Licensing

The contents of this repository (plugin code, build scripts, configuration,
and automation) are licensed under **GPL-3.0**.

`fan2go` itself is licensed under its respective upstream license.

---

## Third-Party Software

This repository builds and packages third-party open-source software.
Packaged components remain licensed under their original upstream licenses.

Refer to `THIRD_PARTY.md` for details.