# Modular YAML Configuration System

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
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
This document explains the modular ESPHome configuration for the Tab5 Home Assistant HMI. The system is split into focused packages, each with a single responsibility and clear boundaries. The entry point includes substitutions, boot logic, and package imports; each package can be edited or replaced in isolation while preserving overall behavior.

Key responsibilities:
- tab5-ui-tokens.yaml: shared UI geometry tokens (modal sizes, offsets).
- tab5-hardware.yaml: low-level hardware setup (display, audio, I2C, wake word, voice assistant).
- tab5-sensors-diagnostics.yaml: system entities (WiFi, power, API status, uptime, core temp, intervals).
- tab5-api-logic.yaml: service handlers that translate HA payloads into UI updates via C++ helpers.
- tab5-styles.yaml: global LVGL styles, fonts, and theme tokens.
- tab5-lvgl.yaml: declarative UI layout and pages (including game pages).
- Supporting packages: globals, scripts, domotique sensors, and user entity substitutions.

The design emphasizes separation of concerns, minimal cross-cutting logic in YAML, and centralized state management through globals and scripts.

## Project Structure
At build time, the root file includes multiple packages. The order matters because some packages depend on IDs defined earlier (e.g., LVGL widgets must exist before scripts or controls reference them).

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Entry point"] --> B["tab5-ui-tokens.yaml<br/>Geometry tokens"]
A --> C["tab5-hardware.yaml<br/>Hardware, audio, voice"]
A --> D["tab5-sensors-diagnostics.yaml<br/>System sensors & intervals"]
A --> E["tab5-sensors-domotique.yaml<br/>HA-driven entities"]
A --> F["tab5-api-logic.yaml<br/>Service handlers"]
A --> G["tab5-styles.yaml<br/>Fonts, colors, LVGL styles"]
A --> H["tab5-globals.yaml<br/>Shared state"]
A --> I["tab5-scripts.yaml<br/>Reusable actions"]
A --> J["tab5-lvgl.yaml<br/>UI layout & pages"]
A --> K["User entities<br/>(substitutions)"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)
- [tab5-hardware.yaml:9-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L16)
- [tab5-sensors-diagnostics.yaml:16-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L22)
- [tab5-api-logic.yaml:11-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L39)
- [tab5-styles.yaml:19-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L32)
- [tab5-lvgl.yaml:10-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L15)
- [tab5-globals.yaml:12-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L16)
- [tab5-scripts.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L16)
- [user_entities.example.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L13-L75)

**Section sources**
- [tab5-ha-hmi.yaml:1-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L1-L194)

## Core Components
- Entry point (tab5-ha-hmi.yaml): Declares device name, minimum version, includes custom C++ modules, defines boot sequence, intervals, and imports all packages. It also loads user entity substitutions from a local file to keep environment-specific IDs out of source control.
- UI tokens (tab5-ui-tokens.yaml): Centralizes modal dimensions and offsets so changes propagate across popups consistently.
- Hardware (tab5-hardware.yaml): Configures board, PSRAM, display, touchscreen, backlight, I2S audio, microphone, speaker, media player, wake word, voice assistant, HTTP request handling, and online image loading.
- Diagnostics (tab5-sensors-diagnostics.yaml): Provides WiFi, antenna selection, USB/external power switches, HA API status, uptime, RSSI, core temperature, loop time, SNTP time, and periodic UI refreshes for the console layer.
- API logic (tab5-api-logic.yaml): Exposes services to Home Assistant that parse payloads and update UI via C++ helpers. Covers forecasts, shutters, climate, weather alerts, rain bars, info text, vocal responses, calendar data, and HA alerts.
- Styles (tab5-styles.yaml): Defines color palette, fonts, and LVGL style definitions used throughout the UI. Also sets LVGL component options like rotation and buffer size.
- Layout (tab5-lvgl.yaml): Declaratively defines pages, widgets, gestures, and includes reusable UI components. Contains main dashboard page and dedicated game pages.
- Globals (tab5-globals.yaml): Holds shared state variables accessed by multiple packages (page index, climate state, alarm flags, calendar view, etc.).
- Scripts (tab5-scripts.yaml): Encapsulates complex sequences such as opening/closing games, volume debouncing, climate recoloring, central rotator, calendar rendering, and alert dismissal flows.
- Domotique sensors (tab5-sensors-domotique.yaml): Bridges Home Assistant entities to UI updates for lights, temperatures, humidity, phone battery, PC/TV presence, and plant metrics.

**Section sources**
- [tab5-ha-hmi.yaml:10-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L194)
- [tab5-ui-tokens.yaml:1-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L33)
- [tab5-hardware.yaml:1-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L1-L522)
- [tab5-sensors-diagnostics.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L1-L310)
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5-styles.yaml:1-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L1-L478)
- [tab5-lvgl.yaml:1-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L747)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5-sensors-domotique.yaml:1-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L1-L410)

