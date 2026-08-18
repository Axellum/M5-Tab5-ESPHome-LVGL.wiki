# Rendering Performance

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains rendering performance for the Tab5 LVGL-based interface with a focus on animation optimization, efficient redraws, color and graphics tuning, modal popups, swipe navigation, real-time data visualization, touch responsiveness, gesture recognition, and battery impact. It synthesizes the LVGL layout, style definitions, global state, and C++ helpers that drive animations, gestures, and UI updates.

## Project Structure
The dashboard is a single LVGL page (page_main) with layered components: home area, central rotating card, bottom region (weather or switches), and multiple overlays (popups). Styles are centralized to minimize allocations. Global variables coordinate state across YAML and C++. The C++ layer provides all LVGL updates via helper functions, ensuring safe, efficient, and consistent rendering.

```mermaid
graph TB
A["LVGL Page<br/>page_main"] --> B["Central Card Rotator"]
A --> C["Bottom Region<br/>Weather / Switches"]
A --> D["Overlays<br/>Popups & Console"]
E["Styles (tab5-styles.yaml)"] --> A
F["Globals (tab5-globals.yaml)"] --> A
G["C++ Helpers (tab5_custom.*)"] --> A
G --> B
G --> C
G --> D
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

## Core Components
- LVGL page and layers: page_main defines widgets, gesture handling, and includes for forecast daily/hourly, switches, console, and popups. Swipe gestures delegate to C++ for pagination and crossfade transitions.
- Style system: Centralized styles reduce per-widget allocations; glassmorphism uses gradients and borders rather than heavy effects.
- Globals: Shared state such as active_page, forecast_page_index, show_switches, and panel visibility flags coordinate UI behavior between YAML and C++.
- C++ helpers: All LVGL updates go through typed helpers (e.g., refresh_daily_forecast, animate_swipe_horizontal, animate_crossfade_layers, animate_popup_open/close), which encapsulate animations, state checks, and redraw logic.

Key performance implications:
- Single-page layout avoids full screen reloads; layers are toggled via hidden flags and opacity animations.
- Bulk parsing and atomic UI updates prevent intermediate redraws.
- Short, tuned animation durations reduce frame counts and perceived latency.

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)

## Architecture Overview
Data arrives from Home Assistant as compact payloads, parsed in C++, then applied to LVGL in one pass. Animations are short and purposeful: swipe transitions use horizontal slide + crossfade; popups fade in/out; alert banners slide-in; weather icons roll with staggered timing.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant CPP as "C++ Helpers"
participant LV as "LVGL Engine"
HA->>API : "tab5_maj_* services (bulk payloads)"
API->>CPP : "parse_and_update_* (in-place tokenization)"
CPP->>LV : "refresh_*_forecast() / update_*_ui()"
Note over CPP,LV : "Atomic updates, no intermediate redraws"
HA->>API : "Gesture triggers (YAML on_gesture)"
API->>CPP : "handle_swipe_gesture()"
CPP->>LV : "animate_swipe_horizontal() / animate_crossfade_layers()"
```

**Diagram sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

## Detailed Component Analysis

### Animation Optimization Techniques
- Frame rate control: LVGL runs from ESPHome loop; animations use short durations (e.g., swipe 200ms, popup open 150ms, close 110ms) to limit frames and improve responsiveness.
- Motion smoothing: Easing curves (ease_in/ease_out) and small offsets create fluid motion without heavy repaints.
- Efficient state transitions: Crossfade layers avoid sliding when content overlaps; swipe animations cancel previous animations to prevent conflicts.

```mermaid
flowchart TD
Start(["User Gesture"]) --> Detect["Detect direction & region"]
Detect --> Decide{"Forecast window?"}
Decide --> |Yes| Swipe["animate_swipe_horizontal(out,in,dir)"]
Decide --> |No| Crossfade["animate_crossfade_layers(out,in)"]
Swipe --> Update["Update page index & title"]
Crossfade --> Update
Update --> End(["Render complete"])
```

