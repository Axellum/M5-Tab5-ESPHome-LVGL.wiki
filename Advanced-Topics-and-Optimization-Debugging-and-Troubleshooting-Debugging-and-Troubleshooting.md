# Debugging and Troubleshooting

<cite>
**Referenced Files in This Document**
- [debugging.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document provides a systematic approach to diagnosing issues in the Tab5 system, with a focus on:
- Using the on-screen console overlay (MEMORY, NETWORK, SYSTEM, MANAGEMENT cards) for live diagnostics without a laptop
- Interpreting ESPHome logs and Home Assistant logs to pinpoint failures
- Applying the debug marker technique using [AI-DEBUG] tags to trace execution flow non-invasively
- Resolving common scenarios such as API connection problems, automation failures, network connectivity issues, and hardware initialization errors

The goal is to equip both human and AI agents with repeatable procedures that minimize guesswork and reduce debugging cycles.

## Project Structure
The debugging surface spans three layers:
- On-device UI: The System Console overlay exposes four glass cards with real-time metrics and management actions
- Device telemetry: ESPHome sensors and intervals feed data into the console via C++ helpers
- Host-side context: Home Assistant automations and services drive device updates; their logs are essential when the issue originates upstream

```mermaid
graph TB
A["User"] --> B["Console Overlay<br/>MEMORY / NETWORK / SYSTEM / MANAGEMENT"]
B --> C["ESPHome Sensors & Intervals<br/>WiFi, RSSI, Uptime, Temp, RAM"]
C --> D["C++ Console Helpers<br/>update_console_* functions"]
D --> E["LVGL Labels/Bars<br/>lbl_sys_*, bar_sys_*"]
F["Home Assistant"] -- "api: services" --> G["Device Services<br/>tab5_maj_*"]
F -- "Logs" --> H["HA Logs"]
I["ESPHome CLI"] -- "esphome logs" --> J["Live Device Logs"]
```

**Diagram sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)
- [README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)

**Section sources**
- [architecture.md:128-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L128-L153)
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L1-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)
- [README.md:71-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L71-L89)

## Core Components
- On-screen console overlay: Four diagnostic cards plus management controls
  - MEMORY: SRAM/PSRAM usage, largest free block, flash info
  - NETWORK: SSID, IP, signal strength, HA connection status
  - SYSTEM: uptime, CPU temperature, loop time, volume slider
  - MANAGEMENT: screen re-push, automation reload, restart HA, reboot device (with confirm overlays)
- Diagnostics data pipeline: ESPHome sensors and intervals update LVGL widgets through C++ helper functions
- Debug markers: [AI-DEBUG] tags mark observation points in code and automations to accelerate future investigations

Key responsibilities:
- YAML defines UI widgets and actions; it does not perform calculations
- C++ functions read runtime state and paint labels/bars safely
- Intervals guard LVGL calls behind visibility checks to avoid unnecessary work

**Section sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)
- [README.md:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L19-L27)

