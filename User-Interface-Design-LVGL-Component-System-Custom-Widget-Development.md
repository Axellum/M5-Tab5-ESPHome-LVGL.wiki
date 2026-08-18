# Custom Widget Development

<cite>
**Referenced Files in This Document**
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
- [chess_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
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
This document explains how to develop custom LVGL widgets for the Tab5 ecosystem, focusing on extending LVGL primitives and integrating with the existing component architecture. It covers C++ integration patterns used in tab5_custom.cpp for complex behaviors such as string tokenization, color mapping algorithms, and gesture handling. It also details how to create reusable components that follow established patterns: initialization, event handling, memory management, cleanup, and the relationship between YAML component definitions and C++ implementation functions. Concrete examples are drawn from existing custom widgets (weather forecast updates, games, and UI helpers).

## Project Structure
The Tab5 UI is defined declaratively in YAML, while business logic and LVGL updates are centralized in C++. The key separation is:
- YAML defines pages, containers, and static widgets; it delegates logic to C++ via lambdas and script calls.
- C++ provides helper functions exposed to YAML, performs parsing, computes colors, handles gestures, and updates LVGL objects safely.

```mermaid
graph TB
YAML["YAML Layout<br/>tab5-lvgl.yaml"] --> Cpp["C++ Helpers<br/>tab5_custom.cpp/.h"]
YAML --> GameYAMLs["Game Pages<br/>ui_components/*.yaml"]
GameYAMLs --> GameCPP["Game Logic<br/>*.cpp"]
Cpp --> LVGL["LVGL Objects"]
GameCPP --> LVGL
```

**Diagram sources**
- [tab5-lvgl.yaml:14-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L36)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)

**Section sources**
- [tab5-lvgl.yaml:14-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L36)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)

## Core Components
- Central C++ helpers:
  - Bulk payload parsing using in-place tokenization to avoid heap fragmentation.
  - Safe LVGL update functions guarded against null pointers before LVGL init.
  - Color mapping algorithms for temperature and humidity.
  - Gesture handling for forecast pagination and central panel transitions.
  - UTF-8 normalization for Home Assistant text payloads.
- Global data structures:
  - Forecast data arrays for daily and hourly forecasts.
  - Slot structures for weather tiles and alert slots.
  - Central panel context aggregating wrapper objects and visibility flags.
- Animation and idle management:
  - Shared animation constants and helpers for popups, swipe, alerts, and icon roll-in effects.
  - Idle detection to auto-return to main forecast page or close popups after inactivity.

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:575-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L672)
- [tab5_custom.h:111-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L142)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)

## Architecture Overview
The widget development pattern in Tab5 follows a strict separation:
- YAML declares only container placeholders and static elements.
- C++ constructs dynamic content, manages state, and updates LVGL objects through centralized helpers.
- Events in YAML call C++ functions via lambdas or scripts, keeping YAML declarative and logic-free.

```mermaid
sequenceDiagram
participant User as "User"
participant YAML as "YAML Page"
participant Cpp as "C++ Helpers"
participant LVGL as "LVGL"
User->>YAML : "Gesture / Click"
YAML->>Cpp : "Call handle_swipe_gesture(...)"
Cpp->>LVGL : "Update layers / slots / titles"
Cpp-->>YAML : "State changes reflected"
YAML-->>User : "UI updated"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:575-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L672)

## Detailed Component Analysis

### Weather Forecast Update Pipeline
Bulk payloads from Home Assistant are parsed in C++ and used to refresh forecast tiles efficiently.

```mermaid
flowchart TD
Start(["Receive Payload"]) --> CheckLen["Check Length Limit"]
CheckLen --> |OK| ParseHourly["Parse Hourly Tokens"]
CheckLen --> |Too Long| Reject["Reject to Avoid OOM"]
ParseHourly --> UpdateData["Update cal_heures_data[]"]
UpdateData --> RefreshHourly["refresh_hourly_forecast(...)"]
RefreshHourly --> SetIcons["update_meteo_icon(...)"]
RefreshHourly --> SetTemp["get_temperature_color(...)"]
RefreshHourly --> ShowProb["Show precipitation if > 0"]
Reject --> End(["Exit"])
SetIcons --> End
SetTemp --> End
ShowProb --> End
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

