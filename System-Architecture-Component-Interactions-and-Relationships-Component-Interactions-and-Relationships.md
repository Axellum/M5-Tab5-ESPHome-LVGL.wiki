# Component Interactions and Relationships

<cite>
**Referenced Files in This Document**
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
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
This document explains how the LVGL UI layer, the C++ logic layer, and the ESPHome framework interact to deliver a cohesive dashboard with forecast pages, a central rotating card, modals, gesture navigation, and multiple game screens. It focuses on:
- How UI components reference global styles from tab5-styles.yaml
- How service handlers in tab5-api-logic.yaml call C++ functions in tab5_custom.cpp
- How the central rotating card coordinates between different data sources
- The modal popup architecture (header + scrim)
- Gesture handling via handle_swipe_gesture()
- Relationship between game modules and the main dashboard
- Lifecycle management, memory optimization using pre-allocated LVGL pools, and navigation flow
- Cross-cutting concerns: error propagation, state synchronization, resource cleanup

## Project Structure
The project is organized into:
- LVGL layout and pages defined declaratively in YAML
- A centralized C++ logic layer that owns all LVGL updates
- ESPHome services that bridge Home Assistant events into the UI
- Shared style tokens and fonts
- Reusable UI component includes for popups and games

```mermaid
graph TB
subgraph "ESPHome"
API["API Services<br/>tab5-api-logic.yaml"]
G["Globals & State<br/>tab5-globals.yaml"]
end
subgraph "C++ Logic Layer"
H["tab5_custom.h / .cpp"]
end
subgraph "LVGL UI"
LVLG["tab5-lvgl.yaml<br/>pages, widgets, gestures"]
STY["tab5-styles.yaml<br/>colors, fonts, lvgl styles"]
MODS["ui_components/*<br/>modals, popups, games"]
end
API --> H
G --> H
H --> LVLG
LVLG --> STY
LVLG --> MODS
```

**Diagram sources**
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [tab5-globals.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L20)
- [tab5_custom.h:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L15)
- [tab5-lvgl.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L10)
- [tab5-styles.yaml:300-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L336)

**Section sources**
- [tab5-lvgl.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L10)
- [tab5-styles.yaml:300-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L336)
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [tab5-globals.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L20)

## Core Components
- Centralized C++ logic layer: All LVGL widget updates go through helpers declared in tab5_custom.h and implemented in tab5_custom.cpp. This enforces a single source of truth for UI mutations and keeps YAML free of direct LVGL calls.
- Style system: Global colors, fonts, and LVGL style definitions live in tab5-styles.yaml and are referenced by IDs across the UI.
- Service handlers: tab5-api-logic.yaml defines ESPHome API services that parse payloads and invoke C++ helpers to update UI state and visuals.
- Globals: Shared state (page indices, flags, modes) is declared in tab5-globals.yaml and synchronized into C++ contexts before rendering.
- Modal shell: A unified header and scrim pattern ensures consistent popups across the app.

**Section sources**
- [tab5_custom.h:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L15)
- [tab5-styles.yaml:300-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L336)
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [tab5-globals.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L20)

