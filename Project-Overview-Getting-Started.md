# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [docs/installation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md)
- [docs/hardware.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md)
- [docs/demo_mode.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md)
- [docs/troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [Tab5/user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [tools/demo/demo_pusher.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py)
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
This guide helps you get the M5Stack Tab5 V2 (ESP32-P4) up and running as a Home Assistant HMI with ESPHome and LVGL. You will:
- Prepare your environment and hardware
- Configure user entities and secrets
- Flash firmware via USB or set up OTA updates
- Optionally run demo mode without Home Assistant to verify everything works
- Verify installation and resolve common first-time issues

The project is push-only: the device never polls Home Assistant; it reacts to ESPHome native API calls from automations or scripts.

**Section sources**
- [README.md:82-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L87)
- [docs/installation.md:9-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L9-L20)

## Project Structure
At a glance, the repository is organized around a single ESPHome entry point that includes modular packages for UI, hardware, sensors, scripts, and integrations. User-specific entity mappings are kept separate from code to simplify customization.

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Entry point"] --> B["Tab5/user_entities.yaml<br/>User entity IDs"]
A --> C["Packages:<br/>hardware, lvgl, scripts,<br/>sensors, styles, globals,<br/>api logic, IMU, HA controls, alarm"]
A --> D["C++ modules included<br/>(games, alarm, custom logic)"]
E["HomeAssistant_Config/<br/>examples"] --> F["Automations, scripts,<br/>template sensors"]
G["tools/demo/demo_pusher.py<br/>Standalone demo"] --> A
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L192)
- [README.md:226-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L226-L264)

**Section sources**
- [tab5-ha-hmi.yaml:10-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L192)
- [README.md:226-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L226-L264)

## Core Components
- Hardware platform: M5Stack Tab5 V2 with ESP32-P4 main processor and ESP32-C6 co-processor for Wi-Fi/BLE
- ESPHome configuration entry point and boot sequence
- User entity mapping file for Home Assistant entities
- Secrets management for Wi-Fi and API encryption
- Optional standalone demo script to drive the screen without Home Assistant

Key responsibilities:
- The entry point includes all packages and defines the boot sequence, including display, audio, and API connection handling
- User entities map dashboard features to your Home Assistant entities
- Secrets store sensitive values like Wi-Fi credentials and the ESPHome API encryption key
- Demo mode uses the same ESPHome native API surface as real automations to push synthetic data

**Section sources**
- [docs/hardware.md:7-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L7-L27)
- [tab5-ha-hmi.yaml:12-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L110)
- [Tab5/user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [docs/installation.md:69-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L69-L86)
- [docs/demo_mode.md:11-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L11-L17)

## Architecture Overview
The system follows a push-only architecture: Home Assistant sends updates to the device via ESPHome native services. The device renders an LVGL-based UI directly on the ESP32-P4’s PSRAM and remains functional offline by keeping last known state.

```mermaid
sequenceDiagram
participant Dev as "M5Stack Tab5 (ESP32-P4)"
participant ESPH as "ESPHome Core"
participant HA as "Home Assistant"
participant DEMO as "demo_pusher.py"
Note over Dev,HA : Normal operation
HA->>ESPH : Service call tab5_maj_* / state updates
ESPH->>Dev : Push events to LVGL UI
Dev-->>HA : Optional service calls (e.g., light/climate)
Note over Dev,DEMO : Demo mode (no HA required)
DEMO->>ESPH : Connect via aioesphomeapi
DEMO->>ESPH : Push synthetic scenes (weather, climate, planning, alerts)
ESPH->>Dev : Update UI with demo data
```

**Diagram sources**
- [README.md:82-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/README.md#L82-L87)
- [docs/demo_mode.md:11-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L11-L17)
- [tools/demo/demo_pusher.py:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L1-L23)

## Detailed Component Analysis

### Hardware Requirements
- Device: M5Stack Tab5 V2 (ESP32-P4 variant)
- Processor details:
  - ESP32-P4: RISC-V dual-core up to 400 MHz, 16 MB PSRAM, 16 MB flash, MIPI-DSI display, ST7123 touch controller
  - ESP32-C6 co-processor: Wi-Fi 6 and BLE handled transparently via SDIO
- Display: 5-inch, 1280×720 px, RGB565 over MIPI-DSI
- Audio: ES8388 DAC for speaker output; ES7210 ADC for microphone input over I2S
- Power: USB-C; use at least 5V/2A to avoid brownouts under peak load

Why PSRAM matters: LVGL needs a framebuffer sized to the display resolution; the ESP32-P4’s internal SRAM alone is insufficient. With 16 MB PSRAM, the framebuffer resides in external memory, enabling smooth 60 FPS rendering.

**Section sources**
- [docs/hardware.md:7-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L7-L27)
- [docs/hardware.md:30-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L30-L41)
- [docs/hardware.md:43-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L43-L69)
- [docs/hardware.md:72-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L72-L84)
- [docs/hardware.md:87-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/hardware.md#L87-L92)

### Tools and Prerequisites
- Home Assistant instance (any installation method)
- ESPHome add-on or standalone CLI installed
- ESPHome version ≥ 2026.7.0 (enforced by min_version in the entry point)
- Python 3 for generating the API encryption key and running the demo script

Optional but used by default configuration:
- Weather integration (e.g., Météo-France if in France)
- Google Calendar integration for planning
- Home Assistant Voice pipeline for voice assistant features

**Section sources**
- [docs/installation.md:9-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L9-L20)
- [tab5-ha-hmi.yaml:12-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L16)

### Step-by-Step Installation

1. Clone the repository and locate the entry point
   - Clone the repo and change into the directory
   - The main ESPHome config is at the repository root

2. Create your user entities file
   - Copy the example file to create your local mapping
   - Edit the file to replace placeholder entity IDs with your actual Home Assistant entities
   - These substitutions propagate across all packages; no other YAML files need editing

3. Create your secrets file
   - Create a secrets.yaml at the repository root (already gitignored)
   - Include Wi-Fi SSID/password, OTA password, and a generated api_encryption_key
   - Generate the encryption key using the provided Python one-liner

4. Set up Home Assistant automations (optional for full experience)
   - Copy example files from HomeAssistant_Config into your HA configuration
   - Replace placeholders with your own entity names
   - Enable packages if using package includes

5. First flash (USB)
   - Connect the Tab5 via USB-C
   - Run the ESPHome build and flash command or use the ESPHome Dashboard
   - The initial flash must be done over USB; subsequent updates can be OTA

6. OTA updates
   - After the first flash, the device registers with ESPHome’s OTA server
   - Push future builds wirelessly via CLI or Dashboard

Verification steps:
- Confirm the device appears in ESPHome Dashboard and logs show successful boot
- Ensure Wi-Fi connects and the device reports online status
- If using Home Assistant, confirm automations are sending push updates to the device

**Section sources**
- [docs/installation.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L23-L31)
- [docs/installation.md:34-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L34-L66)
- [docs/installation.md:69-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L69-L86)
- [docs/installation.md:88-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L88-L103)
- [docs/installation.md:105-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L105-L130)

### Demo Mode (No Home Assistant Required)
Demo mode lets you see the full dashboard on a flashed device without installing Home Assistant. It uses the same ESPHome native API surface that real automations use.

Steps:
- Flash normally, leaving user_entities.yaml unmodified (copy the example as-is)
- Keep secrets.yaml with your Wi-Fi credentials and a valid api_encryption_key
- Note the device’s IP address once connected to Wi-Fi
- Install the demo dependencies and run the script from your PC on the same network
- Watch the screen cycle through synthetic scenes every ~20 seconds
- Stop the script with Ctrl+C; nothing persists outside the device

Interactive mode:
- By default, the script logs when you tap light/climate/shutter controls to confirm touch path
- Disable interactive logging with --no-interactive

Dry-run:
- Validate payloads without any hardware or dependencies using --dry-run

**Section sources**
- [docs/demo_mode.md:7-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L7-L17)
- [docs/demo_mode.md:19-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L19-L35)
- [docs/demo_mode.md:37-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L37-L42)
- [docs/demo_mode.md:43-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L43-L53)
- [tools/demo/demo_pusher.py:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L1-L23)

### Boot Sequence and Initialization
The ESPHome entry point defines a careful boot sequence:
- Delay to allow the I2C GPIO expander to stabilize before display reset
- Resume LVGL and turn on backlight
- Set media player volume, then enable amplifier switch to avoid speaker pop
- Wait for Home Assistant API connection with timeout
- Initialize global pointers for UI components and start background tasks (alarm refresh, central rotator, calendar prefetch)

This ordering ensures stable display and audio initialization and avoids common pitfalls like black screens after software reboots.

**Section sources**
- [tab5-ha-hmi.yaml:66-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L110)
- [tab5-ha-hmi.yaml:152-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L152-L162)
- [docs/troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)

## Dependency Analysis
The ESPHome configuration composes multiple packages to keep concerns separated:
- UI tokens, hardware, diagnostics sensors, home automation sensors, API logic, styles, globals, scripts, LVGL layout, IMU, Home Assistant controls, and alarm clock
- C++ modules are explicitly included for games, alarm engine, and custom logic
- User entity substitutions are loaded at the top and referenced throughout

```mermaid
graph LR
Entry["tab5-ha-hmi.yaml"] --> UI["tab5-ui-tokens.yaml"]
Entry --> HW["tab5-hardware.yaml"]
Entry --> DIAG["tab5-sensors-diagnostics.yaml"]
Entry --> DOMO["tab5-sensors-domotique.yaml"]
Entry --> API["tab5-api-logic.yaml"]
Entry --> STY["tab5-styles.yaml"]
Entry --> GLB["tab5-globals.yaml"]
Entry --> SCR["tab5-scripts.yaml"]
Entry --> LVG["tab5-lvgl.yaml"]
Entry --> IMU["tab5-imu.yaml"]
Entry --> HAC["tab5-ha-controls.yaml"]
Entry --> ALM["tab5-alarm.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- LVGL runs natively on the ESP32-P4 with a large PSRAM framebuffer for smooth 60 FPS rendering
- Data packing reduces network overhead by serializing complex payloads (e.g., forecasts) into delimited strings parsed on-device
- Push-only design keeps CPU usage near zero when nothing changes
- Backlight brightness is software-controlled and can be dimmed to reduce power draw
- Use a 5V/2A charger to prevent brownout resets during peak consumption

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common first-time setup issues and fixes:

- Black screen after software reboot
  - Cause: Display reset pin wired through an I2C GPIO expander needs settle time
  - Fix: A blocking delay was added before display reset in the boot sequence; do not remove it without re-testing

- Missing weather/planning/climate data while device is online
  - Cause: Push automations gated behind a shared boolean helper stuck off; guard automation disabled
  - Fix: Turn helper on, re-enable guard automation, trigger push once

- Touch seems dead but touchscreen detects presses
  - Cause: Home Assistant rejecting service calls due to integration options
  - Fix: Enable “Allow service calls” in the ESPHome integration options

- ESPHome API connections exhausted
  - Cause: Leftover esphome CLI processes holding connections
  - Fix: Close CLI sessions; kill orphaned processes

- Device reboots periodically when Home Assistant is unreachable
  - Cause: API reboot timeout too short; device reboots when no API client connected for that duration
  - Fix: Increase reboot timeout to avoid cycles during HA maintenance windows

- Black screen + device off network after OTA
  - Cause: Wi-Fi co-processor link failed to come up after software reboot; hot retry loop starves firmware
  - Fix: Full power cycle (power off and unplug USB-C for ~15 seconds); soft reboot is insufficient

- STT/TTS broken with duplicate entity warnings
  - Cause: Mirroring another Home Assistant instance caused ID collisions
  - Fix: Disable mirroring integration and restart Home Assistant

Verification checklist:
- Device appears in ESPHome Dashboard and shows online status
- Logs indicate successful boot and API connection
- If using Home Assistant, confirm automations send push updates and UI reflects changes
- For demo mode, ensure the script connects and cycles scenes without errors

**Section sources**
- [docs/troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [docs/troubleshooting.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L31)
- [docs/troubleshooting.md:43-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L50)
- [docs/troubleshooting.md:73-80](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L80)
- [docs/troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)
- [docs/troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)
- [docs/troubleshooting.md:33-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L33-L40)

## Conclusion
You now have the essentials to install, configure, and verify the Tab5 HMI. Start with a clean clone, copy and edit user_entities.yaml, create secrets.yaml, and flash via USB. Use demo mode to validate functionality without Home Assistant, then integrate automations for a complete experience. Refer to troubleshooting if you encounter common first-time issues, and rely on the push-only architecture to keep performance high and resource usage low.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Commands Reference
- Clone and navigate:
  - git clone the repository and cd into it
- Build and flash:
  - esphome run tab5-ha-hmi.yaml (CLI)
  - Or use ESPHome Dashboard to install
- Demo mode:
  - pip install -r tools/demo/requirements.txt
  - python tools/demo/demo_pusher.py --host <device-ip> --key <api_encryption_key>
  - python tools/demo/demo_pusher.py --dry-run

**Section sources**
- [docs/installation.md:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L23-L31)
- [docs/installation.md:105-130](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/installation.md#L105-L130)
- [docs/demo_mode.md:19-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/demo_mode.md#L19-L35)
- [tools/demo/demo_pusher.py:16-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L16-L23)