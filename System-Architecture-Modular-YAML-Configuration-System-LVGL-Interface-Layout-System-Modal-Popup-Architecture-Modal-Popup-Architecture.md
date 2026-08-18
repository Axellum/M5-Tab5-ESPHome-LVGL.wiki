# Modal Popup Architecture

<cite>
**Referenced Files in This Document**
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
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
This document explains the modal popup system architecture used across the Tab5 interface. It covers layered popup management (header, scrim, content), z-index and stacking behavior, animation-driven open/close flows, touch event handling for dismiss actions, consistent styling patterns, and the specific implementations of several popups: climate control with an arc thermostat, light management with brightness controls, TV remote interface, plant monitoring details, calendar view with a day sub-popup, voice assistant overlay, and alarm configuration dialog. It also addresses performance considerations when multiple popups are active and memory optimization techniques.

## Project Structure
The modal system is built from reusable shell components and per-feature popups:
- Shell components
  - Header bar: icon, title, close button
  - Scrim: full-screen backdrop that captures taps to close
- Feature popups: each includes the header and scrim via include directives and defines its own content area
- Root page wiring: triggers to open popups live in the main LVGL layout file

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>Root page / triggers"] --> B["modal_scrim.yaml<br/>Full-screen tap-to-close"]
A --> C["modal_header.yaml<br/>Icon + Title + Close"]
A --> D["climate_popup.yaml"]
A --> E["light_popup.yaml"]
A --> F["tv_remote_popup.yaml"]
A --> G["calendar_popup.yaml"]
A --> H["assistant_popup.yaml"]
A --> I["alarm_popup.yaml"]
A --> J["pots_popup.yaml"]
A --> K["alarm_ring_overlay.yaml"]
```

**Diagram sources**
- [tab5-lvgl.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L57)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [pots_popup.yaml:17-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L38)
- [alarm_ring_overlay.yaml:33-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L44)

**Section sources**
- [tab5-lvgl.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L57)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

## Core Components
- Modal header
  - Provides a fixed-height header with left icon, centered or left-aligned title label, and a right-side close button.
  - Uses variables for icon glyph, color, title text, title label id, close button id, and a close lambda.
  - Body content starts below the header with a defined vertical offset to ensure consistent spacing.
- Modal scrim
  - Full-screen button covering the entire display with configurable opacity.
  - Captures short clicks and invokes a provided close lambda to dismiss the popup.
  - Supports stacking by allowing lower-opacity scims for nested sub-popups.

Key behaviors:
- Consistent geometry ensures all popups share the same header height and body start position.
- Dismissal is centralized through the scrim and header close button, both calling a close lambda.

**Section sources**
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)

## Architecture Overview
The modal system uses a layered approach:
- Layer 1: Scrim (background dimming and tap-to-dismiss)
- Layer 2: Modal card (content container with header and body)
- Layer 3: Optional sub-popups (e.g., calendar day detail) stacked above with a lighter scrim

Z-index and stacking:
- Each popup is a top-level object with full-screen dimensions; they are shown/hidden rather than created/destroyed at runtime.
- Sub-popups use a reduced scrim opacity to visually indicate hierarchy while keeping the parent visible underneath.
- The alarm ring overlay is intentionally not a standard modal card; it sits on top of everything and uses the project’s shared scrim for dismissal.

Animation model:
- Opening/closing is driven by a common animation function invoked from close lambdas.
- Popups are toggled via hidden/style changes coordinated by scripts and lambdas, ensuring smooth transitions without duplicating animation code.

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Scrim"
participant P as "Popup Card"
participant H as "Header Close"
participant A as "animate_popup_close()"
U->>S : Tap scrim
S-->>A : Invoke close_lambda
A-->>P : Hide/transition out
Note over P,A : Same flow for header close button
```

**Diagram sources**
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [climate_popup.yaml:34-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L46)
- [light_popup.yaml:29-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L29-L41)
- [tv_remote_popup.yaml:30-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L30-L42)
- [calendar_popup.yaml:32-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L32-L44)
- [assistant_popup.yaml:24-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L24-L37)
- [alarm_popup.yaml:33-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L33-L44)
- [pots_popup.yaml:26-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L38)

**Section sources**
- [calendar_popup.yaml:190-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L211)
- [alarm_ring_overlay.yaml:1-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L31)

## Detailed Component Analysis

