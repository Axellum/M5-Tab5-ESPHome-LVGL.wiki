# Alarm Clock System

<cite>
**Referenced Files in This Document**
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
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
10. Appendices

## Introduction
This document explains the alarm clock system implemented for the Tab5 device, focusing on:
- The scheduling engine that computes the next ring time from fixed times, calendar work shifts, and safety bounds.
- The notification system that plays alarms locally (RTTTL or optional media URL), shows a full-screen ring overlay, and supports snooze and auto-stop.
- The integration with Home Assistant for appointment reminders and spoken briefings.
- Timezone handling via SNTP and local day calculations.
- Edge cases such as DST transitions, missed rings after reboot, voice assistant interruptions, and I2S bus conflicts between microphone and speaker.

The design ensures the alarm can ring without Home Assistant being available; HA only enhances comfort with TTS briefings and appointment reminders.

## Project Structure
The alarm system spans firmware logic, UI components, and Home Assistant configuration:
- Firmware core: alarm scheduling, labels, melodies, and LVGL rendering helpers live in C++.
- ESPHome orchestration: entities, scripts, intervals, and state management are defined in YAML.
- UI components: LVGL screens for settings and ring overlay.
- Home Assistant: pushes upcoming appointments and provides spoken briefing services.

```mermaid
graph TB
subgraph "Firmware"
A["alarm_clock.h/.cpp<br/>Scheduling engine"]
B["tab5-alarm.yaml<br/>Entities, scripts, intervals"]
C["LVGL helpers<br/>(rendering functions)"]
end
subgraph "UI"
D["alarm_popup.yaml<br/>Settings modal"]
E["alarm_ring_overlay.yaml<br/>Full-screen ring overlay"]
end
subgraph "Home Assistant"
F["tab5_reveil.yaml<br/>Appointment push + briefing"]
end
B --> A
B --> D
B --> E
B --> F
A --> C
```

**Diagram sources**
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5-alarm.yaml:1-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L1133)
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [tab5_reveil.yaml:1-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L1-L199)

**Section sources**
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5-alarm.yaml:1-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L1133)
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [tab5_reveil.yaml:1-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L1-L199)

## Core Components
- Scheduling engine (C++): Computes next ring time using fixed time, workday calendar data, and constraints like earliest/latest bounds and minimum rest after previous day’s closing. It caches results to keep the 1-second tick cheap.
- Ring controller (YAML): Orchestrates starting/stopping the ring, managing cycles, crescendo volume, snooze, max ring duration, and overlay visibility.
- UI layers: Settings popup for configuring alarms; full-screen overlay for active ringing with large stop/snooze targets.
- Appointment reminders: HA pushes upcoming events; firmware stores them and triggers announcements at configured lead time.
- Voice assistant coordination: Ensures I2S bus is free before playing alarm sounds and temporarily enables wake word “Stop” during ringing.

Key responsibilities by file:
- alarm_clock.h/.cpp: Pure logic for next-ring calculation, snooze, dismissal, labels, melodies, and LVGL render helpers.
- tab5-alarm.yaml: Entities, scripts, intervals, and runtime control flow bridging UI and firmware logic.
- alarm_popup.yaml: LVGL layout for alarm settings; delegates actions to scripts.
- alarm_ring_overlay.yaml: Full-screen ring overlay layout and interactions.
- tab5_reveil.yaml: HA scripts to push appointments and speak morning briefing.

**Section sources**
- [alarm_clock.h:31-190](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L190)
- [alarm_clock.cpp:67-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L67-L247)
- [tab5-alarm.yaml:55-330](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L330)
- [alarm_popup.yaml:46-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L772)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5_reveil.yaml:35-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L199)

## Architecture Overview
The system separates concerns cleanly:
- Firmware owns all scheduling and timing decisions.
- YAML defines the user-facing controls and runtime behavior.
- LVGL renders UI but does not implement business logic.
- HA enriches experience with appointment lists and spoken briefings.

