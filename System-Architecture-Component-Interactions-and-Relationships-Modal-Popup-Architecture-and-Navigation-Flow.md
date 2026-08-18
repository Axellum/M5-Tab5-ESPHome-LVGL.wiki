# Modal Popup Architecture and Navigation Flow

<cite>
**Referenced Files in This Document**
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the modal popup architecture and navigation flow across the application. It covers how modals are created, managed, and destroyed using the shared modal header and scrim components; how the central rotating card system coordinates between data sources and screens; how swipe gestures drive navigation between forecast windows; and how state is maintained for modal hierarchies and transitions between the dashboard and game screens. It also documents cleanup processes that ensure resources are released when modals close.

## Project Structure
The UI is a single-page dashboard with overlays (popups) layered on top. Popups share a consistent chrome:
- A full-width title bar via a reusable template
- A full-screen dark overlay (scrim) to dismiss or focus attention
- A centered modal card sized by shared tokens

Key files:
- Shared modal chrome: modal_header.yaml, modal_scrim.yaml
- Dashboard layout and gesture routing: tab5-lvgl.yaml
- Central rotation and swipe logic: tab5_custom.cpp
- Global state for pages, popups, and rotator: tab5-globals.yaml
- Documentation of architecture and screens: docs/architecture.md, docs/screens.md
- Design decision for unified modal chrome: docs/decisions/0009-modal-shell-header.md

```mermaid
graph TB
subgraph "Dashboard"
P["page_main"]
end
subgraph "Modal Chrome"
H["modal_header.yaml"]
S["modal_scrim.yaml"]
end
subgraph "Popups"
C["climate_popup.yaml"]
CAL["calendar_popup.yaml"]
end
P --> C
P --> CAL
C --> H
C --> S
CAL --> H
CAL --> S
```

**Diagram sources**
- [tab5-lvgl.yaml:12-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L36)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

## Core Components
- modal_header.yaml: Provides a compact, full-width title bar with icon, title label, and a close button. Vertical alignment is handled by LVGL so offsets cannot drift. The close button executes a provided lambda to close the modal.
- modal_scrim.yaml: A full-screen button that dims the background and closes the modal on tap. Opacity is passed as a variable to support stacking (top-level vs nested).
- Central rotating card: A small area that auto-rotates among planning, rain, alerts, and info panels. Rotation pauses outside the default forecast window and can be temporarily overridden by user taps.
- Swipe gesture handling: Horizontal swipes in the lower screen region navigate through forecast windows and switch between hourly/daily layers with crossfade animations.

**Section sources**
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [modal_scrim.yaml:1-7](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L7)
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [architecture.md:155-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L160)

## Architecture Overview
The dashboard is a single LVGL page. All home automation features live as overlays or layers on this page. Games use separate pages isolated from the dashboard flow. Modals follow a uniform pattern: include the shared header and scrim, then render content below the header. State is centralized in globals to coordinate between UI events, scripts, and C++ handlers.

