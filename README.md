# OpenSight

Open-source haptic smart glasses for visually impaired people. Work in progress.

A small camera in the frame streams to a Raspberry Pi 5 with an AI HAT+ in your pocket, which detects obstacles (people, chairs, doors, walls) in real time. The glasses warn you by vibration: the left arm buzzes for something on the left, the right arm for the right, and both for straight ahead.

The glasses also work as Bluetooth headphones through bone conduction, so you can listen to music and still hear what's around you. Alerts come through touch, so they never interrupt your audio. Everything is wireless and runs offline. No images are saved or sent anywhere.

Goal: a pair anyone can build for under $300 CAD.

## Status

- [ ] Phase 1: bench prototype (detection on the Pi, haptic alerts over WiFi, Bluetooth music, mode switch)
- [ ] Phase 2: wearable v2 (wraparound printed frame, testing against the Brilliant Labs Frame, build guide)

## Repo layout

| Folder | What's in it |
|---|---|
| `pi/` | Detection and alert code that runs on the Raspberry Pi |
| `firmware/` | Code for the camera board in the frame (Seeed XIAO ESP32S3 Sense) |
| `hardware/` | CAD files for the frame and the wiring schematics |
| `docs/` | Bill of materials (`BOM.xlsx`) and, later, the build guide |

## Bill of materials

See [`docs/BOM.xlsx`](docs/BOM.xlsx). It lists every part with quantity, cost and source link.

## License

- Software (`pi/`, `firmware/`): [GPL-3.0](LICENSE)
- Hardware (`hardware/`): [CERN-OHL-S-2.0](hardware/LICENSE)

Supported by the John M. Thompson Innovation Fund application at Western Engineering.
