# RS SmartHome for Home Assistant

Unofficial Home Assistant integration for Wi-Fi smart plugs that are controlled with the
**RS-SmartHome** app (`com.risingsun.smarthome`, RisingSun). These plugs are sold under
several brand names, e.g. **McPower Comfort**, **Expertan** and **LUNVON**.

[![hacs][hacs-badge]][hacs-url]
[![GitHub release](https://img.shields.io/github/v/release/xphil-22/ha-rs-smarthome)](https://github.com/xphil-22/ha-rs-smarthome/releases)

> [!WARNING]
> This is a reverse-engineered, unofficial integration. It talks to the vendor's cloud
> exactly like the Android app does. If the vendor changes the API or the encryption key
> in an app update, it may stop working.

## Features

- Setup through the UI (Settings → Devices & services), no YAML
- One switch entity (device class `outlet`) per plug, new plugs are added automatically
- Plug shows as unavailable when it is offline in the cloud
- Automatic re-login when the session expires, re-auth dialog when the password changes
- Polls the cloud every 30 seconds (`cloud_polling`)

Tested with a McPower Comfort Wi-Fi plug (device type 4) and RS-SmartHome app 5.7 on
Home Assistant 2026.9.

## Installation

### HACS (recommended)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=xphil-22&repository=ha-rs-smarthome&category=integration)

1. In HACS, search for **RS SmartHome** and open it
2. Download it and restart Home Assistant

If it does not show up in the search (for example if HACS has not refreshed its catalog yet), add it as a
custom repository instead: HACS → ⋮ → **Custom repositories** → `https://github.com/xphil-22/ha-rs-smarthome`,
category **Integration**, then continue with step 2.

### Manual

Copy `custom_components/rs_smarthome` into `<config>/custom_components/` and restart
Home Assistant.

## Configuration

1. **Settings → Devices & services → Add integration → RS SmartHome**
2. Log in with the e-mail address and password of your RS-SmartHome app account

The plugs must already be paired with the RS-SmartHome app. The app can keep being used
in parallel.

## Troubleshooting

| Error | Meaning |
|---|---|
| `invalid_auth` | Wrong e-mail or password |
| `cannot_connect` | The RS-SmartHome cloud is not reachable |

Debug logging:

```yaml
logger:
  logs:
    custom_components.rs_smarthome: debug
```

For testing the API outside of Home Assistant there is a small CLI in
[`tools/rs_cli.py`](tools/rs_cli.py).

## How it works

The protocol is documented in [docs/PROTOCOL.md](docs/PROTOCOL.md). In short: the app posts
`{"code": <api code>, "value": <AES-128-CBC encrypted JSON>}` to
`https://service.rs-smarthome.com:8433/AppService.asmx/Execute`. The static key and IV
were taken from the JavaScript bundle of the Android app (it is a Capacitor/Ionic app).

## Credits

This integration builds on the
[post by **umendi**](https://community.home-assistant.io/t/integration-for-expertan-rs-smart-home/544942/4)
in the Home Assistant community thread
"[Integration for Expertan/RS Smart Home](https://community.home-assistant.io/t/integration-for-expertan-rs-smart-home/544942)".
That post described the API codes, the request format and the structure of a custom
integration. The AES key and IV were left out there; this repository extracts them from the
public Android app and publishes a complete, working integration.

---

## Deutsch (Kurzfassung)

Inoffizielle Home-Assistant-Integration für WLAN-Steckdosen, die mit der App
**RS-SmartHome** gesteuert werden (u. a. **McPower Comfort**, **Expertan**, **LUNVON**).

1. In HACS nach **RS SmartHome** suchen, herunterladen und HA neu starten
   (oder `custom_components/rs_smarthome` manuell nach `<config>/custom_components/` kopieren).
2. **Einstellungen → Geräte & Dienste → Integration hinzufügen → RS SmartHome**
3. Mit E-Mail und Passwort des RS-SmartHome-App-Kontos anmelden.

Basiert auf dem [Beitrag von **umendi**](https://community.home-assistant.io/t/integration-for-expertan-rs-smart-home/544942/4) im Home-Assistant-Forum.

Jede Steckdose erscheint als Schalter. Die Steuerung läuft über die Cloud des Herstellers;
ändert dieser die API, kann die Integration ausfallen.

## License

MIT, see [LICENSE](LICENSE). Not affiliated with RisingSun, McPower, Expertan or LUNVON.

[hacs-badge]: https://img.shields.io/badge/HACS-Default-41BDF5.svg
[hacs-url]: https://hacs.xyz/
