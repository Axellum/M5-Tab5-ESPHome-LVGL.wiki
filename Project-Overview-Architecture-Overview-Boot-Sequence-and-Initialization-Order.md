# Boot Sequence and Initialization Order

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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

## Introduction
This document explains the Tab5 boot sequence and initialization order, focusing on how the system ensures a reliable startup of all components: hardware abstraction (display/touch/audio), Wi-Fi co-processor bring-up, Home Assistant API connection, LVGL graphics engine setup, sensor discovery (IMU), and background coordination via the main loop. It also details the custom initialization code in tab5_custom.cpp that guards LVGL updates, parses bulk data, and supports UI animations, and it documents timing considerations for power-on sequences and partial failure handling during boot.

## Project Structure
The ESPHome configuration is split into packages included by a single entry point. The root file defines substitutions, includes, the critical on_boot sequence, and package imports. Hardware, sensors, styles, LVGL layout, scripts, IMU, and alarm logic are each isolated in their own YAML package to keep responsibilities clear and testable.

```mermaid
graph TB
A["Entry: tab5-ha-hmi.yaml"] --> B["Hardware: tab5-hardware.yaml"]
A --> C["LVGL Layout: tab5-lvgl.yaml"]
A --> D["Globals: tab5-globals.yaml"]
A --> E["Sensors & Diagnostics"]
A --> F["API Logic & Scripts"]
A --> G["IMU: tab5-imu.yaml"]
A --> H["Alarm & Voice"]
A --> I["Custom C++: tab5_custom.*"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

**Section sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Core Components
- Entry point and boot orchestration: tab5-ha-hmi.yaml
- Hardware abstraction and peripherals: tab5-hardware.yaml
- LVGL UI layout and gesture routing: tab5-lvgl.yaml
- Shared state and flags: tab5-globals.yaml
- IMU sensor and adaptive polling: tab5-imu.yaml
- Custom C++ layer for LVGL helpers, parsing, and UI logic: tab5_custom.cpp/.h

Key responsibilities:
- Ensure display reset line stabilizes before use (critical for avoiding black screen after software reboot).
- Resume LVGL and turn on backlight safely.
- Wait for Home Assistant API connection with timeout; emit connected event or log failure.
- Initialize LVGL widget references and weather slots once per boot.
- Start wake-word detection if enabled.
- Pre-fetch calendar data in background.
- Provide null-guarded LVGL update functions so early pushes do not crash the UI.

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-globals.yaml:59-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L74)
- [tab5-imu.yaml:17-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L31)
- [tab5_custom.cpp:14-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L32)

## Architecture Overview
The boot flow is designed to avoid race conditions between hardware init, network availability, and UI rendering. The most critical path is:

1. Power-on and IDF framework start
2. GPIO expander stabilization delay (blocking)
3. LVGL resume and backlight on
4. Media player volume set and amplifier enable (to avoid pop noise)
5. Wait for Home Assistant API connection (timeout 30s)
6. Fire HA event and mark boot_complete
7. Initialize LVGL widget pointers and weather slot arrays
8. Start wake-word detection if enabled
9. Pre-fetch calendar data after short delay

```mermaid
sequenceDiagram
participant FW as "ESPHome FW"
participant HW as "Hardware (Display/Touch/Audio)"
participant NET as "Wi-Fi Co-Proc (ESP32-C6)"
participant HA as "Home Assistant API"
participant LV as "LVGL Engine"
participant UI as "UI Widgets"
FW->>HW : Apply blocking delay for GPIO expander settle
FW->>LV : lvgl.resume
FW->>HW : Turn on backlight
FW->>FW : Set media_player volume
FW->>HW : Enable speaker amp
FW->>NET : Bring up Wi-Fi link (via esp32_hosted)
FW->>HA : Connect native API (wait up to 30s)
alt Connected
FW->>HA : Publish esphome.tab5_connected
FW->>FW : Set boot_complete = true
else Not connected
FW->>FW : Log HA unreachable at boot
end
FW->>UI : Initialize LVGL widget refs and weather slots
FW->>FW : Start micro_wake_word if enabled
FW->>FW : Delay then pre-fetch calendar
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L168)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

## Detailed Component Analysis

