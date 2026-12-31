# Changelog

All notable changes to the Geiger counter configuration. Versions follow
[Semantic Versioning](https://semver.org/).

## 1.0.0 - 2026-12-31

First release.

### Added

- Pulse counting suited to the board's 10 µs INT pulse: internal pull-up on, both edges counted,
  1 ms filter and dead-time correction.
- **Radiation** as a 10-minute average that switches to the last minute when the level really
  changes, plus **Radiation 1h Average**, **Counts per Minute** and **Radiation Uncertainty**.
- **Accumulated Dose**, saved to flash once an hour, with a reset button.
- **Radiation Warning** and **Geiger Fault** (no pulses for 5 minutes).
- Optional, commented out: supply voltage, tube high voltage and click sound on/off.
- Home Assistant dashboard card with built-in cards only.
