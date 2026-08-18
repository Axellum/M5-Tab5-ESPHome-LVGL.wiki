# System Interface Components

<cite>
**Referenced Files in This Document**
- [console_sys.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml)
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [tv_remote_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_tv.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml)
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
This document explains the system interface components that provide diagnostics, alarm scheduling and notifications, voice assistant interaction, calendar display with SNTP time synchronization, Samsung TV IR control, and a consistent modal framework for popups. It covers how each popup is structured, how it interacts with Home Assistant and ESPHome services, and where configuration lives for monitoring intervals, alarm notification methods, and modal styling.

## Project Structure
The UI layer is composed of LVGL-based popups defined in YAML under Tab5/ui_components. Each popup includes:
- A full-screen scrim (modal_scrim.yaml) for tap-to-close behavior
- A standardized header (modal_header.yaml) for icon, title, and close button
- Content panels with absolute positioning to avoid layout shifts when toggling states
- Actions that call ESPHome scripts or Home Assistant services

System sensors and diagnostics are declared in tab5-sensors-diagnostics.yaml and drive labels/bars in the console popup. Alarm logic is split between YAML entities/scripts (tab5-alarm.yaml) and pure C++ engine (alarm_clock.h/.cpp). Calendar integration is implemented via Home Assistant scripts (tab5_calendar.yaml) that push encoded month/day data back to the device. TV remote control uses a dedicated popup (tv_remote_popup.yaml) and a Home Assistant script (tab5_tv.yaml) to launch apps or navigate inputs.

```mermaid
graph TB
subgraph "UI Popups"
Console["Console Sys"]
AlarmPopup["Alarm Popup"]
AlarmOverlay["Alarm Ring Overlay"]
AssistPopup["Assistant Popup"]
CalPopup["Calendar Popup"]
TVPopup["TV Remote Popup"]
ModalHdr["Modal Header"]
ModalScrim["Modal Scrim"]
end
subgraph "ESPHome"
DiagSensors["Diagnostics Sensors<br/>SNTP, WiFi, HA status"]
AlarmEngine["Alarm Engine<br/>(C++)"]
end
subgraph "Home Assistant"
CalScripts["Calendar Scripts"]
TVScript["TV App Launcher"]
end
Console --> ModalHdr
Console --> ModalScrim
AlarmPopup --> ModalHdr
AlarmPopup --> ModalScrim
AlarmOverlay --> ModalScrim
AssistPopup --> ModalHdr
AssistPopup --> ModalScrim
CalPopup --> ModalHdr
CalPopup --> ModalScrim
TVPopup --> ModalHdr
TVPopup --> ModalScrim
Console --> DiagSensors
AlarmPopup --> AlarmEngine
AlarmOverlay --> AlarmEngine
CalPopup --> CalScripts
TVPopup --> TVScript
```

**Diagram sources**
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)
- [alarm_popup.yaml:24-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L44)
- [alarm_ring_overlay.yaml:33-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L44)
- [assistant_popup.yaml:15-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L15-L37)
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [tv_remote_popup.yaml:21-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L21-L42)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [tab5-sensors-diagnostics.yaml:135-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L310)
- [tab5-alarm.yaml:425-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L730)
- [alarm_clock.h:55-165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L165)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [console_sys.yaml:34-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L34-L57)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

## Core Components
- Console sys: Displays memory, network, system metrics, and management actions. Data comes from ESPHome sensors and updates on an interval; management actions call Home Assistant services.
- Alarm popup: Configures fixed-time, workday, and opening-mode alarms, melody, volume, snooze, max ring duration, and appointment reminders.
- Alarm ring overlay: Full-screen overlay during ringing with stop/snooze actions and dynamic labels.
- Assistant popup: Voice assistant settings (LLM mode, wake word, mute, volume, text size), request/response area, and pipeline controls.
- Calendar popup: Monthly grid with day detail sub-popup; integrates with Home Assistant calendars and SNTP time.
- TV remote popup: Directional pad, transport controls, source/menu/power, and app shortcuts mapped through Home Assistant.
- Modal framework: Reusable header and scrim ensure consistent popup chrome and dismissal behavior.

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [alarm_popup.yaml:46-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L709)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [assistant_popup.yaml:39-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L39-L363)
- [calendar_popup.yaml:43-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L229)
- [tv_remote_popup.yaml:41-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L41-L528)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