## Architecture Overview
The runtime flow connects ESPHome services to C++ logic, which then drives LVGL UI updates. Gestures and user actions in LVGL delegate to C++ for complex behavior.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome API<br/>tab5-api-logic.yaml"
participant CPP as "C++ Logic<br/>tab5_custom.cpp"
participant LV as "LVGL UI<br/>tab5-lvgl.yaml"
participant ST as "Styles<br/>tab5-styles.yaml"
HA->>ESP : Call service (e.g., tab5_maj_previsions_heures_bulk)
ESP->>CPP : parse_and_update_heures_bulk(payload)
CPP-->>LV : refresh_hourly_forecast(...)
LV->>ST : Use ids (fonts, colors, styles)
LV-->>HA : UI reflects updated forecast
```

**Diagram sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5-styles.yaml:129-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L180)

## Detailed Component Analysis

### LVGL UI referencing global styles
- Colors, fonts, and LVGL style definitions are centralized in tab5-styles.yaml. UI components reference them by id (for example, fonts like roboto_*, mdi_font_*, and lvgl style_definitions such as style_card, style_meteo_card).
- The LVGL root configuration sets rotation, color depth, buffer size, and background color, enabling dynamic rotation for games like pinball while preserving dashboard orientation.

Key references:
- Fonts and icons: [tab5-styles.yaml:129-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L258)
- LVGL config and style_definitions: [tab5-styles.yaml:300-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L446)
- Dashboard page uses these styles and includes: [tab5-lvgl.yaml:144-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L144-L331)

**Section sources**
- [tab5-styles.yaml:129-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L258)
- [tab5-styles.yaml:300-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L446)
- [tab5-lvgl.yaml:144-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L144-L331)

### Service handlers calling C++ functions
- Services in tab5-api-logic.yaml receive payloads from Home Assistant automations and call C++ helpers to parse and update UI state. Examples include bulk weather updates, climate updates, alerts, calendar data, and voice assistant responses.
- These handlers avoid direct LVGL manipulation; they delegate to C++ functions that encapsulate LVGL calls and ensure safe updates.

Examples:
- Hourly forecast bulk update: [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- Daily forecast bulk update: [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- Climate update: [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- Weather alert parsing: [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- Calendar month/day updates: [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

### Central rotating card coordination
- The central card rotates among planning, rain, Meteo-France alerts, info text, and up to four individual HA alerts. Visibility and active panel are derived from globals and synchronized into a CentralPanelCtx before transitions.
- Functions advance panels, sync visibility, and animate transitions. Titles for forecast pages are refreshed when data changes without requiring manual swipe.

Key flows:
- Syncing context and advancing panels: [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736)
- Synchronizing visibility: [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)
- Parsing HA alerts and updating central panel: [tab5_custom.cpp:780-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L800)
- Updating page title based on current forecast page: [tab5_custom.cpp:624-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L624-L672)

**Section sources**
- [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)
- [tab5_custom.cpp:780-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L800)
- [tab5_custom.cpp:624-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L624-L672)

### Modal popup architecture
- A unified modal shell consists of a shared header (icon, title, close button) and a full-screen scrim that closes the popup on tap. Popups use variables to inject close lambdas and scrim opacity, ensuring consistent chrome and behavior.
- Opening/closing animations are centralized in C++ to guarantee smooth transitions and prevent race conditions.

References:
- Scrim template: [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- Header template: [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- Popup open/close animations: [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004), [tab5_custom.cpp:2150-2171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2171)

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004)
- [tab5_custom.cpp:2150-2171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2171)

### Gesture handling through handle_swipe_gesture()
- The main page’s on_gesture delegates swipe navigation to handle_swipe_gesture(), which paginates between hourly and daily forecast layers with horizontal slide and crossfade animations. It also updates pagination dots and the central card title.
- Inactivity resets forecast pages back to the main view after a timeout.

Flow:
- Gesture capture and delegation: [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- Swipe animation implementation: [tab5_custom.cpp:2213-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2213-L2261)
- Reset to main page on inactivity: [tab5_custom.h:289-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L289-L300)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:2213-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2213-L2261)
- [tab5_custom.h:289-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L289-L300)

### Game modules and main dashboard relationship
- Games are separate LVGL pages included under dedicated page IDs. Navigation to a game involves closing any running game, switching to the game page, and opening the game’s console or initialization routine.
- Some games (like pinball) temporarily change screen orientation to portrait during gameplay and restore it upon exit.

Navigation sequence:
- Arcade selector triggers: [game_selector.yaml:84-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L84-L182)
- Page declarations with skip flag: [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- Orientation note for pinball: [tab5-styles.yaml:300-317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L317)

**Section sources**
- [game_selector.yaml:84-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L84-L182)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-styles.yaml:300-317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L317)

### Data structures and processing logic
- Forecast data is parsed from bulk payloads into arrays of DayForecastData and HourForecastData, then rendered into slots for daily and hourly views.
- Central panel context aggregates visibility flags and wrapper pointers to coordinate rotations and transitions.

Key structures and functions:
- Data structures: [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- Slot structures: [tab5_custom.h:62-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L81)
- Central panel context: [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- Parsing and refreshing: [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436), [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.h:62-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L81)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Lifecycle management and memory optimization
- Games preallocate LVGL objects once and reuse them via show/hide and move operations to avoid allocations in hot paths. This reduces heap fragmentation and improves performance.
- C++ logic avoids std::string in tight loops, preferring stack buffers and strtok_r for parsing to minimize SRAM usage.

References:
- Marble game constraints and pool usage: [marble_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1-L13)
- Arkanoid game constraints and pool usage: [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)
- Memory-conscious parsing: [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

**Section sources**
- [marble_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1-L13)
- [arkanoid_game.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L13)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

### Navigation flow between dashboard and game screens
- From the dashboard, users can open the arcade selector, choose a game, and navigate to its dedicated page. Closing a game returns to the dashboard via the selector’s close action or an in-app “Quit” path.
- The dashboard supports crossfading between forecast layers and Home Assistant switches, keeping interactions fluid.

Flow:
- Dashboard controls and crossfade: [tab5-lvgl.yaml:244-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L279)
- Arcade selection and navigation: [game_selector.yaml:84-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L84-L182)

**Section sources**
- [tab5-lvgl.yaml:244-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L279)
- [game_selector.yaml:84-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L84-L182)

## Dependency Analysis
The following diagram shows how components depend on each other across layers.

```mermaid
graph LR
API["tab5-api-logic.yaml"] --> CPP["tab5_custom.cpp/.h"]
LV["tab5-lvgl.yaml"] --> STY["tab5-styles.yaml"]
LV --> MOD["ui_components/*"]
CPP --> LV
G["tab5-globals.yaml"] --> CPP
MOD --> STY
```

**Diagram sources**
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [tab5_custom.h:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L15)
- [tab5-lvgl.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L10)
- [tab5-styles.yaml:300-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L336)
- [tab5-globals.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L20)

**Section sources**
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [tab5_custom.h:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L15)
- [tab5-lvgl.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L10)
- [tab5-styles.yaml:300-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L336)
- [tab5-globals.yaml:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L20)

## Performance Considerations
- Pre-allocated LVGL pools in games reduce allocations during gameplay, improving frame pacing and reducing heap pressure.
- Parsing strategies use stack buffers and strtok_r to avoid std::string overhead in hot paths.
- Animation durations and amplitudes are tuned for responsiveness and reduced repaint cost.
- Central panel transitions and swipe animations use lightweight transforms and crossfades to minimize redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and where to look:
- Payload truncation or OOM: Bulk payload length checks prevent oversized messages; verify limits and logs.
  - Reference: [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382), [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- Modal race conditions: Ensure popups are not closed mid-animation; helper functions guard against re-entry.
  - Reference: [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004), [tab5_custom.cpp:2150-2171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2171)
- Central panel visibility mismatches: Sync context before advancing panels to reflect actual availability.
  - Reference: [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736), [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)
- Gesture conflicts: Cancel ongoing animations before starting new swipes to avoid visual artifacts.
  - Reference: [tab5_custom.cpp:2213-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2213-L2261)

**Section sources**
- [tab5_custom.cpp:338-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L382)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:1939-2004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2004)
- [tab5_custom.cpp:2150-2171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2171)
- [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)
- [tab5_custom.cpp:2213-2261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2213-L2261)

## Conclusion
The Tab5 interface achieves a clean separation of concerns:
- LVGL YAML defines declarative UI and gestures
- C++ logic centralizes all LVGL updates, parsing, and animations
- ESPHome services bridge external data into the UI safely
- Styles and fonts are centralized for consistency
- Modals follow a unified shell pattern
- Games operate on dedicated pages with optimized lifecycles and memory usage
- The central rotating card coordinates multiple data sources and maintains coherent state

This architecture delivers responsive interactions, robust error handling, and efficient resource usage across a rich dashboard and gaming experience.

[No sources needed since this section summarizes without analyzing specific files]