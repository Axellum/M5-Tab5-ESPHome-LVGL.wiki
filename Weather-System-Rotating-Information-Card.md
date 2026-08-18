# Rotating Information Card

<cite>
**Referenced Files in This Document**
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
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
This document explains the central rotating information card that cycles through weather-related content: planning, short-term rain forecast, Météo-France alerts, and an info panel (calendar recap or alert banner). It covers rotation timing, data sources from Home Assistant, transition animations, user interactions for manual navigation, caching strategies to minimize network requests, offline behavior, and performance optimizations for smooth rendering on the embedded device.

## Project Structure
The rotating card is implemented across LVGL UI definitions, ESPHome scripts, C++ logic, and Home Assistant packages:
- LVGL layout defines the main page and gesture handling that delegates swipe logic to C++.
- ESPHome globals track active panels and flags for available content types.
- ESPHome scripts drive the 8-second auto-rotation and temporary overrides.
- C++ implements panel visibility, transitions, and integration with HA push services.
- Home Assistant packages provide calendar enrichment, alert dismissal, and health monitoring.

```mermaid
graph TB
subgraph "Device (ESPHome + LVGL)"
LVGL["LVGL Layout<br/>tab5-lvgl.yaml"]
Globals["Globals<br/>tab5-globals.yaml"]
Scripts["Scripts<br/>tab5-scripts.yaml"]
Cpp["C++ Logic<br/>tab5_custom.cpp"]
end
subgraph "Home Assistant"
CalPkg["Calendar Package<br/>tab5_calendar.yaml"]
AlertPkg["Alerts Package<br/>tab5_alerts.yaml"]
HealthPkg["Health Package<br/>tab5_health.yaml"]
end
LVGL --> Scripts
Scripts --> Cpp
Cpp --> Globals
Scripts --> Cpp
CalPkg --> Cpp
AlertPkg --> Cpp
HealthPkg -.-> Cpp
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

## Core Components
- Central rotator context and panel visibility are managed in C++, which tracks which panels are active (planning, rain, MF alerts, info, up to four HA alert slots) and advances between them.
- The 8-second auto-rotation is implemented as a restartable script that checks conditions (light on, not showing temporary planning or vocal response, default forecast window) before advancing.
- Globals define flags like has_rain, has_alerts, has_info, and per-HA-alert slot presence, plus current_central_panel and temporary override flags.
- LVGL pages capture gestures and delegate to handle_swipe_gesture(), which updates the central card area when swiping away from the default forecast window.

Key responsibilities:
- Rotation scheduling and guard conditions: tab5-scripts.yaml
- Panel state and transitions: tab5_custom.cpp
- Flags and persistent state: tab5-globals.yaml
- Gesture routing and overlay title: tab5-lvgl.yaml

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Architecture Overview
The system uses a push-only architecture: Home Assistant pushes updates via ESPHome API services to the device, which immediately refreshes the relevant UI components. The central card rotates among panels based on availability flags and user interactions.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Script<br/>tab5-scripts.yaml"
participant CPP as "C++ Logic<br/>tab5_custom.cpp"
participant LV as "LVGL UI<br/>tab5-lvgl.yaml"
HA->>ESP : Push payload (weather/calendar/alerts/info)
ESP->>CPP : Update globals and call sync/refresh functions
CPP->>LV : Show/hide panels, apply transitions
ESP->>ESP : Auto-rotate every 8s if conditions met
ESP->>CPP : Advance to next active panel
CPP->>LV : Animate transition between panels
```

**Diagram sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Detailed Component Analysis

### Rotation Mechanism
- Timing: 8 seconds interval, restartable to reset on interaction or update.
- Guard conditions: backlight on, not temporarily showing day schedule or vocal response, and only on the default forecast window (page index equals the default).
- Advancement: selects next active panel by scanning available panels (rain, MF alerts, info, HA alert slots), then triggers a visual transition.

