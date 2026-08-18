# Entry Point Configuration (tab5-ha-hmi.yaml)

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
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
This document explains the main ESPHome entry point configuration file for the Tab5 Home Assistant HMI device. It is the central orchestrator that:
- Loads user entity substitutions from a local, gitignored file so each deployment maps to its own Home Assistant entities.
- Includes all C++ modules for games and the alarm clock engine.
- Defines the critical boot sequence with a strict hardware initialization order.
- Manages package imports in dependency order.
- Implements an on_boot priority system, a mandatory GPIO expander delay, LVGL resumption logic, Home Assistant connection handling, and global context initialization for UI components.
- Provides an interval-based heartbeat mechanism and captive portal configuration.

The goal is to make this file understandable for both developers and integrators who need to maintain or extend the device behavior without breaking the carefully ordered startup flow.

## Project Structure
At the top level, the entry point file:
- Declares the ESPHome project name and minimum version.
- Includes custom C++ headers and sources for games and the alarm clock.
- Defines the boot sequence with priorities.
- Imports multiple packages in a specific order to satisfy dependencies between UI, hardware, scripts, and features.
- Configures periodic heartbeats and captive portal behavior.

```mermaid
graph TB
A["Entry Point<br/>tab5-ha-hmi.yaml"] --> B["User Entities Substitutions<br/>Tab5/user_entities.yaml"]
A --> C["C++ Modules<br/>Games + Alarm Clock"]
A --> D["Boot Sequence<br/>on_boot priorities"]
A --> E["Packages Import<br/>UI, Hardware, Scripts, etc."]
A --> F["Interval Heartbeat<br/>Periodic HA event"]
A --> G["Captive Portal<br/>Configuration"]
E --> E1["tab5-ui-tokens"]
E --> E2["tab5-hardware"]
E --> E3["tab5-sensors-diagnostics"]
E --> E4["tab5-sensors-domotique"]
E --> E5["tab5-api-logic"]
E --> E6["tab5-styles"]
E --> E7["tab5-globals"]
E --> E8["tab5-scripts"]
E --> E9["tab5-lvgl"]
E --> E10["tab5-imu"]
E --> E11["tab5-ha-controls"]
E --> E12["tab5-alarm"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:12-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L193)

**Section sources**
- [tab5-ha-hmi.yaml:12-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L193)

## Core Components
The entry point coordinates several core responsibilities:

- User entity substitution loading:
  - The file includes a local substitutions file containing Home Assistant entity IDs mapped to firmware variables. This allows per-home customization without changing code.

- C++ module inclusion:
  - All game engines and the alarm clock are included here so they are compiled into the firmware. Each game has header and source files; the alarm clock includes both interface and implementation.

- Boot sequence orchestration:
  - Uses ESPHome’s on_boot with explicit priorities to ensure hardware stabilization before display initialization.
  - Resumes LVGL, turns on backlight, sets media player volume, enables speaker amplifier, waits for Home Assistant API connectivity, emits a connection event, initializes global UI pointers, prepares alarm state, and pre-fetches calendar data.

- Package import ordering:
  - Packages are imported in a dependency-respecting order: UI tokens, hardware, sensors, API logic, styles, globals, scripts, LVGL, IMU, HA controls, and finally alarm.

- Interval heartbeat:
  - Periodically sends a Home Assistant event when connected, keeping the integration aware of device liveness.

- Captive portal:
  - Configured at the end of the file to enable local web access during setup or network issues.

**Section sources**
- [tab5-ha-hmi.yaml:10-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L193)

## Architecture Overview
The entry point acts as the single composition root for the device’s runtime behavior. It composes subsystems through YAML packages and enforces a deterministic startup sequence.

```mermaid
sequenceDiagram
participant FW as "ESPHome Firmware"
participant HW as "Hardware Layer"
participant LVGL as "LVGL UI"
participant HA as "Home Assistant API"
participant ALARM as "Alarm Engine"
FW->>FW : Load substitutions (user entities)
FW->>FW : Include C++ modules (games + alarm)
FW->>HW : Priority 700 block (GPIO expander delay)
FW->>LVGL : Resume LVGL and turn on backlight
FW->>HA : Wait until API connected (timeout)
alt Connected
FW->>HA : Emit tab5_connected event
else Not connected
FW->>FW : Log local interface availability
end
FW->>FW : Set boot_complete global
FW->>ALARM : Initialize skip floor and refresh alarm state
FW->>FW : Pre-fetch calendar data
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:116-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-hardware.yaml#L116-L167)
- [tab5-alarm.yaml:425-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-alarm.yaml#L425-L475)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)

## Detailed Component Analysis

### User Entity Substitutions
The entry point loads user-specific entity mappings from a local file. This pattern keeps production deployments flexible while maintaining a single firmware image.

Key behaviors:
- Substitutions are included at parse time, making entity IDs available throughout the configuration.
- The file is intentionally gitignored to avoid committing environment-specific values.
- Example mappings include lights, climate devices, sensors, and control switches.

Operational impact:
- Changing entity IDs requires an OTA update to apply new substitutions.
- Misconfigured entity IDs will not break compilation but may cause runtime errors when referenced by scripts or UI actions.

**Section sources**
- [tab5-ha-hmi.yaml:10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10)
- [user_entities.yaml:1-67](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L1-L67)

### C++ Module Inclusions
All game engines and the alarm clock are explicitly included in the entry point. This ensures they are compiled into the firmware and available to LVGL pages and scripts.

Included modules:
- Marble game, Arkanoid, Lode Runner, Chess AI and UI, Go engine and AI, Trivia questions and game, Draughts AI and UI, Pinball game, and alarm clock engine.

Design rationale:
- Games are isolated sub-modules with their own UI pages and logic.
- The alarm clock engine is pure C++ with no direct Home Assistant dependencies, ensuring it can function even if the network is down.

**Section sources**
- [tab5-ha-hmi.yaml:16-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L16-L64)
- [alarm_clock.h:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L26)

### Boot Sequence and Priority System
The boot sequence uses ESPHome’s on_boot with explicit priorities to enforce a safe hardware initialization order.

Priority 700:
- Executes a blocking C++ delay to allow the I2C GPIO expander to stabilize before initializing the display reset pin.
- This prevents a known issue where the screen remains black after software reboots due to timing-sensitive hardware initialization.

Priority 600:
- Resumes LVGL, turns on the backlight, sets media player volume, enables the speaker amplifier, waits for Home Assistant API connectivity, emits a connection event, initializes global UI pointers, restores alarm state, and pre-fetches calendar data.

Critical constraints:
- Do not remove or reorder the priority 700 delay without thorough testing.
- The delay must be a blocking C++ delay, not an ESPHome action delay, to ensure real-time waiting.

```mermaid
flowchart TD
Start(["Boot Entry"]) --> P700["Priority 700: GPIO Expander Delay"]
P700 --> P600["Priority 600: LVGL Resume + Backlight"]
P600 --> Volume["Set Media Player Volume"]
Volume --> Amp["Enable Speaker Amplifier"]
Amp --> WaitHA["Wait for Home Assistant API"]
WaitHA --> |Connected| Event["Emit tab5_connected"]
WaitHA --> |Timeout| LocalOnly["Log local interface available"]
Event --> Globals["Initialize Global UI Context"]
LocalOnly --> Globals
Globals --> AlarmInit["Restore Alarm Skip Floor + Refresh"]
AlarmInit --> CalendarPrefetch["Pre-fetch Calendar Data"]
CalendarPrefetch --> End(["Boot Complete"])
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-hardware.yaml#L37-L83)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-hardware.yaml#L37-L83)

### LVGL Resumption Logic
LVGL is resumed early in the boot sequence to ensure the UI is ready for interaction. The backlight is turned on immediately after resuming, and a short delay allows the display to stabilize before further operations.

Integration points:
- LVGL resume is also triggered by light turn-on events, providing resilience if the backlight was restored by persistence mechanisms.
- The UI layout and pages are defined in a separate package, keeping the entry point focused on orchestration.

**Section sources**
- [tab5-ha-hmi.yaml:75-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L75-L88)
- [tab5-lvgl.yaml:10-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L16)

### Home Assistant Connection Handling
After hardware initialization, the device waits for Home Assistant API connectivity with a timeout. If connected, it emits a tab5_connected event to inform Home Assistant of device readiness. If not connected, it logs that the local interface remains available.

Behavioral guarantees:
- The device does not block indefinitely; it proceeds with local functionality even if Home Assistant is unreachable.
- The interval heartbeat continues to publish connection status periodically.

**Section sources**
- [tab5-ha-hmi.yaml:94-106](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L94-L106)
- [tab5-ha-hmi.yaml:164-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L164-L172)

### Global Context Initialization for UI Components
During boot, the entry point initializes global pointers that link LVGL widgets to C++ contexts. This includes wrappers for alerts, weather data, page titles, and current panel references.

Purpose:
- Ensures that UI components have valid references to LVGL objects after the UI is constructed.
- Prevents null pointer dereferences during early UI updates.

Scope:
- Central card context, weather slots, alert containers, and page title labels are initialized here.

**Section sources**
- [tab5-ha-hmi.yaml:121-151](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L121-L151)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)

### Alarm Clock Integration
The alarm clock engine is integrated during boot to restore state and prepare for scheduled alarms.

Key steps:
- Restore the alarm skip floor to prevent immediate re-triggering after a reboot.
- Refresh alarm state using the centralized script that syncs Home Assistant entities with the internal configuration.
- Ensure the alarm engine can function independently of Home Assistant connectivity.

Design principles:
- The alarm engine is pure C++ and relies only on SNTP time and cached calendar data.
- Home Assistant provides comfort features like spoken announcements and custom ringtones but is not required for basic alarm functionality.

**Section sources**
- [tab5-ha-hmi.yaml:152-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L152-L158)
- [tab5-alarm.yaml:425-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L475)
- [alarm_clock.h:10-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L10-L26)
- [alarm_clock.cpp:15-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L15-L98)

### Interval-Based Heartbeat Mechanism
A periodic interval publishes a Home Assistant event every five minutes when the API is connected. This serves as a liveness indicator and helps Home Assistant track device availability.

Characteristics:
- Non-blocking and lightweight.
- Only active when Home Assistant API is connected.
- Complements the boot-time connection event with ongoing status updates.

**Section sources**
- [tab5-ha-hmi.yaml:164-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L164-L172)

### Captive Portal Configuration
The captive portal is configured at the end of the entry point file. It enables local web access for initial setup and troubleshooting when network connectivity is unavailable.

Usage scenarios:
- First-time device provisioning.
- Network recovery when Home Assistant is unreachable.
- Local diagnostics and configuration changes.

**Section sources**
- [tab5-ha-hmi.yaml:194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L194)

## Dependency Analysis
The package import order reflects strict dependencies between components:

```mermaid
graph LR
A["tab5-ui-tokens"] --> B["tab5-hardware"]
B --> C["tab5-sensors-diagnostics"]
C --> D["tab5-sensors-domotique"]
D --> E["tab5-api-logic"]
E --> F["tab5-styles"]
F --> G["tab5-globals"]
G --> H["tab5-scripts"]
H --> I["tab5-lvgl"]
I --> J["tab5-imu"]
J --> K["tab5-ha-controls"]
K --> L["tab5-alarm"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- The boot delay is critical for hardware stability and should not be removed or shortened.
- LVGL resume and backlight activation are sequenced to prevent display artifacts.
- The alarm engine caches next alarm calculations to minimize CPU usage during frequent checks.
- Interval heartbeats are infrequent enough to avoid network overhead while providing meaningful liveness signals.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their resolutions:

Black screen after software reboot:
- Caused by insufficient GPIO expander stabilization time.
- Resolution: Ensure the priority 700 blocking delay remains intact.

Home Assistant not connecting at boot:
- Check network connectivity and Home Assistant service availability.
- The device will continue operating locally even if HA is unreachable.

Alarm not triggering:
- Verify SNTP time synchronization and calendar data availability.
- Check alarm settings and ensure the skip floor is properly restored.

Voice assistant interference with alarm:
- The alarm ring loop manages microphone and speaker bus access to prevent conflicts.
- If audio issues occur, verify wake word detection is properly stopped during alarm playback.

**Section sources**
- [tab5-ha-hmi.yaml:66-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L88)
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-hardware.yaml#L37-L83)
- [tab5-alarm.yaml:674-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L674-L800)

## Conclusion
The tab5-ha-hmi.yaml entry point is the central orchestrator for the Tab5 Home Assistant HMI device. It carefully manages hardware initialization, UI setup, Home Assistant connectivity, and alarm scheduling while maintaining clear separation of concerns through modular package imports. The strict boot sequence, including the mandatory GPIO expander delay, ensures reliable operation across different hardware states. The design balances robustness with flexibility, allowing per-home customization through entity substitutions while preserving consistent firmware behavior.

[No sources needed since this section summarizes without analyzing specific files]