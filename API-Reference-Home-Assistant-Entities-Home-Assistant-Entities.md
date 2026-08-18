# Home Assistant Entities

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_tv.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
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
This document describes all Home Assistant entities exposed by the Tab5 device and how they are used to control volume, manage screens, navigate between UI panels, and monitor system status. It explains entity states, attributes, available actions, state transitions, event-driven updates, availability logic, connection handling, recovery mechanisms when Home Assistant is unavailable, and provides examples for UI interactions, automations, and scripts. It also includes troubleshooting guidance and performance tips for high-frequency state updates.

## Project Structure
The Tab5 integrates with Home Assistant via ESPHome’s native API. The main entry point configures boot behavior, packages, and exposes services that update the UI. Supporting packages define diagnostics sensors, domotique sensors, HA-facing controls, and health monitoring.

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Entry point"] --> B["tab5-api-logic.yaml<br/>API services (push updates)"]
A --> C["tab5-sensors-diagnostics.yaml<br/>System sensors & switches"]
A --> D["tab5-sensors-domotique.yaml<br/>Domotique sensors & switches"]
A --> E["tab5-ha-controls.yaml<br/>HA-facing controls & text_sensor"]
A --> F["tab5-globals.yaml<br/>Shared globals"]
G["tab5_health.yaml<br/>Health automations"] --> H["binary_sensor.ha_api_status<br/>(from diagnostics)"]
I["tab5_alerts.yaml<br/>Alert queue + dismiss"] --> B
J["tab5_calendar.yaml<br/>Calendar scripts"] --> B
K["tab5_tv.yaml<br/>TV app launcher"] --> L["media_player / remote"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-sensors-domotique.yaml:17-410](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L410)
- [tab5-ha-controls.yaml:19-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L266)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [tab5-ha-hmi.yaml:12-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L12-L192)

## Core Components
- Volume control:
  - Number entity “Volume” (percentage) reads and writes the global system volume and applies it to the speaker media player through a single script.
  - Mute/unmute is managed via a global flag and applied to the media player; a background interval reconciles changes made from Home Assistant back to the device.
- Current screen management:
  - Text sensor reports the currently visible screen or popup, including games, assistant, calendar, alarm, climate, plants, TV remote, and system console.
  - Select entity “Go to screen” navigates to a target screen, closing any active game or popup as needed and refreshing activity timers.
- Screen navigation:
  - Navigation uses LVGL page/popup APIs and shared globals to track current panel indices and visibility flags.
- System status monitoring:
  - Diagnostics expose WiFi, IP/SSID, RSSI, core temperature, uptime, free heap, loop time, and HA API status.
  - Health package monitors primary instance activity, unexpected reboots, and API disconnections.

