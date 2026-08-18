# Profiling and Diagnostics

<cite>
**Referenced Files in This Document**
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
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
This document provides comprehensive profiling and diagnostics guidance for the Tab5 system, focusing on the SYSTEM card’s diagnostic capabilities: loop time monitoring, CPU temperature tracking, memory profiling via built-in counters, and resource usage visualization. It also covers performance bottleneck identification through systematic testing and measurement, interpreting diagnostic output, establishing baselines, identifying optimization opportunities, integrating debugging tools, logging strategies, and remote diagnostics for production deployments.

## Project Structure
The Tab5 diagnostics are implemented across ESPHome YAML components that expose sensors and UI updates, a C++ helper layer that reads platform metrics and updates LVGL widgets, and Home Assistant health automations that alert on anomalies. The SYSTEM console is a modal overlay with four glass cards: Memory (SRAM/PSRAM, largest free block, flash), Network (SSID/IP/signal + HA connection status), System (uptime, CPU temperature, loop time, volume), and Management (screen refresh, automation reload, restart HA, reboot device).

```mermaid
graph TB
subgraph "ESPHome Device"
A["tab5-sensors-diagnostics.yaml<br/>Sensors: uptime, wifi_signal, internal_temperature, debug.free, debug.loop_time"]
B["console_sys.yaml<br/>UI: Memory / Network / System / Management cards"]
C["tab5_custom.cpp<br/>update_console_diagnostics_ui() and helpers"]
D["tab5-hardware.yaml<br/>logger, esp32_hosted, display, audio, ota, safe_mode"]
E["tab5-api-logic.yaml<br/>api.reboot_timeout, services"]
end
subgraph "Home Assistant"
F["tab5_health.yaml<br/>Automations: primary off, unexpected reboot, API offline"]
end
A --> C
C --> B
D --> A
E --> D
A --> F
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [tab5-hardware.yaml:37-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L99)
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Core Components
- Diagnostic sensors and intervals:
  - Uptime sensor updated every 60s; updates console label when visible.
  - WiFi RSSI sensor updated every 60s; updates console label when visible.
  - Internal core temperature sensor updated every 60s; updates console label when visible.
  - Debug free heap and loop time sensors exposed as entities for consumption.
  - Interval-based update every 2s refreshes memory bars, fragmentation, flash info, loop time, IP/SSID, and HA connection status.
- Console UI:
  - Glass cards render SRAM/PSRAM usage, largest free block, flash usage, network details, system metrics, and management actions.
- C++ metric aggregation:
  - Reads SRAM/PSRAM free/total and largest free block using platform APIs; formats values and colors; updates LVGL labels and progress bars.
- Home Assistant health automations:
  - Alerts if push gating boolean stays off, unexpected reboots detected via uptime drop, or ESPHome API disconnected for extended periods.

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Architecture Overview
The diagnostics pipeline combines ESPHome sensors, an interval-driven updater, and a C++ helper to render real-time metrics on the SYSTEM console. Home Assistant monitors key health indicators and raises alerts.

```mermaid
sequenceDiagram
participant S as "Sensors (YAML)"
participant I as "Interval (2s)"
participant H as "C++ Helper"
participant U as "LVGL UI"
participant HA as "Home Assistant Health"
S->>S : "uptime, wifi_signal, internal_temperature, debug.free, debug.loop_time"
I->>H : "Read metrics and format"
H->>U : "Update labels/bars (SRAM/PSRAM/frag/flash, loop time, temp, IP/SSID)"
S-->>HA : "Expose entities (uptime, ha_api_status)"
HA-->>HA : "Alert on primary off / unexpected reboot / API offline"
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Detailed Component Analysis

### SYSTEM Card: Loop Time Monitoring
- Exposed via debug loop_time sensor; refreshed by the 2s interval and displayed in the SYSTEM card.
- Interpretation:
  - Consistently high loop times indicate heavy processing or blocking operations in the main loop.
  - Spikes correlate with UI redraws, large payload parsing, or network activity.
