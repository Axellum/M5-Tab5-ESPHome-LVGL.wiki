# Hardware Requirements

<cite>
**Referenced Files in This Document**
- [hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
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

## Introduction
This document specifies the hardware requirements for the Tab5 project on the M5Stack Tab5 V2 platform. It covers the ESP32-P4 processor capabilities, PSRAM and display interface (MIPI-DSI), touch controller, audio hardware (ES8388 DAC + amplifier), I2S microphone path (ES7210 ADC), GPIO mappings, power and USB-C requirements, Wi-Fi antenna selection, thermal considerations, BLE plant sensor compatibility via Home Assistant, and troubleshooting guidance for common hardware-related issues such as display initialization failures, touch calibration problems, and audio conflicts.

## Project Structure
The Tab5 firmware is organized into configuration files that define hardware peripherals, sensors, UI, and integrations:
- Low-level hardware configuration (display, touch, I2C/I2S, audio, PSRAM, Wi-Fi co-processor): tab5-hardware.yaml
- IMU configuration and game tilt input: tab5-imu.yaml
- System diagnostics and network entities (Wi-Fi, antenna select, power switches, core temperature): tab5-sensors-diagnostics.yaml
- Architecture overview and integration points: architecture.md
- Hardware reference and pinouts: docs/hardware.md
- Known incidents and fixes: docs/troubleshooting.md

```mermaid
graph TB
subgraph "Main Processor"
P4["ESP32-P4"]
PSRAM["PSRAM 16MB"]
DSI["MIPI-DSI Display<br/>1280x720 RGB565"]
TOUCH["Touch ST7123 (I2C)"]
I2C["I2C Bus<br/>GPIO31/32 @400kHz"]
I2S["I2S Bus<br/>GPIO26/27/28/29/30"]
end
subgraph "Audio"
DAC["ES8388 DAC"]
AMP["Amplifier Enable"]
MIC["ES7210 ADC"]
end
subgraph "Co-Processor"
C6["ESP32-C6 (Wi-Fi/BLE)"]
end
subgraph "Peripherals"
EXP["PI4IOE5V6408 GPIO Expander"]
ANT["Antenna Select Switch"]
end
P4 --> DSI
P4 --> TOUCH
P4 --> I2C
P4 --> I2S
I2C --> DAC
I2S --> DAC
I2S --> MIC
P4 --> EXP
EXP --> AMP
EXP --> ANT
P4 ---|SDIO 20MHz| C6
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L175)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [tab5-sensors-diagnostics.yaml:16-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L84)

**Section sources**
- [hardware.md:7-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L7-L41)
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-sensors-diagnostics.yaml:16-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L84)

## Core Components
- Main processor: ESP32-P4 (RISC-V dual-core up to 400 MHz; internal SRAM 768 KB; Flash 16 MB; MIPI-DSI LCD peripheral).
- External memory: 16 MB PSRAM (OCT-SPI) required for LVGL framebuffer at 1280×720 RGB565 (~1.8 MB).
- Co-processor: ESP32-C6 handling Wi-Fi 6 and BLE 5 over SDIO (20 MHz).
- Display: 5-inch panel, 1280×720 px, MIPI-DSI 16-bit RGB565.
- Touch: Capacitive multi-touch via ST7123 over I2C with interrupt-driven polling.
- Audio output: ES8388 DAC via I2S with software-controlled amplifier enable.
- Audio input: ES7210 ADC streaming over I2S (16 kHz, 16-bit mono).
- Power: USB-C powered; peak consumption can exceed 1.5 A at 5 V; use a charger rated at least 5 V / 2 A.
- Backlight: PWM via LEDC on GPIO22; dimmable from Home Assistant; auto-on on touch release.

**Section sources**
- [hardware.md:11-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L27)
- [hardware.md:30-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L30-L41)
- [hardware.md:43-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L92)
- [tab5-hardware.yaml:84-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L87)
- [tab5-hardware.yaml:116-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L167)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)

## Architecture Overview
The system centers on the ESP32-P4 driving a high-resolution MIPI-DSI display and managing I2C/I2S peripherals. The ESP32-C6 co-processor provides Wi-Fi and BLE connectivity transparently to ESPHome components. A PI4IOE5V6408 GPIO expander controls critical reset and enable lines (display reset, touch reset, amplifier enable, antenna switch). PSRAM is essential for smooth LVGL rendering at 60 FPS without tearing.

```mermaid
sequenceDiagram
participant Boot as "Boot Sequence"
participant P4 as "ESP32-P4"
participant EXP as "GPIO Expander"
participant DISP as "Display (MIPI-DSI)"
participant AUDIO as "Audio (ES8388)"
participant CO as "ESP32-C6 (Wi-Fi/BLE)"
Boot->>P4 : Initialize peripherals
P4->>EXP : Stabilize expander outputs
P4->>DISP : Assert reset after delay
P4->>AUDIO : Configure I2S clocks
P4->>CO : Establish SDIO link (20 MHz)
Note over P4,CO : Wi-Fi/BLE available to ESPHome components
```

**Diagram sources**
- [tab5-hardware.yaml:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L23-L35)
- [tab5-hardware.yaml:116-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L136)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)

## Detailed Component Analysis

### ESP32-P4 and Memory
- Dual-core RISC-V up to 400 MHz; internal SRAM 768 KB; Flash 16 MB.
- PSRAM configured in hex mode at 200 MHz; required to hold LVGL framebuffer at 1280×720 RGB565 (~1.8 MB) and avoid internal SRAM pressure.

**Section sources**
- [hardware.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L11-L22)
- [tab5-hardware.yaml:84-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L84-L87)

### Display (MIPI-DSI)
- Resolution: 1280×720 px; pixel mode 16-bit RGB565; color order RGB.
- Reset pin routed through PI4IOE5V6408 expander; requires a blocking delay before toggling to ensure reliable reset post-boot.
- Update interval set to never (LVGL drives updates).

**Section sources**
- [tab5-hardware.yaml:116-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L128)
- [troubleshooting.md:13-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L19)

### Touch Input (ST7123)
- I2C-based capacitive multi-touch with interrupt pin on GPIO23.
- Calibration ranges mapped to display dimensions (x: 0–720, y: 0–1280).
- On screen release, backlight turns on if off.

**Section sources**
- [tab5-hardware.yaml:130-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L130-L149)
- [hardware.md:30-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L30-L41)

### I2C Bus
- Dedicated bus (bsp_bus) on GPIO31 (SDA) and GPIO32 (SCL) at 400 kHz.
- Used by display reset/touch reset via expander and IMU (BMI270) at address 0x68.

**Section sources**
- [tab5-hardware.yaml:100-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L104)
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)

### Audio Output (ES8388 DAC)
- I2S output via GPIO26 (DOUT/BCLK shared), GPIO29 (LRCLK shared).
- Amplifier enable controlled via GPIO expander; must be enabled only after I2S clock is stable to avoid pop noise.
- Media player uses stereo I2S speaker with external DAC type; buffer duration tuned to reduce stuttering during TTS streaming.

**Section sources**
- [hardware.md:43-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L68)
- [tab5-hardware.yaml:199-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L199-L221)

### Audio Input (ES7210 ADC)
- I2S input via GPIO28 (DIN), GPIO27 (BCLK), GPIO29 (LRCLK), GPIO30 (MCLK).
- Configured at 16 kHz, 16-bit mono; DC offset correction enabled.
- Mic gain set in analog domain to improve SNR before digital processing.

**Section sources**
- [hardware.md:72-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L72-L83)
- [tab5-hardware.yaml:170-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L198)

### GPIO Mapping Summary
- Display reset: PI4IOE5V6408 channel 1, number 4
- Touch reset: PI4IOE5V6408 channel 1, number 5
- Touch interrupt: GPIO23
- Backlight PWM: GPIO22
- I2C SDA/SCL: GPIO31/GPIO32
- I2S BCLK/LRCLK/DOUT/MCLK/DIN: GPIO26/29/26/30/28
- Wi-Fi power and antenna select: PI4IOE5V6408 channels 1/2

**Section sources**
- [tab5-hardware.yaml:106-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L106-L167)
- [tab5-sensors-diagnostics.yaml:32-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L32-L84)

### IMU (BMI270) for Tilt Detection
- I2C device at address 0x68 on bsp_bus; accelerometer range 4G, ODR 100 Hz; gyroscope range 2000 DPS, ODR 200 Hz.
- Acceleration axes published internally to drive games and tap-to-wake logic; pitch/roll/temp throttled for HA diagnostics.
- Adaptive poll rate: 33 ms when active games are open, 100 ms otherwise.

**Section sources**
- [tab5-imu.yaml:17-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L30)
- [tab5-imu.yaml:32-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L144)

### Power and USB-C Connectivity
- USB-C powered; peak current can exceed 1.5 A at 5 V under load (Wi-Fi active, full backlight, audio playing).
- Use a charger rated at least 5 V / 2 A to avoid brownout resets.
- Backlight brightness controlled via PWM; no ambient light sensor present.

**Section sources**
- [hardware.md:87-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L87-L92)

### Wi-Fi Antenna Placement and Selection
- Antenna selectable between internal and external via GPIO expander switch.
- Diagnostics expose RSSI, IP/SSID, and status indicators; antenna selection controlled through a template select entity.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L84)
- [tab5-sensors-diagnostics.yaml:199-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L199-L229)

### Thermal Management Considerations
- Internal core temperature exposed as a diagnostic sensor for monitoring.
- No active cooling; manage performance by adjusting backlight brightness and workload (e.g., reducing push frequency during heavy audio playback).

**Section sources**
- [tab5-sensors-diagnostics.yaml:169-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L169-L184)

### Compatibility with External Components
- BLE plant sensors: Up to five BLE plant monitors integrated via Home Assistant entities pushed to the Tab5; these are managed in the domotique sensors package and displayed on the UI.
- Home Assistant network connectivity: ESPHome API services receive payloads from HA to update UI elements; robust error handling and state checks prevent crashes during HA restarts.

**Section sources**
- [architecture.md:66-77](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L66-L77)
- [architecture.md:77-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L77-L100)

## Dependency Analysis
Key dependencies and interactions:
- ESP32-P4 depends on PSRAM for LVGL framebuffer stability at high resolution.
- Display and touch rely on the PI4IOE5V6408 expander for reset sequencing; incorrect timing causes black screens.
- Audio subsystem shares I2S pins; proper ordering prevents pops and ensures stable streams.
- Wi-Fi/BLE provided by ESP32-C6 over SDIO; failures require full power cycle to re-establish link.

```mermaid
graph LR
P4["ESP32-P4"] --> PSRAM["PSRAM"]
P4 --> DISP["MIPI-DSI Display"]
P4 --> TOUCH["ST7123 Touch"]
P4 --> I2C["I2C Bus"]
P4 --> I2S["I2S Bus"]
I2C --> EXP["GPIO Expander"]
EXP --> AMP["Amplifier Enable"]
I2S --> DAC["ES8388 DAC"]
I2S --> MIC["ES7210 ADC"]
P4 ---|SDIO| C6["ESP32-C6"]
```

**Diagram sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L221)

**Section sources**
- [tab5-hardware.yaml:9-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L35)
- [tab5-hardware.yaml:100-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L100-L221)

## Performance Considerations
- PSRAM speed and capacity are critical for LVGL performance at 1280×720 RGB565; ensure PSRAM is enabled and running at configured speed.
- I2S buffer tuning reduces TTS stuttering; keep buffer_duration at recommended values to balance latency and continuity.
- IMU poll rate adapts to active games to maintain responsiveness while conserving resources at idle.
- Avoid excessive logging verbosity unless needed; confirmed root cause for boot delays relies on a blocking delay rather than log levels.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Display Initialization Failures (Black Screen After Software Reboot)
- Symptom: Black screen after OTA or software reboot; Wi-Fi/API may still function.
- Root cause: Display reset pin routed through I2C GPIO expander needs settle time; toggling too early has no effect.
- Fix: Maintain the blocking delay before display reset sequence; do not remove without re-testing across multiple reboots.

**Section sources**
- [troubleshooting.md:13-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L19)
- [tab5-hardware.yaml:116-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L136)

### Touch Not Responding
- Symptom: Touch appears dead but controller detects presses.
- Root cause: Home Assistant rejecting service calls due to disabled option.
- Fix: Enable “Allow service calls” in the ESPHome integration options for the device.

**Section sources**
- [troubleshooting.md:43-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L49)

### Audio Conflicts and Pop Noise
- Symptom: Loud pop on boot or stuttering TTS.
- Root cause: Amplifier enabled before I2S clock stable; insufficient I2S buffer causing gaps.
- Fix: Ensure boot sequence sets backlight and volume before enabling amplifier; keep buffer_duration at recommended value.

**Section sources**
- [hardware.md:43-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L68)
- [tab5-hardware.yaml:199-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L199-L221)

### Wi-Fi Co-Processor Link Failure After OTA
- Symptom: Black screen and no API after OTA; device appears online but unreachable.
- Root cause: ESP32-C6 SDIO link did not come up after software reboot; hot retry loop starves firmware.
- Fix: Perform a full power cycle (power off and unplug USB-C for ~15 s); soft reboot is insufficient.

**Section sources**
- [troubleshooting.md:93-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L109)

### Brownout Resets Under Load
- Symptom: Unexpected reboots under high load (Wi-Fi active, full backlight, audio).
- Root cause: Insufficient power supply current capability.
- Fix: Use a USB-C charger rated at least 5 V / 2 A; consider lowering backlight brightness.

**Section sources**
- [hardware.md:87-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L87-L92)

## Conclusion
The Tab5 V2 leverages the ESP32-P4’s MIPI-DSI display engine and substantial PSRAM to deliver a responsive 1280×720 LVGL UI, complemented by an ESP32-C6 co-processor for Wi-Fi/BLE. Correct GPIO sequencing through the PI4IOE5V6408 expander is essential for reliable display and audio operation. Adequate power delivery and careful I2S buffering ensure stable audio playback. The BMI270 IMU enables tilt-based game controls with adaptive polling. For external integrations, BLE plant sensors and Home Assistant connectivity are supported via entity pushes and API services. Following the documented troubleshooting steps resolves the most common hardware-related issues encountered in production.