## Architecture Overview
Popups are declarative LVGL layouts that delegate all logic to scripts and C++. The console reads sensor values and calls HA services. Alarms use a pure-C++ engine synchronized by YAML entities and scripts. Calendar data flows from HA scripts into the device. TV commands route either to remote.send_command or to a REST-based app launcher in HA.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL Popup"
participant ESP as "ESPHome Script"
participant HA as "Home Assistant"
participant TV as "Samsung TV"
User->>UI : Tap action
UI->>ESP : Execute script / set entity
alt Alarm ring start
ESP->>HA : homeassistant.event(esphome.tab5_alarm_start)
ESP->>ESP : Play rtttl/media_player
ESP-->>UI : Show overlay, refresh labels
else Calendar update
UI->>HA : script.tab5_calendrier_mois/jour
HA-->>ESP : esphome service push codes/details
ESP-->>UI : Render grid/detail
else TV app launch
UI->>HA : script.tab5_tv_app(app=...)
HA->>TV : POST REST Tizen or send remote keys
end
```

**Diagram sources**
- [alarm_ring_overlay.yaml:44-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L44-L84)
- [tab5-alarm.yaml:675-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L730)
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_tv.yaml:152-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L152-L177)

## Detailed Component Analysis

### Console Sys (diagnostics and Home Assistant management)
- Displays SRAM/PSRAM usage, flash fragmentation, Wi-Fi SSID/IP/RSSI, HA connection state, uptime, CPU temperature, loop time, and system volume.
- Management buttons trigger Home Assistant services: refresh screen push, reload automations, restart HA, reboot device. Destructive actions require confirmation overlays.
- Volume slider writes through a single entry point shared with the assistant popup and the exposed number entity.

```mermaid
flowchart TD
Start(["Open Console"]) --> ReadSensors["Read sensors at 2s interval"]
ReadSensors --> UpdateLabels["Update labels/bars"]
UpdateLabels --> Actions{"Action?"}
Actions --> |Sync Screen| PushAutomation["Trigger push automation"]
Actions --> |Reload Autos| ReloadAutos["automation.reload"]
Actions --> |Restart HA| ConfirmHA["Show confirm overlay"]
ConfirmHA --> |Confirm| RestartHA["homeassistant.restart"]
Actions --> |Reboot Device| ConfirmReboot["Show confirm overlay"]
ConfirmReboot --> |Confirm| RebootDevice["button.press(btn_restart)"]
Actions --> |Volume| ApplyVol["script.tab5_volume_apply"]
```

**Diagram sources**
- [console_sys.yaml:188-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L188-L389)
- [tab5-sensors-diagnostics.yaml:286-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L310)

Configuration highlights
- Diagnostics update interval: 2 seconds for console UI refresh; sensor update intervals vary (e.g., 60s for uptime, wifi_signal, internal_temperature).
- HA connection label updated every 2s based on binary_sensor status.
- Volume path: slider triggers a script that centralizes volume application and publishing.

**Section sources**
- [console_sys.yaml:59-187](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L59-L187)
- [console_sys.yaml:188-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/console_sys.yaml#L188-L389)
- [tab5-sensors-diagnostics.yaml:135-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L135-L184)
- [tab5-sensors-diagnostics.yaml:286-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L310)

### Alarm Popup and Ring Overlay (scheduling and notifications)
- Settings include enable/disable, fixed time, days-of-week selection, mode (fixed/workday/opening), lead time, earliest/latest bounds, rest hours after closing, snooze duration, max ring duration, melody, crescendo, TTS announcements, and appointment reminder lead.
- Next alarm and next appointment are shown prominently.
- Ring overlay shows large clock, context subtitle, and two big actions: stop and snooze.

```mermaid
classDiagram
class AlarmCfg {
+bool enabled
+uint8_t days_mask
+int fixed_min
+int mode
+int lead_min
+int earliest_min
+int latest_min
+int rest_hours
+int rest_mode
+int snooze_min
+int max_ring_min
}
class AlarmSettingsUI {
+lv_obj_t* btn_enable
+lv_obj_t* lbl_time
+lv_obj_t* day_btn[7]
+lv_obj_t* mode_btn[3]
+lv_obj_t* lbl_next
+lv_obj_t* lbl_melody
+lv_obj_t* slider_vol
+lv_obj_t* btn_cresc
+lv_obj_t* btn_tts
+lv_obj_t* btn_rdv
}
class AlarmRingUI {
+lv_obj_t* root
+lv_obj_t* lbl_time
+lv_obj_t* lbl_title
+lv_obj_t* lbl_sub
+lv_obj_t* lbl_snooze
}
AlarmSettingsUI --> AlarmCfg : "renders from"
AlarmRingUI --> AlarmCfg : "uses snooze/min"
```

**Diagram sources**
- [alarm_clock.h:55-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L73)
- [alarm_clock.h:195-243](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L195-L243)

```mermaid
sequenceDiagram
participant UI as "Alarm Popup"
participant ESP as "ESPHome Scripts"
participant Cpp as "Alarm Engine (C++)"
participant Media as "Speaker/Media Player"
UI->>ESP : Change setting (time/days/mode/volume)
ESP->>ESP : script.tab5_alarm_refresh
ESP->>Cpp : g_alarm_cfg updated, invalidate cache
ESP->>UI : alarm_render_settings()
Note over UI,Cpp : Next alarm computed once and cached
ESP->>Media : Play rtttl or media_url (with gain/crescendo)
ESP->>UI : Show overlay, refresh labels
UI->>ESP : Stop/Snooze
ESP->>Cpp : alarm_dismiss()/alarm_snooze()
```

**Diagram sources**
- [alarm_popup.yaml:46-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L709)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:425-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L730)
- [alarm_clock.h:75-165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L75-L165)
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)

Configuration highlights
- Notification methods: local RTTTL melodies, optional custom media URL via HA, TTS announcements, and appointment reminders.
- Snooze and max ring prevent endless ringing; crescendo increases volume per cycle.
- Appointment reminders announce before scheduled events using stored payloads.

**Section sources**
- [alarm_popup.yaml:46-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L709)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [alarm_clock.cpp:393-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L393-L405)
- [alarm_clock.cpp:431-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L532)

### Assistant Popup (voice assistant interaction)
- Left panel: LLM mode selection (domotics vs discussion), wake word toggle, response text size, mute/unmute, and system volume slider.
- Right panel: user request (STT) and response (Markdown-like content with tables and images).
- Bottom bar: microphone toggle, interrupt, and close.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Assistant Popup"
participant ESP as "ESPHome Scripts"
participant HA as "Home Assistant"
User->>UI : Toggle mic
UI->>ESP : script.tab5_assist_toggle
ESP->>HA : STT/TTS pipeline
HA-->>ESP : Response text/image
ESP-->>UI : Update request/response areas
User->>UI : Adjust volume
UI->>ESP : script.tab5_volume_apply
ESP-->>UI : Sync sliders and percentage
```

