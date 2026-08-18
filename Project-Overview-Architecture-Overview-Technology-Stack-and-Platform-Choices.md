# Technology Stack and Platform Choices

<cite>
**Referenced Files in This Document**
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [hackster.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hackster.md)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the technology stack decisions that define the Tab5 system architecture. It focuses on why ESP32-P4 was chosen, how LVGL 8.4 runs in PSRAM for smooth UI rendering under tight memory constraints, why ESPHome was selected for declarative configuration and OTA updates, how TensorFlow Lite Micro enables local wake-word detection, and how Home Assistant’s Wyoming-based STT/TTS pipeline integrates with the device. It also documents the YAML-heavy, minimal-hardcoded-logic approach used to improve maintainability and support AI-assisted development, along with performance trade-offs, memory usage analysis, rejected alternatives, and future scalability considerations.

## Project Structure
The firmware is organized as a set of modular ESPHome packages imported by a single entry point. Each package has a clear responsibility: hardware, sensors, API logic, styles, globals, scripts, LVGL UI, and IMU. The UI layout is declared in YAML, while complex interactions are implemented in C++ helpers. Data flows via push from Home Assistant; the device never polls.

```mermaid
graph TB
HA["Home Assistant"] --> |ESPHome API services| FW["ESP32-P4 Firmware"]
FW --> LVGL["LVGL 8.4 UI (PSRAM)"]
FW --> I2S["I2S Audio (Mic/Speaker)"]
FW --> WW["microWakeWord (TF Lite Micro)"]
FW --> WiFi["ESP32-C6 Wi-Fi (SDIO)"]
FW --> Display["MIPI-DSI Display (1280x720)"]
```

**Diagram sources**
- [tab5-hardware.yaml:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

**Section sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)

## Core Components
- Platform: ESP32-P4 (RISC-V dual-core up to 400 MHz), 16 MB PSRAM, 16 MB flash, MIPI-DSI display, I2C touch controller, I2S audio codec and ADC, ESP32-C6 co-processor over SDIO for Wi-Fi/BLE.
- Framework: ESPHome with ESP-IDF, enabling declarative configuration, OTA, and native components for display, audio, and voice assistant.
- UI: LVGL 8.4 configured entirely in YAML with C++ helpers for complex logic; UI assets and framebuffers reside in PSRAM.
- Voice: Local wake-word detection via microWakeWord (TensorFlow Lite Micro); STT/TTS via Home Assistant’s Wyoming pipeline; TTS streamed back to the device’s I2S speaker.
- Data flow: Push-only from Home Assistant using ESPHome API services; payloads packed into delimited strings and parsed in C++.

