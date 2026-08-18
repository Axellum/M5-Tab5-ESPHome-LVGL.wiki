# Alarm Scheduling Engine

<cite>
**Referenced Files in This Document**
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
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

## Introduction
This document explains the alarm scheduling engine core that powers wake-up and appointment announcements on the device. It covers:
- Three alarm modes (FIXE, TRAVAIL, EMBAUCHE) and their calculation algorithms
- Next-ring computation with calendar integration, timezone handling via local_day_from_offset(), and daylight saving transitions
- The alarm state machine including snooze, dismissal, and a grace period to prevent missed alarms after restarts
- Performance optimizations such as cached next-ring calculations, one-second tick processing, and skip floor persistence across reboots
- Examples of configuration scenarios, edge cases, and how alarm modes relate to Home Assistant calendar data

## Project Structure
The alarm system is split between:
- A pure C++ scheduling engine (no network calls) for date/time math, mode logic, and state management
- An ESPHome YAML layer that exposes configuration entities, scripts, and UI wiring to LVGL
- Home Assistant packages that push calendar and appointment data into the device

```mermaid
graph TB
subgraph "Device Firmware"
A["alarm_clock.h/.cpp<br/>Scheduling engine"]
B["tab5-alarm.yaml<br/>ESPHome config & scripts"]
C["LVGL UI components<br/>alarm_popup / alarm_ring_overlay"]
end
subgraph "Home Assistant"
D["tab5_calendar.yaml<br/>Calendar aggregation"]
E["tab5_alerts.yaml<br/>Alert queue & dismiss"]
end
D --> A
E --> B
B --> A
B --> C
```

**Diagram sources**
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)

**Section sources**
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)

## Core Components
- AlarmCfg: mirrors ESPHome entities into a single configuration struct used by the engine
- Mode constants: FIXE (fixed time), TRAVAIL (fixed time on workdays), EMBAUCHE (derived from opening hours)
- Next-ring computation: alarm_next_ring() with caching and floor-based skipping
- Due detection: alarm_due() called once per second by the tick loop
- Snooze and dismissal: alarm_snooze(), alarm_dismiss()
- Calendar readiness: alarm_calendar_ready() ensures safe fallback when calendar data is missing
- Appointment reminders: rdv_* functions manage upcoming appointments and announcements
- UI rendering helpers: alarm_render_settings(), alarm_ring_show/refresh/hide(), status icon updates

**Section sources**
- [alarm_clock.h:38-166](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L166)
- [alarm_clock.cpp:108-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L247)

## Architecture Overview
The engine is designed to be fully autonomous: it uses SNTP time and locally cached schedule data to compute alarms without requiring Home Assistant at ring time. HA provides comfort features like spoken announcements and custom media URLs.

```mermaid
sequenceDiagram
participant Tick as "1s Tick"
participant Engine as "alarm_clock.cpp"
participant Cal as "HA Calendar (cached)"
participant UI as "LVGL Overlay"
participant HA as "Home Assistant"
Tick->>Engine : alarm_due(now)
Engine->>Engine : alarm_next_ring(now)
Engine->>Cal : read cal_jours_data[] (local cache)
Cal-->>Engine : work/rest + hours_ouverture
Engine-->>Tick : true if due
alt ringing
Tick->>UI : show overlay
UI->>HA : optional TTS/media URL
UI-->>Engine : snooze/dismiss events
Engine->>Engine : update snooze_until / skip_floor
end
```

**Diagram sources**
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

## Detailed Component Analysis

### Alarm Modes and Calculation Algorithms
- FIXE: Rings at fixed_min on selected days (bitmask). Ignores calendar.
- TRAVAIL: Rings at fixed_min only on days marked as work in the calendar; ignores day bitmask for workdays.
- EMBAUCHE: Derives ring time from calendar opening start minus lead_min, clamped within earliest_min/latest_min. Also enforces minimum rest after previous day’s closing time when configured.

