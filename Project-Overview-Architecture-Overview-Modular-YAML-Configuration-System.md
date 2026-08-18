# Modular YAML Configuration System

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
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
This document explains the modular YAML configuration system that composes the Tab5 firmware across twelve focused files organized by concern. The main entry point orchestrates package imports in a strict dependency order while keeping each module isolated and reusable. It also documents how variables are shared between modules, how user entities are substituted at runtime, and how UI elements are bound to Home Assistant entities. Finally, it provides best practices for extending the system while preserving separation of concerns.

## Project Structure
The system is centered on a single root configuration file that:
- Includes C++ sources for games and custom logic
- Declares substitutions from a user-provided entity map
- Defines boot sequence and intervals
- Imports packages (modules) in a precise order so dependencies resolve correctly

```mermaid
graph TB
A["Root: tab5-ha-hmi.yaml"] --> B["UI Tokens: tab5-ui-tokens.yaml"]
A --> C["Styles: tab5-styles.yaml"]
A --> D["Hardware: tab5-hardware.yaml"]
A --> E["Sensors Diagnostics: tab5-sensors-diagnostics.yaml"]
A --> F["Sensors Domotique: tab5-sensors-domotique.yaml"]
A --> G["API Logic: tab5-api-logic.yaml"]
A --> H["Scripts: tab5-scripts.yaml"]
A --> I["LVGL Layout: tab5-lvgl.yaml"]
A --> J["IMU: tab5-imu.yaml"]
A --> K["HA Controls: tab5-ha-controls.yaml"]
A --> L["Alarm: tab5-alarm.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:1-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L1-L194)

## Core Components
- Root orchestrator: loads user substitutions, includes C++ game modules, defines boot flow, and imports packages in dependency order.
- UI tokens: centralizes geometry tokens used by modals and popups.
- Styles: defines colors, fonts, and LVGL styles; sets LVGL component id and rotation.
- Hardware: configures ESP32-P4, display, touch, audio, wake word, voice assistant, and media pipeline.
- Sensors diagnostics: WiFi, antenna selection, API status, uptime, core temp, SNTP time, console updates.
- Sensors domotique: HA entities for devices, lights, temperatures, humidity, plant sensors, headphone detection, speaker enable.
- API logic: service handlers that parse payloads and update UI via C++ helpers.
- Scripts: reusable sequences for games, volume/light/climate debouncing, calendar rendering, central rotator, and more.
- LVGL layout: declarative pages, widgets, gestures, and included UI components.
- IMU: BMI270 motion sensor with adaptive polling and tap-to-wake.
- HA controls: remote control and observation of the device screen from Home Assistant.
- Alarm: alarm clock and meeting announcements with local ringtone and optional HA media URL.

**Section sources**
- [tab5-ha-hmi.yaml:10-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L192)
- [tab5-ui-tokens.yaml:1-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L33)
- [tab5-styles.yaml:19-321](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L321)
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-ha-controls.yaml:19-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L266)
- [tab5-alarm.yaml:28-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L28-L800)

## Architecture Overview
The root file composes the system by importing packages in a specific order. Early packages provide foundational services (hardware, styles, tokens), mid-layer packages add data and logic (sensors, API), and later packages depend on earlier ones (LVGL UI, HA controls, alarm). User substitutions are merged into all packages, enabling centralized customization.

```mermaid
sequenceDiagram
participant Root as "tab5-ha-hmi.yaml"
participant HW as "tab5-hardware.yaml"
participant ST as "tab5-styles.yaml"
participant TK as "tab5-ui-tokens.yaml"
participant SEN as "tab5-sensors-*.yaml"
participant API as "tab5-api-logic.yaml"
participant SCR as "tab5-scripts.yaml"
participant LV as "tab5-lvgl.yaml"
participant IMU as "tab5-imu.yaml"
participant HA as "tab5-ha-controls.yaml"
participant ALM as "tab5-alarm.yaml"
Root->>TK : Include (geometry tokens)
Root->>HW : Include (board, display, audio)
Root->>SEN : Include (system & home sensors)
Root->>API : Include (service handlers)
Root->>ST : Include (colors, fonts, LVGL styles)
Root->>SCR : Include (reusable scripts)
Root->>LV : Include (pages/widgets)
Root->>IMU : Include (motion/tap-to-wake)
Root->>HA : Include (remote control/observation)
Root->>ALM : Include (alarm engine + UI)
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Detailed Component Analysis

### Root Orchestrator: tab5-ha-hmi.yaml
Responsibilities:
- Loads user entity substitutions from a local file to avoid committing secrets or environment-specific IDs.
- Includes C++ modules for games and custom logic.
- Defines a safe boot sequence with a blocking delay to stabilize the GPIO expander before display initialization, then resumes LVGL, turns on backlight, sets volume, enables speaker, waits for API connection, emits events, initializes globals, starts/stops wake word based on state, synchronizes assist mode, binds LVGL pointers for the central panel, resets alarm floor, refreshes alarms, starts auto-rotator, and prefetches calendar data.
- Imports packages in dependency order to ensure IDs and globals exist when referenced later.

