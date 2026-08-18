# Sensor and Diagnostics System

<cite>
**Referenced Files in This Document**
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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

## Introduction
This document explains the sensor and diagnostics system for the Tab5 device, focusing on:
- System monitoring sensors (WiFi, core temperature, uptime, memory, loop time)
- Resource utilization tracking (SRAM/PSRAM usage, fragmentation, flash info)
- Network connectivity monitoring (WiFi SSID/IP/RSSI, Home Assistant API status)
- Diagnostic reporting mechanisms (system console UI, periodic refresh)
- Sensor aggregation logic and threshold-based alerting (via Home Assistant health package)
- Integration with Home Assistant diagnostic tools and services
- Performance metrics collection and memory usage monitoring
- Troubleshooting utilities available through the system console

The system is implemented primarily in ESPHome YAML with C++ helpers for LVGL updates, and Home Assistant packages for health monitoring and alerts.

## Project Structure
The diagnostics system spans three layers:
- Device-side sensors and UI: ESPHome configuration defines sensors, switches, intervals, and triggers that update the system console UI via C++ helpers.
- Console UI: A modal “System Console” displays memory, network, system stats, and management actions.
- Home Assistant health and alerts: Packages monitor device health and push notifications when anomalies are detected.

```mermaid
graph TB
subgraph "ESPHome Device"
S["Sensors<br/>Uptime / WiFi Signal / Core Temp / Free Heap / Loop Time"]
I["Intervals & Triggers<br/>Periodic refresh / HA status change"]
U["Console UI<br/>Memory / Network / System / Management"]
H["C++ Helpers<br/>update_console_* functions"]
end
subgraph "Home Assistant"
A["Health Package<br/>Automations for primary off / reboot / API down"]
N["Notifications<br/>Persistent + notify"]
end
S --> I
I --> H
H --> U
U --> |Management actions| A
A --> |Alerts| N
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [console_sys.yaml:34-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L309)
- [console_sys.yaml:34-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Core Components
- Sensors and triggers:
  - Uptime, WiFi signal, internal temperature, debug free heap and loop time
  - WiFi info (SSID/IP), binary status of HA API
  - Interval-based checks to colorize WiFi icon and refresh console UI
- Console UI:
  - Four glass cards: Memory, Network, System, Management
  - Labels and bars updated by C++ helpers from sensor values
- Health package:
  - Automations detecting primary instance inactive, unexpected reboots, and ESPHome API offline
  - Notifications via persistent notifications and notify service
- C++ helpers:
  - Update labels/bars for uptime, RSSI, temperature, SRAM/PSRAM, fragmentation, loop time, IP/SSID, and HA connection state

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_custom.h:375-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L375-L407)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

## Architecture Overview
The diagnostics pipeline combines device-side telemetry with Home Assistant health automations:

```mermaid
sequenceDiagram
participant Dev as "ESPHome Device"
participant UI as "Console UI"
participant HA as "Home Assistant"
participant Notif as "Notifications"
Dev->>Dev : Sensors poll (uptime, wifi_signal, internal_temperature, debug free/loop)
Dev->>UI : Interval refresh calls update_console_diagnostics_ui()
UI-->>UI : Update labels/bars (SRAM/PSRAM, frag, flash, loop time, IP/SSID)
Dev->>HA : Binary sensor HA API status changes
HA->>HA : Health automation detects issues (primary off, reboot, API down)
HA->>Notif : Create persistent notification + notify message
UI->>HA : Management actions (restart HA, reload automations, sync screen)
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Detailed Component Analysis

### Device-Side Sensors and Aggregation
- Uptime sensor: Updates a formatted label showing days/hours/minutes; only refreshed when the console layer is visible.
- WiFi signal sensor: Formats dBm value into a label; same visibility guard.
- Internal temperature sensor: Displays CPU temperature with degree symbol formatting.
- Debug sensors: Free heap and loop time provide runtime performance indicators.
- WiFi info: Exposes current SSID and IP address for display in the console.
- HA API status: Binary sensor reflects native API connectivity; used to colorize icons and set console text (“Connecte”/“Hors ligne”).

Aggregation and UI updates:
- An interval runs every 2 seconds to call a C++ helper that updates multiple widgets at once (SRAM/PSRAM bars, fragmentation, flash, loop time, IP/SSID).
- Another interval toggles WiFi icon color based on connection state.
- On HA API status change, a lambda updates an icon’s color and pre-fetches calendar data after reconnect.