Key behaviors:
- If calendar data is not ready, calendar-driven modes fall back to fixed time to avoid missing work shifts.
- For non-work days, behavior depends on rest_mode: silence or fixed time using the day mask.
- EMBAUCHE respects previous day’s closing time to enforce rest_hours, bounded by earliest/latest limits.

```mermaid
flowchart TD
Start(["ring_minute_for_day(offset, day)"])
CheckCal{"Calendar ready?"}
WorkDay{"Work day?"}
Mode{"Mode"}
Fixe["Return fixed_min if day selected else -1"]
Rest{"Rest day"}
Silence["Return -1 (silence)"]
FixedOnRest["Return fixed_min"]
Travail["Return fixed_min"]
EmbaucheStart["Parse shift start"]
Lead["m = clamp(start - lead_min, earliest, latest)"]
PrevClose{"Previous day closed?"}
RestMin["Apply rest_hours floor"]
ReturnM["Return m"]
Start --> CheckCal
CheckCal --> |No| Fixe
CheckCal --> |Yes| WorkDay
WorkDay --> |No| Rest
Rest --> |Silence| Silence
Rest --> |Fixed| FixedOnRest
WorkDay --> |Yes| Mode
Mode --> |TRAVAIL| Travail
Mode --> |EMBAUCHE| EmbaucheStart
EmbaucheStart --> Lead
Lead --> PrevClose
PrevClose --> |Yes| RestMin
PrevClose --> |No| ReturnM
RestMin --> ReturnM
```

**Diagram sources**
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)

**Section sources**
- [alarm_clock.h:38-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L38-L73)
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)

### Next-Ring Computation and Calendar Integration
- Scans up to 8 days ahead to cover all weekday combinations plus a full week of silent rest days.
- Uses local_day_from_offset() to correctly handle DST transitions when converting wall-clock minutes to epoch.
- Skips any candidate times at or before the “floor” (skip floor or last tick), preventing immediate re-rings and missed catches during restarts.
- Caches results for up to 60 seconds unless invalidated by configuration changes, calendar pushes, or ring/snooze/dismiss actions.

```mermaid
flowchart TD
NStart(["alarm_next_ring(now)"])
Cache{"Cache valid < 60s?"}
Invalidate["Reset cache vars"]
Enabled{"Enabled?"}
Floor["Compute floor = max(last_tick, skip_before)"]
Loop["For offset 0..8"]
Day["local_day_from_offset(offset)"]
Minute["ring_minute_for_day(offset, day)"]
Epoch["epoch_at(offset, minute)"]
Skip{"ts > floor?"}
Save["Save next_ts, offset, minute"]
ReturnNext["Return next_ts"]
NoNext["Return 0"]
NStart --> Cache
Cache --> |Yes| ReturnNext
Cache --> |No| Invalidate
Invalidate --> Enabled
Enabled --> |No| NoNext
Enabled --> |Yes| Floor
Floor --> Loop
Loop --> Day
Day --> Minute
Minute --> Epoch
Epoch --> Skip
Skip --> |Yes| Save
Save --> ReturnNext
Skip --> |No| Loop
```

**Diagram sources**
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)
- [alarm_clock.cpp:46-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L46-L59)

**Section sources**
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

### Timezone Handling and DST Transitions
- All date conversions go through local_day_from_offset(), ensuring correct handling of summer/winter time switches.
- epoch_at() builds a full tm structure and uses mktime() to convert wall-clock minutes to epoch safely around DST boundaries.

**Section sources**
- [tab5_custom.h:42-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L42-L48)
- [alarm_clock.cpp:46-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L46-L59)