**Section sources**
- [tab5-ha-controls.yaml:19-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L266)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Architecture Overview
The Tab5 follows a push-only model: Home Assistant pushes data to the device via ESPHome services. The device renders UI locally using LVGL and maintains internal state in globals. When Home Assistant is unavailable, the device continues operating locally (clock, games, last cached UI). Recovery includes periodic reconnection checks and pre-fetching calendars on reconnect.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome (Tab5)"
participant API as "API Services"
participant UI as "LVGL UI"
participant G as "Globals"
HA->>ESP : Call service tab5_maj_* (payload)
ESP->>API : Route to handler
API->>G : Update globals (e.g., forecast, alerts, climate)
API->>UI : Refresh widgets (labels, icons, colors)
Note over ESP,UI : Device remains usable without HA
ESP-->>HA : Events (connected/disconnected)
```

**Diagram sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)

## Detailed Component Analysis

### Volume Control Entity
- Entity ID: number.tab5_volume_pct (template number)
- State: percentage (0–100), derived from global system_volume
- Attributes: unit_of_measurement "%", icon mdi:volume-high
- Actions:
  - Set value triggers script to apply volume to the speaker media player and optionally push back to device if changed remotely.
- Behavior:
  - Muting sets volume to 0 and toggles a mute flag; unmuting restores previous volume.
  - A background interval reconciles differences between the device’s media player volume and the stored system volume after user interaction or HA changes.

```mermaid
flowchart TD
Start(["Set volume"]) --> Apply["Execute volume script"]
Apply --> CheckMuted{"Is muted?"}
CheckMuted --> |Yes| Unmute["Unset mute flag"]
CheckMuted --> |No| KeepMute["Keep mute flag"]
Unmute --> SetVol["Apply volume to media player"]
KeepMute --> SetVol
SetVol --> SyncInterval["Background sync interval checks drift"]
SyncInterval --> End(["Done"])
```

**Diagram sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5-scripts.yaml:324-349](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L349)

**Section sources**
- [tab5-ha-controls.yaml:19-39](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L39)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5-scripts.yaml:324-349](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L349)

### Current Screen Management Entity
- Entity ID: text_sensor.tab5_screen_name
- State: Human-readable name of the currently visible screen or popup (e.g., “Accueil · Planning”, “Assistant vocal”, “Console système”, “Jeu · Arcanoïde”)
- Purpose: Remote visibility of what is shown on the device, including whether a popup covers the dashboard or which central panel is active.

```mermaid
flowchart TD
ReadState["Read LVGL visibility flags"] --> CheckPopup{"Any popup visible?"}
CheckPopup --> |Yes| PopupName["Return popup name"]
CheckPopup --> |No| PanelIndex["Read current_central_panel"]
PanelIndex --> PanelName["Map index to panel name"]
PopupName --> End(["Return screen name"])
PanelName --> End
```

**Diagram sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)

**Section sources**
- [tab5-ha-controls.yaml:41-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L41-L98)

### Screen Navigation Entity
- Entity ID: select.tab5_goto_screen
- Options: “—”, “Accueil”, “Assistant vocal”, “Calendrier”, “Réveil”, “Climatisation”, “Plantes”, “Télécommande TV”, “Console système”
- Actions:
  - Closes any open games/popups, shows the target screen, and refreshes activity timers to prevent auto-close.
  - Special handling for assistant, calendar, alarm, and system console layers.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant SEL as "select.tab5_goto_screen"
participant UI as "LVGL"
participant G as "Globals"
HA->>SEL : Select option
SEL->>UI : Close games/popups if needed
SEL->>UI : Show target page/popup
SEL->>G : Mark activity (prevent auto-close)
SEL-->>HA : Publish state "—"
```

**Diagram sources**
- [tab5-ha-controls.yaml:99-225](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L225)

**Section sources**
- [tab5-ha-controls.yaml:99-225](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L99-L225)

### System Status Monitoring Entities
- Switches:
  - switch.wifi_power
  - switch.usb_5v_power
  - switch.external_5v_power
  - switch.speaker_enable
  - switch.tab5_wake_word_active (template, optimistic)
- Binary sensors:
  - binary_sensor.status_ha (HA API status)
- Text sensors:
  - text_sensor.sys_wifi_ip
  - text_sensor.sys_wifi_ssid
- Sensors:
  - sensor.sys_uptime
  - sensor.sys_wifi_rssi
  - sensor.sys_core_temp
  - sensor.sys_free_heap
  - sensor.sys_loop_time
- Select:
  - select.wifi_antenna_select (Internal/External)

These entities provide network, power, audio, and runtime diagnostics. Some trigger UI updates only when the system console layer is visible.

**Section sources**
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-sensors-domotique.yaml:17-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L17-L61)

### Alert Queue and Dismiss
- input_text.tab5_alerts_dismissed stores dismissed alert IDs.
- Scripts:
  - script.tab5_dismiss_alert adds an alert ID to the dismissed list and triggers the push automation.
  - script.tab5_dismiss_info_panel aggregates multiple categories into the dismissed list.
- Automation:
  - Handles firmware events to mark alerts as read and re-pushes updates.

```mermaid
flowchart TD
Tap["User taps alert on device"] --> Event["Firmware emits esphome.tab5_alert_dismiss"]
Event --> Script["script.tab5_dismiss_alert"]
Script --> Store["Append alert_id to input_text"]
Store --> Push["Trigger push automation"]
Push --> UI["Device receives updated alerts"]
```

**Diagram sources**
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_alerts.yaml:120-134](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L134)

**Section sources**
- [tab5_alerts.yaml:8-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L172)

### Calendar Integration
- Scripts:
  - script.tab5_calendrier_mois computes day codes, work hours, and details for a month and pushes them to the device.
  - script.tab5_calendrier_jour builds day detail lines and pushes to the device.
- Firmware services:
  - api.services tab5_maj_calendrier_mois and tab5_maj_calendrier_jour receive payloads and render calendar popups.

```mermaid
sequenceDiagram
participant UI as "Calendar popup"
participant HA as "Home Assistant"
participant S as "Scripts"
participant ESP as "ESPHome"
UI->>HA : Request month/day data
HA->>S : Execute calendar script
S->>ESP : Call service tab5_maj_calendrier_*
ESP->>UI : Render month/day details
```