### Boot Orchestration in tab5-ha-hmi.yaml
- Priority-ordered on_boot steps ensure the GPIO expander has time to stabilize before display reset is asserted.
- LVGL is resumed explicitly because restore_mode on backlight does not trigger transitions reliably on boot.
- Backlight is turned on, media player volume set, and amplifier enabled in a strict order to prevent audio pops.
- The system waits for HA API connectivity with a 30-second timeout; if unavailable, it logs and continues with local UI.
- After connection, it emits an event to HA and sets boot_complete to gate UI updates until safe.
- LVGL widget references and forecast slot arrays are initialized once at boot to avoid repeated allocations.
- Wake-word detection starts only if enabled; otherwise it remains stopped.
- Calendar pre-fetch runs after a short delay to avoid contention with initial UI setup.

Why this order matters:
- Display reset must occur after the GPIO expander settles; otherwise the display may remain off after software reboots.
- LVGL must be resumed before any UI updates; otherwise labels and widgets cannot be painted.
- HA API must be available before pushing data; otherwise UI updates could receive NaN or stale values.
- Widget pointer initialization must happen after LVGL layout exists; otherwise pointers would be invalid.

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L168)
- [architecture.md:19-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L19-L41)

### Hardware Abstraction and Timing (tab5-hardware.yaml)
- Display driver uses MIPI-DSI with model M5STACK-TAB5-ST7123; update_interval is never to let LVGL drive redraws from the application loop.
- Touch controller st7123 uses official platform; polling stops automatically when interrupts are attached.
- Backlight LEDC output is controlled via a monochromatic light component; turning on/off triggers LVGL pause/resume.
- Audio chain: ES7210 ADC microphone, ES8388 DAC speaker, i2s_audio bus; buffer_duration tuned to reduce TTS artifacts over WiFi streaming.
- esp32_hosted configures the ESP32-C6 Wi-Fi co-processor over SDIO; PSRAM usage for buffers avoids internal SRAM pressure.

Timing considerations:
- The documented black-screen-after-software-reboot issue was resolved by adding a blocking delay before display reset; removing it risks repeat failures.
- Safe mode is configured to detect repeated crashes and recover gracefully.

**Section sources**
- [tab5-hardware.yaml:9-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L36)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-hardware.yaml:116-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L168)
- [tab5-hardware.yaml:170-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L170-L221)
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)

### LVGL Graphics Engine Setup (tab5-lvgl.yaml)
- The dashboard is a single page (page_main) with gesture handling delegated to C++.
- Swipe gestures route to handle_swipe_gesture() which updates forecast pages and central panel visibility.
- All UI logic is kept out of YAML lambdas; LVGL calls are centralized in C++ helpers to avoid duplication and ensure safety.

Initialization notes:
- LVGL resume is triggered by backlight turn_on; explicit resume is also called in on_boot for robustness.
- Gesture callbacks reference global widget arrays (g_day_slots, g_hour_slots) initialized at boot.

**Section sources**
- [tab5-lvgl.yaml:10-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L36)
- [tab5-ha-hmi.yaml:121-151](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L121-L151)

### Sensor Discovery and IMU (tab5-imu.yaml)
- BMI270 IMU is configured on the shared I2C bus; accelerometer axes are internal to avoid flooding HA.
- Adaptive polling switches between 10 Hz at rest and 30 Hz when tilt-controlled games are open; poller is restarted to apply interval changes.
- Tap-to-wake uses acceleration magnitude threshold with debounce; wakes backlight when enabled.

Boot relevance:
- IMU discovery happens during hardware init; no special boot delay is required beyond I2C bus setup.
- Polling rate adjustments are runtime decisions based on game state; they do not block boot.

**Section sources**
- [tab5-imu.yaml:17-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L31)
- [tab5-imu.yaml:32-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L87)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

### Custom Initialization Code in tab5_custom.cpp
- Provides null-guarded LVGL update functions so early pushes do not crash the UI.
- Parses bulk payloads for daily and hourly forecasts using strtok_r to avoid heap fragmentation.
- Updates weather icons, temperatures, humidity colors, and central panel visibility.
- Implements animations for panels, alerts, swipe transitions, and icon roll-in effects.
- Normalizes UTF-8 text from HA to fix mojibake and ensure correct display.

Why these matter during boot:
- Early HA pushes can arrive before LVGL is fully ready; null checks prevent crashes.
- Bulk parsing reduces network overhead and ensures atomic UI updates without intermediate redraws.
- Animation constants are centralized to control performance and perceived responsiveness.

Note on IMU calibration and NVS storage:
- IMU calibration is exposed via game APIs (e.g., Marble::calibrate()) and used within game contexts rather than during general boot.
- NVS persistence is handled per-game save/load routines; boot does not perform IMU calibration or NVS restoration as part of the core HMI startup.

