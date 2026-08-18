# C++ Logic Layer and Service Integration

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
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
This document explains how ESPHome services defined in YAML call into the C++ logic layer to update LVGL UI state, parse payloads, compute colors, and handle gestures. It focuses on:
- How service handlers in tab5-api-logic.yaml invoke C++ functions in tab5_custom.cpp
- Global state management patterns across YAML globals and C++ structs
- Data flow from Home Assistant pushes to LVGL updates
- Utility functions for LVGL operations, animations, and color mapping
- Examples of service handler implementations, lambda usage, and error propagation
- Performance considerations for embedded execution and memory optimization

## Project Structure
The integration spans four layers:
- YAML API services define ESPHome services that receive payloads and run lambdas
- YAML globals hold shared state read/written by multiple handlers and scripts
- LVGL layout defines widgets and event hooks (e.g., gesture handling)
- C++ logic centralizes all LVGL updates, parsing, algorithms, and animations

```mermaid
graph TB
HA["Home Assistant"] --> Svc["ESPHome Services<br/>tab5-api-logic.yaml"]
Svc --> Lamb["Lambdas<br/>(then:)"]
Lamb --> Cpp["C++ Logic<br/>tab5_custom.cpp/.h"]
Cpp --> LVGL["LVGL Widgets<br/>tab5-lvgl.yaml"]
Lamb --> G["Globals<br/>tab5-globals.yaml"]
Cpp --> G
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Core Components
- Service handlers: Each service receives parameters or a payload string, runs a lambda, calls C++ helpers, and updates LVGL via centralized functions.
- Global state: Shared variables (e.g., forecast page index, climate modes, alert flags) are declared in YAML and referenced by both YAML lambdas and C++.
- C++ utilities: Parsing bulk payloads, computing semantic colors, updating weather icons, managing central panel rotator, animations, and assistant popup rendering.
- Gesture handling: The main page’s on_gesture delegates to handle_swipe_gesture() to paginate forecasts and refresh titles and panels.

Key responsibilities:
- tab5-api-logic.yaml: Define services, parse small payloads in lambdas, set globals, call C++ functions, and trigger scripts where appropriate.
- tab5_custom.cpp/.h: Centralize LVGL updates, implement color algorithms, manage global context, and provide animation helpers.
- tab5-globals.yaml: Declare shared state used across handlers and scripts.
- tab5-lvgl.yaml: Define UI structure and wire events (e.g., gesture) to C++ handlers.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.h:14-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L14-L95)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Architecture Overview
End-to-end flow from Home Assistant push to LVGL update:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "ESPHome API"
participant Y as "YAML Service Handler"
participant L as "Lambda"
participant C as "C++ Functions"
participant V as "LVGL UI"
HA->>ES : Call service (e.g., tab5_maj_previsions_heures_bulk)
ES->>Y : Route to service definition
Y->>L : Execute lambda with payload
L->>C : parse_and_update_heures_bulk(payload)
C-->>V : Update weather data slots
L->>C : refresh_hourly_forecast(...)
C-->>V : Paint tiles, icons, temperatures
L->>C : refresh_forecast_page_title_ui(...)
C-->>V : Update page title if visible
```

**Diagram sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.cpp:950-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L950-L960)

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.cpp:950-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L950-L960)

## Detailed Component Analysis

### Service Handlers and Lambda Usage
- Bulk hourly/daily forecasts: Lambdas parse payloads, update global slot arrays, then call C++ refresh functions to paint tiles and update page titles.
- Climate updates: Parse floats, set globals, and delegate recoloring to a script.
- Weather alerts: Parse pipe-delimited fields, build active alerts, update UI slots, and set visibility flags.
- Rain intensity: Map text levels to colors and bar heights; aggregate to a rain presence flag.
- Info text: Normalize UTF-8, apply markup detection, and route to C++ helper for font selection and display.
- Calendar month/day: Store cached data and conditionally re-render if the popup is open and matches current view.

