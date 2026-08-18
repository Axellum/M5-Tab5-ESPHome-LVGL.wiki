# Hardware Reference

<cite>
**Referenced Files in This Document**
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document provides a hardware reference for the M5Stack Tab5 V2 (ESP32-P4) implementation as used by this project. It consolidates ESP32-P4 specifications, memory architecture with PSRAM utilization, GPIO mappings for display, touch, audio, and sensors, MIPI-DSI display interface details, touch controller integration, ES8388 DAC and amplifier chain, I2C bus connections for IMU and other peripherals, power management considerations, and thermal constraints that influence software design. It also explains how the hardware abstraction layer is configured via ESPHome YAML and C++ to initialize and control components at runtime.

## Project Structure
The hardware configuration and behavior are primarily defined in:
- Low-level hardware configuration (display, touch, I2C/I2S, audio, PSRAM, hosted co-processor): tab5-hardware.yaml
- IMU sensor configuration and adaptive polling: tab5-imu.yaml
- LVGL UI layout and pages: tab5-lvgl.yaml
- Global state variables shared across modules: tab5-globals.yaml
- Runtime diagnostics and memory usage reporting: tab5_custom.cpp
- High-level hardware overview and pin references: docs/hardware.md

```mermaid
graph TB
A["ESP32-P4 (Main CPU)"] --> B["MIPI-DSI Display<br/>1280x720 RGB565"]
A --> C["Touch Controller ST7123<br/>I2C"]
A --> D["I2C Bus (GPIO31/32 @400kHz)"]
D --> E["IMU BMI270 (0x68)"]
D --> F["GPIO Expander PI4IOE5V6408"]
A --> G["I2S Audio Subsystem"]
G --> H["ES7210 ADC (Mic)<br/>16 kHz / 16-bit"]
G --> I["ES8388 DAC (Speaker)<br/>Stereo"]
A --> J["ESP32-C6 Co-Processor<br/>Wi-Fi/BLE over SDIO 20MHz"]
A --> K["PSRAM 16MB (OCT-SPI)"]
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [hardware.md:11-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L26)

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [hardware.md:11-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L26)

## Core Components
- Main processor: ESP32-P4 (RISC-V dual-core), configured to run at 360 MHz in this project; internal SRAM 768 KB; Flash 16 MB; PSRAM 16 MB (OCT-SPI).
- Co-processor: ESP32-C6 handling Wi-Fi 6 and BLE 5, connected via SDIO at 20 MHz; buffers use PSRAM to avoid internal SRAM pressure.
- Display: MIPI-DSI 16-bit RGB565, 1280×720 resolution; reset controlled through GPIO expander; update interval set to never (LVGL-driven).
- Touch: ST7123 capacitive multi-touch over I2C with interrupt-driven updates; calibration mapped to display coordinates; backlight auto-on on release.
- Audio input: ES7210 ADC streaming over I2S at 16 kHz, 16-bit mono; analog gain tuned to improve SNR before digital amplification.
- Audio output: ES8388 DAC driving stereo speaker; buffer duration increased to reduce TTS artifacts over WiFi; noise suppression disabled to preserve speech quality.
- Sensors: BMI270 IMU on I2C bus with adaptive polling rate depending on active game; tap-to-wake implemented via acceleration threshold.
- Power: USB-C powered; peak consumption can exceed 1.5A at 5V; backlight dimmable via PWM; no ambient light sensor.

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:116-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [hardware.md:11-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L26)
- [hardware.md:30-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L30-L92)

## Architecture Overview
The system uses a layered approach:
- Hardware Abstraction Layer (HAL) via ESPHome YAML defines pins, buses, and device drivers.
- LVGL manages UI rendering using PSRAM-backed framebuffer.
- Audio pipeline integrates microphone capture (ES7210) and playback (ES8388) with Home Assistant voice assistant and wake word detection.
- IMU data drives both gameplay and tap-to-wake functionality.
- Co-processor offloads networking while main CPU focuses on UI and media.

```mermaid
sequenceDiagram
participant P4 as "ESP32-P4"
participant DSI as "MIPI-DSI Display"
participant TOUCH as "ST7123 Touch"
participant I2C as "I2C Bus"
participant IMU as "BMI270 IMU"
participant I2S as "I2S Audio"
participant MIC as "ES7210 ADC"
participant DAC as "ES8388 DAC"
participant C6 as "ESP32-C6 (Wi-Fi/BLE)"
P4->>DSI : Initialize MIPI-DSI (RGB565)
P4->>TOUCH : Configure ST7123 (I2C + IRQ)
P4->>I2C : Setup bus (GPIO31/32 @400kHz)
I2C->>IMU : Poll accelerometer/gyro
P4->>I2S : Start mic capture (16kHz/16bit)
I2S->>MIC : Stream audio data
P4->>I2S : Start speaker playback (48kHz/16bit)
I2S->>DAC : Output audio to speaker
P4-->>C6 : SDIO traffic (Wi-Fi/BLE)
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)

## Detailed Component Analysis

