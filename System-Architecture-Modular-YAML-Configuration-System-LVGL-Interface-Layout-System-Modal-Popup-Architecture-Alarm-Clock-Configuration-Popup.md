# Alarm Clock Configuration Popup

<cite>
**Referenced Files in This Document**
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains the alarm clock configuration popup system for managing alarms and appointment reminders on the Tab5 device. It covers the scheduling interface, ring tone selection, notification settings, integration with the alarm engine and calendar, snooze behavior, ring overlay display during activation, dismissal mechanisms, recurring patterns, and configuration options for sounds and notifications. The design ensures that the alarm can sound even if Home Assistant is unavailable, while HA enhances the experience with spoken briefings and appointment reminders.

## Project Structure
The alarm system spans UI definitions, a C++ alarm engine, ESPHome scripts/entities, and Home Assistant packages:
- UI components define the configuration popup and the full-screen ring overlay.
- The C++ engine computes next alarm times, handles snooze/dismiss, and formats labels.
- ESPHome exposes entities and scripts to bridge UI actions with the engine and media playback.
- Home Assistant pushes calendar data and provides spoken announcements.

```mermaid
graph TB
subgraph "UI"
A["alarm_popup.yaml"]
B["alarm_ring_overlay.yaml"]
end
subgraph "ESPHome"
C["tab5-alarm.yaml"]
end
subgraph "Firmware"
D["alarm_clock.h/.cpp"]
end
subgraph "Home Assistant"
E["tab5_reveil.yaml"]
F["tab5_calendar.yaml"]
end
A --> C
B --> C
C --> D
E --> D
F --> D
```

**Diagram sources**
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5_reveil.yaml:1-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L1-L199)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)

**Section sources**
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5_reveil.yaml:1-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L1-L199)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)

## Core Components
- Alarm configuration popup: two-column layout for scheduling (time, days, mode, bounds) and behavior (next alarm, melody, volume/crescendo, snooze/max ring, TTS, appointment reminders).
- Ring overlay: full-screen overlay with large stop/snooze buttons and dynamic time/title/subtitle.
- Alarm engine: pure C++ logic for computing next ring, snooze/dismiss, labels, and LVGL rendering helpers.
- ESPHome integration: entities mirror user settings; scripts copy them into the engine, manage ring loop, preview, and UI sync.
- Home Assistant integration: pushes upcoming appointments and provides spoken briefing via services.

Key capabilities:
- Scheduling modes: fixed time, workdays only, or derived from opening hours with lead time and early/late bounds plus minimum rest after previous day’s closing.
- Recurrence: weekly day mask for fixed-time mode; calendar-driven modes ignore the mask for workdays.
- Snooze: configurable interval; overlay shows remaining count and duration.
- Dismiss: stops ringing and advances search floor so it does not re-ring immediately.
- Notifications: optional spoken announcement and appointment reminders with configurable lead time.

**Section sources**
- [alarm_popup.yaml:47-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L47-L708)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [alarm_clock.h:55-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L120)
- [alarm_clock.cpp:106-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L247)
- [tab5-alarm.yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)

