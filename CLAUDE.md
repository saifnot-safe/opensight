# CLAUDE.md

OpenSight: open-source haptic + Bluetooth-music smart glasses, funded through the Thompson Innovation Fund application (Dec 2026).

- Pi 5 (8GB) + AI HAT+ 13 TOPS in a pocket case runs detection. Python lives in `pi/`.
- XIAO ESP32S3 Sense in the frame streams camera frames to the Pi over WiFi and drives the vibration motors. Arduino code lives in `firmware/`.
- A separate Bluetooth audio receiver board in the frame plays phone music through bone conduction. It isn't connected to the Pi.
- Licenses: GPL-3.0 for software, CERN-OHL-S-2.0 for `hardware/`.
- Saif is new to embedded C, soldering and CAD, so explain the why.