### Alarm State Machine: Snooze, Dismissal, Grace Period
- Snooze: Sets a future time until which no ring will occur; when reached, alarm_due() returns true exactly once.
- Dismissal: Clears snooze and advances the skip floor so the current day’s ring does not repeat immediately.
- Grace period: On first call after boot, a 120-second window allows catching a missed ring shortly after restart or OTA.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Snoozed : "alarm_snooze(minutes)"
Snoozed --> Idle : "now >= snooze_until"
Idle --> Ringing : "alarm_due() && next == now"
Ringing --> Snoozed : "user presses snooze"
Ringing --> Idle : "dismiss / stop"
Idle --> Idle : "tick continues"
```

**Diagram sources**
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)

**Section sources**
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)

### Persistence Across Reboots: Skip Floor
- The skip floor is persisted in NVS and restored at boot to avoid ringing again within a short window after a stop or restart.
- The refresh script restores the floor from ESPHome globals if present, then writes back periodically.

**Section sources**
- [tab5-alarm.yaml:431-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L475)
- [tab5-alarm.yaml:1125-1132](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1125-L1132)

### Appointment Reminders
- Appointments are stored and announced based on a lead time. Each entry is tracked by epoch to avoid re-announcing after repeated pushes.
- rdv_due() checks for upcoming appointments within the lead window and formats screen and speech outputs.

**Section sources**
- [alarm_clock.cpp:408-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L408-L532)

### UI and Interaction
- Settings popup renders current mode, time, day mask, bounds, rest settings, melody, volume, crescendo, snooze, and appointment toggles.
- Ring overlay shows current time, title, subtitle, and snooze button; refreshes with snooze count and remaining time.

**Section sources**
- [alarm_clock.cpp:551-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L551-L724)
- [tab5-alarm.yaml:537-554](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L537-L554)

## Dependency Analysis
- The engine depends on:
  - tab5_custom.h for timezone-safe date arithmetic
  - Local calendar cache populated by Home Assistant scripts
  - ESPHome entities and scripts for configuration and UI
  - Optional Home Assistant services for TTS and custom media URLs

```mermaid
graph LR
HA["Home Assistant"] --> CalPush["tab5_calendar.yaml"]
CalPush --> Cache["cal_jours_data[] (device cache)"]
Cache --> Engine["alarm_clock.cpp"]
Engine --> UI["LVGL overlays"]
Engine --> RTTTL["rtttl speaker"]
UI --> HA
```

**Diagram sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [alarm_clock.cpp:108-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L193)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [alarm_clock.cpp:108-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L193)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)

## Performance Considerations
- One-second tick: alarm_due() performs a single integer comparison path; heavy computation is avoided by caching.
- Cached next-ring: Results are reused for up to 60 seconds unless invalidated by configuration/calendar changes or ring/snooze/dismiss events.
- Skip floor: Prevents unnecessary re-evaluation and avoids re-ringing after stop/restart; persisted to NVS every minute.
- Minimal I/O: Scheduling logic is pure C++; network calls are limited to optional TTS/media URL playback.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No ring on workday: Ensure calendar data is ready; otherwise calendar-driven modes fall back to fixed time. Verify cal_jours_data contains work/rest flags and hours_ouverture.
- Missed ring after reboot: Confirm grace period behavior and skip floor restoration; check that alarm_skip_floor is loaded from NVS and written back periodically.
- DST issues: Validate that local_day_from_offset() is used for all date conversions; avoid direct minuit+offset arithmetic.
- Snooze not triggering: Verify snooze_until is set and alarm_due() is called each second; ensure snooze is not cleared by accidental dismiss.
- Volume or sound issues: During ringing, microphone capture can block I2S bus; the ring loop stops mic capture before playing rtttl to avoid silence.

**Section sources**
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

## Conclusion
The alarm scheduling engine delivers reliable, low-overhead wake-up and appointment notifications with robust timezone handling and graceful recovery after restarts. Its three modes provide flexibility for fixed schedules, workday-aware alerts, and dynamic pre-opening alarms tied to calendar data. Performance is optimized through caching, minimal tick work, and persistent skip floors, while UI and HA integrations enhance usability without compromising autonomy.

[No sources needed since this section summarizes without analyzing specific files]