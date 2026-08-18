# System Console and Diagnostics

<cite>
**Referenced Files in This Document**
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the on-device System Console overlay used for monitoring device health and managing Home Assistant operations from the tablet’s screen. It covers:
- What diagnostic information is shown (RAM/PSRAM usage, Wi-Fi signal, uptime, CPU temperature, loop time, volume).
- How Home Assistant management actions are exposed (screen re-push, automation reload, Home Assistant restart, tablet reboot) with safety confirmations.
- The sensor integration that feeds real-time metrics to the console.
- Configuration options for diagnostics data collection and log access methods.
- Troubleshooting workflows using the console and logs.

The console is not a log viewer; it provides at-a-glance system status and safe controls to recover or refresh the UI and services when needed.

## Project Structure
The console is implemented as an LVGL modal overlay composed of four glass cards:
- Memory (SRAM/PSRAM, largest free block, flash)
- Network (Wi-Fi SSID/IP, RSSI, Home Assistant connection state)
- System (uptime, CPU temperature, loop time, volume slider)
- Management (screen re-push, automation reload, restart HA, reboot device)

Data sources and updates are defined in the diagnostics sensors file, while the C++ layer formats values and updates LVGL widgets. Scripts centralize side effects like volume changes and debouncing.

```mermaid
graph TB
subgraph "Console Overlay"
A["Memory Card"]
B["Network Card"]
C["System Card"]
D["Management Card"]
end
subgraph "Diagnostics Sensors"
S1["Uptime Sensor"]
S2["WiFi Signal Sensor"]
S3["Internal Temp Sensor"]
S4["Debug Free Heap / Loop Time"]
S5["WiFi Info (SSID/IP)"]
S6["HA API Status"]
end
subgraph "C++ UI Layer"
U1["update_console_diagnostics_ui(...)"]
U2["update_console_uptime_label(...)"]
U3["update_console_rssi_label(...)"]
U4["update_console_temp_label(...)"]
end
subgraph "Scripts"
SC1["tab5_volume_apply"]
end
A --> U1
B --> U1
C --> U2
C --> U3
C --> U4
D --> SC1
S1 --> U2
S2 --> U3
S3 --> U4
S4 --> U1
S5 --> U1
S6 --> U1
```

**Diagram sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

**Section sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L1-L310)

## Core Components
- Console overlay layout and widgets: defines labels, bars, sliders, and buttons for memory, network, system, and management.
- Diagnostics sensors: ESPHome entities for uptime, Wi-Fi signal, internal temperature, debug heap/loop time, Wi-Fi info, and HA API status.
- C++ UI update functions: format and render metrics into LVGL widgets.
- Scripts: centralized volume control with debounce and UI sync across multiple UI elements.

Key responsibilities:
- Display live metrics only when the console is visible.
- Provide safe management actions with confirmation overlays.
- Keep UI consistent by routing volume changes through a single script.

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

## Architecture Overview
The console reads from ESPHome sensors and C++ runtime metrics, then renders them into LVGL widgets. A periodic interval updates the UI only when the console layer is visible. Management actions call Home Assistant services via the ESPHome integration.

```mermaid
sequenceDiagram
participant User as "User"
participant Console as "Console Overlay"
participant Interval as "2s Interval"
participant Sensors as "ESPHome Sensors"
participant Cpp as "C++ UI Functions"
participant HA as "Home Assistant Services"
User->>Console : Open console
Console->>Interval : Start periodic updates
Interval->>Sensors : Read uptime/RSSI/temp/heap/loop/WiFi/HA status
Sensors-->>Interval : Values
Interval->>Cpp : Update labels/bars
Cpp-->>Console : Rendered UI
User->>Console : Click "Recharge automations"
Console->>HA : automation.reload
User->>Console : Click "Redémarrer HA"
Console->>Console : Show confirmation overlay
User->>Console : Confirm
Console->>HA : homeassistant.restart
User->>Console : Click "Reboot tablette"
Console->>Console : Show confirmation overlay
User->>Console : Confirm
Console->>Console : Trigger device reboot
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [console_sys.yaml:200-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L389)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)

## Detailed Component Analysis

### Console Overlay: Layout and Controls
- Four glass cards organize diagnostics and management.
- Labels and bars show SRAM/PSRAM usage, largest free block, and flash size.
- Network card shows SSID, IP, RSSI, and HA connection state.
- System card shows uptime, CPU temperature, loop time, and a volume slider.
- Management card includes:
  - Screen re-push: toggles primary active flag and triggers push automation.
  - Automation reload: reloads automations.
  - Restart Home Assistant: confirmation overlay before calling service.
  - Reboot tablet: confirmation overlay before triggering device reboot.

Safety measures:
- Destructive actions require explicit confirmation overlays.
- Volume changes go through a single script to keep UI and device in sync.

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [console_sys.yaml:200-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L389)

### Diagnostics Sensors and Real-Time Updates
- Uptime, Wi-Fi signal, and internal temperature sensors publish values at set intervals.
- Debug sensors provide free heap and loop time.
- WiFi info provides SSID and IP.
- HA API status binary sensor indicates connectivity.
- A 2-second interval updates the console UI only when visible, refreshing memory, loop time, Wi-Fi details, and HA status.

```mermaid
flowchart TD
Start(["2s Interval"]) --> CheckVisible{"Console Visible?"}
CheckVisible --> |No| End(["Skip Update"])
CheckVisible --> |Yes| ReadSensors["Read uptime/RSSI/temp/heap/loop/WiFi/HA"]
ReadSensors --> UpdateUI["Call C++ update functions"]
UpdateUI --> Render["LVGL labels/bars updated"]
Render --> End
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)

