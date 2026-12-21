<div align="center">

# Hi, I'm nostos 🚴

**From sensor to screen — I build embedded devices, edge AI, and the software that connects them.**

[한국어](README.md) · **English**

</div>

I like wiring a whole system together end to end: from the Raspberry Pi and STM32
on a bike to a Mac server and an iPhone app. My work moves between firmware, data
pipelines, object detection and apps.

## Projects

| Project | What it is | Built with |
| :--- | :--- | :--- |
| [**Argos**](https://github.com/snowflake-rider/Argos) | A bicycle IoT system that lets two riders see each other's position and the cars coming up behind them. Pi sensor stream, iPhone app, Mac ingest and map matching, STM32 display, ESP32 radar | C · Swift · Python · NATS · PostgreSQL · OSRM |
| [**Pathfinder**](https://github.com/snowflake-rider/Pathfinder) | Crosswalk navigation that finds a route from BEV-CAM frames. Six machines share the work: Pi navigation, AI-G person detection (YOLOv8s), D3-G floor regions, pedestrian-signal color and countdown reading, and a server that records and serves the viewer | Python · C · C++ · TypeScript (Bun) · OpenCV · NATS JetStream · TimescaleDB |
| [**NOSTOS**](https://github.com/snowflake-rider/nostos) | A group-riding system where three riders share one state. Local decisions on STM32F411RE with ESP32-S3 Bluetooth Mesh | C · FreeRTOS · BLE Mesh |
| [**ODIA**](https://github.com/snowflake-rider/detect_object_plus) | A local macOS object-detection app whose targets change with Korean voice and text | Python · YOLO-World · Whisper · PySide6 |

## Skills

**Languages**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Hardware · embedded**

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2E7D32?style=flat-square)
![Bluetooth](https://img.shields.io/badge/BLE%20Mesh-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![LoRa · UWB](https://img.shields.io/badge/LoRa%20·%20UWB%20·%20Radar-00A3E0?style=flat-square)

**AI · vision**

![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)

**Servers · apps**

![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat-square&logo=natsdotio&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black)
![Protocol Buffers](https://img.shields.io/badge/Protocol%20Buffers-4285F4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

## How I work

- **I check on real devices.** I record what passed tests separately from what actually ran on hardware.
- **I make it runnable without hardware.** Simulators and demo modes ship alongside the real thing.
- **I treat docs like code.** What changed and why stays in the repository.