### ESP32-P4 Specifications and Memory Architecture
- CPU: RISC-V dual-core, configured to 360 MHz for stable OTA and performance balance.
- Internal SRAM: 768 KB, insufficient for full framebuffer at 1280×720 RGB565 (~1.8 MB).
- External PSRAM: 16 MB OCT-SPI, critical for LVGL framebuffer and large buffers.
- Flash: 16 MB for firmware and assets.
- PSRAM mode: hex, speed 200 MHz for optimal bandwidth.

Memory optimization techniques:
- Framebuffer stored entirely in PSRAM to prevent tearing and enable 60 FPS rendering.
- SDIO buffers for co-processor communication placed in PSRAM to free internal SRAM.
- Wake word task stack allocated in PSRAM to save ~3 KB internal SRAM.

**Section sources**
- [tab5-hardware.yaml:9-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L21)
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:290-296](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L296)
- [hardware.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L22)

### MIPI-DSI Display Interface
- Resolution: 1280×720 pixels, RGB565 color format.
- Interface: MIPI-DSI with 16-bit pixel mode.
- Reset control: Via GPIO expander (PI4IOE5V6408) for reliable boot sequence.
- Update strategy: Manual updates only (update_interval: never) to avoid tearing.
- Calibration: Touch coordinates mapped to display dimensions.

Boot sequence considerations:
- Display reset pin requires stabilization time after GPIO expander initialization.
- Blocking delay ensures reliable display startup after software restarts.

**Section sources**
- [tab5-hardware.yaml:116-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L129)
- [tab5-hardware.yaml:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L79)

### Touch Controller Integration (ST7123)
- Platform: Official ESPHome ST7123 component.
- Interrupt-driven: Uses GPIO23 for touch interrupts to reduce polling overhead.
- Calibration: Maps touch coordinates to display resolution (0-720 X, 0-1280 Y).
- Auto-backlight: Turns on backlight when screen is touched while off.
- Polling: Initial polling stops once interrupt is attached.

**Section sources**
- [tab5-hardware.yaml:130-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L149)

### Audio System - ES8388 DAC and Amplifier Chain
- DAC platform: Native ESPHome ES8388 driver.
- Speaker output: Stereo I2S audio at 48 kHz, 16-bit.
- Buffer duration: 500ms to handle network latency during TTS streaming.
- Noise suppression: Disabled to preserve speech quality for Whisper recognition.
- Amplifier enable: Software-controlled to prevent pop sounds during boot.

Audio routing:
- Media player configured for FLAC format at 24 kHz to match both local Piper and cloud TTS engines.
- Announcement pipeline prioritizes speaker output for voice responses.

**Section sources**
- [tab5-hardware.yaml:199-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L199-L220)
- [tab5-hardware.yaml:242-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L242-L288)
- [hardware.md:43-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L68)

### Microphone Input - ES7210 ADC
- ADC platform: ES7210 external ADC over I2S.
- Capture format: 16 kHz, 16-bit mono matching wake word and voice assistant requirements.
- Analog gain: 30 dB to improve signal-to-noise ratio before digital processing.
- DC offset correction: Enabled to remove any DC bias from ES7210 output.

**Section sources**
- [tab5-hardware.yaml:170-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L197)
- [hardware.md:72-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L72-L83)

### I2C Bus and Sensor Connections
- Bus configuration: GPIO31 (SDA), GPIO32 (SCL) at 400 kHz.
- IMU (BMI270): Address 0x68, accelerometer range 4G, gyroscope range 2000DPS.
- Adaptive polling: 100 Hz when idle, 33 Hz during active games for responsive tilt controls.
- Tap-to-wake: Acceleration magnitude threshold >2.5g with 500ms debounce.

Sensor data flow:
- Accelerometer axes processed locally for game input and tap detection.
- Pitch, roll, and temperature published to Home Assistant with 60-second throttling.

**Section sources**
- [tab5-hardware.yaml:100-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L104)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [tab5-imu.yaml:32-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L86)
- [tab5-imu.yaml:88-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L88-L144)

### GPIO Pin Mapping Summary
| Component | Signal | GPIO | Notes |
|-----------|--------|------|-------|
| Display | MIPI-DSI | Built-in LCD peripheral | RGB565, 1280×720 |
| Touch | Interrupt | GPIO23 | ST7123 touch events |
| Touch | Reset | GPIO expander pin 5 | Via PI4IOE5V6408 |
| I2C | SDA | GPIO31 | Shared bus @400kHz |
| I2C | SCL | GPIO32 | Shared bus @400kHz |
| I2S Mic | DIN | GPIO28 | ES7210 ADC input |
| I2S Mic | BCLK | GPIO27 | Microphone clock |
| I2S Mic | LRCLK | GPIO29 | Word select |
| I2S Mic | MCLK | GPIO30 | Master clock |
| I2S Speaker | DOUT | GPIO26 | ES8388 DAC output |
| Backlight | PWM | GPIO22 | LEDC output @1kHz |
| Co-processor | SDIO | GPIO8-13,15 | ESP32-C6 connection |

**Section sources**
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)

