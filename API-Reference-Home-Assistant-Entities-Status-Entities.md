# Status Entities

<cite>
**Referenced Files in This Document**
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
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
This document explains the status monitoring entities that provide visibility into the Tab5 device state, with a focus on:
- The current screen entity (tab5_screen_name), including its complex state machine for active popups, games, and dashboard panels
- The priority system for screen detection and game overlay handling
- Central panel rotation states (planning, rain, weather alerts, info, Home Assistant alerts)
- Connection status monitoring, device availability indicators, and diagnostic information exposure
- Practical examples for dashboards, alerting automations when the device is unresponsive, and debugging tools to identify UI state issues

## Project Structure
The status system spans ESPHome firmware configuration, LVGL UI layout, shared C++ logic, and Home Assistant packages:
- ESPHome exposes diagnostic sensors and a template text sensor that reports the currently visible screen
- LVGL defines pages, popups, layers, and the central card where panels rotate
- Shared C++ structures and helpers manage idle timeouts, animations, and central panel visibility
- Home Assistant packages monitor health and expose alert dismissal flows

```mermaid
graph TB
subgraph "ESPHome"
A["tab5-ha-controls.yaml<br/>text_sensor: tab5_screen_name"]
B["tab5-sensors-diagnostics.yaml<br/>WiFi, HA API status, uptime, temp"]
C["tab5-lvgl.yaml<br/>pages, popups, central card"]
end
subgraph "C++ Logic"
D["tab5_custom.h/.cpp<br/>CentralPanelCtx, idle, transitions"]
end
subgraph "Home Assistant"
E["tab5_health.yaml<br/>health automations"]
F["tab5_alerts.yaml<br/>alert queue + dismiss"]
end
A --> D
C --> D
B --> D
D --> E
D --> F
```

**Diagram sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)
- [tab5-lvgl.yaml:353-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L674)
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)
- [tab5-lvgl.yaml:353-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L674)
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)

## Core Components
- Current screen entity (tab5_screen_name): A template text sensor that inspects LVGL page state and popup visibility to report the exact screen or overlay shown. It includes a strict priority order so that alarm ring overlays, popups, and games are correctly reported even when underlying pages remain technically “shown.”
- Central panel rotator: Tracks which of the eight central panels (planning, rain, weather alerts, info, up to four HA alerts) is currently active and rotates them with smooth transitions.
- Device diagnostics: WiFi SSID/IP, RSSI, core temperature, free heap, loop time, SNTP time, and HA API status are exposed as sensors and binary sensors, updated periodically and refreshed when the system console layer is visible.
- Health monitoring: Home Assistant automations watch for push pipeline degradation, unexpected reboots, and loss of native API connectivity.

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Architecture Overview
The current screen determination follows a layered priority model:
1. If the main dashboard page is not showing, check if any game is open and return the corresponding game name.
2. If the main page is showing, scan a fixed list of popups/layers in priority order (alarm ring overlay first, then alarm popup, voice assistant, calendar, lights, climate, plants, TV remote, system console).
3. If no overlay is visible, read the central panel index to determine which dashboard panel is active (planning, rain, weather alerts, info, or HA alerts).

```mermaid
flowchart TD
Start(["Read tab5_screen_name"]) --> CheckMain{"Is main page showing?"}
CheckMain --> |No| GameCheck["Check game overlays:<br/>Marble, Arkanoid, Lode, Go, Trivia, Draughts, Chess, Pinball"]
GameCheck --> GameFound{"Any game open?"}
GameFound --> |Yes| ReturnGame["Return 'Jeu · <game>'"]
GameFound --> |No| ReturnArcade["Return 'Arcade'"]
CheckMain --> |Yes| PopupScan["Scan priority list:<br/>Alarm ring, Alarm popup, Voice assistant,<br/>Calendar, Lights, Climate, Plants, TV remote, Console"]
PopupScan --> PopupFound{"Any popup visible?"}
PopupFound --> |Yes| ReturnPopup["Return popup name"]
PopupFound --> |No| PanelRead["Read current_central_panel"]
PanelRead --> PanelType{"Panel type"}
PanelType --> |0| ReturnPlanning["Return 'Accueil · Planning'"]
PanelType --> |1| ReturnRain["Return 'Accueil · Pluie'"]
PanelType --> |2| ReturnWeather["Return 'Accueil · Vigilance météo'"]
PanelType --> |3| ReturnInfo["Return 'Accueil · Info'"]
PanelType --> |4..7| ReturnHAAlert["Return 'Accueil · Alerte HA'"]
```

