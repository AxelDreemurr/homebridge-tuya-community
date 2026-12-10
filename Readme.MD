<p align="center">
  <img src="assets/Tuya-Plugin-Branding.png" height="100" alt="Homebridge Tuya Community">
</p>

<h1 align="center">Homebridge Tuya Community</h1>

<p align="center">
  Control your Tuya devices <b>locally</b> from Apple Home — no cloud, no lag.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/homebridge-tuya-community"><img src="https://img.shields.io/npm/v/homebridge-tuya-community?color=purple&label=npm" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/homebridge-tuya-community"><img src="https://img.shields.io/npm/dt/homebridge-tuya-community?color=purple" alt="npm downloads"></a>
  <img src="https://img.shields.io/badge/homebridge-v1.6%20%7C%20v2-blueviolet" alt="Homebridge v1.6 | v2">
  <img src="https://img.shields.io/badge/node-18%20%7C%2020%20%7C%2022%20%7C%2024%20%7C%2026-green" alt="Node.js 18 | 20 | 22 | 24 | 26">
  <a href="LICENSE"><img src="https://img.shields.io/npm/l/homebridge-tuya-community" alt="MIT license"></a>
</p>

---

## Contents

- [Features](#features)
- [Supported devices](#supported-devices)
- [Installation](#installation)
- [Getting your device ID and key](#getting-your-device-id-and-key)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Credits](#credits)
- [Support the project](#support-the-project)
- [License](#license)

## Features

- **100% local** — talks to your devices over your LAN using the Tuya protocol.
- **Homebridge v2 ready** — works on Homebridge v1.6+ and v2, Node.js 18 through 26.
- **Many device types** — lights, plugs, power strips, switches, climate, fans, blinds, garage doors and more.
- **Energy monitoring** — voltage, current and power for plugs that report them (visible in Eve).
- **Adaptive Lighting** for color and tunable white bulbs.
- **Multi-gang switches and strips** — each gang or outlet appears as its own accessory.
- **Config UI support** — set everything up from the Homebridge UI.

## Supported devices

Use the value in the **Type** column for the `type` field of each device (case-insensitive).

| Category | Device | Type |
| --- | --- | --- |
| 💡 Lights | Simple light bulb / socket (on/off) | `SimpleLight` |
| | Tunable white bulb | `TWLight` |
| | White and color bulb (Adaptive Lighting) | `RGBTWLight` |
| | Simple dimmer | `SimpleDimmer`, `SimpleDimmer2` |
| 🔌 Plugs & strips | Smart plug (with optional energy monitoring) | `Outlet` |
| | Smart plug with color lights | `RGBTWOutlet` |
| | Power strip (sequential DPs 1, 2, 3…) | `MultiOutlet` |
| | Power strip (custom DPs per outlet) | `CustomMultiOutlet` |
| 🎛️ Switches | Switch | `Switch` |
| | Multi-gang light switch (sequential DPs) | `MultiLight` |
| | Multi-gang light switch (custom DPs per gang) | `CustomMultiLight` |
| 🌡️ Climate | Air conditioner | `AirConditioner` |
| | Heat convector | `Convector` |
| | Heater | `SimpleHeater` |
| | Dehumidifier | `Dehumidifier` |
| | Air purifier | `AirPurifier` |
| 🌀 Fans | Fan | `Fan` |
| | Fan with light | `FanLight` |
| 🏠 Other | Garage door | `GarageDoor` |
| | Blinds | `SimpleBlinds` |
| | Water valve | `WaterValve` |
| | Oil diffuser | `OilDiffuser` |

> [!NOTE]
> `SimpleDimmer2`, `Dehumidifier`, `WaterValve` and `OilDiffuser` are not yet selectable in the Homebridge UI; add them by editing `config.json` directly.
>
> Motion sensors and other battery-powered devices don't respond reliably to local requests, so they are not supported.

For the DataPoint (DP) values of each device type, see the [Supported Device Types wiki](https://github.com/iRayanKhan/homebridge-tuya/wiki/Supported-Device-Types).

## Installation

**Homebridge UI (recommended):** open the **Plugins** tab, search for `homebridge-tuya-community` and click **Install**.

**Command line:**

```sh
npm install -g homebridge-tuya-community
```

## Getting your device ID and key

Every device needs its Tuya `id` and local `key`. The most reliable way to get them is with a free **Tuya IoT Developer Platform** account and [TinyTuya](https://github.com/jasonacox/tinytuya).

<details>
<summary><b>Step 1 — Create a Tuya cloud project</b></summary>

1. Sign up at [platform.tuya.com](https://platform.tuya.com/).
2. Go to **Cloud → Development → Create Cloud Project**.
   - **Development Method:** Smart Home
   - **Data Center:** the same region as your Tuya Smart / Smart Life account (e.g. *Western America*, *Central Europe*). A wrong region is the most common reason no devices show up.
3. When asked to authorize API services, keep the defaults (they include **IoT Core** and **Authorization Token Management**).
4. Open the project's **Overview** tab and copy the **Access ID/Client ID** and **Access Secret/Client Secret**.

</details>

<details>
<summary><b>Step 2 — Link your app account</b></summary>

1. In the project, open **Devices → Link App Account → Add App Account**.
2. A QR code appears. In the **Tuya Smart** or **Smart Life** app, go to **Me** and tap the scan icon (top-right) to scan it.
3. Your devices should now be listed in the **Devices** tab.

</details>

<details>
<summary><b>Step 3 — Fetch IDs and local keys</b></summary>

With Python 3 installed, run:

```sh
pip install tinytuya
python -m tinytuya wizard
```

Enter the Access ID, Access Secret and region when prompted. The wizard prints each device's **name**, **id** and **key**, saves them to `devices.json`, and can scan your network to show each device's **IP** and protocol version.

</details>

> [!TIP]
> - The local key changes whenever you remove and re-pair a device in the app. If a device stops responding after re-pairing, run the wizard again.
> - The free IoT Core trial must be renewed periodically from **Cloud → Cloud Services**. You only need it while fetching keys; your devices keep working locally if it expires.

## Configuration

### Homebridge UI

1. Go to **Plugins** → **Homebridge Tuya Community** → **Settings**.
2. Add a device, pick its type and fill in its ID and key.
3. Add the DP values your device needs.
4. Restart Homebridge (or the plugin's child bridge).

### `config.json`

```json
{
  "platforms": [
    {
      "platform": "TuyaLan",
      "devices": [
        {
          "name": "Hallway Light",
          "type": "SimpleLight",
          "id": "011233455677899abbcd",
          "key": "0123456789abcdef"
        }
      ]
    }
  ]
}
```

| Option | Required | Description |
| --- | :---: | --- |
| `name` | ✅ | Name shown in Apple Home. |
| `type` | ✅ | Device type from the [table above](#supported-devices). |
| `id` | ✅ | Tuya device ID. |
| `key` | ✅ | Tuya local key. |
| `ip` | | Device IP. Only needed if discovery fails. |
| `manufacturer`, `model` | | Shown in the accessory details. |
| `serialNumber`, `firmwareVersion` | | Custom values shown in the accessory details. |

Each device type has extra options for its DPs (e.g. `dpPower`, `dpBrightness`, `voltsId`). See [config-example.MD](config-example.MD) and the [wiki](https://github.com/iRayanKhan/homebridge-tuya/wiki/Supported-Device-Types) for details.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Device appears in Home but can't be controlled | Check the DP values for your device type. |
| Device shows "No Response" | Make sure Homebridge and the device are on the same network, then set `ip` manually. |
| Stopped working after re-pairing | The local key changed. Get the new one and update `key`. |
| Child bridge keeps restarting | Update to the latest version and check the logs. |

Still stuck? Search the [existing issues](https://github.com/AxelDreemurr/homebridge-tuya-community/issues) or [open a new one](https://github.com/AxelDreemurr/homebridge-tuya-community/issues/new) with your Homebridge logs.

## Contributing

Pull requests are welcome! If you add support for a new device, include its accessory logic in `lib/`, register it in `index.js`, add it to `config.schema.json`, and document it in this README.

## Credits

- [iRayanKhan](https://github.com/iRayanKhan) — original developer of [homebridge-tuya](https://github.com/iRayanKhan/homebridge-tuya).
- [AMoo-Miki](https://github.com/AMoo-Miki) — developer of [homebridge-tuya-lan](https://github.com/AMoo-Miki/homebridge-tuya-lan), which this plugin is based on.
- [CodeTheWeb](https://github.com/codetheweb) — developer of [TuyaAPI](https://github.com/codetheweb/tuyapi), who kindly provided the original repo name.
- [Oznu](https://github.com/oznu) — developer of Homebridge, added `config.schema.json` and fixed dependencies.
- mxDanger — plugin branding.

## Support the project

If this plugin is useful to you, consider supporting its development:

<a href="https://github.com/sponsors/AxelDreemurr"><img src="https://img.shields.io/badge/GitHub%20Sponsors-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
<a href="https://buymeacoffee.com/axeldreemurr"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>

## License

[MIT](LICENSE)
