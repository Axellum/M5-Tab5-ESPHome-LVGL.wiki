# Debugging Techniques and Tools

<cite>
**Referenced Files in This Document**
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [AGENTS.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/AGENTS.md)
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
This document provides a comprehensive, practical guide to debugging the Tab5 system. It focuses on:
- The on-screen console overlay with MEMORY, NETWORK, SYSTEM, and MANAGEMENT cards
- The debug marker system using [AI-DEBUG] tags for non-intrusive tracing
- Log analysis techniques across ESPHome logs, Home Assistant logs, and device-specific patterns
- ESP32-P4 specific debugging tools, serial console access, and OTA debugging capabilities
- Practical examples for setting up debug markers, interpreting memory reports, and analyzing network issues
- Performance profiling techniques and common debugging workflows

## Project Structure
The debugging surface is composed of:
- An on-screen diagnostic overlay (LVGL UI) that displays live metrics and management actions
- A diagnostics sensor layer that periodically updates the overlay with memory, network, and system data
- Hardware configuration for logging, OTA, and ESP32-P4 specifics
- Documentation conventions for marking observation points in code

```mermaid
graph TB
subgraph "Device UI"
CONSOLE["Console Overlay<br/>MEMORY / NETWORK / SYSTEM / MANAGEMENT"]
end
subgraph "Diagnostics Layer"
SENSORS["Diagnostics Sensors<br/>WiFi / Uptime / Temp / Loop Time / Free Heap"]
INTERVALS["Intervals & Timers<br/>2s refresh loop"]
end
subgraph "Hardware & Runtime"
HW["ESP32-P4 Config<br/>Logger / PSRAM / OTA / Safe Mode"]
LOGS["Serial Logger<br/>USB_SERIAL_JTAG @ 115200"]
end
subgraph "Host"
HA["Home Assistant<br/>Logs & Services"]
SERIAL["Serial Console<br/>esphome logs / USB"]
end
CONSOLE --> INTERVALS
INTERVALS --> SENSORS
SENSORS --> HW
HW --> LOGS
LOGS --> SERIAL
CONSOLE --> HA
```

**Diagram sources**
- [console_sys.yaml:34-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L390)
- [tab5-sensors-diagnostics.yaml:135-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L309)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)
- [tab5-ha-hmi.yaml:164-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L164-L189)

**Section sources**
- [console_sys.yaml:34-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L390)
- [tab5-sensors-diagnostics.yaml:135-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L309)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)
- [tab5-ha-hmi.yaml:164-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L164-L189)

## Core Components
- On-screen console overlay: A modal LVGL screen with four glass cards showing live diagnostics and management controls.
- Diagnostics sensors: Periodic updates of WiFi status, IP/SSID, RSSI, uptime, CPU temperature, loop time, and heap usage.
- Logging and OTA: Serial logger via USB JTAG at 115200 baud; OTA with safe mode and post-update reboot.
- Debug markers: [AI-DEBUG] comments to mark useful observation points without changing runtime behavior.

Key responsibilities:
- UI: Render and update labels/bars for MEMORY, NETWORK, SYSTEM, and MANAGEMENT sections.
- Data: Poll or receive values from ESPHome sensors and push them to the UI.
- Control: Expose management actions (screen refresh, automation reload, HA restart, device reboot) with confirm overlays.

**Section sources**
- [console_sys.yaml:59-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L390)
- [tab5-sensors-diagnostics.yaml:135-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L309)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)

## Architecture Overview
The console overlay is updated by a 2-second interval that calls into C++ helpers to read heap stats, loop time, and WiFi info, then writes to LVGL widgets. Management actions call Home Assistant services through the ESPHome integration.