**Diagram sources**
- [tab5_custom.h:173-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L173-L182)
- [tab5_custom.cpp:2004-2097](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2004-L2097)
- [tab5_custom.cpp:2315-2355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2315-L2355)

**Section sources**
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [tab5_custom.cpp:2004-2097](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2004-L2097)
- [tab5_custom.cpp:2315-2355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2315-L2355)

### UI Component Rendering Strategies
- Lazy loading: Popups and overlays are hidden by default and shown only on interaction; inactive layers remain hidden to avoid unnecessary drawing.
- Virtual scrolling: Not used; instead, fixed slots (5-day/5-hour windows) are reused and updated in place.
- Efficient redraw regions: Layer toggling via LV_OBJ_FLAG_HIDDEN and opacity changes minimizes redraw scope; icon roll-in targets only changed icons.

Examples:
- Forecast pages reuse g_day_slots/g_hour_slots arrays; refresh functions update labels and icons conditionally.
- Central panel rotator hides non-active panels and animates only the active one.

**Section sources**
- [tab5-lvgl.yaml:631-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L631-L674)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.cpp:738-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L738-L764)

### Color and Graphics Optimization
- Palette usage: Centralized UIColor constants mirror YAML tokens; semantic colors ensure consistency and avoid hardcoding.
- Image compression: Custom fonts (IconeMeteo.ttf, MDI subsets) include only needed glyphs; chess pieces subset reduces font size.
- Font rendering efficiency: Small glyph sets and targeted sizes reduce memory and draw cost; Roboto Mono used for aligned Markdown tables in assistant responses.

Practical notes:
- Weather icons use two-layer composition with precise offsets; rolling animation only triggers when icon condition changes.
- Glassmorphism achieved via gradients and border opacities rather than expensive backdrop effects.

**Section sources**
- [tab5-styles.yaml:129-298](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L129-L298)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.h:591-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L591-L742)

### Modal Popup Performance
- Open/close animations: Fade-in (150ms) and fade-out (110ms) with scrim; closing hides both card and scrim automatically.
- Guard against re-entry: Close-if-open prevents flicker by checking visibility and ongoing animations.
- Foreground management: Popups moved to foreground to ensure correct z-order without extra redraws.

```mermaid
sequenceDiagram
participant User as "User"
participant YAML as "YAML Handlers"
participant CPP as "C++ Helpers"
participant LV as "LVGL"
User->>YAML : "Tap button"
YAML->>CPP : "animate_popup_open(card, scrim)"
CPP->>LV : "Fade scrim + card (ease_out)"
User->>YAML : "Tap overlay or ×"
YAML->>CPP : "animate_popup_close(card, scrim)"
CPP->>LV : "Fade out + hide (ease_in)"
```

**Diagram sources**
- [tab5-lvgl.yaml:253-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L253-L328)
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)
- [tab5_custom.h:153-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L168)

**Section sources**
- [tab5-lvgl.yaml:253-328](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L253-L328)
- [tab5_custom.cpp:1973-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1973-L2002)
- [tab5_custom.h:153-168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L168)

### Swipe Navigation Optimization
- Gesture routing: on_gesture delegates to handle_swipe_gesture based on y-region; ensures swipe only affects forecast layers.
- Transition strategy: Horizontal slide + crossfade; cancels prior animations to avoid visual artifacts.
- Title overlay: Non-default forecast pages show a page-title wrapper; rotation pauses while overlay is visible.