**Diagram sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-globals.yaml:121-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L121-L123)

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-globals.yaml:121-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L121-L123)

## Detailed Component Analysis

### Current Screen Entity (tab5_screen_name)
- Purpose: Expose the exact screen/overlay currently visible to Home Assistant for dashboards and automations.
- Priority rules:
  - Games take precedence when the main page is hidden; each game namespace provides an is_open() check.
  - On the main page, a fixed priority list ensures the highest-layer overlay wins (e.g., alarm ring overlay before other popups).
  - When no overlay is visible, the central panel index determines the dashboard panel label.
- Update cadence: Template updates every 5 seconds to reflect changes without excessive CPU usage.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "ESPHome"
participant TS as "text_sensor : tab5_screen_name"
participant LV as "LVGL"
participant G as "Globals : current_central_panel"
HA->>ES : Poll text_sensor every 5s
ES->>TS : Evaluate lambda
TS->>LV : Check page_main->is_showing()
alt Main page hidden
TS->>LV : Query game overlays (is_open())
TS-->>HA : "Jeu · <game>" or "Arcade"
else Main page visible
TS->>LV : Scan popup layers in priority order
alt Popup found
TS-->>HA : "Réveil qui sonne", "Réveil", "Assistant vocal", etc.
else No popup
TS->>G : Read current_central_panel
TS-->>HA : "Accueil · Planning/Pluie/Vigilance météo/Info/Alerte HA"
end
end
```

**Diagram sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-globals.yaml:121-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L121-L123)

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5-globals.yaml:121-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L121-L123)

### Central Panel Rotation State Machine
- Context structure: CentralPanelCtx aggregates wrapper objects, activity flags (rain, MF alerts, info, HA alerts), and the current panel index.
- Rotation behavior:
  - advance_central_panel_rotator cycles through panels, skipping inactive ones based on flags.
  - sync_central_panel_visibility hides all wrappers and shows only the active one, resetting to planning if needed.
  - update_central_forecast_page_ui and related helpers refresh titles and content for forecast pages.
- Integration: The central card contains multiple wrappers (alerts, rain, info, HA alerts) plus a page title wrapper used on forecast pages.

```mermaid
classDiagram
class CentralPanelCtx {
+lv_obj_t* planning_wrap
+lv_obj_t* rain_wrap
+lv_obj_t* alert_cont
+lv_obj_t* info_wrap
+lv_obj_t* ha_wrap[4]
+lv_obj_t* page_title_sub
+bool has_rain
+bool has_mf_alerts
+bool has_info
+bool has_ha[4]
+int current_panel
}
class Rotator {
+advance_central_panel_rotator(ctx)
+sync_central_panel_visibility(ctx)
+update_central_forecast_page_ui(forecast_page, wrap, lbl, ctx)
}
Rotator --> CentralPanelCtx : "reads/writes"
```

**Diagram sources**
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5_custom.cpp:722-754](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L754)

**Section sources**
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5_custom.cpp:722-754](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L754)
- [tab5-lvgl.yaml:353-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L674)

### Game Overlay Handling
- Each game resides on its own LVGL page marked with skip: true to prevent swipe navigation from interfering with game timers and state.
- The current screen entity checks game-specific is_open() methods to accurately report the active game when the main page is hidden.
- Closing all games via a dedicated script ensures consistent cleanup and restores landscape orientation after portrait games like pinball.

```mermaid
flowchart TD
OpenGame["Open game page (skip=true)"] --> HideMain["Hide main page"]
HideMain --> ReportScreen["tab5_screen_name returns 'Jeu · <game>'"]
CloseGame["Close all games"] --> RestoreMain["Restore main page"]
RestoreMain --> ResetIdle["Reset idle timer via ui_mark_activity()"]
```

**Diagram sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)

**Section sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)

### Connection Status Monitoring and Device Availability
- HA API Status: A binary sensor indicates whether the native Home Assistant API connection is available; it also drives UI color changes and console status text.
- WiFi diagnostics: SSID, IP address, and signal strength are exposed as text sensors and sensors, updated at intervals and refreshed when the system console is visible.
- Uptime and core metrics: Internal uptime, free heap, loop time, and core temperature are exposed for diagnostics.
- Health automations: Home Assistant watches for primary instance inactivity, unexpected reboots (uptime decrease), and extended API disconnection to alert operators.

```mermaid
graph LR
S1["binary_sensor: HA API Status"] --> UI["UI icon color / console text"]
S2["sensor: WiFi RSSI"] --> UI
S3["text_sensor: WiFi SSID/IP"] --> UI
S4["sensor: Uptime / Free RAM / Loop Time / Core Temp"] --> UI
UI --> HA["Home Assistant dashboards & automations"]
HA --> Alerts["Health alerts on degradation"]
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