```mermaid
sequenceDiagram
participant Tick as "1s Interval"
participant Engine as "alarm_due()"
participant Controller as "tab5_alarm_ring_start"
participant Overlay as "alarm_ring_show/refresh"
participant Speaker as "rtttl/media_player"
participant VA as "microWakeWord"
Tick->>Engine : check now()
alt due
Engine-->>Tick : true
Tick->>Controller : start ring
Controller->>VA : enable "Stop" model
Controller->>Overlay : show overlay
loop until stop/snooze/max
Controller->>Speaker : play melody/cycle
Controller->>Overlay : refresh UI
Controller->>VA : stop/start around playback
end
Controller->>Controller : cleanup
else not due
Engine-->>Tick : false
end
```

**Diagram sources**
- [tab5-alarm.yaml:1061-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1061-L1091)
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)

## Detailed Component Analysis

### Scheduling Engine
Responsibilities:
- Compute next ring time across up to 8 days considering:
  - Fixed-time mode with weekly mask.
  - Workday-only mode using calendar shift data.
  - Opening-mode derived time based on shift start minus lead, clamped to earliest/latest, plus minimum rest after previous day’s closing.
- Handle timezone correctly by building local tm via helper and mktime.
- Cache next ring to avoid scanning every second; invalidate on config changes, calendar updates, or ring/snooze/dismiss.
- Provide labels for UI and diagnostic sensors.

Algorithm highlights:
- Next ring search uses a floor to prevent re-triggering already-passed times and a grace window on first boot to avoid missing early rings after OTA/restart.
- Snooze sets a future trigger time and increments a counter; dismiss advances the skip floor to prevent same-day re-ringing.
- Calendar readiness fallback ensures alarms still ring on fixed time if calendar data is unavailable.

```mermaid
flowchart TD
Start(["alarm_next_ring(now)"]) --> CheckCache{"Dirty or >1min?"}
CheckCache --> |No| ReturnCached["Return cached next_ts"]
CheckCache --> |Yes| Reset["Reset cache vars"]
Reset --> Enabled{"Enabled?"}
Enabled --> |No| ReturnZero["Return 0"]
Enabled --> |Yes| Floor["Compute floor = max(last_tick, skip_before)"]
Floor --> LoopDays["For offset 0..8"]
LoopDays --> DayCalc["ring_minute_for_day(offset)"]
DayCalc --> Valid{"Valid minute?"}
Valid --> |No| NextDay["Next day"]
Valid --> |Yes| Epoch["epoch_at(offset, minute)"]
Epoch --> AfterFloor{"ts > floor?"}
AfterFloor --> |No| NextDay
AfterFloor --> |Yes| SetNext["Set next_ts, offset, minute"]
SetNext --> ReturnNext["Return ts"]
NextDay --> LoopDays
ReturnZero --> End(["Exit"])
ReturnCached --> End
ReturnNext --> End
```

**Diagram sources**
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)
- [alarm_clock.cpp:46-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L46-L59)

**Section sources**
- [alarm_clock.h:75-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L75-L120)
- [alarm_clock.cpp:67-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L67-L193)
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)

### Notification System and Ring Overlay
Responsibilities:
- Start ring sequence when alarm is due.
- Manage cycles with crescendo volume and optional custom media URL from HA.
- Show/hide full-screen overlay with large stop/snooze buttons.
- Coordinate with voice assistant to allow “Stop” command while ensuring I2S bus availability.
- Enforce maximum ring duration and clean up resources.

Key behaviors:
- On start: mark ringing, interrupt vocal activity, ensure backlight on, close games, show overlay, enable wake word “Stop”, then run ring loop.
- Ring loop: set gain per cycle, refresh UI, play either RTTTL or media URL, manage microphone/speaker bus, listen for “Stop” in silence windows, enforce max duration.
- Stop/Snooze: stop audio, clear flags, optionally dismiss scheduled ring, hide overlay, restore volume, restart/stop wake word appropriately.

```mermaid
sequenceDiagram
participant UI as "alarm_ring_overlay.yaml"
participant Script as "tab5-alarm.yaml scripts"
participant Engine as "alarm_clock.cpp"
participant Speaker as "rtttl/media_player"
participant VA as "microWakeWord"
UI->>Script : "Arrêter" or "Répéter"
Script->>Engine : alarm_dismiss / alarm_snooze
Script->>Speaker : stop playback
Script->>UI : hide overlay
Script->>VA : manage models
Script->>Script : restore volume & refresh
```