## Architecture Overview
The configuration follows a layered architecture:
- Layer 0: Substitutions and device setup (entry point).
- Layer 1: Hardware abstraction (display, audio, peripherals).
- Layer 2: System sensors and diagnostics.
- Layer 3: Service handlers bridging HA to UI updates.
- Layer 4: Global styles and UI tokens.
- Layer 5: Layout and pages (LVGL).
- Layer 6: Shared state (globals) and reusable scripts.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API Services"
participant Logic as "tab5-api-logic.yaml"
participant Custom as "tab5_custom.cpp"
participant LVGL as "LVGL UI"
HA->>API : "service : tab5_maj_previsions_heures_bulk(payload)"
API->>Logic : "Parse payload"
Logic->>Custom : "parse_and_update_heures_bulk(...)"
Custom-->>LVGL : "refresh_hourly_forecast(...)"
LVGL-->>HA : "UI updated"
```

**Diagram sources**
- [tab5-api-logic.yaml:41-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L53)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)

## Detailed Component Analysis

### Entry Point: tab5-ha-hmi.yaml
- Loads user entity substitutions from a gitignored file to keep environment-specific IDs private.
- Includes custom C++ modules for games and alarm clock functionality.
- Defines a critical boot sequence with priorities to ensure stable display initialization and API connectivity.
- Imports all packages in a deliberate order to satisfy dependencies (e.g., LVGL layout after styles and globals).

Best practices:
- Keep boot sequence intact; modifications require explicit approval due to hardware timing constraints.
- Use substitutions for environment-specific values rather than hardcoding.

**Section sources**
- [tab5-ha-hmi.yaml:10-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L194)

### UI Tokens: tab5-ui-tokens.yaml
- Centralizes modal card dimensions and offsets to ensure consistent popup sizing.
- Changes here affect all modals uniformly, reducing duplication and risk of misalignment.

Maintenance tip:
- When adjusting modal dimensions, verify dependent popups and recalculate derived offsets manually since ESPHome does not perform arithmetic in substitutions.

**Section sources**
- [tab5-ui-tokens.yaml:13-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L32)

### Hardware: tab5-hardware.yaml
- Configures ESP32-P4 board, PSRAM, display (MIPIDSI), touchscreen, backlight PWM, I2S audio pipeline, microphone, speaker, media player, wake word models, and voice assistant integration.
- Includes safeguards against software reboot black screen issues via a blocking delay during boot.
- Sets up HTTP requests and online image handling for dynamic content in the assistant popup.

Critical notes:
- Do not modify GPIO pins or I2C frequencies without validation.
- Audio gain has been shifted to analog stage to improve signal-to-noise ratio.

**Section sources**
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)

### Diagnostics: tab5-sensors-diagnostics.yaml
- Provides WiFi configuration, antenna selection, power switches, HA API status, uptime, RSSI, core temperature, loop time, and SNTP time synchronization.
- Uses intervals to periodically update console UI elements only when visible, avoiding unnecessary LVGL calls.

Design principle:
- No presentation logic; only triggers C++ helpers to update UI.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)

### API Logic: tab5-api-logic.yaml
- Exposes services to Home Assistant for bulk forecast updates, shutter status, climate control, weather alerts, rain visualization, info text, vocal responses, calendar data, and HA alerts.
- Each service parses payloads and delegates UI updates to C++ functions, keeping YAML free of complex logic.

Validation approach:
- Payloads are parsed with bounds checking and safe string handling to prevent buffer overflows.
- UI updates are guarded by null checks to avoid crashes if widgets are not yet initialized.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)

### Styles: tab5-styles.yaml
- Defines a cohesive "Dark Mode Slate" theme with glassmorphism effects using gradients, opacities, and borders.
- Centralizes fonts, including Roboto variants, Material Design Icons, weather icons, and chess pieces.
- Configures LVGL component settings such as rotation, color depth, and buffer size.

Best practice:
- Avoid hardcoded hex colors; use defined color tokens for consistency and maintainability.

**Section sources**
- [tab5-styles.yaml:19-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L478)

### Layout: tab5-lvgl.yaml
- Declaratively defines the main dashboard page with gesture handling for pagination, widgets for voice assistant, climate control, central card, and system console.
- Includes reusable UI components for moisture sensors, forecasts, switches, and popups.
- Defines dedicated pages for games, each isolated with skip flags to prevent accidental navigation.

Interaction pattern:
- Gestures delegate to C++ handlers for swipe logic, keeping YAML purely descriptive.
- Popups are animated and managed via scripts to ensure consistent behavior.

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)

### Globals: tab5-globals.yaml
- Stores shared state such as active page, climate modes, alarm flags, calendar view, and system volume.
- Ensures consistency across packages by providing a single source of truth for cross-cutting state.

Rule:
- Only declare pure variables here; business logic belongs in scripts or C++.

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

### Scripts: tab5-scripts.yaml
- Encapsulates complex sequences like opening/closing games, debouncing volume and brightness controls, climate recoloring, central rotator, calendar rendering, and alert dismissal.
- Provides reusable entry points for UI interactions, reducing duplication and ensuring consistent behavior.

Design principle:
- Scripts should remain simple; complex logic is delegated to C++ helpers.

**Section sources**
- [tab5-scripts.yaml:8-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L8-L800)

### Domotique Sensors: tab5-sensors-domotique.yaml
- Bridges Home Assistant entities to UI updates for lights, temperatures, humidity, phone battery, PC/TV presence, and plant metrics.
- Uses helper functions to update UI elements, avoiding direct LVGL manipulation in YAML.

Extension guideline:
- Add new sensors by defining platform: homeassistant and calling appropriate update helpers.

**Section sources**
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)

## Dependency Analysis
The package dependency graph ensures proper initialization order and avoids circular references:

```mermaid
graph LR
A["tab5-ha-hmi.yaml"] --> B["tab5-ui-tokens.yaml"]
A --> C["tab5-hardware.yaml"]
A --> D["tab5-sensors-diagnostics.yaml"]
A --> E["tab5-sensors-domotique.yaml"]
A --> F["tab5-api-logic.yaml"]
A --> G["tab5-styles.yaml"]
A --> H["tab5-globals.yaml"]
A --> I["tab5-scripts.yaml"]
A --> J["tab5-lvgl.yaml"]
J --> K["ui_components/*.yaml"]
F --> L["tab5_custom.cpp"]
I --> M["tab5_custom.cpp"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-lvgl.yaml:659-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L659-L747)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)

