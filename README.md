# Jetson Lab

Hardware projects on a Jetson Orin Nano. [Write-up](https://loganhutcheson.com/2026/03/24/jetson-project-1.html)

| Folder | What | Status |
| --- | --- | --- |
| [projects/panini-clock](projects/panini-clock/) | OLED clock that starts at boot | Active |
| [projects/posture](projects/posture/) | Cameras, IMU and pose detection | Paused |
| [experiments](experiments/) | Early C++ prototypes | Archived |
| [docs](docs/) | [Where I left off](docs/pick-up-here.md) | |

## Build

```sh
cmake -S . -B build && cmake --build build
```
