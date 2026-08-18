# Alert and Notification Schemas

<cite>
**Referenced Files in This Document**
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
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
This document describes the alert and notification schemas used across the Tab5 system. It covers:
- Home Assistant alert payloads, dismissal tracking, and UI slot mapping
- Weather alerts from Meteo-France vigilance levels and hazard-specific notifications
- System diagnostics and network status indicators
- Alarm clock notification schema including scheduled events, reminder priorities, snooze behavior, and media fallbacks
- Examples of payload structures, queuing mechanisms, user interaction states, persistence, read/unread tracking, and batch processing for concurrent alerts

## Project Structure
Alerting spans both Home Assistant (configuration and automations) and the ESPHome firmware (services, parsing, and LVGL rendering). Key areas:
- Home Assistant packages define scripts, templates, and automations that push alerts to the device and manage dismissed state
- Firmware services parse incoming payloads and update UI slots with colors, icons, and visibility flags
- Diagnostics sensors expose hardware/network health and HA connectivity
- Alarm engine runs independently on-device with SNTP time and cached calendar data; Home Assistant augments it with calendar reminders and optional TTS briefings

```mermaid
graph TB
subgraph "Home Assistant"
A["tab5_alerts.yaml<br/>Dismissed list + cleanup"]
B["tab5_reveil.yaml<br/>Calendar reminders push"]
C["tab5_health.yaml<br/>Health automations"]
end
subgraph "ESPHome Firmware"
D["tab5-api-logic.yaml<br/>Services: weather, HA alerts, info text"]
E["tab5-sensors-diagnostics.yaml<br/>WiFi, HA API status, uptime"]
F["tab5-alarm.yaml<br/>Alarm entities + scripts"]
G["alarm_clock.cpp/.h<br/>Alarm engine + reminders"]
end
A --> D
B --> G
C --> A
D --> |Updates UI slots| F
E --> |Status updates| D
F --> |Ring/TTS/Reminders| G
```

**Diagram sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_sensors_diagnostics_yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [tab5_alarm_yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)

**Section sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_sensors_diagnostics_yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [tab5_alarm_yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)

## Core Components
- Home Assistant alert dismissal storage and automation-driven cleanup
- Meteo-France weather alert service with global vigilance coloring and hazard-level filtering
- Central panel HA alert slots with per-alert IDs and dismissal via firmware events
- Alarm engine with configuration mirroring, ring scheduling, snooze, and calendar reminders
- Diagnostics sensors for WiFi, HA API status, uptime, and core metrics

**Section sources**
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_api_logic_yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_alarm_yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)

