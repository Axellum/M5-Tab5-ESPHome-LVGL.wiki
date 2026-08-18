# Central Information Card System

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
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
This document explains the central rotating information card system on the Tab5 device. It covers how the carousel cycles through content types (planning, rain forecast, weather alerts, info banners, and Home Assistant alerts), how swipe gestures navigate pages, how automatic rotation timing works, and how crossfade transitions are applied between different layers and panels. It also documents integration points with Home Assistant entities, weather APIs, and local sensors, and provides configuration guidance for rotation speed, content prioritization, and custom card development patterns.

## Project Structure
The central card lives in a dedicated LVGL container that hosts multiple wrappers: planning, rain, alerts, info, and up to four individual Home Assistant alert panels. The page-level gesture handler routes horizontal swipes to C++ logic that manages forecast pagination and cross-layer animations. A global context object aggregates all wrapper pointers and visibility flags so the UI can switch panels consistently.

```mermaid
graph TB
A["LVGL Page<br/>page_main"] --> B["Central Card Container<br/>central_card"]
B --> C["Planning Wrapper<br/>planning_wrapper"]
B --> D["Rain Wrapper<br/>rain_wrapper"]
B --> E["Alerts Container<br/>alert_container"]
B --> F["Info Wrapper<br/>info_wrapper"]
B --> G["HA Alert Wrappers<br/>ha_wrap[0..3]"]
A --> H["Forecast Layers<br/>layer_forecast_daily / layer_forecast_hourly"]
A --> I["Pagination Bars<br/>pbar_0..pbar_4"]
```

**Diagram sources**
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)
- [tab5-lvgl.yaml:631-653](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L631-L653)

**Section sources**
- [tab5-lvgl.yaml:1-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L747)

## Core Components
- CentralPanelCtx: Holds LVGL wrapper pointers, per-panel visibility flags, and current panel index.
- Forecast page engine: Manages hourly/daily pages, titles, and pagination bars.
- Swipe gesture handler: Routes horizontal swipes within the central band to page changes and cross-layer animations.
- Central rotator: Auto-cycles among active panels every 8 seconds when idle and backlight is on.
- Transitions: Crossfade and slide animations for both forecast layers and central panels.

Key responsibilities:
- Keep LVGL updates centralized in C++.
- Synchronize YAML globals into the C++ context before each transition.
- Provide reusable animation primitives with consistent durations and easing.

**Section sources**
- [tab5_custom.h:258-325](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L325)
- [tab5_custom.h:111-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L142)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:63-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L123)

## Architecture Overview
The system separates concerns across three layers:
- UI layout (YAML): Declares widgets, containers, and event bindings.
- State and scripts (YAML + ESPHome): Global state, timers, and service calls.
- Logic and rendering (C++): Gesture handling, data parsing, animations, and LVGL updates.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Page"
participant Script as "ESPHome Scripts"
participant Cpp as "C++ Logic"
participant HA as "Home Assistant"
User->>LVGL : Swipe left/right in central band
LVGL->>Cpp : handle_swipe_gesture(dir, y, page_index, ...)
alt Layer change (hourly <-> daily)
Cpp->>Cpp : refresh_daily/hourly forecast
Cpp->>LVGL : animate_swipe_horizontal(out_layer, in_layer, dir)
else Same layer
Cpp->>LVGL : update page content instantly
end
Note over Script : Every 8s, if idle and on main forecast page
Script->>Cpp : advance_central_panel_rotator(ctx)
Cpp->>LVGL : transition_widgets(current_panel -> next_panel)
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1005-1050](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1005-L1050)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)

## Detailed Component Analysis

### Central Panel Context and Visibility
- CentralPanelCtx groups all central card wrappers and flags:
  - planning_wrap, rain_wrap, alert_cont, info_wrap, ha_wrap[4].
  - has_rain, has_mf_alerts, has_info, has_ha[4].
  - current_panel index.