### Gesture Handling and Forecast Pagination
Swipe gestures on the lower band trigger forecast pagination and central panel title updates.

```mermaid
sequenceDiagram
participant Indev as "Input Device"
participant YAML as "page_main.on_gesture"
participant Cpp as "handle_swipe_gesture"
participant Layers as "Forecast Layers"
participant Slots as "Day/Hour Slots"
participant Title as "Page Title"
Indev->>YAML : "Gesture event"
YAML->>Cpp : "handle_swipe_gesture(dir, y, ...)"
Cpp->>Layers : "Animate swipe / crossfade"
Cpp->>Slots : "Refresh daily/hourly forecast"
Cpp->>Title : "Update chapeau & plage"
Cpp-->>YAML : "forecast_page_index updated"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:575-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L672)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:575-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L672)

### Color Mapping Algorithms
Temperature and humidity values are mapped to semantic colors using continuous gradients and thresholds.

```mermaid
flowchart TD
TStart(["Input Temperature"]) --> NaN{"Is NaN?"}
NaN --> |Yes| ReturnNaN["Return TEMP_NAN"]
NaN --> |No| Range1{"<= -12?"}
Range1 --> |Yes| AlertRed["Return ALERT_RED"]
Range1 --> |No| Range2{"<= 0?"}
Range2 --> |Yes| BlueMix["Interpolate blue ratio"]
Range2 --> |No| Range3{"<= 14?"}
Range3 --> |Yes| CyanMix["Interpolate cyan mix"]
Range3 --> |No| Range4{"<= 24?"}
Range4 --> |Yes| WarmMix["Interpolate warm mix"]
Range4 --> |No| HotMix["Interpolate hot red"]
BlueMix --> TEnd(["Color"])
CyanMix --> TEnd
WarmMix --> TEnd
HotMix --> TEnd
AlertRed --> TEnd
ReturnNaN --> TEnd
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

**Section sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

### String Tokenization and UTF-8 Normalization
Bulk payloads are split in place using strtok_r to minimize SRAM usage. Incoming strings from Home Assistant may be Latin-1 or mojibake; they are normalized to valid UTF-8 before display.