Key implementation anchors:
- Hardware and voice stack: [tab5-hardware.yaml:9-24, 84-99, 116-142, 170-221, 290-484:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- LVGL pages and gestures: [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- Push-only data flow: [architecture.md:19-41, 191-221:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- Memory diagnostics and PSRAM usage: [tab5_custom.h:401-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L401-L407)

**Section sources**
- [tab5-hardware.yaml:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5_custom.h:401-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L401-L407)

## Architecture Overview
The system uses a push-only architecture where Home Assistant detects state changes and pushes updates to the device via ESPHome API services. The device parses payloads and updates LVGL widgets in one pass. The voice pipeline runs local wake-word detection continuously; when triggered, it streams audio to Home Assistant for STT, processes intent, and streams TTS back to the device for playback.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant FW as "ESP32-P4 Firmware"
participant LV as "LVGL"
participant WW as "microWakeWord"
participant I2S as "I2S Mic/Speaker"
participant W as "ESP32-C6 Wi-Fi"
Note over FW,WW : Idle : continuous wake-word detection
WW->>FW : Wake word detected
FW->>W : Stream audio to HA (Wyoming STT)
HA-->>FW : TTS audio stream
FW->>I2S : Play TTS
FW->>LV : Update UI states/colors
```

**Diagram sources**
- [tab5-hardware.yaml:290-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L484)
- [voice_assistant.md:23-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L60)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [voice_assistant.md:23-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L60)

## Detailed Component Analysis

### ESP32-P4 selection and capabilities
- Dual-core RISC-V up to 400 MHz provides headroom for concurrent tasks: LVGL rendering, I2S audio streaming, Wi-Fi handling, and wake-word inference.
- 16 MB PSRAM is essential for the 1280×720 RGB565 framebuffer (~1.8 MB) and other buffers; internal SRAM alone is insufficient.
- MIPI-DSI interface drives the high-resolution display efficiently; touch handled via I2C controller.
- Co-processor ESP32-C6 handles Wi-Fi/BLE over SDIO, keeping radio work off the main core.

Why not other MCUs?
- Lower-end ESP32 variants lack sufficient PSRAM or CPU headroom to sustain 60 FPS LVGL at this resolution while running wake-word detection and audio streaming.
- The ESP32-P4’s combination of CPU power, PSRAM capacity, and dedicated display/audio peripherals makes it uniquely suited for this workload.

Evidence and references:
- Platform and PSRAM configuration: [tab5-hardware.yaml:9-24, 84-87:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- Hardware specs and PSRAM necessity: [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)
- Resource cost of wake-word: [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)

**Section sources**
- [tab5-hardware.yaml:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)
- [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)

### LVGL 8.4 in PSRAM for smooth UI
- LVGL is configured declaratively in YAML; all heavy graphics buffers (framebuffer, fonts, images) reside in PSRAM to avoid internal SRAM pressure.
- Global style definitions minimize allocations; inline styles would allocate per widget, increasing PSRAM fragmentation.
- Gesture handling delegates complex logic to C++ to keep YAML purely declarative.

Performance implications:
- Framebuffer size ~1.8 MB fits comfortably in PSRAM; LVGL can render at 60 FPS without tearing.
- Declaring styles globally reduces allocations and improves responsiveness.

References:
- LVGL configuration and gesture delegation: [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- Style allocation rationale: [architecture.md:104-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L110)
- PSRAM framebuffer necessity: [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)

**Section sources**
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [architecture.md:104-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L104-L110)
- [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)

### ESPHome framework choice
- Declarative configuration simplifies maintenance and enables AI-assisted development through structured YAML.
- Native components for display, audio, and voice assistant reduce custom code complexity.
- OTA updates are built-in; safe mode and boot guards help recover from failures.

Rejected alternatives:
- Custom frameworks would require more low-level driver code and increase maintenance burden.
- Purely C++ firmware would be harder to iterate quickly and less accessible to non-experts.

References:
- Package structure and imports: [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- OTA and safe mode: [tab5-hardware.yaml:88-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L88-L99)

**Section sources**
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)
- [tab5-hardware.yaml:88-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L88-L99)

### TensorFlow Lite Micro for local wake-word detection
- microWakeWord runs continuously in the background, processing I2S frames locally without network transmission during idle listening.
- Model runs on-device in ESP32-P4 memory; resource cost is approximately 5–8% CPU at 400 MHz, leaving ample headroom for UI and audio.
- A second model (“Stop”) is conditionally armed during specific actions (e.g., roller shutter movement) for immediate local control.

Trade-offs:
- Continuous wake-word detection consumes CPU but avoids network overhead and latency.
- On lower-power chips, this would constrain available resources significantly.

References:
- Wake-word integration and resource cost: [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- Second wake-word model usage: [voice_assistant.md:33-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L33-L36)
- microWakeWord configuration: [tab5-hardware.yaml:290-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L302)

**Section sources**
- [voice_assistant.md:23-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L36)
- [tab5-hardware.yaml:290-302](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L302)

### Wyoming protocol for STT/TTS communication
- After wake-word detection, audio is streamed to Home Assistant’s Wyoming-based STT pipeline; responses (TTS) are streamed back and played via I2S.
- Preferred playback format is FLAC at 24 kHz mono to match engine outputs and minimize bandwidth while preserving quality.
- Buffer duration and timeout settings mitigate network hiccups and prevent audible gaps.

References:
- Pipeline overview and formats: [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)
- Media player announcement pipeline: [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)

**Section sources**
- [voice_assistant.md:43-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L83)
- [tab5-hardware.yaml:242-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L264)

### YAML-heavy configuration with minimal hardcoded logic
- UI layout, entities, and behaviors are defined in YAML; complex logic is centralized in C++ helpers to ensure consistency and safety.
- Globals manage shared state across packages; strict typing and initialization avoid undefined behavior.
- Push-only architecture keeps the device reactive and minimizes network/CPU usage when idle.

References:
- YAML UI and C++ helper separation: [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- Globals and typed variables: [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- Push-only decision: [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-globals.yaml:12-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L75)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)

## Dependency Analysis
The system’s dependencies center around ESPHome components and external integrations:
- ESP32-P4 platform and ESP-IDF framework provide base OS and drivers.
- LVGL depends on PSRAM for framebuffer and global styles to minimize allocations.
- microWakeWord depends on I2S microphone input and runs locally.
- Voice assistant depends on ESP32-C6 Wi-Fi for streaming to Home Assistant’s Wyoming pipeline.
- Display and touch depend on MIPI-DSI and I2C controllers respectively.

```mermaid
graph LR
P4["ESP32-P4"] --> LVGL["LVGL 8.4"]
P4 --> WW["microWakeWord"]
P4 --> I2S["I2S Audio"]
P4 --> WiFi["ESP32-C6 Wi-Fi"]
P4 --> Display["MIPI-DSI Display"]
LVGL --> PSRAM["PSRAM"]
WW --> Mic["ES7210 ADC"]
I2S --> DAC["ES8388 DAC"]
```

**Diagram sources**
- [tab5-hardware.yaml:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)

**Section sources**
- [tab5-hardware.yaml:9-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L24)
- [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)

## Performance Considerations
- CPU utilization: Wake-word detection uses ~5–8% CPU; remaining ~92% covers LVGL, I2S, and Wi-Fi.
- Memory usage: Framebuffer ~1.8 MB in PSRAM; global styles reduce allocations; task stacks for wake-word moved to PSRAM to save internal SRAM.
- Network pacing: Push automation delays between service calls prevent TCP socket exhaustion during large payload updates alongside audio streaming.
- Audio buffer: 500 ms speaker buffer mitigates network hiccups; lowering it risks audible gaps.

Optimization opportunities:
- Monitor PSRAM fragmentation and adjust font/image sizes if needed.
- Tune wake-word VAD to reduce false triggers without sacrificing responsiveness.
- Continue refining push pacing based on observed network conditions.

References:
- CPU cost and headroom: [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- PSRAM task stack optimization: [tab5-hardware.yaml:290-294](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L294)
- Traffic pacing: [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- Speaker buffer tuning: [voice_assistant.md:63-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L83)

**Section sources**
- [voice_assistant.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L31)
- [tab5-hardware.yaml:290-294](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L294)
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [voice_assistant.md:63-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L83)

## Troubleshooting Guide
Common issues and resolutions:
- Black screen after software reboot: Display reset line via GPIO expander needs stabilization time; ensure blocking delay before display init.
- Post-OTA black screen and no API: ESP32-C6 co-processor link not re-established; perform full power cycle (unplug USB-C for ~15 seconds).
- Audio pop on boot: Amplifier enable must occur after I2S clock is stable; follow boot sequence in on_boot block.

References:
- Display reset timing issue: [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- Post-OTA co-processor link failure: [troubleshooting.md:189-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L189-L203)
- Boot sequence to avoid pop: [hardware.md:58-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L58-L69)

**Section sources**
- [tab5-hardware.yaml:37-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L82)
- [troubleshooting.md:189-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L189-L203)
- [hardware.md:58-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L58-L69)

## Conclusion
The Tab5 architecture leverages the ESP32-P4’s dual-core performance and 16 MB PSRAM to run LVGL 8.4 smoothly at high resolution while maintaining real-time audio and wake-word detection. ESPHome’s declarative configuration and OTA capabilities simplify development and maintenance. TensorFlow Lite Micro enables local wake-word detection with minimal network dependency, and the Wyoming protocol integrates seamlessly with Home Assistant for STT/TTS. The YAML-heavy approach enhances maintainability and supports AI-assisted development. Future upgrades should consider PSRAM efficiency, wake-word model tuning, and network pacing optimizations to scale with additional features.

## Appendices

### Memory Usage Monitoring
The system exposes SRAM and PSRAM usage metrics in the console UI, allowing operators to monitor fragmentation and utilization trends.

References:
- Console diagnostics functions: [tab5_custom.h:401-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L401-L407)

**Section sources**
- [tab5_custom.h:401-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L401-L407)