```mermaid
flowchart TD
Start(["Interval tick"]) --> CheckConsole{"Console visible?"}
CheckConsole --> |No| End(["Skip UI updates"])
CheckConsole --> |Yes| ReadSensors["Read sensors:<br/>free heap, loop time, wifi IP/SSID"]
ReadSensors --> UpdateUI["Call update_console_diagnostics_ui()"]
UpdateUI --> RefreshBars["Update SRAM/PSRAM bars and labels"]
RefreshBars --> RefreshLoop["Update loop time label if available"]
RefreshLoop --> RefreshNet["Update IP/SSID labels"]
RefreshNet --> End
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.h:401-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L401-L407)
- [tab5_custom.cpp:1957-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1957-L1967)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.h:375-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L375-L407)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

### Console UI: System Console
The system console is a modal overlay with four cards:
- Memory: SRAM and PSRAM usage bars, largest free block, flash info
- Network: Wi-Fi SSID, IP address, signal strength, Home Assistant connection state
- System: Uptime, CPU temperature, loop time, volume control
- Management: Sync screen, reload automations, restart Home Assistant, reboot tablet

Data binding:
- Labels and bars are populated by the 2-second interval calling the C++ helper.
- The HA connection label is updated both by the interval and by the HA API status change handler.

```mermaid
classDiagram
class ConsoleLayer {
+hidden : bool
+widgets : list
}
class MemoryCard {
+lbl_sram_val
+bar_sram
+lbl_psram_val
+bar_psram
+lbl_frag_val
+lbl_flash_val
}
class NetworkCard {
+lbl_ssid_val
+lbl_ip_val
+lbl_rssi_val
+lbl_ha_val
}
class SystemCard {
+lbl_uptime_val
+lbl_temp_val
+lbl_loop_val
+slider_volume
}
class ManagementCard {
+btn_sync_screen
+btn_reload_autos
+btn_restart_ha
+btn_reboot_sys
}
ConsoleLayer --> MemoryCard : "contains"
ConsoleLayer --> NetworkCard : "contains"
ConsoleLayer --> SystemCard : "contains"
ConsoleLayer --> ManagementCard : "contains"
```

**Diagram sources**
- [console_sys.yaml:34-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L390)

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [console_sys.yaml:188-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L188-L390)

### Home Assistant Health Monitoring and Threshold-Based Alerting
The health package defines three key automations:
- Primary instance inactive: Alerts if the boolean enabling pushes to the screen remains OFF for more than 5 minutes.
- Unexpected reboot: Detects when the device’s uptime drops or returns unavailable with low uptime, indicating a reboot.
- ESPHome API disconnected: Alerts if the device’s HA API status is off/unavailable for more than 2 minutes.

Each automation creates a persistent notification and sends a notify message, ensuring operators are informed even if one channel fails.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Auto as "Health Automations"
participant PNotify as "Persistent Notification"
participant Notify as "notify.notify"
HA->>Auto : Trigger on state changes (input_boolean, sensor uptime, binary_sensor ha_api_status)
Auto->>PNotify : Create persistent notification with title/message
Auto->>Notify : Send notify message with details
Note over Auto,PNotify : continue_on_error ensures other channels still run
```

**Diagram sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

### Alert Dismissal and Info Panel
The alerts package provides:
- Scripts to mark alerts as dismissed and to clear the entire info panel (weather + HA summary)
- A template sensor counting unavailable entities, computed periodically to avoid heavy scans during each push
- Automation handling dismiss events from the firmware to remove alerts from the pushed queue

This mechanism supports user-driven dismissal and background cleanup of stale IDs.

**Section sources**
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_alerts.yaml:87-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L87-L119)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

### C++ Helpers for Diagnostics UI
The C++ layer centralizes LVGL updates:
- Formatting uptime into human-readable strings
- Formatting RSSI and temperature labels
- Updating memory bars and labels (SRAM/PSRAM, fragmentation, flash)
- Updating loop time, IP/SSID labels, and HA connection state

These helpers ensure consistent rendering and avoid direct LVGL calls scattered across YAML lambdas.

**Section sources**
- [tab5_custom.h:375-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L375-L407)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

## Dependency Analysis
Key dependencies and relationships:
- tab5-sensors-diagnostics.yaml depends on:
  - ESPHome components (wifi, switch, binary_sensor, text_sensor, sensor, time, interval)
  - C++ helpers declared in tab5_custom.h and implemented in tab5_custom.cpp
  - Console UI widget IDs defined in console_sys.yaml
- console_sys.yaml depends on:
  - Widget IDs referenced by the diagnostics interval
  - Home Assistant services for management actions
- Home Assistant packages depend on:
  - Device entity IDs exposed by ESPHome (uptime, HA API status)
  - Notify services and persistent notifications

```mermaid
graph LR
Diag["tab5-sensors-diagnostics.yaml"] --> Helper["tab5_custom.h/.cpp"]
Diag --> Console["console_sys.yaml"]
Console --> HAService["Home Assistant Services"]
Health["tab5_health.yaml"] --> Entities["Device Entities (ESPHome)"]
Health --> Notify["Notifications"]
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_custom.h:375-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L375-L407)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Performance Considerations
- Visibility guards: UI updates are skipped unless the console layer is visible, reducing unnecessary LVGL operations.
- Periodic refresh: A 2-second interval batches multiple UI updates to minimize redraw overhead.
- Debounced interactions: Volume and brightness controls debounce to avoid flooding Home Assistant with repeated commands.
- Template sensor optimization: Unavailable count is computed on a schedule rather than on every push to reduce state machine scans.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Screen freeze due to primary instance inactive:
  - Use the “Sync Screen” button in the console to turn on the primary active flag and trigger a full push.
  - Check the health automation alert for “primary instance inactive.”
- Unexpected reboots:
  - Monitor the “unexpected reboot” alert triggered by uptime dropping.
  - Verify power supply and ESPHome logs.
- ESPHome API disconnected:
  - The health automation will alert if the device is offline for more than 2 minutes.
  - Check Wi-Fi connectivity and device power.
- Using the console:
  - Restart Home Assistant or reboot the tablet using the management buttons, which require confirmation overlays.
  - Reload automations after editing YAML on the server side.

**Section sources**
- [console_sys.yaml:200-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L390)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Conclusion
The Tab5 diagnostics system integrates device-side sensors, a structured console UI, and Home Assistant health automations to provide comprehensive monitoring and alerting. It tracks resource utilization, network connectivity, and system performance while offering practical troubleshooting tools through the system console. The design emphasizes efficiency (visibility guards, debouncing, scheduled computations) and reliability (health automations with robust notifications).

[No sources needed since this section summarizes without analyzing specific files]