Coupling and cohesion:
- High cohesion within packages: each file focuses on a specific concern.
- Low coupling between packages: communication occurs via well-defined interfaces (services, globals, scripts).

Potential circular dependencies:
- None detected; packages are structured to avoid cycles.

External dependencies:
- Home Assistant entities referenced via substitutions.
- C++ helpers in tab5_custom.cpp for UI updates and complex logic.

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)

## Performance Considerations
- Display initialization includes a blocking delay to ensure stable boot sequence, preventing black screen issues.
- LVGL buffer size is set to 100% for optimal rendering performance.
- Audio pipeline uses FLAC format for efficient streaming and reduced network overhead.
- Interval-based updates are conditional on UI visibility to minimize unnecessary LVGL operations.
- Debounce mechanisms prevent excessive API calls during user interactions (volume, brightness, climate controls).

Optimization opportunities:
- Monitor memory usage and adjust buffer sizes if needed.
- Consider lazy-loading heavy resources (images, fonts) only when required.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Black screen after software reboot: Ensure the blocking delay in boot sequence remains intact.
- Voice assistant interruptions: Verify wake word model activation and media player states.
- Calendar popup delays: Check SNTP time synchronization and cache validity.
- Alert dismissal inconsistencies: Confirm global state updates and service calls.

Debugging tips:
- Use logger levels appropriately; DEBUG logs may reveal compilation issues hidden at INFO level.
- Validate service payloads and check for truncation or parsing errors.
- Inspect global state changes during script execution.

**Section sources**
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-scripts.yaml:657-787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L787)

## Conclusion
The modular YAML configuration system for the Tab5 HMI demonstrates effective separation of concerns, clear package boundaries, and robust dependency management. By centralizing shared resources (tokens, styles, globals) and isolating responsibilities (hardware, sensors, API logic, UI layout), the system achieves maintainability and scalability. Following the established patterns and best practices ensures consistent behavior and simplifies future enhancements.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Validation Approaches
- Substitution validation: User entities are loaded from a separate file to prevent runtime errors due to missing or incorrect entity IDs.
- Service payload validation: API handlers include bounds checking and safe string handling to prevent buffer overflows.
- UI guard clauses: Null checks prevent crashes when accessing uninitialized LVGL widgets.

### Best Practices for Maintaining Modular Configurations
- Keep packages focused: Each file should have a single responsibility.
- Use globals sparingly: Only for state shared across multiple packages.
- Delegate complex logic to C++: YAML should remain declarative where possible.
- Document changes: Update comments and AI context blocks when modifying critical sections.
- Test incrementally: Validate changes in isolation before integrating with other packages.

**Section sources**
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)