**Diagram sources**
- [assistant_popup.yaml:39-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L39-L363)

Configuration highlights
- Pipeline status shown in bottom-left label.
- Volume goes through the same centralized script used by the console to keep consistency across UI elements and the HA number entity.

**Section sources**
- [assistant_popup.yaml:39-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L39-L363)

### Calendar Popup (work schedule and holidays with SNTP)
- Monthly grid with navigation and “Today” button; legend explains today’s outline, work hours, holidays, school vacations, appointments, and birthdays.
- Day detail sub-popup shows up to six lines of info populated by HA scripts.
- Time source: SNTP; calendar data pushed from HA on demand and cached locally.

```mermaid
sequenceDiagram
participant UI as "Calendar Popup"
participant HA as "Home Assistant"
participant FW as "Firmware"
UI->>HA : script.tab5_calendrier_mois(annee, mois)
HA-->>FW : esphome service push codes/heures/details
UI->>HA : On cell tap -> script.tab5_calendrier_jour(date)
HA-->>FW : esphome service push day details
FW->>FW : Render grid/detail using SNTP date
```

**Diagram sources**
- [calendar_popup.yaml:43-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L229)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-sensors-diagnostics.yaml:230-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L230-L264)

Configuration highlights
- SNTP timezone configured; clock/date updated on sync and every minute.
- Calendar payload encodes workdays, holidays, school vacations, appointments, and birthdays per day; work hours per day included.

**Section sources**
- [calendar_popup.yaml:43-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L43-L229)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5-sensors-diagnostics.yaml:230-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L230-L264)

### TV Remote Popup (Samsung TV IR control and app launching)
- Controls: power, source, menu; directional pad with OK; transport row (play/pause/return/home); mute in volume rocker center; bottom row app shortcuts.
- Two command paths:
  - Physical keys via remote.send_command on the TV remote entity.
  - App launching via Home Assistant script that POSTs to Tizen REST API or navigates input sources with key sequences.