### Power Management and Thermal Considerations
- Power source: USB-C, minimum 5V/2A charger recommended due to peak consumption exceeding 1.5A.
- Backlight control: Software dimming via PWM reduces power consumption; auto-on on touch interaction.
- Thermal monitoring: CPU temperature exposed as diagnostic sensor.
- Safe mode: Configured with 10 attempts and 30-second boot validation window.

Power optimization techniques:
- Backlight dimming through Home Assistant controls.
- Adaptive IMU polling reduces sensor overhead when not gaming.
- PSRAM usage prevents internal SRAM exhaustion during high-load scenarios.

**Section sources**
- [hardware.md:87-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L87-L92)
- [tab5-hardware.yaml:96-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L96-L98)

## Dependency Analysis
The hardware components have clear dependency relationships:

```mermaid
graph TD
A["ESP32-P4"] --> B["Display Driver"]
A --> C["Touch Driver"]
A --> D["I2C Bus"]
D --> E["IMU BMI270"]
D --> F["GPIO Expander"]
A --> G["I2S Audio"]
G --> H["ES7210 ADC"]
G --> I["ES8388 DAC"]
A --> J["PSRAM"]
A --> K["ESP32-C6"]
B --> L["LVGL UI"]
C --> M["Touch Events"]
E --> N["Game Input"]
H --> O["Voice Input"]
I --> P["Audio Output"]
K --> Q["Network Services"]
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L168)
- [tab5-hardware.yaml:170-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L220)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)

## Performance Considerations
- Display performance: PSRAM-backed framebuffer enables smooth 60 FPS LVGL rendering without tearing.
- Audio quality: Increased buffer duration (500ms) compensates for network latency during TTS streaming over WiFi.
- Memory optimization: Wake word task stack moved to PSRAM, saving ~3KB internal SRAM.
- Sensor efficiency: Adaptive IMU polling reduces CPU load during non-gaming periods.
- Network stability: TCP window size increased to 16KB for more reliable OTA updates.

Runtime monitoring:
- Memory usage displayed in console showing SRAM and PSRAM utilization percentages.
- CPU temperature and WiFi RSSI available for system diagnostics.

**Section sources**
- [tab5-hardware.yaml:84-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L86)
- [tab5-hardware.yaml:210-218](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L210-L218)
- [tab5-hardware.yaml:290-296](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L290-L296)
- [tab5-hardware.yaml:16-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L16-L21)
- [tab5_custom.cpp:1760-1787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1760-L1787)

## Troubleshooting Guide
Common issues and solutions:

### Display Black Screen After Restart
- Cause: Display reset pin via GPIO expander requires stabilization time after boot.
- Solution: Blocking delay ensures GPIO expander stabilizes before display reset.
- Prevention: Maintain blocking delay in boot sequence; do not rely on non-blocking delays.

### Audio Pop During Boot
- Cause: Amplifier enable fires before I2S clock is stable.
- Solution: Proper boot sequencing turns on backlight first, sets volume, then enables amplifier.
- Prevention: Follow documented boot order in ESPHome configuration.

### Memory Exhaustion
- Symptoms: System crashes or freezes during heavy UI operations.
- Monitoring: Use console to check SRAM and PSRAM usage percentages.
- Optimization: Ensure framebuffers and large buffers use PSRAM; monitor memory trends.

### Touch Not Responding
- Check: Verify interrupt pin (GPIO23) is properly configured.
- Calibration: Ensure touch coordinates match display resolution mapping.
- Power: Confirm backlight is on (touch triggers backlight activation if off).

**Section sources**
- [tab5-hardware.yaml:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L79)
- [hardware.md:58-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L58-L68)
- [tab5_custom.cpp:1760-1787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1760-L1787)

## Conclusion
The M5Stack Tab5 V2 implementation leverages the ESP32-P4's capabilities with careful attention to memory management, audio quality, and user experience. The combination of PSRAM for graphics, optimized audio buffering, and adaptive sensor polling creates a responsive embedded system suitable for home automation and interactive applications. The hardware abstraction layer through ESPHome provides a clean separation between hardware configuration and application logic, enabling maintainable and extensible code organization.

Key success factors include proper boot sequencing, adequate power supply, and continuous monitoring of system resources. The modular architecture allows for easy upgrades and feature additions while maintaining system stability.

## Appendices

### Configuration Parameters Reference
- CPU frequency: 360 MHz (balanced performance/stability)
- PSRAM speed: 200 MHz (hex mode)
- I2C bus: 400 kHz (optimal for all connected devices)
- Display: 1280×720 RGB565 (MIPI-DSI)
- Audio input: 16 kHz, 16-bit mono (ES7210)
- Audio output: 48 kHz, 16-bit stereo (ES8388)
- Network: SDIO 20 MHz (ESP32-C6 co-processor)

### Hardware Limitations Influencing Software Design
- Limited internal SRAM necessitates PSRAM usage for graphics and large buffers
- Network-dependent TTS requires robust buffering to handle latency variations
- Sensor polling must be adaptive to balance responsiveness with power consumption
- Boot sequence timing is critical for display and audio reliability

[No sources needed since this section summarizes configuration parameters without analyzing specific files]