- Baseline:
  - Record typical loop time under idle and active states (e.g., weather updates, games).
  - Track trends over days to detect gradual degradation.

```mermaid
flowchart TD
Start(["Loop Time Update"]) --> Read["Read debug.loop_time entity"]
Read --> HasState{"Has state?"}
HasState -- No --> Skip["Skip update"]
HasState -- Yes --> Format["Format value for label"]
Format --> Render["Update SYSTEM card label"]
Render --> End(["Done"])
Skip --> End
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:185-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L185-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [console_sys.yaml:149-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L149-L157)

**Section sources**
- [tab5-sensors-diagnostics.yaml:185-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L185-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [console_sys.yaml:149-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L149-L157)

### CPU Temperature Tracking
- Internal temperature sensor polled every 60s; updates SYSTEM card label when visible.
- Interpretation:
  - Sustained high temperatures may indicate thermal throttling or heavy workloads.
  - Correlate spikes with intensive tasks (games, voice assistant, OTA).
- Baseline:
  - Measure typical idle and load temperatures; set thresholds for alerts if needed.

```mermaid
flowchart TD
TStart(["Temp Sensor Tick"]) --> CheckVis{"Console visible?"}
CheckVis -- No --> TEnd(["No update"])
CheckVis -- Yes --> Update["Update SYSTEM card temp label"]
Update --> TEnd
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:169-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L169-L184)
- [console_sys.yaml:152-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L152-L154)

**Section sources**
- [tab5-sensors-diagnostics.yaml:169-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L169-L184)
- [console_sys.yaml:152-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L152-L154)

### Memory Profiling: Built-in Counters and Custom Metrics
- Free heap and PSRAM metrics:
  - debug.free exposes free heap; interval updates memory bars and labels.
  - C++ reads SRAM/PSRAM free/total and largest free block; formats and renders.
- Fragmentation insight:
  - Largest free block indicates fragmentation; low values suggest memory pressure.
- Flash usage:
  - Displayed alongside memory metrics to understand storage footprint.
- Baseline:
  - Record free SRAM/PSRAM at boot and under load; track fragmentation trends.
  - Identify allocations causing spikes or leaks.