## Architecture Overview
The system separates concerns cleanly:
- UI files describe widgets and bind gestures to ESPHome scripts.
- ESPHome scripts read/write entities, call into the C++ engine, and orchestrate media playback and LVGL updates.
- The C++ engine performs all date/time math and state transitions without network dependencies.
- Home Assistant supplies calendar-derived schedules and spoken announcements.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "alarm_popup.yaml"
participant ESP as "tab5-alarm.yaml"
participant ENG as "alarm_clock.cpp"
participant HA as "tab5_reveil.yaml / tab5_calendar.yaml"
User->>UI : Adjust time/days/mode/volume
UI->>ESP : Execute script (e.g., shift_time, toggle_day, cycle_melody)
ESP->>ENG : Copy entities into g_alarm_cfg + invalidate cache
ESP->>ESP : Sync UI labels via alarm_render_settings()
Note over ESP,ENG : Engine computes next ring using calendar cache
HA-->>ESP : Push upcoming appointments (periodic)
ESP->>ENG : rdv_store(payload)
Note over User,UI : When due, overlay appears and ring loop starts
```

**Diagram sources**
- [alarm_popup.yaml:71-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L71-L139)
- [tab5-alarm.yaml:431-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L535)
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_calendar.yaml:35-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L35-L222)

## Detailed Component Analysis

### Alarm Configuration Popup
- Activation and time: enable/disable switch and fixed time picker with ± hour/minute steps.
- Days of week: seven chips toggling the day mask; only applies to fixed-time mode.
- Mode selector: Fixed, Workdays, Opening-hours mode with hints explaining behavior.
- Bounds and rest: lead before opening, earliest/latest bounds, minimum rest after previous day’s closing.
- Next alarm summary: shows next ring time and reason (workday, rest, etc.).
- Melody and volume: cycle through built-in RTTTL melodies; slider sets independent alarm volume; crescendo toggle for gradual increase.
- Repetition and max ring: snooze interval and maximum auto-stop duration.
- Notifications: toggle spoken announcement and appointment reminders; configure reminder lead time.
- Action bar: test ring, stop now, close popup.

```mermaid
flowchart TD
Start(["Open alarm popup"]) --> SetTime["Set fixed time"]
SetTime --> SetDays["Toggle days (fixed mode)"]
SetDays --> SetMode["Choose mode"]
SetMode --> Bounds{"Opening-hours?"}
Bounds -- Yes --> Lead["Set lead minutes"]
Lead --> EarlyLate["Set earliest/latest bounds"]
EarlyLate --> Rest["Set min rest after closing"]
Bounds -- No --> Melody["Select melody & volume"]
Rest --> Melody
Melody --> Repeat["Configure snooze & max ring"]
Repeat --> Notify["Toggle TTS & RDV reminders"]
Notify --> Next["Review next alarm summary"]
Next --> End(["Close or test"])
```

**Diagram sources**
- [alarm_popup.yaml:47-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L47-L708)

**Section sources**
- [alarm_popup.yaml:47-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L47-L708)

### Ring Overlay Display
- Full-screen overlay with large stop and snooze buttons; tap anywhere on the scrim stops the alarm.
- Displays current time, title (“Alarm” or “Repeat N”), and subtitle with context (date/work hours or repeat info).
- Snooze button label includes the configured snooze interval.
- Hides automatically when stopped, snoozed, or when max ring duration elapses.

```mermaid
sequenceDiagram
participant Overlay as "alarm_ring_overlay.yaml"
participant ESP as "tab5-alarm.yaml"
participant ENG as "alarm_clock.cpp"
ENG->>ESP : Trigger ring start
ESP->>Overlay : Show overlay + refresh labels
Overlay->>ESP : Stop or Snooze pressed
ESP->>ENG : Dismiss or Snooze
ESP->>Overlay : Hide when done
```

**Diagram sources**
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:675-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L731)
- [alarm_clock.cpp:679-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L679-L708)

**Section sources**
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:675-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L731)
- [alarm_clock.cpp:679-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L679-L708)

### Alarm Engine and Scheduling Logic
- Modes:
  - Fixed: rings at fixed time on selected days.
  - Workdays: rings at fixed time only on days marked as work by calendar.
  - Opening-hours: rings before opening based on lead time, bounded by earliest/latest, and respecting minimum rest after previous day’s closing.
- Calendar integration: uses cached work schedules pushed by HA; falls back to fixed time if calendar data is unavailable.
- Next ring computation: caches result and recalculates on changes or once per minute for safety.
- Snooze and dismiss: snooze defers to a future time; dismiss cancels snooze and advances skip floor to prevent immediate re-ring.
- Labels: human-friendly next alarm text and detail strings for UI.

```mermaid
flowchart TD
Tick["Every second tick"] --> Due{"alarm_due(now)?"}
Due -- No --> CacheNext["Use cached next ring"]
CacheNext --> Tick
Due -- Yes --> ShowOverlay["Show ring overlay"]
ShowOverlay --> Loop["Ring loop with crescendo"]
Loop --> Stop{"Stop/Snooze?"}
Stop -- Stop --> Dismiss["Dismiss: advance floor"]
Stop -- Snooze --> Snooze["Snooze until now+minutes"]
Snooze --> Loop
Dismiss --> Tick
```

**Diagram sources**
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [alarm_clock.cpp:679-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L679-L708)
- [tab5-alarm.yaml:737-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L737-L800)

**Section sources**
- [alarm_clock.h:55-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L120)
- [alarm_clock.cpp:106-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L247)
- [alarm_clock.cpp:257-321](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L257-L321)

### Notification Settings and Appointment Reminders
- Spoken announcement: optional TTS briefing triggered after ring starts; reads daily schedule and next appointment from calendars.
- Appointment reminders: firmware stores upcoming events pushed by HA and announces them at configurable lead time before each event.
- Data flow: HA periodically pushes up to 8 upcoming events; firmware marks them announced and generates screen and speech texts.

```mermaid
sequenceDiagram
participant HA as "tab5_reveil.yaml"
participant ESP as "tab5-alarm.yaml"
participant ENG as "alarm_clock.cpp"
HA->>ESP : Push upcoming appointments (every ~5 min)
ESP->>ENG : rdv_store(payload)
ENG->>ENG : Check rdv_due(lead_min) every second
ENG-->>ESP : out_screen/out_speech when due
ESP-->>HA : Trigger spoken briefing if enabled
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:420-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L420-L532)
- [tab5-alarm.yaml:350-373](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L350-L373)