```mermaid
sequenceDiagram
participant U as "User"
participant L as "LVGL Layer"
participant G as "Globals"
participant C as "C++ Logic"
participant M as "Modal (Header+Scrim)"
U->>L : Tap/Long-press/Swipe
L->>C : Route event (gesture or widget action)
C->>G : Read/Update state (page index, popup flags)
C->>M : Show/Hide modal (animate_popup_open/close)
M-->>U : Visual feedback (header + scrim + card)
U->>M : Tap scrim or close button
M->>C : Close callback
C->>G : Update state (hide modal, reset)
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:2150-2172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2172)
- [tab5_globs:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)

## Detailed Component Analysis

### Modal Header and Scrim
- Header: Fixed geometry, left-aligned icon and title, right-aligned close button. The close action is injected via a lambda parameter, enabling each popup to define its own close behavior without duplicating chrome code.
- Scrim: Full-screen button with configurable opacity. Tapping it triggers the same close lambda used by the header’s close button, ensuring consistent dismissal semantics. Nested popups use a lower scrim opacity to stack visually over an already-dimmed screen.

```mermaid
flowchart TD
Start(["Popup Open"]) --> IncludeH["Include modal_header"]
IncludeH --> IncludeS["Include modal_scrim"]
IncludeS --> Render["Render modal card below header"]
Render --> UserTap{"User taps?"}
UserTap --> |Scrim| CloseS["Execute close_lambda"]
UserTap --> |Close Button| CloseB["Execute close_lambda"]
CloseS --> Animate["animate_popup_close(card, scrim)"]
CloseB --> Animate
Animate --> Cleanup["Set hidden, reset opacity/scale"]
Cleanup --> End(["Closed"])
```

**Diagram sources**
- [modal_header.yaml:45-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [tab5_custom.cpp:2166-2172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2166-L2172)

**Section sources**
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)
- [modal_header.yaml:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L23)
- [modal_scrim.yaml:1-7](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L7)

### Central Rotating Card System
- Purpose: Displays planning, rain, alerts, and info panels in a rotating carousel. Rotation runs every 8 seconds but pauses when the user navigates away from the default forecast window.
- Temporary override: Tapping temperature values on forecast cards shows a specific day’s schedule for 6 seconds, then restores the previous panel.
- Integration: The rotator updates labels and visibility based on global flags (e.g., has_alerts, has_rain, has_info) and interacts with the forecast layer to pause/resume rotation.

```mermaid
stateDiagram-v2
[*] --> Planning
Planning --> Rain : "has_rain == true"
Planning --> Alerts : "has_alerts == true"
Planning --> Info : "has_info == true"
Rain --> Planning : "timer tick"
Alerts --> Planning : "timer tick"
Info --> Planning : "timer tick"
Planning --> TempOverride : "tap temp on forecast card"
TempOverride --> Planning : "6s elapsed"
```

**Diagram sources**
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [tab5-globals.yaml:79-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L87)

**Section sources**
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

### Swipe Gesture Handling and Forecast Navigation
- Gesture detection: The dashboard registers a gesture handler that reads touch point and direction, then delegates to C++ to process swipe-based pagination.
- Pagination rules: Swiping left/right cycles through five forecast windows (two hourly, three daily). Wrapping is non-circular within daily windows; certain directions jump back to the start of the daily set rather than looping fully.
- Layer switching: When crossing between hourly and daily layers, a horizontal swipe animation with crossfade is applied; otherwise, the update is instantaneous.

```mermaid
sequenceDiagram
participant U as "User"
participant L as "LVGL"
participant C as "handle_swipe_gesture()"
participant A as "apply_forecast_page()"
participant V as "Layers"
U->>L : Swipe in lower band
L->>C : dir, y, current page index
C->>C : Validate zone and direction
C->>C : Compute new page (non-wrapping rules)
C->>A : old_page, new_page, direction
A->>V : Refresh data if needed
A->>V : animate_swipe_horizontal(out, in, dir)
V-->>U : Visible transition to new window
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1136-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1193)

**Section sources**
- [architecture.md:155-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L160)
- [tab5_custom.cpp:1136-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1193)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)

### Modal Popups: Climate and Calendar
- Climate popup: Near-fullscreen modal with three glass cards (Mode, Temperature, Options). Uses shared header and scrim. Interactions update optimistic UI state and call Home Assistant services with debouncing.
- Calendar popup: Near-fullscreen monthly grid with local date computation and HA enrichment on demand. Includes a nested day-detail sub-popup with a lower-opacity scrim to stack visually. Both use the shared header and close via the same animation helpers.

```mermaid
classDiagram
class ModalChrome {
+include("modal_header")
+include("modal_scrim")
+close_lambda()
}
class ClimatePopup {
+open()
+update_mode()
+set_temperature()
+toggle_options()
}
class CalendarPopup {
+open()
+render_month()
+open_day_detail()
+close_all()
}
ModalChrome <|-- ClimatePopup
ModalChrome <|-- CalendarPopup
```

**Diagram sources**
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [screens.md:90-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L124)
- [screens.md:127-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L127-L139)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)