```mermaid
flowchart TD
Start(["Auto-rotator tick"]) --> CheckLight["Check light is on"]
CheckLight --> |No| Wait["Wait until next tick"]
CheckLight --> |Yes| CheckTemp["Not showing temp planning or vocal response?"]
CheckTemp --> |No| Wait
CheckTemp --> |Yes| CheckPage["On default forecast window?"]
CheckPage --> |No| Wait
CheckPage --> |Yes| SyncCtx["Sync context with globals"]
SyncCtx --> Advance["Advance to next active panel"]
Advance --> Transition["Animate transition"]
Transition --> Restart["Restart timer"]
```

**Diagram sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

### Data Sources and Integration
- Planning: Derived locally from daily forecast data pushed via bulk service; used to build two-line planning text shown in the central card.
- Rain forecast: Short-term 1-hour graph sourced from Météo-France via HA service calls pushing 9 intensity points at specific minute marks.
- Weather alerts: Météo-France vigilance types and severity pushed via alert service; overall level also colors the date under the clock.
- Info panel: Pushed via info service; can be a 3-day calendar recap or a single-line alert banner. Dismissed locally with id tracking to ignore re-pushes until new id arrives.
- Calendar events: Enriched monthly and daily via calendar package; month codes and hours pushed on demand; details pushed on tap.

```mermaid
graph LR
HA_Cal["HA Calendar Package<br/>tab5_calendar.yaml"] --> |Push monthly/day payloads| CPP
HA_Alerts["HA Alerts Package<br/>tab5_alerts.yaml"] --> |Push alert banners & dismissals| CPP
HA_Weather["HA Weather Services"] --> |Push hourly/daily/rain/alerts| CPP
CPP --> LV["LVGL Panels<br/>Central Card"]
```

**Diagram sources**
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5_api_logic_yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

**Section sources**
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)

### Transition Animations
- Panel transitions use LVGL animation helpers to slide out the current panel and slide in the next one.
- The transition function receives both outgoing and incoming panel wrappers and applies consistent timing and easing.

```mermaid
sequenceDiagram
participant S as "Script<br/>tab5-scripts.yaml"
participant C as "C++<br/>tab5_custom.cpp"
participant L as "LVGL<br/>tab5-lvgl.yaml"
S->>C : advance_central_panel_rotator()
C->>C : select next active panel
C->>L : transition_widgets(out_obj, in_obj)
L-->>C : animation completes
C->>S : update current_central_panel
```

**Diagram sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

**Section sources**
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)

### User Interaction Patterns
- Swipe navigation: Swiping left/right changes forecast windows and replaces the central card with a page-title overlay; rotation pauses while off the default window.
- Temporary planning override: Tapping max/min temperature on any bottom forecast card interrupts rotation for 6 seconds to show that day’s opening-hours text, then restores previous panel.
- Dismiss actions: Tapping info panel or HA alert slots dismisses them immediately; ids are stored locally to ignore subsequent re-pushes until new ids arrive.

