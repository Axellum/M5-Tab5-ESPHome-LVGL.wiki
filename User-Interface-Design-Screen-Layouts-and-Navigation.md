# Screen Layouts and Navigation

<cite>
**Referenced Files in This Document**
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [0002-single-page-swipe-navigation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [switches_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the single-page screen layout architecture that organizes the interface into functional areas rather than traditional multi-screen navigation. The main dashboard is a single 1280×720 page with three primary regions: an always-visible home area, a central rotating card, and a bottom region that toggles between weather forecasts and quick actions. Navigation uses swipe gestures for forecast windows, modal overlays for detailed controls, and contextual menus via long-press or tap patterns. State management preserves context across interactions, while animations and efficient rendering keep the experience responsive on embedded hardware.

## Project Structure
The UI is defined declaratively in LVGL YAML with logic centralized in C++. The dashboard lives on one page; overlays and separate game pages are isolated from the main flow. Global variables track state shared across components.

```mermaid
graph TB
A["page_main (1280x720)"] --> B["Home area<br/>clock, sensors, climate, moisture"]
A --> C["Central rotating card<br/>planning / rain / alerts / info"]
A --> D["Bottom region<br/>weather or switches"]
D --> E["Forecast layers<br/>hourly/daily"]
D --> F["Switches layer"]
A --> G["Overlays<br/>climate/light/tv/assistant/calendar/pots/console/alarm"]
H["Global state<br/>tab5-globals.yaml"] --> A
I["C++ helpers<br/>tab5_custom.h/.cpp"] --> A
```

**Diagram sources**
- [tab5-lvgl.yaml:12-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L163)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-lvgl.yaml:12-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L163)
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)

## Core Components
- Single-page dashboard: one LVGL page hosts all home automation features as layers and overlays.
- Central rotating card: cycles through planning, rain, alerts, and info panels automatically.
- Bottom region toggle: switches between weather forecast cards and Home Assistant control cards.
- Swipe pagination: horizontal swipes navigate forecast windows without wrapping.
- Modal overlays: near-fullscreen popups for climate, lights, TV remote, assistant, calendar, plant details, console, and alarm ring.
- Global state: shared flags and values coordinate visibility, rotation, and user context.

**Section sources**
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-globals.yaml:63-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L75)

## Architecture Overview
The system follows a push-only data model: Home Assistant pushes updates to ESPHome services, which parse payloads and update LVGL widgets directly. The dashboard remains stable even if connectivity drops.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant Cpp as "C++ Layer"
participant LV as "LVGL UI"
HA->>API : "Service call with payload"
API->>Cpp : "parse_and_update_*()"
Cpp->>LV : "Update labels/widgets"
LV-->>HA : "Last known state persists offline"
```

**Diagram sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)

## Detailed Component Analysis

### Main Dashboard Layout
- Always-visible home area: clock/date, indoor sensors, microphone status, compact climate card, plant moisture slots.
- Central rotating card: auto-cycles every 8 seconds among planning, rain graph, weather alerts, and info panel; pauses when navigating away from default forecast window.
- Bottom region: two layers (forecast vs switches), crossfaded via a dedicated button; forecast supports left/right swipe pagination across hourly and daily windows.

```mermaid
flowchart TD
Start(["User Interaction"]) --> CheckRegion{"Which region?"}
CheckRegion --> |Top/Home| HomeActions["Tap/Long-press actions<br/>alarm open, calendar open, mic mode"]
CheckRegion --> |Center| RotateCard["Auto-cycle panels<br/>pause on off-default window"]
CheckRegion --> |Bottom| ToggleLayer{"Forecast or Switches?"}
ToggleLayer --> |Forecast| SwipePages["Swipe left/right paginate<br/>non-wrapping 0..4"]
ToggleLayer --> |Switches| ControlCards["Direct HA actions per card"]
HomeActions --> End(["State preserved"])
RotateCard --> End
SwipePages --> End
ControlCards --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [tab5-lvgl.yaml:631-668](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L631-L668)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)