### Climate Control Popup (Arc Thermostat)
- Layout: Three glass cards — Mode, Temperature, Options.
- Arc thermostat: Adjustable arc with min/max range, center target label, and ± buttons with debounced updates.
- Optimistic UI: Immediate local state update before Home Assistant service calls; recoloring script keeps icons in sync.
- Header and scrim: Standard modal shell with close lambda invoking animation-based close.

```mermaid
flowchart TD
Start(["Arc value change"]) --> UpdateLocal["Update local target temp"]
UpdateLocal --> UpdateUI["Refresh target label and arc indicator"]
UpdateUI --> Debounce["Debounce timer"]
Debounce --> |Timeout| CallHA["Call Home Assistant service"]
CallHA --> End(["Done"])
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)

**Section sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)

### Light Management Popup (Brightness Controls)
- Layout: Three glass cards — Bulb selector, Brightness, Colors.
- Brightness arc: Live percentage label, adjustable arc, and preset shortcuts; updates are debounced to avoid excessive service calls.
- Color presets: Grid of color buttons using a shared template for consistency.
- Header and scrim: Standard modal shell with close lambda.

```mermaid
sequenceDiagram
participant U as "User"
participant A as "Brightness Arc"
participant L as "Label"
participant D as "Debounce Script"
participant HA as "Home Assistant"
U->>A : Drag knob
A-->>L : Update % label immediately
A-->>D : Execute debounce
D-->>HA : Send turn_on with brightness after delay
```

**Diagram sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [light_popup.yaml:192-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L192-L271)

**Section sources**
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)

### TV Remote Interface
- Layout: Symmetric grid with three columns and a bottom action row.
- Controls: Directional pad, OK, transport controls, volume rocker with mute, power/source/menu.
- App shortcuts: Bottom row launches apps via a Home Assistant script; source selection is limited to TV/HDMI.
- Header and scrim: Standard modal shell with close lambda.

```mermaid
graph LR
U["User"] --> R["Remote Buttons"]
R --> S["Home Assistant Services"]
S --> T["TV Remote Entity"]
R --> APP["App Shortcuts"]
APP --> SCRIPT["tab5_tv_app Script"]
SCRIPT --> T
```

**Diagram sources**
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:336-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L336-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)

**Section sources**
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [tv_remote_popup.yaml:149-245](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L149-L245)
- [tv_remote_popup.yaml:336-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L336-L414)
- [tv_remote_popup.yaml:434-527](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L434-L527)

### Plant Monitoring Popup
- Layout: Five fixed plant detail cards showing moisture status, metrics (EC, lux, temperature, battery), and dynamic coloring based on sensor values.
- Data flow: Continuous updates via UI helper functions; no explicit open-time synchronization required.
- Header and scrim: Standard modal shell with close lambda.

**Section sources**
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)

### Calendar View
- Layout: Monthly grid with navigation (previous/next month, today), weekday headers, and a legend.
- Sub-popup: Day detail appears as a smaller modal over the calendar with a lighter scrim.
- Data strategy: Local rendering with optional HA enrichment; caching and prefetching reduce network load.

```mermaid
sequenceDiagram
participant U as "User"
participant M as "Month Grid"
participant D as "Day Detail Popup"
participant S as "Scrim"
U->>M : Tap cell
M-->>D : Show day detail
U->>S : Tap scrim
S-->>D : Close day detail
U->>S : Tap scrim again
S-->>M : Close calendar
```

**Diagram sources**
- [calendar_popup.yaml:43-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L101)
- [calendar_popup.yaml:190-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L211)

**Section sources**
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [calendar_popup.yaml:190-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L211)

### Voice Assistant Overlay
- Layout: Left settings panel (LLM mode, wake word, text size, mute/volume) and right panels for request/response with scrolling support.
- Interaction: Opens via long press on the mic zone or voice trigger; closes via scrim, close button, or explicit close action.
- Header and scrim: Standard modal shell with close lambda bound to assistant-specific close script.

**Section sources**
- [assistant_popup.yaml:1-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L37)
- [assistant_popup.yaml:39-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L39-L229)
- [assistant_popup.yaml:231-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L363)
- [tab5-lvgl.yaml:42-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L42-L57)

### Alarm Configuration Dialog
- Layout: Two-column configuration with activation/time, days, modes, lead times, next alarm preview, sound selection, repetition, and announcements.
- Action bar: Test alarm, stop, and close actions.
- Header and scrim: Standard modal shell with close lambda bound to alarm-specific close script.

**Section sources**
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [alarm_popup.yaml:46-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L424)
- [alarm_popup.yaml:456-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L456-L772)

### Alarm Ring Overlay
- Purpose: Full-screen alert layer above all modals during ringing; uses the shared scrim for tap-to-stop.
- Design: Large time display, clear stop/snooze buttons, minimal text for quick recognition.
- Behavior: Not part of the normal modal stack; excluded from auto-dismiss logic to ensure it remains until explicitly handled.

**Section sources**
- [alarm_ring_overlay.yaml:1-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L31)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)

## Dependency Analysis
- Shared shell dependencies
  - All popups include modal_scrim.yaml and modal_header.yaml to enforce consistent chrome and dismissal behavior.
  - Close lambdas call a common animation function to hide popups, centralizing transition logic.
- Trigger dependencies
  - Root page (tab5-lvgl.yaml) wires user interactions to open scripts or services that show specific popups.
- Content dependencies
  - Feature popups depend on Home Assistant services/scripts for state changes (e.g., climate, lights, TV, alarms).
  - Some popups rely on local calculations (calendar grid) and optional HA enrichment.

```mermaid
graph TB
L["tab5-lvgl.yaml"] --> O1["Open Scripts/Services"]
O1 --> P1["climate_popup.yaml"]
O1 --> P2["light_popup.yaml"]
O1 --> P3["tv_remote_popup.yaml"]
O1 --> P4["calendar_popup.yaml"]
O1 --> P5["assistant_popup.yaml"]
O1 --> P6["alarm_popup.yaml"]
P1 --> SH["modal_scrim.yaml"]
P1 --> HD["modal_header.yaml"]
P2 --> SH
P2 --> HD
P3 --> SH
P3 --> HD
P4 --> SH
P4 --> HD
P5 --> SH
P5 --> HD
P6 --> SH
P6 --> HD
```

**Diagram sources**
- [tab5-lvgl.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L57)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [light_popup.yaml:20-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L41)
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)

**Section sources**
- [tab5-lvgl.yaml:12-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L57)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

## Performance Considerations
- Reuse of shell components
  - Including modal_scrim.yaml and modal_header.yaml avoids duplication and reduces memory footprint.
- Hidden objects instead of recreation
  - Popups are pre-defined and toggled via hidden/style changes, minimizing allocation/deallocation overhead.
- Debouncing frequent updates
  - Brightness and temperature adjustments debounce rapid inputs to limit Home Assistant service calls and UI repaints.
- Optimistic UI updates
  - Immediate local state changes provide responsive feedback before network round-trips complete.
- Stacking with reduced opacity
  - Sub-popups use a lighter scrim to maintain context without re-rendering heavy backgrounds.
- Avoiding unnecessary layouts
  - Fixed geometries and non-scrollable containers reduce layout recalculations.
- Centralized animations
  - Common close/open animation functions prevent redundant animation code and keep transitions efficient.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Scrim does not dismiss popup
  - Verify the scrim includes a valid close_lambda and that the popup’s close handler invokes the animation function.
- Header close button unresponsive
  - Ensure the header include receives a correct close_btn_id and close_lambda.
- Sub-popup not closing properly
  - Confirm the sub-popup scrim has a lower scrim_opa and its close_lambda targets the sub-popup id only.
- Excessive network calls on slider/arc changes
  - Check that debounce scripts are executed on value changes and that UI labels update locally first.
- Alarm ring overlay persists unexpectedly
  - Ensure the overlay is closed via dedicated stop/snooze handlers and not subject to auto-dismiss rules.

**Section sources**
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [calendar_popup.yaml:190-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L211)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [alarm_ring_overlay.yaml:16-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L16-L28)

## Conclusion
The modal popup system achieves consistency and efficiency through shared shell components, standardized dismissal via scims and headers, and centralized animation-driven transitions. Each feature popup composes these primitives to deliver specialized interfaces—climate control with an arc thermostat, light management with brightness controls, a TV remote interface, plant monitoring details, a calendar with a day sub-popup, a voice assistant overlay, and an alarm configuration dialog. By leveraging hidden objects, debounced updates, optimistic UI, and careful stacking with varied scrim opacities, the system maintains responsiveness and low memory usage even with multiple simultaneous popups.