```mermaid
sequenceDiagram
participant UI as "Console Overlay (LVGL)"
participant INT as "Interval 2s"
participant DIAG as "Diagnostics Sensors"
participant CPP as "C++ Helpers"
participant HA as "Home Assistant"
UI->>INT : Open console layer
INT->>DIAG : Read WiFi/IP/SSID, RSSI, Uptime, Temp, Loop Time, Free Heap
DIAG-->>CPP : Values + flags
CPP->>UI : Update labels/bars (MEMORY/NETWORK/SYSTEM)
UI->>HA : Management actions (reload automations, restart HA, reboot)
HA-->>UI : Service results / state changes
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)

## Detailed Component Analysis

### On-Screen Console Overlay
- Access: Open via the console button on the main UI (not by swipe).
- Cards:
  - MEMORY: SRAM/PSRAM usage bars, largest free block, flash size.
  - NETWORK: SSID, IP address, signal strength, Home Assistant connection status.
  - SYSTEM: Uptime, CPU temperature, loop time, volume slider.
  - MANAGEMENT: Screen refresh (re-push), reload automations, restart Home Assistant, reboot device — destructive actions behind confirmation overlays.
- Behavior:
  - Non-scrollable modal to avoid accidental scrolling.
  - Destructive actions use dedicated overlays with cancel/confirm buttons.
  - Volume slider uses a single script entry point to keep UI and HA consistent.

```mermaid
flowchart TD
Start(["Open Console"]) --> Memory["MEMORY Card<br/>SRAM/PSRAM/Frag/Flash"]
Start --> Network["NETWORK Card<br/>SSID/IP/RSSI/HA Status"]
Start --> System["SYSTEM Card<br/>Uptime/Temperature/Loop/Volume"]
Start --> Manage["MANAGEMENT Card<br/>Refresh/Reload/Restart/Reboot"]
Manage --> Confirm{"Destructive Action?"}
Confirm --> |Yes| Overlay["Show Confirmation Overlay"]
Confirm --> |No| Execute["Execute Action"]
Overlay --> ConfirmAction{"Confirm?"}
ConfirmAction --> |Yes| Execute
ConfirmAction --> |No| Cancel["Cancel"]
```

**Diagram sources**
- [console_sys.yaml:59-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L390)

**Section sources**
- [console_sys.yaml:59-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L390)

### Diagnostics Data Pipeline
- Sources:
  - WiFi info (IP/SSID), WiFi signal (RSSI), internal temperature, uptime, debug free heap and loop time.
- Refresh:
  - Every 2 seconds, if the console layer is visible, update UI elements via C++ helpers.
- UI mapping:
  - Labels and bars are bound to IDs filled by the diagnostics layer.
  - Color coding indicates health (e.g., HA connection green/red).

```mermaid
flowchart TD
T0["Every 2s"] --> Check["Console Visible?"]
Check --> |No| End["Skip Update"]
Check --> |Yes| Read["Read Sensors<br/>WiFi/IP/SSID/RSSI/Uptime/Temp/Heap/Loop"]
Read --> Update["Update LVGL Widgets<br/>Labels/Bars/Colors"]
Update --> End
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L309)

### Debug Marker System ([AI-DEBUG])
- Purpose: Mark valuable observation points in code for future debugging sessions without altering runtime behavior.
- Usage: Add a comment tag [AI-DEBUG] near a log line, entity, or technique that proved useful during investigation.
- Benefits: Saves time for subsequent debugging passes (human or AI) by reusing known vantage points.

Practical guidance:
- Place markers near key transitions or decision points.
- Keep markers minimal and non-invasive.
- Remove or comment out temporary markers after confirming fixes.

**Section sources**
- [debugging.md:18-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L30)
- [AGENTS.md:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/AGENTS.md#L19-L26)

### Logging and Serial Console
- Logger configuration:
  - Level INFO by default; DEBUG level can be enabled when needed.
  - Baud rate 115200 over USB_SERIAL_JTAG.
- Live logs:
  - Use ESPHome logs to observe boot sequence, API connections, and any ESP_LOG* lines.
  - Close log sessions promptly to avoid holding an API connection open.
- Serial access:
  - Connect via USB to capture boot messages and runtime logs.
  - Be aware that opening/closing the serial port can reset the chip on this hardware.

**Section sources**
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)
- [troubleshooting.md:107-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L107-L110)

### OTA Debugging and Safe Mode
- OTA:
  - Platform configured with password protection and automatic reboot after successful update.
- Safe mode:
  - Configured to recover from repeated boot failures.
- Post-OTA behavior:
  - Device reboots automatically after OTA completion.
  - If issues occur, verify co-processor link and perform full power cycle if necessary.

**Section sources**
- [tab5-hardware.yaml:88-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L88-L99)
- [troubleshooting.md:189-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L189-L203)

### ESP32-P4 Specific Notes
- Board and framework:
  - ESP32-P4 EVBoard with ESP-IDF framework.
  - PSRAM enabled for large buffers and reduced SRAM pressure.
- Co-processor Wi-Fi:
  - Wi-Fi provided by ESP32-C6 over SDIO; ensure link comes up after software reboots.
- Display reset timing:
  - A blocking delay before display reset is required due to I2C GPIO expander settle time.

**Section sources**
- [tab5-hardware.yaml:9-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L36)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [troubleshooting.md:13-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L21)

## Dependency Analysis
The console overlay depends on:
- Diagnostics sensors for live data
- C++ helpers for formatting and updating LVGL widgets
- Home Assistant services for management actions
- Logger and serial for low-level diagnostics

