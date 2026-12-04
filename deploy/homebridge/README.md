# Homebridge Setup

This directory holds the Homebridge configuration that exposes the Xiaomi Mi Air Purifier 3H to Apple HomeKit through the [`homebridge-miot`](https://github.com/merdok/homebridge-miot) plugin.

The purifier is added to an **existing** Homebridge instance, the one that already serves the [LED strip light](https://github.com/janrothen/led-strip-light). If you still need to install Homebridge itself, follow that project's guide for your Pi: [`deploy/homebridge/`](https://github.com/janrothen/led-strip-light/tree/main/deploy/homebridge) (ARMv6 npm method for a Pi Zero W, apt for newer models).

## 1. Install the plugin

Either search for **homebridge-miot** in the Homebridge UI (`http://<pi>:8581` → Plugins), or run this on the Pi:

```bash
sudo npm install -g homebridge-miot
```

`homebridge-miot` needs Node.js `^18.20.4 || ^20.15.1 || ^22 || ^24` and Homebridge `^1.6.0` or `2.x`. To check your versions:

```bash
node -v && homebridge -V
```

## 2. Merge the config

Copy the `platforms[]` entry from [`config.example.json`](config.example.json) into the Pi's `~/.homebridge/config.json`, next to the existing `config` platform and the `HTTP-RGB` accessory, then fill in:

| Field | Value |
|---|---|
| `ip` | The purifier's LAN address (give it a DHCP reservation in your router) |
| `token` | The 32-character hex device token (see the [main README](../../README.md#getting-the-device-token)) |
| `deviceId` | The numeric device ID shown in the Xiaomi Home app (Device → ⋯ → Settings → About) |
| `model` | `zhimi.airpurifier.mb3`. Setting it skips model discovery at startup |
| `_bridge.pin` | Any HomeKit pin in `xxx-xx-xxx` format |

Never commit the real `config.json`: it holds the token. This repo's `.gitignore` excludes it.

### Why a child bridge?

The `_bridge` block runs the plugin in its own Homebridge process with its own HomeKit identity. A purifier that is unreachable or a plugin crash then can't take the LED strip offline with it.

The child bridge **must** use a different `username` (virtual MAC) and `port` from the main bridge (`0E:4F:67:3A:12:34` / `51826` in the LED strip config). HomeKit identifies bridges by that username.

## 3. Restart and pair

1. Restart Homebridge (UI → power icon → Restart, or `sudo systemctl restart homebridge`).
2. In the logs, check that the device connects and reads properties. A healthy start lists the device's MIoT properties without `timeout` or `token` errors.
3. In the Homebridge UI, open **Bridges** (or the plugin's child-bridge settings) to show the child bridge's QR code.
4. In the Home app, choose **+ → Add Accessory**, scan the QR code (or enter the `_bridge.pin`) and assign the accessories to a room.

## What shows up in HomeKit

| HomeKit service | Purifier feature |
|---|---|
| Air Purifier | Power, Auto/Manual mode, fan speed |
| Air Quality Sensor | PM2.5 (mapped to HomeKit's Excellent…Poor scale) |
| Temperature Sensor | Built-in temperature sensor |
| Humidity Sensor | Built-in humidity sensor |
| Filter Maintenance | Filter life remaining (%) and change indication |
| Switches (optional) | Mode, buzzer and display LED switches (see below) |

## Hiding switch tiles

By default the plugin adds extra switch tiles next to the main accessories. Each one can be turned off with a key in the purifier's entry in `devices[]`:

| Key | Default | Tiles it controls | Recommendation |
|---|---|---|---|
| `modeControl` | `true` | **Mode Auto**, **Mode Sleep**, **Mode Favorite**, **Mode None** | `false`: the **Air Purifier** tile already switches between Auto and Manual, so these four tiles only add clutter |
| `buzzerControl` | `true` | **Buzzer**: turns the beep on button presses on or off | `false`, unless you want to mute the beep from HomeKit |
| `ledControl` | `true` | **Led**: turns the display on or off | `true`: useful for turning the display off at night |
| `childLockControl` | `true` | Child lock (no tile appeared for the mb3 in testing) | Leave as is |

Example: hide the mode and buzzer tiles:

```json
          "pollingInterval": 30,
          "modeControl": false,
          "buzzerControl": false
```

Restart Homebridge afterwards. Hidden tiles disappear from the Home app on their own; no re-pairing is needed.

To also hide the temperature or humidity tiles, add `"suppressAutoServiceCreation": ["temperature", "relativeHumidity"]` to the device entry.