Key behaviors:
- Boot priority ordering ensures hardware stabilization before UI resume.
- Central panel context binding wires LVGL widget IDs into C++ structures for efficient UI updates.
- Package import order guarantees that LVGL-dependent modules load after LVGL itself.

**Section sources**
- [tab5-ha-hmi.yaml:10-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L163)
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

### UI Tokens: tab5-ui-tokens.yaml
Responsibilities:
- Centralizes geometry tokens for modal cards, header heights, body offsets, calendar grid positioning, and assistant response placement.
- Provides a single source of truth for popup sizing; changing these values adjusts multiple popups consistently.

Best practices:
- Keep token names descriptive and grouped by feature.
- Avoid hardcoding pixel offsets elsewhere; reference tokens instead.

**Section sources**
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

### Styles: tab5-styles.yaml
Responsibilities:
- Defines color palette (dark slate glassmorphism), fonts (Roboto, MDI, weather icons, chess pieces), and LVGL style definitions (cards, buttons, modals, accents).
- Sets LVGL component id and rotation to allow runtime orientation changes for games like pinball.

Best practices:
- Use named color ids rather than hex literals in UI code.
- Keep font glyph sets minimal to reduce flash usage.

**Section sources**
- [tab5-styles.yaml:19-321](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L321)

### Hardware: tab5-hardware.yaml
Responsibilities:
- Configures ESP32-P4 board, PSRAM, OTA, logger, I2C bus, GPIO expanders, MIPI DSI display, touchscreen, backlight PWM, I2S audio ADC/DAC, speaker, media player, microWakeWord, voice assistant, HTTP request, online image, restart button, and debug.
- Implements robust audio pipeline with preferred format and sample rate, noise suppression, and automatic gain.
- Integrates wake word models and voice assistant lifecycle hooks to update UI states and manage microphone/speaker resources.

Critical notes:
- Display reset relies on a GPIO expander; a blocking delay during boot prevents black screen issues.
- Wake word and TTS share the I2S bus; careful sequencing avoids conflicts.

**Section sources**
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)

### Sensors Diagnostics: tab5-sensors-diagnostics.yaml
Responsibilities:
- Exposes WiFi configuration, AP fallback, power switches, antenna selection, API status, uptime, RSSI, core temperature, free RAM, loop time, and SNTP time.
- Updates console labels only when the console layer is visible to avoid unnecessary LVGL calls.

Best practices:
- Keep diagnostic updates throttled and conditional on visibility.
- Use helper functions from C++ to update UI labels efficiently.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)

### Sensors Domotique: tab5-sensors-domotique.yaml
Responsibilities:
- Bridges Home Assistant entities for PC/TV presence, lights, brightness, phone battery, room temperatures/humidity, and plant moisture/metrics.
- Uses helper functions to update light cards, temperature UI, humidity colors, and pot detail popups without embedding presentation logic here.

Best practices:
- Delegate presentation to C++ helpers; keep on_value blocks thin.
- Reuse shared lambdas and anchors to reduce duplication.

**Section sources**
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)

### API Logic: tab5-api-logic.yaml
Responsibilities:
- Defines ESPHome API services that receive payloads from Home Assistant automations and call C++ functions to update UI state.
- Handles bulk forecast updates, shutter state, climate updates, Meteo-France alerts, probabilities, current weather, rain intensity, info text, vocal responses, rich assistant responses with images, HA alert slots, planning, upcoming meetings, and calendar month/day details.

Data flow pattern:
- Service receives payload -> parses fields -> updates globals/UI via C++ helpers -> triggers dependent scripts or UI refreshes.

**Section sources**
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

### Scripts: tab5-scripts.yaml
Responsibilities:
- Encapsulates complex actions: closing/opening games, volume/light/climate debouncing, central rotator automation, vocal response display, calendar open/render/navigation, light popup show, and more.
- Ensures consistent behavior across UI and remote triggers by reusing the same paths.

Design patterns:
- Single entry points per action (e.g., close all games) prevent duplication and missed cleanup.
- Debounce scripts group rapid inputs into a single effective command.

**Section sources**
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)

### LVGL Layout: tab5-lvgl.yaml
Responsibilities:
- Declaratively defines pages, widgets, gestures, and includes UI components for forecasts, climate, switches, console, popups, and games.
- Wires gesture handling to C++ swipe logic and manages crossfade animations between layers.
- Organizes game pages separately with skip flags to avoid unintended navigation.

Best practices:
- Keep layout purely declarative; move logic to C++.
- Use include files for reusable components to maintain clarity.

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

### IMU: tab5-imu.yaml
Responsibilities:
- Configures BMI270 motion sensor with accelerometer and gyroscope ranges and ODR.
- Publishes pitch/roll/temp to HA with throttling; keeps acceleration axes internal for games and tap-to-wake.
- Dynamically adjusts polling frequency based on active games to balance responsiveness and power.

Behavioral flow:
- On acceleration Z update, push axes to game engines, handle tap-to-wake if enabled, and throttle diagnostic sensors.

**Section sources**
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)