**Diagram sources**
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)
- [tab5-alarm.yaml:859-951](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L859-L951)
- [alarm_ring_overlay.yaml:44-87](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L44-L87)
- [alarm_clock.cpp:232-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L232-L247)

**Section sources**
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)
- [tab5-alarm.yaml:859-951](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L859-L951)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)

### Alarm Popup Interface
Responsibilities:
- Present alarm configuration: enable/disable, fixed time, weekly mask, mode selection, calendar bounds, snooze duration, max ring duration, volume, crescendo, TTS, and appointment reminder settings.
- Delegate all interactions to ESPHome scripts; no logic in UI layer.
- Keep visual state synchronized through a central sync script that calls C++ render helpers.

User flows:
- Adjust time with hour/minute increment/decrement buttons.
- Toggle days of week chips; preset selector updates underlying mask.
- Choose mode (fixed, workdays, opening-derived).
- Configure lead time, earliest/latest bounds, and minimum rest hours.
- Preview melody and adjust volume; toggle crescendo.
- Enable spoken briefing and appointment announcements; configure lead time for reminders.

**Section sources**
- [alarm_popup.yaml:46-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L46-L772)
- [tab5-alarm.yaml:431-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L535)

### Calendar Integration and Appointment Reminders
Responsibilities:
- HA periodically pushes upcoming appointments (up to 8) with epoch timestamps and titles.
- Firmware stores and deduplicates entries, marking announced ones to avoid repeats.
- At configured lead time before an appointment, firmware displays a banner and optionally speaks a reminder.

Data contract:
- Payload format: “epoch|title~epoch|title…” with cleaned separators.
- Matching by epoch ensures stability across repeated pushes.