Examples of patterns:
- Payload size guards and safe copying into stack buffers before strtok_r parsing
- Conditional early returns when LVGL objects are not yet initialized
- Using globals to bridge between YAML and C++ (e.g., current panel, flags)
- Invoking scripts for shared behavior (e.g., recoloring climate UI)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-api-logic.yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5-api-logic.yaml:323-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L371)
- [tab5-api-logic.yaml:375-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L375-L386)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)

### C++ Parsing and Data Structures
- Bulk hourly parser: Copies payload into a stack buffer, tokenizes by “;”, splits each token by “|”, and fills HourForecastData entries within bounds.
- Bulk daily parser: Similar approach, filling DayForecastData including opening hours and flags (rest day, Sunday, past).
- Dismissed IDs: Local store parsed and pruned to avoid re-displaying old alerts.
- Central panel context: Aggregates wrapper pointers and activity flags to drive rotation and visibility.

Complexity notes:
- Parsing uses O(n) passes over payload with fixed-size stack buffers to avoid heap fragmentation
- Array bounds checks prevent out-of-bounds writes
- Minimal allocations; uses char* and strtok_r to keep SRAM usage low

**Section sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)

### Color Mapping Algorithms
- Humidity color: Maps ranges to distinct colors, including NaN handling, extreme wet, and gradient transitions
- Temperature color: Maps cold to warm extremes with segmented gradients and NaN handling
- Alert colors: Derives semantic colors from French vigilance strings (“Jaune”, “Orange”, “Rouge”)
- Planning lines: Uses markup to highlight early shifts vs normal times

These functions ensure consistent visual semantics across UI components and avoid hard-coded hex values in YAML.

**Section sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:674-678](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L674-L678)
- [tab5_custom.cpp:1046-1103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1046-L1103)
- [tab5_custom.h:594-642](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L642)

### Gesture Handling through handle_swipe_gesture()
- Entry point: Main page on_gesture reads gesture direction and touch Y coordinate, then calls handle_swipe_gesture()
- Pagination rules: Pages 0–1 are hourly; pages 2–4 are daily; left/right navigation wraps within daily pages and returns to daily main on overflow
- Application: Applies correct refresh function based on target layer, animates horizontal swipe when switching layers, updates pagination dots, and refreshes central card title or rotator