**Diagram sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L529)

**Section sources**
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-api-logic.yaml:481-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L529)

### TV App Launcher
- REST command: rest_command.tab5_tv_lancer_app POSTs to Tizen API to launch apps by ID.
- Script: script.tab5_tv_app maps short names to app IDs or physical input sequences and handles TV power-on delays and remote key sequences.

```mermaid
sequenceDiagram
participant UI as "TV remote popup"
participant HA as "Home Assistant"
participant R as "REST Command"
participant TV as "Samsung TV"
UI->>HA : Launch app (name)
HA->>R : POST /api/v2/applications/<app_id>
R->>TV : HTTP request
TV-->>R : Response
HA-->>UI : Result
```

**Diagram sources**
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Dependency Analysis
- Boot sequence initializes LVGL, backlight, speaker enable, waits for API connection, emits connected event, and runs initial scripts.
- API services depend on LVGL widget IDs and globals; they update UI directly via C++ helpers.
- Diagnostics sensors update UI conditionally based on console visibility.
- Health automations rely on binary_sensor.ha_api_status and sensor.tab5_uptime to detect issues.

```mermaid
graph LR
Boot["Boot handlers"] --> API["API services"]
API --> Globals["Globals"]
API --> UI["LVGL UI"]
Diag["Diagnostics sensors"] --> UI
Health["Health automations"] --> API
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

**Section sources**
- [tab5-ha-hmi.yaml:66-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L163)

## Performance Considerations
- Push-only design avoids polling; updates are event-driven from Home Assistant.
- High-frequency updates (e.g., weather, rain bars) batch data where possible and guard UI updates to avoid unnecessary redraws.
- Background intervals reconcile state drift (e.g., volume) with minimal overhead.
- Avoid raw now() in templates; use bounded windows and trigger-based logic to reduce template churn.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Screen freezes when Home Assistant is down:
  - The device continues running locally; check binary_sensor.ha_api_status and ensure push automations are enabled.
  - Use health automations to detect prolonged downtime and notify.
- Unexpected reboots:
  - Monitor sensor.sys_uptime; health automation detects drops indicating reboot.
  - Check power supply and logs for brownouts.
- API disconnected:
  - binary_sensor.ha_api_status indicates connection; health automation alerts after 2 minutes.
  - Ensure WiFi credentials and AP fallback are configured correctly.
- Volume mismatch between device and HA:
  - The background interval reconciles differences; verify script execution and mute state.
- Calendar not updating:
  - Trigger script.tab5_calendrier_mois or press “Reload calendar” button; ensure calendars are accessible and queries succeed.
- TV app launch failures:
  - Verify app IDs and REST endpoint; confirm TV is reachable and powered on; use remote key sequences for physical inputs if needed.

**Section sources**
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5-sensors-diagnostics.yaml:16-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L16-L310)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Conclusion
The Tab5 exposes a focused set of Home Assistant entities to control volume, manage and navigate screens, and monitor system health. Its push-only architecture ensures efficient updates while maintaining local usability during outages. Robust recovery mechanisms, health monitoring, and clear entity behaviors make it reliable for daily use. For best results, configure entity IDs in user_entities.yaml, keep push automations active, and leverage health alerts to maintain system stability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Interactions

- UI interactions:
  - Adjust volume via number.tab5_volume_pct; observe text_sensor.tab5_screen_name reflecting current screen.
  - Navigate to screens using select.tab5_goto_screen; verify popup closures and activity reset.
- Automations:
  - On HA startup, trigger calendar prefetch and ensure push automation runs.
  - If binary_sensor.ha_api_status goes off for 2 minutes, send notifications.
- Scripts:
  - Use script.tab5_dismiss_alert to mark alerts as read and refresh the rotator.
  - Use script.tab5_tv_app to launch TV apps or switch inputs.

**Section sources**
- [tab5-ha-controls.yaml:19-225](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L225)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [tab5_tv.yaml:56-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L56-L177)

### Configuration Notes
- Copy and customize user_entities.example.yaml to your environment before deployment.
- Ensure secrets (WiFi, API encryption key) are properly configured.
- Validate entity IDs in Home Assistant under Development Tools → States to match expected prefixes.

**Section sources**
- [user_entities.example.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L1-L75)
- [tab5-ha-hmi.yaml:8-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L8-L10)