```mermaid
sequenceDiagram
participant HA as "tab5_reveil.yaml"
participant FW as "alarm_clock.cpp"
participant UI as "Central banner"
participant TTS as "assist_satellite"
HA->>FW : Push appointments (payload)
FW->>FW : Store & deduplicate
loop each second
FW->>FW : rdv_due(now, lead_min)
alt due
FW->>UI : Show screen text
FW->>TTS : Speak reminder
end
end
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:431-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L532)
- [tab5-alarm.yaml:1030-1051](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1030-L1051)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [alarm_clock.cpp:431-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L532)
- [tab5-alarm.yaml:1030-1051](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1030-L1051)

### Timezone Handling
- Local day calculations use a dedicated helper to convert offsets to local tm structures, avoiding pitfalls of simple arithmetic across DST boundaries.
- Epochs for specific wall-clock minutes are built by constructing a full tm and calling mktime, ensuring correct DST-aware conversion.
- SNTP provides current time; the system relies on local time for user-facing schedules.

**Section sources**
- [alarm_clock.cpp:46-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L46-L59)
- [alarm_clock.h:23-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L23-L26)

### Configuration and Entity Mapping
Core configuration lives in C++ struct mirrored from ESPHome entities:
- enabled, days_mask, fixed_min, mode, lead_min, earliest_min, latest_min, rest_hours, rest_mode, snooze_min, max_ring_min.
- All entity changes call a refresh script that updates the struct and invalidates the next-ring cache.

Melodies and preferences:
- Built-in RTTTL melodies with approximate durations used to size ring cycles.
- Optional custom media URL played via media player; falls back silently to local melody if HA is unreachable.
- Crescendo support increases volume gradually across cycles.

**Section sources**
- [alarm_clock.h:31-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L73)
- [alarm_clock.h:149-166](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L149-L166)
- [tab5-alarm.yaml:55-330](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L330)
- [alarm_clock.cpp:358-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L358-L405)

### Edge Cases and Coordination
- Missed rings after reboot: Grace window allows catching a ring shortly after startup; otherwise, skipped times are honored to avoid immediate re-ringing.
- DST transitions: Handled by building tm and using mktime; recalculation occurs at least once per minute as a safety net.
- Voice assistant interruptions: During ringing, wake word “Stop” is enabled; I2S bus is managed by stopping microphone capture before playing sound and restarting it afterward.
- Max ring duration: Prevents indefinite ringing if user is absent; cleans up and publishes events.
- Snooze vs dismiss: Snooze schedules a future ring; dismiss advances the skip floor so the same day’s alarm won’t repeat.

**Section sources**
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)
- [tab5-alarm.yaml:859-951](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L859-L951)

## Dependency Analysis
```mermaid
graph LR
A["alarm_clock.h/.cpp"] --> B["tab5-alarm.yaml"]
B --> C["alarm_popup.yaml"]
B --> D["alarm_ring_overlay.yaml"]
B --> E["tab5_reveil.yaml"]
B --> F["LVGL helpers (render)"]
```

- Firmware depends on calendar data pushed by HA and SNTP for time.
- YAML scripts depend on firmware APIs for scheduling and labels.
- UI components depend on YAML scripts to change state and on firmware render helpers to update visuals.
- HA depends on firmware services to receive appointment lists and emits TTS briefings.

**Diagram sources**
- [alarm_clock.h:1-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L1-L247)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)
- [tab5-alarm.yaml:1-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L1133)
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [tab5_reveil.yaml:1-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L1-L199)

**Section sources**
- [tab5-alarm.yaml:1-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L1133)
- [alarm_clock.cpp:1-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L1-L724)

## Performance Considerations
- The 1-second interval performs a single integer comparison against a cached next ring timestamp; recalculations occur only on config/calendar changes or at least once per minute.
- Scanning up to 8 days is bounded and infrequent; caching avoids heavy computation on hot path.
- Volume crescendo uses simple arithmetic per cycle; melody durations are approximate but sufficient for pacing.
- I2S bus coordination prevents silent alarms and ensures reliable playback by explicitly stopping microphone capture before speaker use and vice versa.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Alarm does not ring:
  - Verify SNTP time is valid and calendar data has been pushed.
  - Ensure alarm is enabled and at least one day or workday matches within the search window.
  - Check that the next ring is not in the past due to skip floor; dismiss or wait for next day.
- Missed ring after reboot:
  - Grace window covers short delays; if missed, the system will schedule the next occurrence.
- No sound during ringing:
  - Confirm I2S bus is free; microphone capture may block speaker. The system stops mic before playing and waits for release.
  - If using custom media URL, ensure HA is reachable; otherwise, local RTTTL melody will play.
- Voice assistant interference:
  - Wake word “Stop” is enabled during ringing; ensure microWakeWord is running and not blocked by ongoing TTS or media playback.
- Excessive ringing:
  - Max ring duration prevents indefinite loops; verify configuration and that dismiss/snooze clears state properly.

**Section sources**
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)
- [tab5-alarm.yaml:859-951](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L859-L951)
- [alarm_clock.cpp:155-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L193)

## Conclusion
The alarm clock system delivers robust, offline-capable scheduling with rich integrations for calendar-based work shifts and appointment reminders. Its design emphasizes reliability (caching, grace windows, DST-safe time math), usability (clear UI, snooze, crescendo), and resilience (voice assistant coordination, I2S bus management). Home Assistant enhances the experience without becoming a dependency for core alarm functionality.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API and Data Contracts Summary
- Next ring computation:
  - Inputs: enabled flag, days mask, fixed time, mode, lead time, earliest/latest bounds, rest hours, rest mode.
  - Outputs: next ring timestamp and labels for UI.
- Appointment reminders:
  - Input payload: “epoch|title~epoch|title…”.
  - Behavior: store, deduplicate by epoch, announce at lead time, mark announced.
- Ring lifecycle:
  - Start on due, cycle with crescendo, allow snooze/dismiss, enforce max duration, cleanup resources.

**Section sources**
- [alarm_clock.h:55-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L120)
- [alarm_clock.cpp:108-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L193)
- [alarm_clock.cpp:431-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L532)
- [tab5-alarm.yaml:675-857](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L857)