### Diagnostic Information Exposure
- System console layer: Provides real-time diagnostics (uptime, RSSI, core temp, SRAM/PSRAM usage, loop time, WiFi IP/SSID, HA connection status).
- Visibility gating: Diagnostics UI updates are guarded by a check to avoid LVGL calls when the console layer is hidden, reducing unnecessary work.
- Refresh triggers: Opening the console button immediately refreshes status rows; background intervals keep values current.

**Section sources**
- [tab5-lvgl.yaml:281-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L281-L309)
- [tab5-sensors-diagnostics.yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_custom.h:375-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L375-L407)

## Dependency Analysis
- tab5_screen_name depends on:
  - LVGL page state (page_main visibility)
  - Game overlay states (namespace is_open() methods)
  - Popup layer visibility (priority list)
  - Central panel index (current_central_panel global)
- Central panel logic depends on:
  - CentralPanelCtx fields (flags and wrappers)
  - LVGL wrapper visibility and transitions
- Diagnostics depend on:
  - ESPHome platform sensors (wifi_info, internal_temperature, debug, uptime)
  - Binary sensor for HA API status
  - Console layer visibility checks

```mermaid
graph TB
TS["tab5_screen_name"] --> LV["LVGL page/popups"]
TS --> G["current_central_panel"]
CP["CentralPanelCtx"] --> LV
Diag["Diagnostics sensors"] --> UI["Console UI"]
UI --> TS
```

**Diagram sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)
- [tab5_custom.h:252-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L336)
- [tab5-sensors-diagnostics.yaml:86-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L197)

## Performance Considerations
- Push-only architecture: The screen is updated via pushes; absence of pulls means stale screens do not self-report errors. Health automations act as a safety net.
- Idle management: Popups and forecast pages auto-return after inactivity thresholds defined in UIIdle constants, preventing stuck overlays.
- Diagnostics gating: LVGL updates are skipped when the console layer is hidden to reduce overhead.
- Central panel transitions: Short animation durations and small offsets minimize repaint costs while maintaining responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and how to diagnose them:
- Stuck popup or game: Use tab5_screen_name to verify what the device reports; if it shows a popup/game unexpectedly, close all games and return to the main page using the provided controls.
- Unresponsive device: Check HA API Status and WiFi diagnostics; health automations will alert on prolonged disconnections or unexpected reboots.
- Central panel not rotating: Verify flags in CentralPanelCtx (rain, MF alerts, info, HA alerts) and ensure the current panel index aligns with expected content.
- Alert dismissal: Use the alert dismissal scripts to mark alerts as read; the system will refresh the rotator accordingly.

**Section sources**
- [tab5-ha-controls.yaml:99-225](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L225)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)

## Conclusion
The Tab5 status system combines a robust current screen reporter, a well-defined central panel rotator, comprehensive diagnostics, and Home Assistant health monitoring to provide full visibility into device state. By leveraging tab5_screen_name, central panel context, and diagnostic sensors, you can build dashboards, automate alerts for unresponsive devices, and quickly debug UI state issues.

[No sources needed since this section summarizes without analyzing specific files]