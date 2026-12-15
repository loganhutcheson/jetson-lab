# Jetson Lab

Hardware bring-up and Linux projects on an 8 GB NVIDIA Jetson Orin Nano. Read the project notes at [loganhutcheson.com/2026/03/24/jetson-project-1.html](https://loganhutcheson.com/2026/03/24/jetson-project-1.html) or start with the [return checklist](docs/pick-up-here.md) before resuming hardware work.

| Folder | Focus | Status |
| --- | --- | --- |
| [projects/panini-clock](projects/panini-clock/) | SSD1306 I²C OLED 12-hour clock with NTP-gated systemd boot service | Active |
| [projects/posture](projects/posture/) | CSI cameras, MPU-6050 IMU, C++20 sensor runtime, Python pose inference, and local dashboard | Paused |
| [experiments](experiments/) | Early C++ observer and pub/sub messaging prototypes | Archive |
| [docs](docs/) | Hardware restart checklist and next-project notes | Reference |

## Build

```sh
cmake -S . -B build
cmake --build build
```

Builds the posture C++ runtime and OLED demo. Real camera capture and inference run separately in Python on the Jetson; see [projects/posture/README.md](projects/posture/README.md).

## Convention

Each project gets its own self-contained folder under `projects/` with its hardware setup and dependencies; code is shared only when two projects need it.