**Section sources**
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)
- [alarm_clock.cpp:420-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L420-L532)

### Integration with Calendar Events
- Work schedules: calendar-derived work hours drive “before opening” mode and inform details shown in the popup.
- Month/day views: calendar popup requests month codes and day details; HA responds with encoded flags and working hours.
- Robustness: if calendar data is missing, engine falls back to fixed-time mode to avoid missing work alarms.

**Section sources**
- [tab5_calendar.yaml:35-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L35-L222)
- [alarm_clock.cpp:106-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L106-L153)

## Dependency Analysis
- UI depends on ESPHome scripts for actions; scripts depend on C++ engine for calculations and on media subsystem for audio.
- Engine depends on SNTP for accurate time and on cached calendar data for work schedules.
- HA depends on calendar entities to push schedules and to provide spoken announcements.

```mermaid
graph LR
UI["alarm_popup.yaml"] --> Scripts["tab5-alarm.yaml"]
Overlay["alarm_ring_overlay.yaml"] --> Scripts
Scripts --> Engine["alarm_clock.cpp"]
Engine --> Media["rtttl/media_player"]
HA["tab5_reveil.yaml / tab5_calendar.yaml"] --> Scripts
HA --> Engine
```

**Diagram sources**
- [alarm_popup.yaml:71-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L71-L139)
- [alarm_ring_overlay.yaml:44-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L44-L87)
- [tab5-alarm.yaml:431-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L535)
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_calendar.yaml:35-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L35-L222)

**Section sources**
- [tab5-alarm.yaml:431-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L535)
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)

## Performance Considerations
- Next ring calculation is cached and invalidated only on relevant changes or once per minute for safety against time resyncs.
- UI repaint is centralized via a single render function to keep HA and device in sync.
- Audio bus arbitration avoids conflicts between microphone and speaker; the ring loop explicitly manages wake word and speaker states to ensure audible alarms.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Alarm does not sound:
  - Ensure the alarm is enabled and a valid next ring exists.
  - Verify calendar data has been pushed; otherwise, calendar-based modes fall back to fixed time.
  - Check that the device time is synchronized via SNTP.
- Ring overlay not appearing:
  - Confirm the ring start script runs and overlay visibility is set.
  - Ensure no other modal blocks the overlay; the ring layer moves to foreground.
- Snooze not working:
  - Verify snooze interval is set and greater than zero.
  - Check that snooze_until is cleared on dismiss or when max ring duration ends.
- Appointment reminders not triggering:
  - Confirm HA pushes appointment payloads regularly.
  - Ensure the reminder lead time is configured and the device is active.

**Section sources**
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)

## Conclusion
The alarm clock configuration popup provides a comprehensive, user-friendly interface to schedule alarms, choose ring tones, and configure notifications. The underlying engine guarantees reliable timing and integrates tightly with calendar data for smart scheduling. The ring overlay offers clear controls for stopping or snoozing, while Home Assistant enriches the experience with spoken briefings and appointment reminders. The separation of concerns ensures robust operation even when Home Assistant is unavailable.