**Section sources**
- [tab5_custom.cpp:14-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L14-L32)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.h:97-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L127)
- [tab5_custom.h:213-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L213-L233)

### Main Loop Coordination and Background Tasks
- The dashboard uses LVGL’s event-driven model; the application loop drives redraws and handles gestures.
- Background tasks include:
  - Sensor polling (IMU) with adaptive intervals.
  - Network reconnection attempts (handled by ESPHome/Wi-Fi components).
  - UI updates via push services from HA; updates are gated by boot_complete and api.connected().
  - Central panel rotator cycling through planning/rain/alerts/info panels.
  - Calendar pre-fetch after boot to improve popup responsiveness.

How partial failures are handled:
- If HA API is not connected at boot, the device still renders last known state and local features (clock, arcade, diagnostics).
- Push handlers validate inputs and skip updates if LVGL is not ready or data is invalid.
- Safe mode detects repeated crashes and recovers; OTA end triggers restart after delay.

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-globals.yaml:59-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L74)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)

## Dependency Analysis
The boot sequence enforces a strict dependency order:

```mermaid
graph LR
A["GPIO Expander Stabilization"] --> B["Display Reset & LVGL Resume"]
B --> C["Backlight On"]
C --> D["Media Player Volume Set"]
D --> E["Amplifier Enable"]
E --> F["Wi-Fi Co-Proc Bring-Up"]
F --> G["Home Assistant API Connect"]
G --> H["Set boot_complete"]
H --> I["Initialize LVGL Widget Pointers"]
I --> J["Start Wake Word (if enabled)"]
J --> K["Pre-Fetch Calendar"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L168)

Coupling and cohesion:
- Hardware abstraction is encapsulated in tab5-hardware.yaml; UI logic is separated into tab5-lvgl.yaml and tab5_custom.*.
- Globals centralize shared state to avoid scattered static variables and ensure consistent behavior across packages.
- IMU polling is decoupled from UI; it adapts to game state without blocking boot.

Potential circular dependencies:
- None observed; packages are layered and include order is managed by the entry point.

External dependencies:
- Home Assistant API for data push and voice pipeline.
- ESP32-C6 co-processor for Wi-Fi; SDIO link must be stable to avoid hot retry loops that starve firmware.

**Section sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)
- [tab5-globals.yaml:59-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L59-L74)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)

## Performance Considerations
- Use of bulk payloads reduces network overhead and ensures atomic UI updates.
- LVGL styles are declared globally to minimize allocations; inline styles would allocate per widget.
- IMU polling adapts to activity to balance responsiveness and power consumption.
- Audio buffer duration is tuned to mitigate TTS stuttering over WiFi streaming.
- Blocking delays are minimized but necessary for hardware stability (e.g., GPIO expander settle).

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common boot issues and techniques:
- Black screen after software reboot: caused by display reset via GPIO expander needing settle time; fix is the blocking delay in on_boot priority 700.
- Device reboots periodically when HA is unreachable: due to api reboot_timeout; raised to 60min to avoid cycles during long outages.
- Wi-Fi co-processor not coming up after OTA: requires full power cycle; soft reboot does not reset the C6.
- Debugging resources: live ESPHome logs, on-screen console overlay, and HA logs for upstream issues.

Recommended debugging steps:
- Check ESPHome logs for boot sequence events and API connection status.
- Use the on-screen console to verify memory, network, and system metrics.
- Validate that boot_complete is set and LVGL widget pointers are initialized.
- Confirm IMU polling rates and tap-to-wake behavior if touch seems unresponsive.

**Section sources**
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)
- [troubleshooting.md:83-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L109)
- [debugging.md:9-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L17)
- [debugging.md:42-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L42-L49)

## Conclusion
The Tab5 boot sequence is carefully ordered to ensure hardware stability, network readiness, and safe UI initialization. Critical phases include GPIO expander stabilization, LVGL resume, backlight activation, HA API connection, and widget pointer initialization. The custom C++ layer provides robust LVGL helpers and efficient payload parsing to support responsive UI updates. Background tasks like IMU polling and calendar pre-fetch operate independently without blocking boot. Partial failures are handled gracefully, allowing the device to remain useful even when HA is unavailable. For persistent issues, consult the troubleshooting guide and leverage logging and the on-screen console for diagnosis.

[No sources needed since this section summarizes without analyzing specific files]