```mermaid
classDiagram
class DiagnosticsUpdater {
+update_console_diagnostics_ui(...)
-read_sram_psram_metrics()
-format_and_render_labels()
}
class Sensors {
+sys_free_heap
+sys_loop_time
+sys_uptime
+sys_wifi_rssi
+sys_core_temp
}
class LVGLUI {
+lbl_sys_sram_val
+bar_sys_sram
+lbl_sys_psram_val
+bar_sys_psram
+lbl_sys_frag_val
+lbl_sys_flash_val
}
DiagnosticsUpdater --> Sensors : "reads entities"
DiagnosticsUpdater --> LVGLUI : "updates labels/bars"
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:176-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L176-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [console_sys.yaml:69-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L69-L111)

**Section sources**
- [tab5-sensors-diagnostics.yaml:176-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L176-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [console_sys.yaml:69-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L69-L111)

### Resource Usage Visualization
- Network:
  - SSID, IP address, and RSSI displayed in NETWORK card; HA connection status shown with color-coded text.
- System:
  - Uptime, CPU temperature, loop time, and volume controls in SYSTEM card.
- Management:
  - Screen refresh triggers re-push and automation reload; restart HA and reboot device with confirmation overlays.

```mermaid
flowchart TD
NStart(["Network/System Update"]) --> ReadNet["Read SSID/IP/RSSI"]
ReadNet --> ReadSys["Read Uptime/Temp/LoopTime"]
ReadSys --> UpdateUI["Update NETWORK/SYSTEM cards"]
UpdateUI --> Manage{"Management action?"}
Manage -- Refresh --> Push["Re-push screen data"]
Manage -- Reload --> ReloadAutos["Reload automations"]
Manage -- RestartHA --> ConfirmHA["Confirm restart HA"]
Manage -- Reboot --> ConfirmReboot["Confirm reboot device"]
ConfirmHA --> End(["Done"])
ConfirmReboot --> End
Push --> End
ReloadAutos --> End
```

**Diagram sources**
- [console_sys.yaml:112-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L112-L187)
- [tab5-sensors-diagnostics.yaml:119-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

**Section sources**
- [console_sys.yaml:112-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L112-L187)
- [tab5-sensors-diagnostics.yaml:119-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L119-L184)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

### Interpreting Diagnostic Output
- Loop time:
  - High sustained values point to bottlenecks; spikes during UI updates or network ops are expected.
- Temperature:
  - Elevated temps under load are normal; persistent highs warrant investigation into workload or cooling.
- Memory:
  - Declining free SRAM/PSRAM or shrinking largest free block suggests fragmentation or leaks.
- Network:
  - Low RSSI or frequent disconnects can cause delays; HA connection status helps isolate upstream issues.
- Uptime:
  - Drops indicate reboots; correlate with power events or firmware crashes.

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)

### Setting Up Performance Baselines
- Capture metrics under known conditions:
  - Idle: record loop time, temperature, free memory, RSSI.
  - Load: run games, voice assistant, OTA; record peaks and averages.
- Establish thresholds:
  - Define acceptable ranges for loop time and temperature.
  - Alert on memory drops below baseline or fragmentation increases.
- Monitor trends:
  - Use Home Assistant history graphs to track changes over time.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)

### Identifying Optimization Opportunities
- Reduce loop time:
  - Offload heavy tasks to background or chunk processing.
  - Minimize LVGL updates in tight loops.
- Improve memory efficiency:
  - Avoid large temporary buffers; reuse char arrays.
  - Monitor largest free block to detect fragmentation early.
- Network optimizations:
  - Batch payloads; reduce frequency of updates.
  - Handle reconnects gracefully to avoid repeated retries.

**Section sources**
- [tab5_custom.cpp:1744-1761](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1744-L1761)
- [tab5-sensors-diagnostics.yaml:266-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L310)

## Dependency Analysis
Diagnostics depend on ESPHome components (wifi, internal_temperature, debug), C++ helpers, and LVGL UI. Home Assistant health automations rely on exposed entities.

```mermaid
graph LR
W["WiFi Component"] --> SI["sys_wifi_rssi"]
IT["Internal Temp"] --> TI["sys_core_temp"]
DBG["Debug Component"] --> FH["sys_free_heap"]
DBG --> LT["sys_loop_time"]
SI --> UI["console_sys.yaml"]
TI --> UI
FH --> UI
LT --> UI
UI --> HA["Home Assistant Health"]
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Performance Considerations
- Logging level impacts boot and runtime overhead; INFO is balanced for production.
- Wi-Fi co-processor initialization requires careful timing to avoid black screens after reboots.
- API reboot timeout prevents zombie devices but must be tuned to avoid unnecessary reboots during HA outages.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Live logs:
  - Use ESPHome logs for boot sequence, API connections, and ESP_LOG lines.
  - Close sessions promptly to avoid exhausting API connections.
- On-screen console:
  - Access via the SYSTEM console button; view memory, network, system, and management cards.
  - Not a log viewer; use ESPHome logs for event payloads.
- Home Assistant logs:
  - Check automation triggers, template errors, and service call rejections.

**Section sources**
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)
- [debugging.md:42-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L42-L49)
- [troubleshooting.md:73-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L81)

## Conclusion
The Tab5 system provides robust diagnostics through ESPHome sensors, a C++ helper, and a user-friendly SYSTEM console. By monitoring loop time, CPU temperature, memory usage, and network status, operators can establish baselines, identify bottlenecks, and optimize performance. Home Assistant health automations add a safety net for production deployments. Integrating logging strategies and remote diagnostics ensures reliable operation and quick issue resolution.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Remote Diagnostics Capabilities
- API reboot timeout configured to balance between preventing zombie devices and avoiding unnecessary reboots during HA outages.
- Health automations alert on critical states like API disconnection and unexpected reboots.

**Section sources**
- [tab5-api-logic.yaml:11-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L37)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)