```mermaid
graph LR
UI["Console Overlay"] --> DATA["Diagnostics Sensors"]
DATA --> HELPERS["C++ Helpers"]
UI --> HA["Home Assistant Services"]
HARDWARE["ESP32-P4 Config"] --> LOGGER["Serial Logger"]
LOGGER --> SERIAL["Serial Console"]
```

**Diagram sources**
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)

**Section sources**
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)

## Performance Considerations
- Monitor loop time: High loop times indicate UI or task bottlenecks.
- Watch memory usage: Track SRAM/PSRAM percentages and largest free block to detect fragmentation or leaks.
- Avoid excessive logging: Keep logger level at INFO unless investigating; DEBUG adds overhead.
- Minimize UI updates: The console only updates when visible to reduce unnecessary work.
- Audio buffer tuning: Speaker buffer duration affects audio smoothness; adjust only with understanding of trade-offs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Black screen after software reboot
- Symptom: After OTA or software reboot, display remains black while other subsystems appear healthy.
- Root cause: Display reset pin routed through I2C GPIO expander needs settle time; toggling too early has no effect.
- Fix: Ensure a blocking delay precedes display reset initialization.

**Section sources**
- [troubleshooting.md:13-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L21)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-ha-hmi.yaml:66-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L88)

### Wi-Fi co-processor not coming up after OTA
- Symptom: Device appears offline despite ping responses; logs show repeated failed Wi-Fi setup.
- Root cause: ESP32-C6 co-processor link not restored after software reboot; hot loop starves firmware including LVGL.
- Resolution: Perform a full power cycle (power off and unplug USB-C for ~15 seconds).

**Section sources**
- [troubleshooting.md:189-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L189-L203)

### Serial log session causing unexpected reboot
- Symptom: Unexpected reboot at the end of an esphome logs session.
- Cause: Opening/closing the USB serial port can reset the chip.
- Mitigation: Use device entities and Home Assistant logs once back online.

**Section sources**
- [troubleshooting.md:107-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L107-L110)

### Diagnosing silent automation failures
- Approach: Insert a debug marker directly into the real automation to observe execution with actual context.
- Technique: Use a low-cost side effect (e.g., input text update) at the suspected step, trigger the automation, and inspect the value.

**Section sources**
- [debugging.md:22-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L22-L30)

## Practical Examples

### Setting up debug markers
- Identify a critical path or decision point in your code or automation.
- Add a [AI-DEBUG] comment near a log line or observable state change.
- Trigger the scenario and capture logs or states to validate behavior.
- Remove or comment out temporary markers after confirming the fix.

**Section sources**
- [debugging.md:18-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L30)
- [AGENTS.md:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/AGENTS.md#L19-L26)

### Interpreting memory usage reports
- Open the console overlay and check the MEMORY card:
  - SRAM percentage and KB used; color indicates severity.
  - PSRAM percentage and MB used; helps assess offloading effectiveness.
  - Largest free block in KB; low values suggest fragmentation.
  - Flash size confirms available storage.
- Correlate spikes with UI interactions or heavy tasks.

**Section sources**
- [console_sys.yaml:59-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L111)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)

### Analyzing network connectivity issues
- Check the NETWORK card:
  - SSID and IP address confirm Wi-Fi association and DHCP.
  - Signal strength (RSSI) indicates link quality.
  - Home Assistant status shows API connectivity.
- Cross-check with ESPHome logs for Wi-Fi events and errors.
- If co-processor link is down, follow the full power cycle procedure.

**Section sources**
- [console_sys.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L112-L136)
- [tab5-sensors-diagnostics.yaml:119-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L167)
- [troubleshooting.md:189-203](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L189-L203)

### Using the serial console and OTA debugging
- Connect via USB and run ESPHome logs to capture boot and runtime messages.
- Enable DEBUG logger level temporarily for deeper insight.
- After OTA, allow auto-reboot; if issues persist, verify co-processor link and consider full power cycle.

**Section sources**
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)

### Performance profiling workflow
- Observe loop time on the SYSTEM card; high values indicate bottlenecks.
- Monitor memory usage trends under load; watch for fragmentation.
- Reduce logging verbosity to baseline (INFO) for normal operation.
- Validate UI responsiveness after changes; use the console overlay to quickly assess impact.

**Section sources**
- [console_sys.yaml:137-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L137-L187)
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)

## Conclusion
The Tab5 system provides a robust set of debugging tools:
- An on-screen console overlay for immediate visibility into memory, network, system health, and management actions.
- A structured debug marker convention to preserve insights across sessions.
- Comprehensive logging and OTA support tailored to the ESP32-P4 platform.
- Practical workflows for diagnosing common issues such as black screens, Wi-Fi co-processor problems, and silent automation failures.

Use these techniques together to efficiently locate, analyze, and resolve issues with minimal disruption to production environments.