```mermaid
sequenceDiagram
participant UI as "TV Remote Popup"
participant ESP as "ESPHome"
participant HA as "Home Assistant"
participant TV as "Samsung TV"
UI->>ESP : remote.send_command(KEY_*)
ESP->>TV : IR/NVIR command
UI->>HA : script.tab5_tv_app(app=...)
HA->>TV : POST REST Tizen app_id or send key sequence
TV-->>HA : Running state (REST)
```

**Diagram sources**
- [tv_remote_popup.yaml:54-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L54-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

Configuration highlights
- App catalog and mappings live in HA; firmware only sends short names.
- Input navigation sequences are tuned per device; delays ensure reliable menu transitions.

**Section sources**
- [tv_remote_popup.yaml:54-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/tv_remote_popup.yaml#L54-L528)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

### Modal Framework (consistent popup experiences)
- modal_header.yaml provides a uniform header with icon, title, and close button; geometry ensures body starts below the header with consistent spacing.
- modal_scrim.yaml provides a full-screen backdrop that closes the popup on tap; opacity can be adjusted for nested popups.

```mermaid
flowchart TD
Open["Open Popup"] --> Scrim["Show Scrim (opaque)"]
Scrim --> Header["Render Header"]
Header --> Body["Render Body Widgets"]
Body --> Close{"Close?"}
Close --> |Tap Scrim| Hide["Hide Popup"]
Close --> |Header X| Hide
```

**Diagram sources**
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

## Dependency Analysis
- UI popups depend on:
  - modal_header and modal_scrim for chrome and dismissal
  - ESPHome scripts/entities for state changes and actions
  - Home Assistant services for HA operations (restart, reload, calendar, TV)
- Alarm engine depends on:
  - SNTP for accurate time
  - Calendar data pushed from HA (cached locally)
  - Speaker/media player for audio output
- Calendar popup depends on:
  - HA calendar sources and scripts to compute codes and details
  - SNTP for current date/time
- TV popup depends on:
  - Remote entity for IR commands
  - HA script for app launching via REST or key sequences

```mermaid
graph LR
UI["Popups"] --> ESP["ESPHome Scripts"]
UI --> HA["Home Assistant Services"]
ESP --> Cpp["Alarm Engine (C++)"]
HA --> TV["Samsung TV"]
HA --> Cal["Calendar Scripts"]
Cal --> FW["Firmware UI"]
```

**Diagram sources**
- [tab5-alarm.yaml:425-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L730)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

**Section sources**
- [tab5-alarm.yaml:425-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L730)
- [tab5_calendar.yaml:34-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L342)
- [tab5_tv.yaml:47-177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L47-L177)

## Performance Considerations
- Diagnostics UI updates at 2s interval; heavy LVGL updates guarded by visibility checks to avoid unnecessary rendering when console is hidden.
- Alarm engine caches next ring computation and recalculates at most once per minute or on invalidation, minimizing CPU usage.
- Calendar scripts limit event queries to relevant windows and pre-fetch adjacent months to reduce latency on navigation.
- TV app launching uses REST POST which is more reliable than deprecated WebSocket APIs on newer firmware.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Console shows “Hors ligne” for HA: check binary_sensor status and network connectivity; HA restart will temporarily show “Redemarrage...” until reconnected.
- Alarm does not ring:
  - Ensure SNTP is valid and calendar data has been received (modes relying on calendar need cal_ready).
  - Verify no snooze is blocking and skip floor advanced past intended time.
  - Check I2S bus conflicts: if wake word is active, speaker may be blocked; scripts handle micro/speaker handoff but ensure wake word is stopped before playing.
- Calendar appears empty:
  - Confirm HA calendar scripts ran and pushed codes/heures; verify SNTP time is set.
  - If month is fully past, scripts still return static vacation flags; tap day to fetch details.
- TV app shortcut does nothing:
  - Use the HA script path; direct select_source only supports TV/HDMI.
  - For physical inputs, rely on key sequences; ensure delays are sufficient for menu navigation.

**Section sources**
- [tab5-sensors-diagnostics.yaml:286-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L286-L310)
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [tab5_calendar.yaml:120-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L120-L221)
- [tab5_tv.yaml:10-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_tv.yaml#L10-L44)

## Conclusion
The system interface components provide a cohesive, configurable experience for diagnostics, alarms, voice assistance, calendar visualization, and TV control. They leverage a consistent modal framework, centralized scripts, and clear separation between UI and logic. Configuration points exist for monitoring intervals, alarm notification methods, and modal styling tokens, enabling customization without altering core behavior.

[No sources needed since this section summarizes without analyzing specific files]