### C++ UI Functions and Data Formatting
- Formats uptime into human-readable strings.
- Formats RSSI in dBm.
- Formats CPU temperature with units.
- Computes SRAM/PSRAM usage percentages and colors progress bars based on thresholds.
- Displays largest free block and flash size.
- Updates loop time, Wi-Fi IP, and SSID labels.

Complexity considerations:
- Minimal allocations in hot paths; uses fixed-size buffers for formatting.
- Conditional checks prevent unnecessary updates when console is hidden.

**Section sources**
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)

### Volume Control Integration
- Slider in the console calls a centralized script to apply volume.
- Script debounces repeated volume_set calls and synchronizes UI elements (console slider, assistant popup slider, percentage label, mute icons).
- Prevents I2S saturation by throttling media_player.volume_set until the user stops dragging.

```mermaid
sequenceDiagram
participant User as "User"
participant Slider as "Volume Slider"
participant Script as "tab5_volume_apply"
participant Debounce as "Debounce Delay"
participant Player as "media_player"
participant UI as "LVGL Widgets"
User->>Slider : Drag to new value
Slider->>Script : Execute with normalized volume
Script->>UI : Sync sliders and % label
Script->>Debounce : Start 150ms delay
Debounce-->>Player : Apply volume_set once
Note over Script,Player : Avoid spamming I2S during drag
```

**Diagram sources**
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5_custom.cpp:1928-1955](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1928-L1955)

**Section sources**
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5_custom.cpp:1928-1955](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1928-L1955)

### Home Assistant Management Actions
- Screen re-push: turns on primary active flag and triggers push automation to refresh the display.
- Automation reload: reloads automations after YAML edits.
- Restart Home Assistant: confirmation overlay warns about ~1 minute downtime; confirms to call restart service.
- Reboot tablet: confirmation overlay warns about immediate screen reboot; confirms to trigger device reboot.

Safety design:
- Confirmation overlays replace older double-tap mechanisms to ensure a single source of truth for destructive actions.
- Error styling highlights risky actions.

**Section sources**
- [console_sys.yaml:200-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L389)

## Dependency Analysis
- The console overlay depends on LVGL widget IDs defined in its YAML.
- The diagnostics sensors depend on ESPHome components (wifi, sensor, text_sensor, binary_sensor, time, interval).
- C++ functions depend on LVGL APIs and platform-specific heap queries.
- Scripts depend on ESPHome scripting and Home Assistant service integration.

```mermaid
graph LR
YAML_UI["console_sys.yaml"] --> LVGL["LVGL Widgets"]
YAML_SENSORS["tab5-sensors-diagnostics.yaml"] --> ESPHOME["ESPHome Runtime"]
ESPHOME --> CPP["tab5_custom.cpp"]
CPP --> LVGL
YAML_SCRIPTS["tab5-scripts.yaml"] --> HA_SERVICES["Home Assistant Services"]
YAML_UI --> YAML_SCRIPTS
```

**Diagram sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5_custom.cpp:1907-2025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1907-L2025)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)

## Performance Considerations
- UI updates are gated by console visibility to avoid unnecessary LVGL calls.
- Periodic updates run every 2 seconds; sensor intervals are longer (e.g., 60s) for less frequent metrics.
- Volume changes are debounced to prevent flooding I2S and HA.
- C++ formatting uses fixed buffers to minimize allocations in hot paths.
- Color-coded progress bars help quickly identify high usage without extra processing.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Use the console and logs together to diagnose issues:
- Open the console to check RAM/PSRAM usage, Wi-Fi signal, uptime, CPU temperature, loop time, and HA connection state.
- Use “Recharge automations” if automations were edited and need reloading.
- Use “MAJ Écran” to re-arm the primary active flag and force a full push if the screen appears frozen.
- Use “Redémarrer HA” or “Reboot tablette” with confirmation overlays when necessary.
- For detailed logs, use ESPHome logs; close sessions afterward to avoid exhausting API connections.
- If the device reboots unexpectedly due to long HA outages, review API reboot timeout settings.

Common pitfalls:
- Leaving `esphome logs` open consumes API connections.
- Some symptoms (like missing weather/planning) may be caused by shared guard flags or template validation errors upstream in Home Assistant.
- After OTA, a full power cycle may be required if the Wi-Fi co-processor fails to come up.

**Section sources**
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)
- [debugging.md:42-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L42-L49)
- [troubleshooting.md:73-80](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L80)
- [troubleshooting.md:83-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L83-L90)
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

## Conclusion
The System Console provides a focused, safe interface for monitoring device health and performing essential Home Assistant management tasks. It integrates real-time diagnostics from ESPHome sensors and C++ runtime metrics, presents them clearly, and protects users from accidental changes through confirmation overlays. Combined with log access and documented troubleshooting workflows, it serves as a practical tool for debugging and maintaining device stability during normal operation.

[No sources needed since this section summarizes without analyzing specific files]