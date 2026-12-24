<div align="center">

# 안녕하세요, Alex Kim입니다 🚴

**센서에서 화면까지 — 임베디드 기기, 엣지 AI, 그리고 그 사이를 잇는 소프트웨어를 만듭니다.**

**한국어** · [English](README.en.md)

</div>

자전거 위의 Raspberry Pi와 STM32부터 Mac 서버, iPhone 앱까지
하나의 시스템을 처음부터 끝까지 직접 연결하는 것을 좋아합니다.
펌웨어, 데이터 파이프라인, 객체 인식, 앱을 오가며 작업합니다.

## 프로젝트

| 프로젝트 | 내용 | 기술 |
| :--- | :--- | :--- |
| [**Argos**](https://github.com/snowflake-rider/argos-public) | 두 라이더가 서로의 위치와 뒤에서 오는 차를 함께 보는 자전거 IoT 시스템. Pi 센서 스트림, iPhone 앱, Mac 수집·맵매칭, STM32 디스플레이, ESP32 레이더 | C · Swift · Python · NATS · PostgreSQL · OSRM |
| [**Pathfinder**](https://github.com/snowflake-rider/Pathfinder) | BEV-CAM 프레임으로 경로를 찾는 횡단보도 내비게이션. 여섯 장비가 분담 — Pi 내비게이션, AI-G 사람 감지(YOLOv8s), D3-G 바닥 영역, 보행 신호 색·남은 초 판독, 서버 기록·뷰어 | Python · C · C++ · TypeScript (Bun) · OpenCV · NATS JetStream · TimescaleDB |
| [**NOSTOS**](https://github.com/snowflake-rider/nostos) | 세 명의 라이더가 하나의 상태를 공유하는 그룹 라이딩 시스템. STM32F411RE 로컬 판단과 ESP32-S3 Bluetooth Mesh | C · FreeRTOS · BLE Mesh |
| [**ODIA**](https://github.com/snowflake-rider/detect_object_plus) | 한국어 음성·텍스트로 탐지 대상을 바꾸는 macOS 로컬 객체 탐지 앱 | Python · YOLO-World · Whisper · PySide6 |

## 기술

**언어**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**하드웨어 · 임베디드**

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2E7D32?style=flat-square)
![Bluetooth](https://img.shields.io/badge/BLE%20Mesh-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![LoRa · UWB](https://img.shields.io/badge/LoRa%20·%20UWB%20·%20Radar-00A3E0?style=flat-square)

**AI · 비전**

![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)

**서버 · 앱**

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

## 작업 방식

- **실제 기기에서 확인합니다.** 테스트를 통과한 것과 하드웨어에서 동작한 것을 구분해 기록합니다.
- **하드웨어 없이도 돌려볼 수 있게 만듭니다.** 시뮬레이터와 데모 모드를 함께 둡니다.
- **문서를 코드처럼 관리합니다.** 무엇을 왜 바꿨는지 저장소에 남깁니다.