```mermaid
flowchart TD
SStart(["Payload String"]) --> CopyBuf["Copy to stack buffer"]
CopyBuf --> SplitTokens["strtok_r(';') loop"]
SplitTokens --> SubSplit["strchr('|') sub-split"]
SubSplit --> ParseFields["atoi/atof fields"]
ParseFields --> UpdateStructs["Update Day/Hour structs"]
UpdateStructs --> SEnd(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

### Central Panel Rotator and Visibility
Central panel rotates among planning, rain, alerts, info, and HA alert panels based on availability flags.

```mermaid
classDiagram
class CentralPanelCtx {
+lv_obj_t* planning_wrap
+lv_obj_t* rain_wrap
+lv_obj_t* alert_cont
+lv_obj_t* info_wrap
+lv_obj_t* ha_wrap[4]
+bool has_rain
+bool has_mf_alerts
+bool has_info
+bool has_ha[4]
+int current_panel
}
class Functions {
+sync_central_ctx(ctx, ...)
+advance_central_panel_rotator(ctx)
+sync_central_panel_visibility(ctx)
}
Functions --> CentralPanelCtx : "reads/writes"
```

**Diagram sources**
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

**Section sources**
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

### Games as Reusable Widgets
Games like Arkanoid, Chess, and Lode Runner demonstrate full-screen widgets built entirely in C++, driven by minimal YAML placeholders. They preallocate LVGL objects once, manage state machines, persist settings via NVS, and use efficient rendering caches.

```mermaid
graph LR
YAML_Arkanoid["arkanoid_game.yaml"] --> CPP_Arkanoid["Arkanoid::open()/build_ui()"]
YAML_Chess["chess_game.yaml"] --> CPP_Chess["Chess::open()/build_ui()"]
YAML_Lode["lode_game.yaml"] --> CPP_Lode["Lode::open()/build_ui()"]
CPP_Arkanoid --> LVGL_A["LVGL Pool"]
CPP_Chess --> LVGL_B["LVGL Pool"]
CPP_Lode --> LVGL_C["LVGL Pool"]
```

**Diagram sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [lode_game.cpp:729-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L729-L800)

**Section sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [lode_game.cpp:729-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L729-L800)

## Dependency Analysis
- YAML depends on C++ functions declared in tab5_custom.h and implemented in tab5_custom.cpp.
- Game YAMLs depend on their respective C++ modules for runtime construction and behavior.
- Centralized color tokens in UIColor ensure consistent theming across components.

```mermaid
graph TB
YAML_Main["tab5-lvgl.yaml"] --> Cpp_H["tab5_custom.h"]
YAML_Main --> Cpp_CPP["tab5_custom.cpp"]
YAML_Ark["arkanoid_game.yaml"] --> Ark_CPP["arkanoid_game.cpp"]
YAML_Chess["chess_game.yaml"] --> Chess_CPP["chess_game.cpp"]
Cpp_CPP --> Colors["UIColor namespace"]
Ark_CPP --> Colors
Chess_CPP --> Colors
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)

## Performance Considerations
- Use in-place tokenization (strtok_r) and stack buffers to avoid heap fragmentation and OOM on limited SRAM.
- Guard all LVGL updates with null checks to prevent crashes before LVGL initialization.
- Prefer idempotent setters (e.g., set_text_if) to reduce unnecessary LVGL invalidations.
- Preallocate LVGL object pools per game and reuse them across states to avoid allocations in hot paths.
- Keep animations short and amplitudes modest to reduce repaint costs on an update_interval: never screen.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If LVGL objects are null when updating, ensure updates occur after LVGL initialization or guard with null checks.
- If payloads are too large, they are rejected to avoid OOM; verify payload size limits and chunking strategies.
- If text displays incorrectly, check UTF-8 normalization and mojibake fixes applied to incoming strings.
- For gesture issues, confirm that on_gesture handlers pass correct parameters and that forecast_page_index is maintained in globals.

**Section sources**
- [tab5_custom.cpp:339-344](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L344)
- [tab5_custom.cpp:384-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L389)
- [tab5_custom.cpp:97-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L97-L101)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Conclusion
Custom widget development in Tab5 centers on a clean separation between declarative YAML layouts and robust C++ logic. By following established patterns—centralized helpers, safe LVGL updates, efficient parsing, semantic color mapping, and careful memory management—you can build reusable, high-performance widgets. Games illustrate best practices for full-screen components, while weather forecast updates demonstrate bulk data handling and real-time UI synchronization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a New Reusable Component: Step-by-Step
- Define a minimal YAML page with container placeholders for HUD, field, and menu layers.
- Implement C++ module:
  - Build UI once in a dedicated function, preallocating LVGL objects.
  - Expose open/close functions called from YAML or navigation logic.
  - Manage state machine and input events via LVGL callbacks.
  - Persist user preferences using ESPHome preferences.
  - Use UIColor tokens for consistent theming.
- Integrate with YAML:
  - Reference container IDs and fonts provided by styles.
  - Call C++ functions from lambdas or scripts for interactions.
- Test and debug:
  - Validate payload sizes and parsing paths.
  - Ensure LVGL guards prevent null dereferences.
  - Profile animations and repaints for performance.

**Section sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)