**Section sources**
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:244-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L329)
- [tab5-lvgl.yaml:631-668](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L631-L668)

### Swipe Navigation and Pagination
- Horizontal swipe on lower band navigates forecast windows (2 hourly + 3 daily). No wrap-around; past last window stays at end.
- Gesture handling delegates to C++ to avoid complex logic in YAML.
- Page title overlay shows current window family and range; rotation pauses outside default window.

```mermaid
sequenceDiagram
participant User as "User"
participant LV as "LVGL page_main"
participant Cpp as "handle_swipe_gesture()"
participant Layers as "Forecast layers"
participant UI as "Page title & bars"
User->>LV : "Swipe left/right (y >= 333)"
LV->>Cpp : "Pass gesture dir and point"
Cpp->>Layers : "Animate crossfade/swipe"
Cpp->>UI : "Update pagination dots and title"
Cpp-->>LV : "Set new forecast_page_index"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)

### Modal Overlays and Contextual Menus
- Climate popup: opened by tapping compact climate card; includes mode, temperature arc, and options.
- Light popup: long-press on light shortcut; brightness arc and color presets.
- TV remote popup: long-press on PC switch or dedicated button; sends commands via HA remote integration.
- Assistant popup: long-press on mic zone; STT transcription and Markdown response.
- Calendar popup: long-press on clock; monthly grid computed locally; HA enriches on demand.
- Plant details popup: long-press on moisture slots; fixed cards per sensor.
- Console overlay: dedicated button opens diagnostics and HA management with confirm overlays.
- Alarm ring overlay: highest z-order; stops via touch or voice wake word.

```mermaid
classDiagram
class OverlayManager {
+open(card, scrim)
+close(card)
+foreground(card)
}
class Popups {
+ClimatePopup
+LightPopup
+TVRemotePopup
+AssistantPopup
+CalendarPopup
+PotsPopup
+ConsoleSys
+AlarmRingOverlay
}
OverlayManager <|-- Popups : "shared animation helpers"
```

**Diagram sources**
- [tab5_custom.h:153-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L187)
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)

**Section sources**
- [screens.md:90-227](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L227)
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)
- [tab5_custom.h:153-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L153-L187)

### Bottom Region: Weather vs Switches
- Toggle via top-right house button; crossfade animation swaps visible layer.
- Forecast layer: 5 cards per window; each daily card doubles as a quick action button; shutter card has direction flip behavior.
- Switches layer: 5 dedicated cards with visible icons, state labels, and action buttons.

```mermaid
flowchart TD
Toggle["btn_control_ha"] --> ShowSwitches{"show_switches?"}
ShowSwitches --> |True| LayerSwitches["layer_switches visible"]
ShowSwitches --> |False| LayerForecast["layer_forecast_daily/hourly visible"]
LayerForecast --> Swipe["Swipe paginate windows"]
LayerSwitches --> Actions["Per-card HA actions"]
```

**Diagram sources**
- [tab5-lvgl.yaml:244-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L279)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)

**Section sources**
- [screens.md:55-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L55-L88)
- [tab5-lvgl.yaml:244-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L279)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)

### Central Rotating Card Logic
- Panels: planning (always), rain (conditional), MF alerts (conditional), info panel (conditional), HA alert slots (up to 4).
- Rotation interval controlled globally; pausing occurs when navigating away from default forecast window.
- Temporary override: tapping max/min temperature shows day schedule for 6 seconds then restores previous panel.

```mermaid
flowchart TD
Start(["Timer tick"]) --> SyncCtx["Sync globals -> ctx flags"]
SyncCtx --> NextPanel["advance_central_panel_rotator()"]
NextPanel --> ShowPanel{"Panel active?"}
ShowPanel --> |Yes| Render["Render wrapper + text/icons"]
ShowPanel --> |No| Skip["Skip inactive panel"]
Render --> End(["Next tick"])
Skip --> End
```

**Diagram sources**
- [tab5_custom.h:321-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L321-L356)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)

**Section sources**
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [tab5_custom.h:321-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L321-L356)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)

### State Management and Transitions
- Global variables track active page, forecast index, visibility flags, and feature states (e.g., show_switches, conversation_mode).
- Animations use consistent durations and offsets for panels, popups, swipes, and alerts to ensure smooth transitions.
- Inactivity timers return to main forecast page or close popups after idle periods.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> ForecastWindow : "swipe"
ForecastWindow --> ForecastWindow : "swipe"
ForecastWindow --> PopupOpen : "tap/long-press"
PopupOpen --> PopupClosed : "idle/close"
PopupClosed --> ForecastWindow : "resume"
ForecastWindow --> MainForecast : "inactivity reset"
```