```mermaid
flowchart TD
Start(["Gesture Event"]) --> CheckY["Check Y >= threshold"]
CheckY --> |No| End(["Ignore"])
CheckY --> |Yes| Dir{"Direction"}
Dir --> |Left| NextPage["Increment page (wrap within daily)"]
Dir --> |Right| PrevPage["Decrement page (wrap to daily start)"]
NextPage --> Apply["Apply forecast page"]
PrevPage --> Apply
Apply --> Refresh["Refresh daily/hourly tiles"]
Refresh --> Animate{"Layer changed?"}
Animate --> |Yes| SwipeAnim["Animate horizontal swipe"]
Animate --> |No| DirectUpdate["Direct update"]
SwipeAnim --> Title["Update page title if visible"]
DirectUpdate --> Title
Title --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)
- [tab5_custom.cpp:927-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L927-L960)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)
- [tab5_custom.cpp:927-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L927-L960)

### Global State Management Patterns
- YAML globals: Declared once and accessed by multiple handlers/scripts; include forecast page index, climate modes, alert flags, calendar view state, alarm states, and system volume/mute
- C++ context: CentralPanelCtx aggregates LVGL wrappers and flags to simplify rotation and visibility logic
- Sync pattern: YAML lambdas set globals, then pass them to C++ functions which may update the context and reflect changes back to globals

```mermaid
classDiagram
class CentralPanelCtx {
+planning_wrap
+rain_wrap
+alert_cont
+info_wrap
+ha_wrap[4]
+page_title_sub
+has_rain
+has_mf_alerts
+has_info
+has_ha[4]
+current_panel
}
class Globals {
+forecast_page_index
+clim_hvac_mode
+clim_preset_mode
+clim_fan_mode
+clim_swing_mode
+has_alerts
+has_rain
+has_info
+has_ha_alert_0..3
+cal_view_year
+cal_view_month
+system_volume
+system_muted
}
CentralPanelCtx <.. Globals : "sync via handlers"
```

**Diagram sources**
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)

### LVGL Utility Functions and Animations
- Weather icon updater: Maps conditions to glyphs, positions overlays, selects fonts, and manages visibility
- Forecast refreshers: Paint tiles, compute colored temperature labels, and animate icon roll-in with stagger
- Central panel rotator: Advances to next active panel with smooth transition
- Popup and crossfade animations: Open/close popups, crossfade layers, slide-in alerts, and swipe transitions
- Clock roller: Per-digit rolling animation for HH:MM updates
- Markdown formatting: Strips inline markers, aligns tables in monospace, and prepares assistant responses

These utilities encapsulate LVGL calls so YAML never touches lv_obj_set_* directly.

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.cpp:2093-2143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2093-L2143)
- [tab5_custom.cpp:2219-2275](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2219-L2275)
- [tab5_custom.cpp:2280-2306](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2280-L2306)
- [tab5_custom.cpp:2315-2361](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2315-L2361)
- [tab5_custom.cpp:1109-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1109-L1133)
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)

### Error Propagation and Safety
- Payload length checks: Reject oversized payloads to avoid OOM; log errors
- Null object guards: Early return if LVGL objects are uninitialized
- Safe string handling: strncpy with explicit null termination; strtok_r for in-place parsing
- Bounds checks: Validate indices before array access
- Graceful fallbacks: If SNTP time unavailable, use pushed short labels; if details missing, show loading status

**Section sources**
- [tab5_custom.cpp:339-344](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L344)
- [tab5_custom.cpp:384-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L389)
- [tab5_custom.cpp:800-807](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L800-L807)
- [tab5_custom.cpp:927-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L927-L960)
- [tab5_custom.cpp:1109-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1109-L1133)

## Dependency Analysis
- YAML services depend on C++ functions for parsing and LVGL updates
- C++ depends on LVGL framework and ESPHome font types
- YAML globals are consumed by both YAML lambdas and C++ context synchronization
- Gesture handling in YAML delegates to C++ to keep logic centralized

```mermaid
graph LR
A["tab5-api-logic.yaml"] --> B["tab5_custom.cpp"]
A --> C["tab5-globals.yaml"]
D["tab5-lvgl.yaml"] --> B
B --> E["LVGL Framework"]
B --> C
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.cpp:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L26)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.cpp:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L26)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)

## Performance Considerations
- Memory efficiency:
  - Use stack buffers (char buf[]) instead of std::string copies for large payloads
  - Avoid heap allocations in hot paths; prefer strtok_r and fixed-size arrays
  - Limit payload sizes with explicit checks and logging
- Rendering efficiency:
  - Skip redundant repaints by caching previous icon conditions
  - Suppress icon roll animations during layer transitions to reduce double repaints
  - Keep animations short and minimal amplitude to reduce frame cost
- CPU efficiency:
  - Minimize heavy operations in lambdas; delegate to C++
  - Use efficient sorting for small arrays (bubble sort for 5 elements)
  - Batch updates (bulk parsers) to reduce repeated UI work

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Silent truncation of long payloads: Enforced buffer sizes and explicit null termination; logs indicate oversized payloads
- LVGL not initialized: Guard checks prevent crashes; handlers return early if required objects are null
- Incorrect page title after bulk updates: Ensure refresh_forecast_page_title_ui is called after tile updates
- Gesture not paging: Verify gesture Y threshold and that no scrollable widget intercepts the gesture under the finger
- Mismatched mute/volume icons: Use centralized sync functions to keep dashboard and popup in sync

**Section sources**
- [tab5-custom.cpp:339-344](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L344)
- [tab5-custom.cpp:800-807](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L800-L807)
- [tab5-custom.cpp:950-960](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L950-L960)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-custom.cpp:1931-1955](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1931-L1955)

## Conclusion
The Tab5 HMI integrates ESPHome services with a robust C++ logic layer to centralize LVGL updates, parsing, and animations. YAML services act as thin adapters that validate inputs, set globals, and delegate complex work to C++. This separation improves maintainability, performance, and reliability on embedded hardware. Following the patterns documented here ensures consistent behavior, minimizes memory pressure, and keeps UI interactions responsive.