## Architecture Overview
The console overlay is a modal layer on the main dashboard. It is opened by a dedicated button and uses shared modal chrome. Data flows from ESPHome sensors into C++ helpers that update LVGL widgets. Management buttons call Home Assistant services or trigger device-level actions.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layer"
participant Diag as "Diagnostics Interval"
participant Cpp as "C++ Helpers"
participant HA as "Home Assistant"
User->>LVGL : Open Console Overlay
LVGL-->>Diag : Visible flag set
Diag->>Cpp : update_console_diagnostics_ui(...)
Cpp-->>LVGL : Update labels/bars (SRAM, PSRAM, IP, SSID, loop time)
User->>LVGL : Click "MAJ Écran"
LVGL->>HA : input_boolean.turn_on (primary active)
LVGL->>HA : automation.trigger (push automation)
User->>LVGL : Click "Redémarrer HA"
LVGL->>HA : homeassistant.restart
User->>LVGL : Click "Reboot tablette"
LVGL->>LVGL : Trigger device reboot
```

**Diagram sources**
- [console_sys.yaml:200-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L389)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)
- [tab5_custom.cpp:1957-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1957-L1967)

## Detailed Component Analysis

### On-Screen Console Overlay
- Purpose: Provide immediate, at-a-glance diagnostics and safe management actions directly on the device
- Cards:
  - MEMORY: Shows SRAM/PSRAM usage and fragmentation; useful for memory leaks or allocation pressure
  - NETWORK: Displays SSID, IP, RSSI, and HA connection status; helps isolate Wi-Fi vs API issues
  - SYSTEM: Shows uptime, CPU temperature, loop time, and volume; indicates performance bottlenecks or thermal throttling
  - MANAGEMENT: Re-push screen data, reload automations, restart HA, reboot device; includes confirmation overlays for destructive actions
- Interaction model:
  - Modal header with close action hides overlays
  - Destructive actions require explicit confirmation overlays
  - Volume control goes through a single script entry point to keep UI and HA consistent

Best practices:
- Use the console when you cannot connect a laptop; it is not a log viewer
- For payload/event tracing, use ESPHome logs instead
- Confirm destructive actions carefully; overlays prevent accidental HA/device restarts

**Section sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)

### Diagnostics Data Pipeline
- Sources:
  - WiFi info (SSID, IP), WiFi signal (RSSI)
  - Uptime, internal core temperature
  - Debug sensors (free heap, loop time)
  - HA API status binary sensor
- Update cadence:
  - Periodic interval refreshes console UI only when visible
  - Sensor on_value handlers call C++ helpers to update specific labels
- Safety:
  - LVGL updates guarded by visibility check to avoid drawing when hidden
  - C++ helpers format values efficiently without heavy allocations

Performance considerations:
- Avoid string conversions in hot paths; use small buffers
- Keep interval work minimal; formatting happens in C++ helpers

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

### Debug Marker System ([AI-DEBUG])
- Purpose: Mark high-value observation points in code or automations to speed up future debugging sessions
- Usage:
  - Add [AI-DEBUG] comments near log lines, entities, or techniques proven to work
  - In Home Assistant, insert low-cost side effects (e.g., setting an input text) directly into the real automation to observe actual runtime context
- Benefits:
  - Reduces need to reconstruct failing contexts in isolated scripts
  - Captures exact template context, entity availability, and condition evaluation at trigger time
- Cleanup:
  - Remove or comment out temporary markers after confirming fixes

**Section sources**
- [debugging.md:18-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L30)
- [README.md:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L19-L27)

## Dependency Analysis
The console overlay depends on:
- LVGL components defined in YAML
- Diagnostics sensors and intervals feeding data
- C++ helpers that translate runtime state into UI updates
- Home Assistant services for management actions

```mermaid
graph LR
YAML["console_sys.yaml"] --> LVGL["LVGL Widgets"]
YAML --> HA["Home Assistant Services"]
SENSORS["tab5-sensors-diagnostics.yaml"] --> HELPERS["C++ Helpers"]
HELPERS --> LVGL
HA --> LVGL
```

**Diagram sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

**Section sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)

## Performance Considerations
- Keep LVGL updates conditional on console visibility to avoid wasted work
- Prefer lightweight formatting in C++ helpers; avoid dynamic allocations in hot paths
- Use debounced scripts for frequent UI changes (e.g., volume slider) to limit service calls
- Close ESPHome log sessions promptly to avoid exhausting API connections

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Step-by-Step Diagnostic Procedures

#### 1) Start with the On-Screen Console
- Open the console overlay via the dedicated button
- Check NETWORK card:
  - If SSID/IP/RSSI are missing, investigate Wi-Fi configuration and antenna selection
  - If HA status shows offline, verify API connectivity and consider restarting HA
- Check SYSTEM card:
  - High loop time suggests UI or automation overload
  - Elevated CPU temperature may indicate thermal throttling
- Check MEMORY card:
  - Low free blocks or high fragmentation can cause crashes or freezes
- Use MANAGEMENT card:
  - “MAJ Écran” re-arms push flags and triggers a full refresh
  - “Recharger autos” reloads automations after YAML edits
  - “Redémarrer HA” and “Reboot tablette” require confirmation overlays

**Section sources**
- [console_sys.yaml:1-390](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L1-L390)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)

#### 2) Inspect Live ESPHome Logs
- Run `esphome logs` or use the ESPHome dashboard log view
- Look for boot sequence issues, API connection state changes, and any ESP_LOG* lines
- Close the session when done to avoid holding API connections open

**Section sources**
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)

#### 3) Inspect Home Assistant Logs
- Check automation trigger/condition evaluation results
- Look for template rendering errors and service call rejections
- Focus on steps immediately before the failure point

**Section sources**
- [debugging.md:16-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L16-L17)

#### 4) Apply the Debug Marker Technique
- Insert a low-cost side effect (e.g., setting an input text) directly into the real automation at the suspected failure point
- Trigger the automation under real conditions and read back the value
- Remove or comment out the marker after confirming the fix

**Section sources**
- [debugging.md:22-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L22-L30)

### Common Scenarios and Resolution Strategies

#### API Connection Issues
- Symptom: Device intermittently fails to accept new API connections
- Root cause: Leftover ESPHome CLI processes hold connections indefinitely
- Resolution: Close CLI sessions; kill orphaned local esphome processes if connections seem exhausted

**Section sources**
- [troubleshooting.md:73-80](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L73-L80)

#### Automation Failures
- Symptom: Weather/planning/climate data missing despite healthy Wi-Fi/API
- Root cause: Push automations gated by a shared boolean helper stuck off; guard automation disabled
- Resolution: Enable helper and guard automation; manually trigger push once; ensure guard automations stay enabled

- Symptom: Calendar/weather push silently breaks rest of automation
- Root cause: Passing raw datetime object to calendar service; validation failure aborts subsequent actions
- Resolution: Format datetime explicitly; add continue_on_error per push action; add is defined guards downstream

**Section sources**
- [troubleshooting.md:23-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L30)
- [troubleshooting.md:53-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L60)

#### Network Connectivity Problems
- Symptom: Black screen + device off the network after OTA; Wi-Fi co-processor never came up
- Root cause: Software reboot did not reset co-processor; hot retry loop starves firmware
- Resolution: Perform a full power cycle (power off and unplug USB-C for ~15 seconds); soft reboot is insufficient

**Section sources**
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

#### Hardware Initialization Errors
- Symptom: Black screen after software reboot (not power cycle)
- Root cause: Display reset pin wired through GPIO expander needs settle time; toggling too early is ineffective
- Resolution: Blocking delay added before display reset sequence; do not remove without re-testing across multiple reboots

**Section sources**
- [troubleshooting.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L13-L20)

#### Touch Not Responding
- Symptom: Tapping screen does nothing; touch controller appears dead
- Root cause: Home Assistant rejecting service calls due to integration options
- Resolution: Enable “Allow service calls” in ESPHome integration options for the device

**Section sources**
- [troubleshooting.md:43-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L50)

### Log Interpretation Guides

#### ESPHome Logs
- Boot sequence: Verify display reset timing and expander readiness
- API connections: Watch for connection limits and client drops
- Runtime warnings: Note repeated error loops that may starve other subsystems

**Section sources**
- [debugging.md:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L9-L16)
- [troubleshooting.md:93-110](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L93-L110)

#### Home Assistant Logs
- Automation evaluation: Identify failed conditions or invalid payloads
- Template rendering: Catch type mismatches (e.g., raw datetime objects)
- Service calls: Detect rejected calls due to integration settings

**Section sources**
- [debugging.md:16-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L16-L17)
- [troubleshooting.md:53-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L53-L60)

### Best Practices for Non-Intrusive Debugging
- Use the console overlay for quick checks without external tools
- Prefer markers in real automations over isolated reproduction scripts
- Keep debug markers temporary; remove them after fixes
- Guard LVGL updates behind visibility checks to avoid overhead
- Debounce frequent UI interactions to reduce service call load

**Section sources**
- [debugging.md:18-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/debugging.md#L18-L30)
- [tab5-sensors-diagnostics.yaml:286-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L309)

## Conclusion
Effective debugging of the Tab5 system combines on-screen diagnostics, targeted log inspection, and disciplined use of debug markers. The console overlay provides immediate visibility into memory, network, system health, and management actions. ESPHome and Home Assistant logs reveal runtime behavior and upstream failures. By following the documented procedures and best practices, you can quickly isolate root causes and apply reliable fixes while minimizing disruption.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: Console Card Responsibilities
- MEMORY: SRAM/PSRAM usage, largest free block, flash info
- NETWORK: SSID, IP, RSSI, HA connection status
- SYSTEM: Uptime, CPU temperature, loop time, volume
- MANAGEMENT: Screen re-push, automation reload, restart HA, reboot device

**Section sources**
- [console_sys.yaml:59-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L389)

### Data Flow Summary
- Sensors and intervals collect runtime metrics
- C++ helpers format and update LVGL widgets
- Management actions call Home Assistant services or trigger device actions

**Section sources**
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5_custom.cpp:1888-1967](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1888-L1967)
- [console_sys.yaml:200-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L200-L389)