**Diagram sources**
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)
- [tab5_custom.h:139-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L139-L142)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)

**Section sources**
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)
- [tab5_custom.h:139-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L139-L142)

### Guidelines for Adding New Sections
- Keep layout declarative in LVGL YAML; move logic to C++ helpers.
- Use global tokens for dimensions and styles to maintain consistency.
- Add new overlays as separate include files; manage visibility via hidden flags and animation helpers.
- For new bottom-region content, follow the existing layer pattern (forecast vs switches) and ensure crossfade toggling works.
- Respect swipe zones and avoid overlapping gesture areas unless explicitly handled.

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)

### Optimizing for Touch Interactions
- Limit swipe detection to lower band to prevent accidental triggers.
- Use invisible buttons over content to capture taps without altering visuals.
- Debounce frequent updates (e.g., brightness, volume, climate target) to reduce network calls and UI churn.
- Provide clear visual feedback with press animations and consistent timing.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [forecast_daily.yaml:48-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L61)
- [switches_card.yaml:47-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L47-L61)

## Dependency Analysis
- LVGL YAML declares UI structure and includes component templates.
- C++ layer provides parsing, animation, and state synchronization functions referenced by YAML lambdas.
- Global variables coordinate visibility and behavior across packages.
- Push-only data flow ensures UI updates are driven by HA events.

```mermaid
graph LR
YAML["tab5-lvgl.yaml"] --> CPP["tab5_custom.h/.cpp"]
YAML --> GLOBALS["tab5-globals.yaml"]
CPP --> GLOBALS
YAML --> COMPONENTS["ui_components/*.yaml"]
COMPONENTS --> YAML
```

**Diagram sources**
- [tab5-lvgl.yaml:12-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L163)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [tab5-lvgl.yaml:12-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L163)
- [tab5_custom.h:278-300](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L278-L300)
- [tab5-globals.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L13-L75)

## Performance Considerations
- Native LVGL avoids browser overhead; only changed widgets are invalidated.
- Global style objects reduce PSRAM fragmentation and allocations.
- Avoid rounded corners on transparent containers to minimize clipping costs.
- Use minimal padding on structural containers to reduce collision checks.
- Prefer targeted invalidation over full-screen repaints.
- Pre-allocate LVGL pools for games; zero allocation in hot loops.

**Section sources**
- [ui_design.md:7-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L7-L18)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

## Troubleshooting Guide
- If swipe pagination misbehaves, verify gesture zone and that forecast layers are not animated under hidden flags.
- If central rotation does not pause, ensure page title overlay is correctly managed when off-default window.
- If overlays do not close on idle, check inactivity timers and activity markers.
- For large layouts, review invalidation scope and avoid unnecessary radius on transparent objects.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.h:139-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L139-L142)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)

## Conclusion
The Tab5 dashboard uses a single-page architecture with functional areas, swipe-based navigation, and modal overlays to deliver a glanceable, responsive interface optimized for embedded hardware. State is centralized, animations are consistent, and rendering is efficient. Following the guidelines ensures maintainability and performance as new sections are added.

## Appendices

### Decision Reference: Single-Page Swipe Navigation
- The project intentionally avoids a tab bar; everything resides on one page with overlays and swipe gestures.
- Game consoles are isolated pages excluded from swipe navigation to prevent unintended access.

**Section sources**
- [0002-single-page-swipe-navigation.md:1-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L1-L30)