## Architecture Overview
The system uses a push-only model:
- Home Assistant pushes alerts and reminders to the device via ESPHome services
- The firmware parses payloads and updates LVGL UI slots with appropriate colors/icons
- Dismissal is tracked in Home Assistant and reflected back to the device through events
- The alarm engine runs locally using SNTP time and cached calendar data; Home Assistant provides calendar reminders and optional TTS announcements

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant FW as "Firmware Services"
participant UI as "LVGL UI"
participant ALM as "Alarm Engine"
HA->>FW : tab5_maj_alerte_meteo_france(payload)
FW->>UI : Update date color + up to 4 hazard slots
HA->>FW : tab5_maj_ha_alerts_bulk(payload)
FW->>UI : Parse slots, set icons/colors, mark has_ha[i]
FW-->>HA : esphome.tab5_alert_dismiss(alert_id)
HA->>HA : Update input_text.tab5_alerts_dismissed
ALM->>ALM : alarm_due(now), schedule ring/snooze
ALM-->>HA : Optional TTS briefing via script
```

**Diagram sources**
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_api_logic_yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_alerts_yaml:120-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L133)
- [alarm_clock_cpp:200-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L237)
- [tab5_reveil_yaml:94-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L94-L160)

## Detailed Component Analysis

### Home Assistant Alerts: Payload, Dismissal, and Persistence
- Dismissed list:
  - Stored in an input_text entity as a pipe-delimited list of alert IDs
  - Supports special markers like “ha:unavailable” and “meteo:<level>”
  - Scripts append new IDs only if not already present and trigger a screen update automation
- Cleanup automation:
  - Runs daily at a fixed time to remove obsolete entries based on current states
  - Keeps “ha:unavailable” when there are unavailable entities
  - Keeps “meteo:<level>” while the level matches current sensor value
  - Keeps update entities while they remain “on”
  - Keeps original alert IDs while their source remains in problematic states
- Dismiss handling:
  - Firmware emits an event with the alert ID when a user taps to dismiss
  - Home Assistant automation receives the event and calls the dismiss script
- Batch processing:
  - Firmware accepts a semicolon-separated list of alerts, each with three fields separated by pipes
  - Up to four slots are supported; each slot can wrap content and stores its own ID for tracking

Example payload structure (conceptual):
- Single alert: “alert_id|title|icon_or_color”
- Multiple alerts: “alert_id|title|icon_or_color;alert_id|title|icon_or_color;…”

Read/unread tracking:
- Each slot stores an ID; the same ID prevents re-display after dismissal
- The Home Assistant side maintains a persistent dismissed list to survive restarts

User interaction states:
- Dismiss triggers a queued script that updates the persisted list and refreshes the UI
- Cleanup ensures stale entries do not block future alerts

**Section sources**
- [tab5_alerts_yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)
- [tab5_alerts_yaml:120-171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L171)
- [tab5_api_logic_yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)

### Weather Alerts: Meteo-France Vigilance and Hazard-Specific Notifications
- Service payload format (pipe-delimited):
  - phrase_prochaine_pluie|globale|vent|inondation|orages|pluie_inondation|neige_verglas|grand_froid|vagues_submersion|canicule|avalanches
- Global vigilance levels:
  - “Jaune”, “Orange”, “Rouge” influence the date label color
- Hazard-specific levels:
  - Non-green values populate up to four visible slots with corresponding icons and colors
  - Green or empty values are ignored
- UI behavior:
  - Date color changes based on global level
  - Active hazards are shown with colored icons; inactive ones are hidden
  - A flag indicates whether any alerts are active

Example payload structure (conceptual):
- “Next rain phrase|Global Level|Wind Level|Flooding Level|Thunderstorms Level|Rain-Flooding Level|Snow-Ice Level|Extreme Cold Level|Waves/Submersion Level|Heatwave Level|Avalanche Level”

Processing flow:
- Firmware splits the payload into fields
- Applies global color to date label
- Filters out green/empty hazard levels
- Populates up to four slots with icons and severity-based colors

**Section sources**
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### System Alerts: Hardware Diagnostics and Network Status
- Diagnostics sensors:
  - WiFi SSID/IP, RSSI, internal temperature, uptime, free heap, loop time
  - HA API status binary sensor reflects native API connectivity
- UI integration:
  - Console layer updates labels and bars for memory, loop time, IP, SSID
  - HA connection status is shown with color-coded text
- Health automations:
  - Detect primary instance inactivity, unexpected reboots, and long API disconnections
  - Create persistent notifications and send mobile notifications with continue-on-error to avoid blocking other channels

Example indicators:
- “Connecté” vs “Hors ligne” for HA API status
- Color changes for WiFi icon based on connectivity
- Uptime drop detection triggers reboot alerts

**Section sources**
- [tab5_sensors_diagnostics_yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [tab5_sensors_diagnostics_yaml:135-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L198)
- [tab5_sensors_diagnostics_yaml:266-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L309)
- [tab5_health_yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

### Alarm Clock Notification Schema: Scheduled Events, Reminders, Snooze, and Media
- Configuration entities exposed to Home Assistant:
  - Enable/disable, days mask, fixed time, earliest/latest bounds, lead time before opening, rest hours mode, snooze interval, max ring duration, volume, melody selection, TTS announcement toggle, calendar reminder toggle, custom media URL
- Alarm engine:
  - Computes next ring time using SNTP and cached calendar data
  - Supports modes: fixed time, workdays only, and before-opening derived time
  - Enforces minimum rest after previous day’s closing when configured
  - Snooze sets a future trigger and increments a counter
  - Dismiss clears snooze and advances skip floor to prevent immediate re-ring
- Reminder announcements:
  - Home Assistant pushes a compact payload of upcoming appointments with epoch timestamps and titles
  - Firmware stores up to eight entries, marks them announced once triggered, and avoids re-announcing on subsequent pushes
  - Announcements produce both screen text and speech output
- Ring behavior:
  - Uses local RTTTL melodies or an optional media URL served by Home Assistant
  - Implements crescendo gain progression and respects I2S bus constraints by temporarily stopping microphone capture during playback
  - Shows overlay UI with time, title, and snooze options

Payload contract for reminders:
- Format: “epoch|title~epoch|title~…”
- Epochs are UTC start times; titles are sanitized to avoid protocol separators
- Maximum eight entries; sorting and deduplication occur in Home Assistant before pushing

Snooze functionality:
- Configurable snooze interval
- Each snooze sets a future trigger and increments count
- Display shows repetition number and remaining minutes until next ring

Media fallback:
- If a custom media URL is configured and HA is reachable, play via media player
- Otherwise, fall back to local RTTTL melody

**Section sources**
- [tab5_alarm_yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [tab5_alarm_yaml:425-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L800)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)
- [alarm_clock_cpp:155-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L237)
- [alarm_clock_cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [tab5_reveil_yaml:19-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L19-L22)
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)

### Alert Queuing and Batch Processing
- Home Assistant scripts use queued mode to handle rapid dismissals without conflicts
- Firmware processes batched alerts in a single service call:
  - Splits by semicolons
  - Parses each alert into three parts
  - Updates up to four UI slots
  - Tracks per-slot IDs for dismissal
- Weather alerts are processed in a separate service with a dedicated payload format and limited to four active hazard slots

**Section sources**
- [tab5_alerts_yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)
- [tab5_api_logic_yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)

### User Interaction States and Persistence
- Dismissal:
  - User tap triggers firmware event with alert ID
  - Home Assistant appends ID to persisted list and triggers UI refresh
  - Daily cleanup removes obsolete entries
- Read/unread tracking:
  - Per-slot IDs ensure an alert is not re-shown after dismissal
  - Special markers persist across restarts and reflect current system state
- Batch processing:
  - Multiple alerts can be displayed simultaneously in up to four slots
  - Each slot maintains its own visibility and ID state

**Section sources**
- [tab5_alerts_yaml:120-171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L171)
- [tab5_api_logic_yaml:427-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L427-L451)

## Dependency Analysis
- Home Assistant depends on:
  - Calendar services for reminder payloads
  - Health automations to detect issues and notify operators
  - Dismissed list to track user interactions
- Firmware depends on:
  - SNTP for accurate time
  - Cached calendar data for alarm calculations
  - Diagnostics sensors for UI feedback
  - Services to parse and render alerts and weather data

```mermaid
graph LR
HA_Calendar["Home Assistant Calendar"] --> HA_Script["Reminder Script"]
HA_Script --> FW_Service["Firmware Service: tab5_maj_rdv_prochains"]
FW_Service --> FW_Alarm["Alarm Engine"]
FW_Alarm --> FW_UI["LVGL UI"]
HA_Health["Health Automations"] --> HA_Dismiss["Dismissed List"]
FW_Diagnostics["Diagnostics Sensors"] --> FW_UI
FW_API["Weather Service"] --> FW_UI
```

**Diagram sources**
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_sensors_diagnostics_yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)

**Section sources**
- [tab5_reveil_yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_sensors_diagnostics_yaml:86-118](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L86-L118)
- [alarm_clock_h:55-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L119)

## Performance Considerations
- Push-only design minimizes polling; alerts are updated only when needed
- Dismissed list operations are queued to avoid race conditions
- Firmware limits payload size and slot count to prevent overflow and excessive UI updates
- Alarm engine caches next ring time and recalculates only on changes or periodic safety checks
- Weather alert processing filters non-active hazards early to reduce UI churn

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Alerts not appearing:
  - Verify Home Assistant pushed payload via the correct service
  - Check that dismissed list does not contain the alert ID
  - Ensure payload length is within firmware limits
- Dismissal not working:
  - Confirm firmware event is emitted and received by Home Assistant
  - Validate script execution and UI refresh trigger
- Weather alerts incorrect:
  - Check global vigilance level and hazard-specific levels in payload
  - Ensure non-green levels are correctly capitalized and not empty
- Alarm not ringing:
  - Verify SNTP time synchronization
  - Check calendar cache availability and mode settings
  - Confirm snooze or dismiss did not advance skip floor
- Health alerts:
  - Monitor HA API status and uptime trends
  - Investigate power or network issues if reboots are frequent

**Section sources**
- [tab5_alerts_yaml:120-171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L171)
- [tab5_api_logic_yaml:200-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L279)
- [tab5_health_yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)
- [alarm_clock_cpp:155-237](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L237)

## Conclusion
The Tab5 alert and notification system combines robust Home Assistant automation with efficient firmware processing to deliver timely, actionable alerts. It supports:
- Persistent dismissal tracking and cleanup
- Meteo-France vigilance with hazard-specific visualization
- System diagnostics and network status feedback
- Reliable alarm scheduling with snooze and calendar reminders
- Batch processing and safe queuing for concurrent alerts

This design ensures resilience even when Home Assistant is unavailable, while providing rich interactivity and clear visual cues for users.

[No sources needed since this section summarizes without analyzing specific files]