- sync_central_ctx synchronizes these flags from YAML globals before any navigation or auto-rotation.
- sync_central_panel_visibility hides all panels and shows only the active one; falls back to first available if none is active.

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
```

**Diagram sources**
- [tab5_custom.h:258-273](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L273)

**Section sources**
- [tab5_custom.h:258-325](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L325)
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

### Swipe Gesture Handling and Forecast Pagination
- Gesture binding on page_main delegates to handle_swipe_gesture when the touch Y is within the central band.
- Pages 0–1 are hourly; pages 2–4 are daily. Left/right navigation wraps within daily pages and crosses to the other layer at boundaries.
- When crossing layers, data is refreshed first, then a horizontal swipe animation with crossfade is applied. Within the same layer, updates are immediate.

```mermaid
flowchart TD
Start(["Gesture received"]) --> CheckY["Check Y >= 333"]
CheckY --> |No| End(["Ignore"])
CheckY --> |Yes| Dir{"Direction"}
Dir --> |Left| CalcLeft["Compute new page"]
Dir --> |Right| CalcRight["Compute new page"]
CalcLeft --> UpdatePage["Set forecast_page_index"]
CalcRight --> UpdatePage
UpdatePage --> LayerChange{"Cross layer?"}
LayerChange --> |Yes| Refresh["Refresh daily/hourly data"]
Refresh --> Animate["animate_swipe_horizontal(out,in,dir)"]
LayerChange --> |No| Instant["Instant update of current layer"]
Animate --> End
Instant --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1005-1050](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1005-L1050)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1005-1050](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1005-L1050)

### Automatic Rotation Timing
- A restartable script runs every 8 seconds.
- Conditions: backlight on, not showing temporary planning or vocal response, and currently on the main forecast page (index 2).
- On trigger, it syncs the central context and advances to the next active panel using advance_central_panel_rotator, which skips inactive panels.

```mermaid
sequenceDiagram
participant Timer as "Auto Rotator"
participant Script as "tab5_central_rotator_auto"
participant Cpp as "advance_central_panel_rotator"
participant LVGL as "transition_widgets"
Timer->>Script : Every 8s
Script->>Script : Check conditions (backlight, idle, page==2)
Script->>Cpp : sync_central_ctx(...)
Script->>Cpp : advance_central_panel_rotator(ctx)
Cpp->>LVGL : transition_widgets(out, in)
Script->>Script : Restart timer
```

**Diagram sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:722-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L736)

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:722-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L736)

### Crossfade and Slide Transitions
- Horizontal swipe between forecast layers uses animate_swipe_horizontal with duration and offset defined in UIAnim constants.
- Pure crossfade between full-frame layers (e.g., toggling switches vs forecasts) uses animate_crossfade_layers.
- Central panel transitions use transition_widgets, which applies slide-in/out with opacity changes.

```mermaid
flowchart TD
Trigger["Transition requested"] --> Type{"Type"}
Type --> |Layer swap| Swipe["animate_swipe_horizontal(out,in,dir)"]
Type --> |Full frame| Crossfade["animate_crossfade_layers(out,in)"]
Type --> |Central panel| Slide["transition_widgets(out,in)"]
Swipe --> Done["Done"]
Crossfade --> Done
Slide --> Done
```

**Diagram sources**
- [tab5_custom.h:111-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L142)
- [tab5_custom.cpp:2099-2124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2099-L2124)

**Section sources**
- [tab5_custom.h:111-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L142)
- [tab5_custom.cpp:2099-2124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2099-L2124)

### Data Sources Integration
- Weather and planning data arrive via bulk payloads parsed by C++ helpers and rendered into daily/hourly slots and central text elements.
- Rain visualization updates bar heights and labels based on incoming data.
- Home Assistant alerts are pushed in bulk, parsed, and mapped to individual panels with dismiss behavior.
- Climate control values are updated via services and mirrored optimistically on tap, then reconciled with HA state.