```mermaid
flowchart TD
TapTemp["Tap forecast temp"] --> PauseRot["Pause rotation"]
PauseRot --> ShowPlan["Show day schedule for 6s"]
ShowPlan --> Restore["Restore previous panel"]
TapInfo["Tap info panel"] --> DismissInfo["Dismiss info immediately"]
TapHA["Tap HA alert slot"] --> DismissSlot["Dismiss slot immediately"]
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_scripts_yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_alerts_yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)

**Section sources**
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)

### Caching Strategies
- Calendar month cache: Monthly codes and hours are cached per month and cleared on open; details are fetched on tap for selected days.
- Day detail cache: When opening day detail, firmware first tries a cached month detail; if unavailable, it shows loading state and fetches details from HA.
- Dismiss tracking: Local storage of dismissed ids prevents repeated display of the same alert/info until a new id is pushed.

```mermaid
flowchart TD
OpenMonth["Open calendar month"] --> ClearCache["Clear month cache"]
ClearCache --> FetchMonth["Fetch month codes/hours"]
FetchMonth --> CacheMonth["Cache month data"]
TapDay["Tap day"] --> TryCached["Try cached day detail"]
TryCached --> |Found| RenderDetail["Render detail"]
TryCached --> |Not found| FetchDetail["Fetch day detail from HA"]
FetchDetail --> RenderDetail
```

**Diagram sources**
- [tab5_calendar_yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_scripts_yaml:690-716](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L690-L716)

**Section sources**
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5-scripts.yaml:690-716](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L690-L716)

### Offline Behavior
- Push-only design: If push stops, the screen freezes silently without error; health automations monitor primary instance status, unexpected reboots, and ESPHome API connectivity.
- Calendar grid works offline using SNTP time; calendar enrichment is on-demand and shows “Home Assistant offline” states when needed.
- Alarm functionality relies on local SNTP and cached work hours; ringtone synthesis is local.

```mermaid
stateDiagram-v2
[*] --> Online
Online --> Offline : "API disconnected > 2 min"
Offline --> Online : "API reconnected"
Note right of Offline : "Screen freezes; no pull fallback"
```

**Diagram sources**
- [tab5_health_yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [screens.md:127-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L127-L139)

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [screens.md:127-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L127-L139)

### Performance Optimizations
- Minimal invalidation: Icon condition change detection avoids unnecessary redraws when payloads repeat the same condition.
- Preallocated LVGL pool: Zero allocation during ticks ensures smooth rendering.
- Efficient payload parsing: Bulk payloads are parsed and applied directly to UI slots; size limits prevent oversized messages.
- Local computations: Calendar grid and planning lines are computed locally where possible to reduce network calls.

```mermaid
flowchart TD
Payload["Receive payload"] --> Parse["Parse bulk payload"]
Parse --> Apply["Apply to UI slots"]
Apply --> CheckIcon{"Icon changed?"}
CheckIcon --> |No| SkipRedraw["Skip redraw"]
CheckIcon --> |Yes| Redraw["Trigger LVGL redraw"]
Redraw --> End["Render complete"]
SkipRedraw --> End
```

**Diagram sources**
- [tab5_custom_cpp:387-404](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L387-L404)
- [tab5_custom_cpp:406-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L406-L419)

**Section sources**
- [tab5_custom.cpp:387-404](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L387-L404)
- [tab5_custom.cpp:406-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L406-L419)

## Dependency Analysis
The central card depends on multiple subsystems:
- Forecast data (hourly/daily) drives planning and bottom cards.
- Rain and alert data control conditional inclusion in rotation.
- Calendar package enriches info panel and calendar popup.
- Health package monitors system state and notifies on issues.

```mermaid
graph TB
Forecast["Forecast Data<br/>tab5-api-logic.yaml"] --> Central["Central Card<br/>tab5_custom.cpp"]
Rain["Rain Data"] --> Central
Alerts["MF Alerts"] --> Central
Info["Info Panel"] --> Central
Calendar["Calendar Package"] --> Info
Health["Health Package"] -.-> Central
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:607-634](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L607-L634)
- [tab5_calendar.yaml:34-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L133)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Performance Considerations
- Use push-only updates to avoid polling overhead.
- Batch large datasets into bulk payloads to reduce network calls.
- Cache calendar month data and clear on navigation to balance freshness and performance.
- Avoid redundant redraws by checking icon condition changes before triggering LVGL invalidation.
- Keep animations lightweight with preallocated resources and minimal object creation during ticks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Screen freeze: Indicates push has stopped; check primary instance status and ESPHome API connectivity via health package notifications.
- Missing calendar data: Ensure calendar package scripts are triggered and payloads are received; verify month cache clearing on open.
- Alert dismissal not working: Verify local dismissed ids are updated and re-pushes have new ids.
- Rotation not advancing: Confirm guard conditions (light on, correct forecast window, no temporary overlays).

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L86)
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)

## Conclusion
The central rotating information card provides a dynamic, efficient way to present weather-related content on the Tab5 device. Its design leverages push-based updates, smart caching, and optimized rendering to deliver smooth transitions and responsive interactions. By integrating with Home Assistant for rich data sources and maintaining robust offline capabilities, it ensures reliable operation even during connectivity interruptions.

[No sources needed since this section summarizes without analyzing specific files]