### HA Controls: tab5-ha-controls.yaml
Responsibilities:
- Exposes system volume, current screen name, and “Go to screen” select to Home Assistant.
- Implements remote navigation that mirrors on-device behavior, including closing games and opening popups safely.
- Syncs volume changes made remotely back to the device’s UI state.

Best practices:
- Always route volume changes through the unified script to avoid divergence.
- Guard against recursive triggers when republishing select options.

**Section sources**
- [tab5-ha-controls.yaml:19-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L266)

### Alarm: tab5-alarm.yaml
Responsibilities:
- Defines alarm settings (enable, days, times, modes, melodies, volumes, lead times, snooze, max ring duration), next alarm/next meeting sensors, test/stop/snooze buttons, and scripts to refresh settings, sync UI, open/close popup, shift times, toggle days, cycle melodies, preview sounds, and manage ringing cycles.
- Integrates with rtttl for local ringtone and optionally uses HA media URL for custom sounds.
- Manages I2S bus sharing with wake word and TTS to ensure reliable ring playback.

Ringing flow:
- Start ring -> interrupt vocal pipeline -> close games -> show overlay -> arm stop model -> loop melody with pauses -> respect media URL or rtttl -> restore volume and wake word state.

**Section sources**
- [tab5-alarm.yaml:28-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L28-L800)

## Dependency Analysis
Package import order enforces correct resolution of IDs, globals, and UI references:
- Early: tokens, hardware, sensors, API, styles, scripts
- Middle: LVGL layout (defines widgets/scripts rely on)
- Late: HA controls and alarm (reference LVGL widgets and scripts)

```mermaid
graph LR
TK["UI Tokens"] --> ST["Styles"]
ST --> LV["LVGL Layout"]
HW["Hardware"] --> LV
SEN["Sensors"] --> API["API Logic"]
API --> SCR["Scripts"]
SCR --> LV
IMU["IMU"] --> LV
LV --> HA["HA Controls"]
LV --> ALM["Alarm"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

## Performance Considerations
- Throttle high-frequency sensors (acceleration axes kept internal; pitch/roll/temp published with 60s throttle).
- Use conditional UI updates (e.g., console-only updates when visible) to minimize LVGL overhead.
- Prefer helper functions in C++ for hot paths to avoid string allocations in YAML callbacks.
- Debounce user interactions (volume, brightness, climate targets) to reduce network and UI churn.
- Adaptive IMU polling reduces CPU usage when no fast-input game is active.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Black screen after software reboot: Ensure the blocking delay before display init remains in place; it stabilizes the GPIO expander reset line.
- I2S bus conflicts: When playing ringtone or TTS, ensure wake word is stopped and resumed appropriately; alarm and voice assistant pipelines coordinate bus access.
- Volume divergence: Always use the unified volume script; remote changes must be reflected back to the device UI via periodic checks.
- Calendar not updating: Trigger pre-fetch on HA reconnect or manually reload calendar; cache eviction keeps only relevant months.
- Alert dismissal not persisting: Ensure dismiss flows call both local storage and HA scripts to mark alerts as dismissed.

**Section sources**
- [tab5-hardware.yaml:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L79)
- [tab5-alarm.yaml:674-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L674-L800)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)

## Conclusion
The Tab5 firmware’s modular YAML configuration achieves clear separation of concerns through focused packages orchestrated by a root file that enforces dependency order. User substitutions centralize customization, while scripts and C++ helpers encapsulate complex logic. This structure supports extensibility: new features can be added as dedicated modules, integrated via controlled imports, and exposed through well-defined APIs and scripts. Adhering to the documented patterns ensures maintainability, performance, and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Import Mechanism and Variable Sharing
- Substitutions: The root file includes user entities to merge variables across all packages.
- Globals: Central panel contexts and UI state flags are initialized at boot and updated by scripts and API handlers.
- Widget IDs: LVGL widgets are declared in layout and referenced by scripts and API logic via their ids.

**Section sources**
- [tab5-ha-hmi.yaml:10-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L163)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

### Runtime Entity Substitution Flow
```mermaid
flowchart TD
Start(["Boot"]) --> LoadSubs["Load user_entities.yaml substitutions"]
LoadSubs --> InitHW["Initialize hardware and audio"]
InitHW --> InitSensors["Start sensors and diagnostics"]
InitSensors --> InitAPI["Register API services"]
InitAPI --> InitStyles["Apply styles and fonts"]
InitStyles --> InitScripts["Load reusable scripts"]
InitScripts --> InitLVGL["Build LVGL pages and widgets"]
InitLVGL --> InitIMU["Configure IMU and tap-to-wake"]
InitIMU --> InitHAControls["Expose HA controls"]
InitHAControls --> InitAlarm["Setup alarm engine and UI"]
InitAlarm --> Ready(["System ready"])
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L163)
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)

### Best Practices for Extending the System
- Add new features as separate packages and import them in the correct order.
- Keep YAML modules thin; delegate heavy logic to C++ helpers.
- Use tokens and styles consistently to maintain visual coherence.
- Route all user interactions through scripts to avoid duplicated behavior.
- Throttle frequent updates and condition UI updates on visibility.
- Test I2S bus coordination when adding audio paths.

[No sources needed since this section provides general guidance]