```mermaid
graph LR
HA["Home Assistant Services"] --> Parsers["Bulk Parsers<br/>parse_and_update_*"]
Parsers --> Slots["Weather Day/Hour Slots"]
Parsers --> Alerts["HA Alert Slots"]
Parsers --> Central["Central Text/UI"]
Slots --> LVGL["LVGL Widgets"]
Alerts --> LVGL
Central --> LVGL
```

**Diagram sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:780-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L800)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:780-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L800)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)

### Moisture Sensors Display
- Four fixed UI slots display a dynamic subset of five BLE moisture sensors: driest, second driest, median, wettest.
- Sorting and updating are performed in C++ and triggered whenever any sensor value changes.

```mermaid
flowchart TD
SensorUpdate["Sensor value change"] --> Sort["sort_and_update_moisture_slots(values, icons, slots)"]
Sort --> LVGL["Update icon/value labels"]
```

**Diagram sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)

**Section sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)

## Dependency Analysis
- tab5-lvgl.yaml binds gestures and declares UI structure; it delegates logic to C++ functions.
- tab5-globals.yaml holds shared state such as current central panel, visibility flags, and forecast page index.
- tab5-scripts.yaml implements timers and user interactions that call into C++ helpers to update the UI.
- tab5_custom.h/cpp centralize all LVGL manipulation, animations, and data parsing.

```mermaid
graph TB
YAML_UI["tab5-lvgl.yaml"] --> CPP_LOGIC["tab5_custom.cpp/.h"]
YAML_STATE["tab5-globals.yaml"] --> CPP_LOGIC
YAML_SCRIPTS["tab5-scripts.yaml"] --> CPP_LOGIC
CPP_LOGIC --> LVGL["LVGL Runtime"]
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:63-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L123)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.h:258-325](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L325)

**Section sources**
- [tab5-lvgl.yaml:1-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L1-L747)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5-scripts.yaml:491-689](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L689)
- [tab5_custom.h:1-744](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L744)

## Performance Considerations
- Animation timings are tuned for responsiveness and reduced repaint cost:
  - Panel transitions: ~190ms with small offsets.
  - Swipe transitions: ~200ms with moderate offsets.
  - Alert entries: ~180ms with ease-out.
- Icon roll animations are suppressed during layer swaps to avoid redundant repaints.
- Bulk payload parsing uses stack buffers and in-place tokenization to minimize heap usage and fragmentation.
- Avoid unnecessary label recoloring and reflows; checks prevent redundant updates when content hasn’t changed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If weather/planning/climate data do not update while the device appears online, check shared condition flags on the Home Assistant side that gate push automations. Ensure the guard automation enabling the active instance is enabled.
- If the central card does not rotate, verify:
  - Backlight is on.
  - Not showing temporary planning or vocal response.
  - Current forecast page index is 2 (main daily view).
- If swipe gestures do not paginate, ensure the gesture Y threshold matches the central card’s top position and that the gesture handler is wired to page_main.on_gesture.

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [docs/troubleshooting.md:23-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L35)

## Conclusion
The central rotating information card system combines declarative LVGL layout, robust ESPHome scripting, and centralized C++ logic to deliver smooth, predictable navigation and presentation of diverse content types. Swipe gestures provide manual control, while an 8-second auto-rotator keeps the most relevant panels visible. Crossfade and slide animations maintain visual clarity, and bulk data pipelines keep the UI responsive under frequent updates. Configuration is primarily done via YAML globals and scripts, with C++ providing stable, testable interfaces for animations and rendering.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options
- Rotation speed: Adjust the delay in the auto-rotator script (currently 8 seconds).
- Content prioritization: Set visibility flags (has_rain, has_mf_alerts, has_info, has_ha[0..3]) and current panel index; the rotator will skip inactive panels.
- Custom cards: Add a new wrapper in the central card container, set its visibility flag, and include it in the rotator’s active set. Use existing transition helpers to integrate smoothly.

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)