```mermaid
flowchart TD
GStart["on_gesture detected"] --> CheckY{"y >= 333?"}
CheckY --> |No| Ignore["Ignore (console only via button)"]
CheckY --> |Yes| Route["handle_swipe_gesture(dir, pt_y, ...)"]
Route --> UpdateLayers["animate_swipe_horizontal / update page index"]
UpdateLayers --> RefreshTitle["update_central_forecast_page_ui()"]
RefreshTitle --> EndG["Done"]
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

### Real-Time Data Visualization Techniques
- Bulk payload parsing: In-place tokenization avoids heap fragmentation; O(n) parse on string length.
- Atomic UI updates: After parsing, LVGL updates occur once per batch, preventing intermediate redraws.
- Conditional icon roll: Rolling animation only when icon condition changes, reducing unnecessary repaints.

```mermaid
flowchart TD
PStart["Receive bulk payload"] --> Parse["strtok_r split (hours/days)"]
Parse --> Validate{"Length OK?"}
Validate --> |No| Drop["Drop payload (OOM guard)"]
Validate --> |Yes| Apply["Apply to structs (cal_heures_data/cal_jours_data)"]
Apply --> Render["refresh_*_forecast()"]
Render --> Animate{"Icon changed?"}
Animate --> |Yes| Roll["animate_icon_roll_in(staggered)"]
Animate --> |No| Skip["Skip roll"]
Roll --> PRestore["Restore central rotator if applicable"]
Skip --> PRestore
```

**Diagram sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Touch Input Responsiveness and Gesture Recognition
- Gesture zone: Swipe recognized only in lower band (y ≥ 333); console opens via dedicated button to avoid accidental swipes.
- Delegation to C++: YAML handlers call C++ functions for complex logic, keeping YAML declarative and fast.
- Idle return: Auto-return to main forecast page after inactivity resets state without user action.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)
- [tab5_custom.h:129-151](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L129-L151)

### Battery Impact Considerations
- Short animations: Reduced duration and amplitude cut frame counts, lowering CPU and display power.
- Minimal redraws: Hidden layers and conditional updates avoid unnecessary repainting.
- Adaptive IMU polling: Tilt-controlled games increase polling rate only when active; rest uses lower frequency.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The LVGL page depends on styles, globals, and C++ helpers. YAML declares structure and events; C++ implements logic and animations.

```mermaid
graph LR
YAML["tab5-lvgl.yaml"] --> STY["tab5-styles.yaml"]
YAML --> GLB["tab5-globals.yaml"]
YAML --> CPPH["tab5_custom.h"]
YAML --> CPPE["tab5_custom.cpp"]
STY --> LV["LVGL Engine"]
GLB --> LV
CPPH --> LV
CPPE --> LV
```

**Diagram sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

**Section sources**
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-styles.yaml:302-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L446)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L197)
- [tab5_custom.cpp:571-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L672)

## Performance Considerations
- Prefer bulk payloads and atomic updates to minimize network and render overhead.
- Use centralized styles to reduce allocations and keep draw calls efficient.
- Keep animations short and meaningful; cancel conflicting animations promptly.
- Reuse widget slots and update only changed elements (e.g., icon roll only on change).
- Avoid heavy effects; simulate glassmorphism with gradients and borders.
- Gate LVGL updates behind boot_complete and API connected checks to prevent crashes during restarts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- NaN values during HA restarts: Ensure boot_complete and api.connected() before LVGL calls.
- Conflicting animations: Cancel prior animations before starting new ones (e.g., lv_anim_delete before animate_swipe_horizontal).
- Stale layer positions: Reset X and opacity when switching layers to avoid leftover states.
- Payload size limits: Reject oversized payloads to prevent OOM conditions.

**Section sources**
- [architecture.md:82-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L101)
- [tab5_custom.cpp:2004-2097](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2004-L2097)
- [tab5_custom.cpp:2315-2355](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2315-L2355)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

## Conclusion
The Tab5 LVGL interface achieves responsive rendering through a single-page architecture, centralized styles, and robust C++ helpers that manage animations, gestures, and data updates efficiently. By using bulk payloads, atomic UI updates, short animations, and careful redraw strategies, the system maintains smooth interactions while conserving battery. Modal popups, swipe navigation, and real-time visualizations are optimized for low latency and minimal resource usage.

[No sources needed since this section summarizes without analyzing specific files]