### Navigation Between Dashboard and Game Screens
- Dashboard remains a single page; games are isolated fullscreen pages not reachable by swipe. Entry to games is via a dedicated selector page opened by tapping a specific control. Exit returns cleanly to the dashboard.
- This separation ensures game pages do not interfere with dashboard state or modal hierarchies and avoid unnecessary redraw costs when inactive.

```mermaid
graph LR
D["Dashboard (page_main)"] --> |Tap greenhouse temp| A["Arcade Selector (page_arcade)"]
A --> |Select game| G["Game Page (skip:true)"]
G --> |Quit| A
A --> |Back| D
```

**Diagram sources**
- [architecture.md:224-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L237)
- [screens.md:263-286](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L263-L286)

**Section sources**
- [architecture.md:224-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L237)
- [screens.md:263-286](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L263-L286)

### State Management for Modal Hierarchies
- Globals track active page indices, popup visibility flags, rotator state, and context for calendar and assistant popups. These variables are read/written by YAML lambdas, scripts, and C++ functions to keep UI and logic synchronized.
- Example states:
  - forecast_page_index: Current forecast window
  - show_switches: Toggle between weather and switches views
  - assist_popup_open: Whether the voice assistant popup is open
  - cal_view_year/month, cal_detail_date: Calendar navigation and detail context

```mermaid
flowchart TD
S["State Change"] --> UpdateG["Update globals"]
UpdateG --> TriggerUI["Trigger UI update (script/C++)"]
TriggerUI --> Render["Re-render affected widgets"]
Render --> NextEvent["Await next interaction"]
```

**Diagram sources**
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)
- [tab5-globals.yaml:149-175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L175)

**Section sources**
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)
- [tab5-globals.yaml:149-175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L175)

## Dependency Analysis
- UI components depend on shared templates (header, scrim) and global tokens for sizing and positioning.
- Gesture handling depends on LVGL events routed to C++ logic, which manipulates layers and animations.
- Popups depend on scripts and lambdas to open/close and update state; they rely on C++ animation helpers for consistent transitions.
- Central rotation depends on global flags and timers to cycle panels and respond to user overrides.

```mermaid
graph TB
LV["tab5-lvgl.yaml"] --> Cpp["tab5_custom.cpp"]
Cpp --> Anim["Animation Helpers"]
LV --> Mods["Popups (YAML)"]
Mods --> Header["modal_header.yaml"]
Mods --> Scrim["modal_scrim.yaml"]
Cpp --> G["tab5-globals.yaml"]
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [screens.md:11-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L11-L22)

## Performance Considerations
- Reuse of shared modal chrome reduces duplication and keeps rendering predictable.
- Instant open/close animations minimize perceived latency for modals.
- Swipe animations are tuned for responsiveness, avoiding double animations when layers already move.
- Central rotation uses short durations to keep pace with frequent updates.
- Games are isolated pages to avoid walking hidden widget trees during dashboard redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Swipe not paging: Ensure the gesture occurs in the lower band (y threshold) and direction is left/right; verify LVGL gesture delivery and scrollable children under the finger.
- Modal not closing: Confirm close_lambda is wired in both header and scrim; check that animate_popup_close is called and that objects are set hidden afterward.
- Rotation paused unexpectedly: Check if the user navigated away from the default forecast window; rotation resumes when returning to the main window.
- Stacked popups dimming too much: Nested popups use a lower scrim opacity; ensure the correct scrim_opa is passed for sub-popups.

**Section sources**
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:2150-2172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2150-L2172)
- [calendar_popup.yaml:190-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L190-L211)

## Conclusion
The application uses a unified modal architecture built around shared header and scrim components, ensuring consistent UX and simplified maintenance. The central rotating card system orchestrates multiple data sources while respecting user interactions. Swipe gestures provide intuitive navigation within forecast windows, and state is centralized to coordinate UI and logic across the dashboard and game screens. Clean-up routines guarantee resources are released promptly when modals close, maintaining performance and stability.

[No sources needed since this section summarizes without analyzing specific files]