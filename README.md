# homekit-mi-air-purifier-3

![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%20%7C%20Linux-lightgrey.svg)
![Homebridge](https://img.shields.io/badge/homebridge-plugin-purple?logo=homebridge&logoColor=white)
[![homebridge-miot](https://img.shields.io/npm/v/homebridge-miot?label=homebridge-miot)](https://www.npmjs.com/package/homebridge-miot)

Brings the Xiaomi Mi Air Purifier 3H into Apple HomeKit, so you can control it from the Home app, with Siri and with automations. A Raspberry Pi running [Homebridge](https://homebridge.io) and the [`homebridge-miot`](https://github.com/merdok/homebridge-miot) plugin talks to the purifier directly over your local network using the miIO/MIoT protocol. Once set up, it needs neither the Xiaomi cloud nor the Xiaomi Home app.

In HomeKit you get:

- **Air Purifier**: power, Auto/Manual mode, fan speed
- **Air Quality Sensor**: PM2.5
- **Temperature** and **Humidity** sensors
- **Filter Maintenance**: filter life remaining
- Optional switch tiles for modes, the buzzer and the display LED, each of which can be hidden (see [Hiding switch tiles](deploy/homebridge/README.md#hiding-switch-tiles))

## Requirements

**Hardware**
- Xiaomi Mi Air Purifier 3H (`zhimi.airpurifier.mb3`). Other 3-series models may work, see the plugin's [supported devices](https://github.com/merdok/homebridge-miot/blob/main/supported_devices.md)
- A Raspberry Pi already running Homebridge, on the same network/VLAN as the purifier

**Software**
- Homebridge `1.6+` or `2.x`, Node.js `18.20.4+` (see [`deploy/homebridge/`](deploy/homebridge/README.md))
- The purifier's **device token** (see below)

## Architecture

```mermaid
graph LR
    Home["Apple Home app / Siri"] -- HAP --> Bridge
    subgraph Pi["Raspberry Pi"]
        Main["Homebridge main bridge<br/>(LED strip light)"]
        Bridge["Child bridge<br/>homebridge-miot"]
    end
    Bridge -- "miIO / MIoT<br/>UDP 54321" --> Purifier["Mi Air Purifier 3H"]
```

## Getting the device token

The purifier only accepts local commands signed with its 32-character hex token. The token is stored in your Xiaomi account and changes whenever the purifier is reset or re-paired in the Xiaomi Home app.

You can get it in any of these ways:

1. **Homebridge UI**: in the `homebridge-miot` plugin settings, use **Discover All Devices via MiCloud** and sign in with your Xiaomi account.
2. **Xiaomi Cloud Tokens Extractor**: run it on your Mac:
   ```bash
   git clone https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor.git
   ```
   ```bash
   cd Xiaomi-cloud-tokens-extractor && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
   ```
   ```bash
   .venv/bin/python token_extractor.py
   ```
   Pick your server region (the one set in the Xiaomi Home app, e.g. `de` for Europe) and copy the `TOKEN` printed for `zhimi.airpurifier.mb3`.

Keep the token out of git. The `.gitignore` excludes `config.json` and `*.token`.

### Verify the token (optional)

Before touching Homebridge, confirm the token and network path from any machine on the LAN:

```bash
python3 -m venv .venv && .venv/bin/pip install python-miio "click<8.2"
```

```bash
.venv/bin/miiocli device --ip <purifier-ip> --token <token> info
```

The output should report the model `zhimi.airpurifier.mb3`. To also read live values (power, PM2.5, temperature, humidity, filter life):

```bash
.venv/bin/miiocli airpurifiermiot --ip <purifier-ip> --token <token> status
```

A `FutureWarning` about `functools.partial` on Python 3.13 is harmless.

## Installation

Plugin installation, the config to merge, the child bridge and pairing are covered in [`deploy/homebridge/README.md`](deploy/homebridge/README.md). The config template is [`deploy/homebridge/config.example.json`](deploy/homebridge/config.example.json).

## Project Structure

```
.
├── deploy/
│   └── homebridge/
│       ├── README.md            # Install, configure, pair
│       └── config.example.json  # Platform block to merge into config.json
├── LICENSE
└── README.md
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Log shows `timeout` / device unreachable | Wrong IP, purifier on a different subnet/VLAN, or UDP 54321 blocked | Give the purifier a DHCP reservation, put the Pi and the purifier on the same network, check `ping <purifier-ip>` from the Pi |
| Log shows invalid token / response cannot be decrypted | Token changed after a reset or re-pair in Xiaomi Home | Get the token again and update `config.json` |
| Accessory shows **No Response** in Home | The child bridge isn't running, or the purifier dropped off Wi-Fi | Check the child bridge's status in the Homebridge UI, then restart it. Power-cycle the purifier if it is offline in Xiaomi Home too |
| Wrong or missing services after startup | Model detection failed | Set `"model": "zhimi.airpurifier.mb3"` explicitly in the device entry |
| LED strip and purifier both appear as "already added" / pairing fails | Child bridge reuses the main bridge's `username` or `port` | Give `_bridge` a unique `username` (virtual MAC) and `port` |
| Air quality reads "Excellent" while Xiaomi Home shows a number | HomeKit shows a category; the PM2.5 value is in the accessory's details | Open the Air Quality tile → details to see PM2.5 µg/m³ |
| Homebridge crashes with `SIGILL` on a Pi Zero W | apt package ships an ARMv7+ Node.js binary | Use the ARMv6 npm install method from the [LED strip light guide](https://github.com/janrothen/led-strip-light/tree/main/deploy/homebridge/armv6) |
| Values update slowly | Default polling interval | Lower `pollingInterval` (seconds) in the device entry. Very low values add load on a Pi Zero |

## License

MIT © Jan Rothen — see [LICENSE](LICENSE) for details.
