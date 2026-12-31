[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)
![Project Maintenance][maintenance-shield]

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg?style=for-the-badge&logo=paypal)](https://www.paypal.me/cyberjunkynl/)
[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub-red.svg?style=for-the-badge&logo=github)](https://github.com/sponsors/cyberjunky)

# Geiger counter: ESPHome firmware

![ESPHome](https://img.shields.io/badge/ESPHome-2026.12-blue.svg?style=for-the-badge)
![ESP8266](https://img.shields.io/badge/ESP8266-D1_mini-green.svg?style=for-the-badge)

ESPHome firmware for the RH Electronics *Radiation Detector Arduino Compatible DIY Kit*
(PCB 3.10), read by a Wemos D1 mini. The board only gives one short pulse per detected particle;
the ESP turns those pulses into a dose rate, averages, accumulated dose and fault detection in
Home Assistant.

<img src="docs/board.webp" alt="RH Electronics Radiation Detector Arduino Compatible DIY Kit, PCB ver. 3.10, with the Geiger tube fitted" width="800">

* **Every pulse counts once**: tuned to the board's 10 µs pulse, which ESPHome's default settings
  can miss.
* **Steady but quick**: a 10-minute average that follows a real change within about a minute.
* **Checks itself**: reports a fault when the tube stops counting.

> [!NOTE]
> This is a hobby project, not a certified instrument. Don't use it for safety decisions.

## How it works

![How the Geiger counter works](docs/how-it-works.svg)

### Counting one pulse

![Counting one pulse](docs/pulse-counting.svg)

## What it reports

| Entity | Meaning |
| --- | --- |
| Radiation | dose rate in μSv/h: 10-minute average, or the last minute when the level really changes |
| Radiation 1h Average | dose rate over the last hour, available after one hour |
| Counts per Minute | pulses in the last minute |
| Accumulated Dose | in μSv, saved to flash once an hour |
| Radiation Uncertainty | statistical uncertainty (1 sigma), without the calibration error |
| Radiation Warning | on above `warn_level` |
| Geiger Fault | on after 5 minutes without pulses |
| Reset Accumulated Dose | button that sets the dose to zero |

<img src="docs/home-assistant.png" alt="The Geiger counter card in Home Assistant, shortly after installing" width="400">

The first readings appear about a minute after start-up. A power cut can lose up to an hour of
accumulated dose.

## Hardware

| Geiger board | D1 mini |
| --- | --- |
| GND | G |
| INT | D2 (GPIO4) |
| 5V | 5V |

Keep **JMP1 closed** for a 400 V tube such as the SBM-20 or STS-5. See the
[hardware notes](docs/hardware.md) for all jumpers and for the optional supply voltage, tube
voltage and click sound additions.

> [!WARNING]
> The tube clips carry about 400 V. Never touch the board while it is powered.

## Getting started

1. Copy `esphome/secrets.example.yaml` to `esphome/secrets.yaml` and fill it in.
2. Optional: set a static IP in `esphome/local/network.yaml`, see
   [esphome/local/README.md](esphome/local/README.md).
3. Flash over USB the first time, then over the air:

   ```sh
   cd esphome
   esphome run espgeiger.yaml
   ```

4. Adopt the device in Home Assistant (*Settings → Devices & services → ESPHome*).
5. Add the [dashboard card](homeassistant/espgeiger_card.yaml): *Edit dashboard → Add card →
   Manual*, and paste the file. Home Assistant chooses the entity name prefix, so change the names
   if a tile says "entity not found".

OTA updates are authenticated and encrypted with the API key; there is no separate OTA password.

## Settings

Under `substitutions` in `esphome/espgeiger.yaml`:

| Setting | Default | Meaning |
| --- | --- | --- |
| `usv_per_cpm` | `0.006315` | μSv/h per count per minute. Values in use for the SBM-20 and STS-5 run from about 0.0057 to 0.0066 |
| `warn_level` | `0.8` | warning level in μSv/h. Change the red gauge segment in the card too |
| `dead_time_us` | `1000` | minimum time between two counted pulses, also used for the dead-time correction |

## Troubleshooting

* **Counts are about double the LED flashes**: raise `dead_time_us` to `2000`.
* **Geiger Fault is on**: check the 5 V supply, the INT wire and the tube clips. Flux left on the
  board can also pull the high voltage down.
* **Build stops with `FileNotFoundError` in the build folder**: make sure only one build is
  running, choose *Clean Build Files* and install again.

## Status

Running on a real board: background reads about 19 to 24 counts per minute (0.12 to 0.15 μSv/h).
The averaging was checked with simulated pulses. The dose rate hasn't been compared with a
calibrated meter, and the optional hardware hasn't been built yet.

## Repository layout

```txt
esphome/         ESPHome configuration and example secrets
homeassistant/   dashboard card
docs/            hardware notes and diagrams
```

## 💖 Support This Project

If you find this project useful, please consider supporting its continued development and
maintenance:

- **⭐ Star this repository** - Help others discover the project
- **🐛 Report Issues** - Help improve stability and compatibility
- **📖 Spread the Word** - Share with other Home Assistant users

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg?style=for-the-badge&logo=paypal)](https://www.paypal.me/cyberjunkynl/)
[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub-red.svg?style=for-the-badge&logo=github)](https://github.com/sponsors/cyberjunky)

## Community

Questions, ideas or just want to chat? Join The Junkyard on Discord:

<a href="https://discord.gg/hUBQxRhJCU">
  <img src="https://raw.githubusercontent.com/cyberjunky/cyberjunky/main/assets/junkyard-discord.svg"
       alt="Join The Junkyard on Discord" width="600">
</a>

See also my other [ESPHome projects](https://github.com/cyberjunky/esp-home).

## License

MIT License - see the [LICENSE](LICENSE) file for details.

---

[commits-shield]: https://img.shields.io/github/commit-activity/y/cyberjunky/geigercounter.svg?style=for-the-badge
[commits]: https://github.com/cyberjunky/geigercounter/commits/main
[license-shield]: https://img.shields.io/github/license/cyberjunky/geigercounter.svg?style=for-the-badge
[maintenance-shield]: https://img.shields.io/badge/maintainer-cyberjunky-blue.svg?style=for-the-badge
