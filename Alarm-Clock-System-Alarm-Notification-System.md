# Alarm Notification System

<cite>
**Referenced Files in This Document**
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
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
10. [Appendices](#appendices)

## Introduction
This document explains the alarm notification and ring system for the device, covering:
- Full-screen ring overlay with large time display, alarm title, and snooze controls
- RTTTL melody system with built-in sounds, volume ramping (crescendo), and automatic ring duration limits
- Notification pipeline including speech announcements for upcoming appointments, coordination with voice assistant interruptions, and status icon behavior in the header bar
- Snooze functionality with configurable intervals and dismissal that prevents same-day recurrence
- Customization examples and integration with Home Assistant for custom sound URLs
- Troubleshooting common audio issues related to microphone/speaker bus contention

## Project Structure
The alarm system spans firmware logic, LVGL UI components, and Home Assistant configuration:
- Firmware engine: pure C++ alarm scheduler, melodies, and rendez-vous announcer
- LVGL overlays: full-screen ring overlay and settings popup
- ESPHome orchestration: entities, scripts, rtttl player, media player path, and state synchronization
- Home Assistant: calendar data push and optional custom sound URL

```mermaid
graph TB
subgraph "Firmware"
A["alarm_clock.cpp/.h<br/>Scheduler, melodies, RDV"]
B["LVGL Overlay<br/>alarm_ring_overlay.yaml"]
C["LVGL Popup<br/>alarm_popup.yaml"]
end
subgraph "ESPHome"
D["tab5-alarm.yaml<br/>Scripts, entities, rtttl/media_player"]
end
subgraph "Home Assistant"
E["tab5_calendar.yaml<br/>Work hours & events"]
end
E --> D
D --> A
D --> B
D --> C
A --> B
A --> C
```

**Diagram sources**
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.h:55-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L73)
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

**Section sources**
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.h:55-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L73)
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [alarm_popup.yaml:1-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L1-L772)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

## Core Components
- Alarm scheduler and state machine: computes next ring time, handles snooze/dismiss, and enforces grace periods and skip floors to avoid immediate re-ringing or missed rings after restarts
- Ring overlay UI: full-screen layer with large clock, title, subtitle, stop and snooze buttons, and a scrim tap-to-stop
- Settings popup: mode selection (fixed, workdays, opening-time based), day mask, lead/bounds, rest hours, snooze interval, max ring duration, volume/crescendo, TTS and RDV announcement toggles
- Melody system: built-in RTTTL melodies with approximate durations; crescendo gain per cycle
- Announcement pipeline: stores upcoming appointments from HA, announces on screen and via TTS at configured lead times, coordinated with voice assistant interruptions
- Status icon: header bar alarm icon reflects enabled state and whether a future ring is actually scheduled

**Section sources**
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [alarm_clock.cpp:359-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L359-L405)
- [alarm_clock.cpp:473-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L473-L520)
- [alarm_clock.cpp:670-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L670-L724)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [alarm_popup.yaml:257-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L257-L772)
- [tab5-alarm.yaml:55-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L346)

## Architecture Overview
The system is designed to ring without Home Assistant. Time comes from SNTP, work schedules are cached locally, and melodies are synthesized on-device. HA augments the experience with appointment lists and optional custom sound URLs.

```mermaid
sequenceDiagram
participant Tick as "1s tick"
participant Sched as "alarm_due()"
participant UI as "Overlay + Popup"
participant ESP as "ESPHome scripts"
participant Audio as "rtttl / media_player"
participant VA as "Voice Assistant"
Tick->>Sched : check now
alt due
Sched-->>ESP : trigger ring start
ESP->>VA : interrupt vocal if needed
ESP->>UI : show overlay (time, title, snooze)
loop until stop/snooze/max
ESP->>Audio : play melody or HA URL with crescendo
Audio-->>ESP : finished
ESP->>UI : refresh snooze label
opt user says "Stop"
VA-->>ESP : wake word detected
ESP->>Audio : stop
ESP->>UI : hide overlay
end
end
else not due
Sched-->>Tick : wait
end
```

**Diagram sources**
- [alarm_clock.cpp:200-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L230)
- [tab5-alarm.yaml:675-830](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L830)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)

## Detailed Component Analysis

### Full-Screen Ring Overlay
- Purpose: Immediate, glanceable alarm interface with minimal interaction
- Elements:
  - Scrim background that stops the alarm when tapped
  - Large current time display
  - Title (“Réveil” or “Répétition N”)
  - Subtitle showing context (e.g., work schedule details)
  - Two large action buttons: Stop and Snooze
  - Bottom hint text guiding voice or touch stop
- Behavior:
  - Always brought to foreground and hidden only by explicit stop, snooze, or max ring duration
  - Not auto-closed by inactivity timers

**Section sources**
- [alarm_ring_overlay.yaml:1-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L1-L95)
- [alarm_clock.cpp:670-708](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L670-L708)

### Alarm Scheduler and Next Ring Calculation
- Computes next ring across up to 8 days using:
  - Fixed time mode with day mask
  - Workday mode (calendar-driven)
  - Opening-time mode derived from calendar shift start minus lead, clamped to earliest/latest bounds and respecting minimum rest after previous day’s close
- Cache strategy:
  - Recomputes only on changes or once per minute for safety against DST/SNTP resync
  - Uses a skip floor to prevent immediate re-trigger after dismissal or during grace window post-restart
- Snooze and dismiss:
  - Snooze sets a future time and increments repetition count
  - Dismiss clears snooze and advances skip floor so the same day does not ring again

```mermaid
flowchart TD
Start([Next ring computation]) --> CheckEnabled{"Enabled?"}
CheckEnabled --> |No| None["No ring scheduled"]
CheckEnabled --> |Yes| ComputeFloor["Compute floor = max(skip_before, last_tick or grace)"]
ComputeFloor --> LoopDays["For next 8 days"]
LoopDays --> DayMode{"Mode"}
DayMode --> |Fixed| UseFixed["Use fixed_min if day selected"]
DayMode --> |Workdays| UseCal["Use fixed_min on workdays"]
DayMode --> |Opening| Derive["Start - lead, clamp to bounds, apply rest_hours"]
UseFixed --> Candidate["Candidate timestamp"]
UseCal --> Candidate
Derive --> Candidate
Candidate --> Valid{"ts > floor?"}
Valid --> |Yes| ReturnNext["Return ts"]
Valid --> |No| NextDay["Next day"]
NextDay --> LoopDays
LoopDays --> |Done| None
```

**Diagram sources**
- [alarm_clock.cpp:108-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L193)
- [alarm_clock.h:55-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L73)

**Section sources**
- [alarm_clock.cpp:108-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L193)
- [alarm_clock.cpp:200-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L200-L247)
- [alarm_clock.h:79-114](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L79-L114)

### RTTTL Melodies and Crescendo Volume Ramping
- Built-in melodies defined as RTTTL strings with approximate durations used to size loops
- Volume ramping:
  - Base volume set by user entity
  - If crescendo enabled, each cycle increases effective gain from a floor (35%) toward full base over several cycles
  - Applied both to local rtttl playback and to media_player when playing a custom URL
- Safety:
  - Max ring duration prevents indefinite ringing if no interaction occurs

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
class Melody {
+string name
+string score
+uint32_t ms
}
class RingGain {
+float alarm_ring_gain(base, cycle, crescendo) float
}
AlarmCfg --> RingGain : "uses"
RingGain --> Melody : "applies per cycle"
```

**Diagram sources**
- [alarm_clock.h:55-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L55-L73)
- [alarm_clock.cpp:359-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L359-L405)
- [tab5-alarm.yaml:738-815](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L738-L815)

**Section sources**
- [alarm_clock.cpp:359-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L359-L405)
- [tab5-alarm.yaml:738-815](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L738-L815)

### Appointment Announcements and Voice Assistant Coordination
- Upcoming appointments are pushed from HA into a local list with epoch timestamps and titles
- At each tick, the system checks if any appointment is within the configured lead time and not yet announced
- On due:
  - Updates a screen banner with time and title
  - Produces a TTS announcement formatted for natural speech
- During active ringing, announcements are suppressed to avoid audio overlap and interference with wake-word listening for “Stop”
- Voice assistant interruption:
  - Before starting the ring, the system interrupts any ongoing voice response to free the I2S bus
  - While ringing, the system periodically stops the microphone to allow the speaker to play without contention, then restores it for wake-word detection between cycles

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant FW as "Firmware"
participant TTS as "TTS"
participant VA as "Voice Assistant"
participant SPK as "Speaker"
HA->>FW : push appointments (epoch|title~...)
loop every second
FW->>FW : rdv_due(now, lead_min)
alt due
FW->>SPK : announce (screen + TTS)
Note over FW,SPK : If alarm_ringing == true, skip to avoid overlap
end
end
FW->>VA : interrupt if speaking before ring
FW->>SPK : play ring (rtttl or HA URL)
loop between cycles
FW->>VA : stop mic capture temporarily
FW->>SPK : play next cycle
FW->>VA : resume mic capture
end
```

**Diagram sources**
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [tab5-alarm.yaml:675-830](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L830)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

**Section sources**
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [tab5-alarm.yaml:675-830](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L830)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

### Status Icon in Device Header Bar
- Displays an alarm icon whose color indicates:
  - Off: inactive color
  - Armed but no future ring: warning color (e.g., weekend-only or no workdays)
  - Armed with a future ring: success color
- Updated whenever settings sync or at ring start/end

**Section sources**
- [alarm_clock.cpp:710-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L724)
- [tab5-alarm.yaml:477-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L477-L535)

### Snooze Functionality and Dismissal
- Snooze:
  - Configurable interval (1–30 minutes)
  - Sets a future time; each snooze increments repetition count
  - Overlay shows “Repeat · X min” updated per cycle
- Dismiss:
  - Clears snooze and advances skip floor so the same day will not ring again
  - Turning off the alarm also dismisses any active ring and cancels snooze

**Section sources**
- [alarm_clock.cpp:232-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L232-L247)
- [alarm_ring_overlay.yaml:70-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L70-L88)
- [tab5-alarm.yaml:55-77](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L77)

### Calendar Integration and Opening-Time Mode
- HA pushes daily codes and work hours for up to 31 days, including holidays, school vacations, and events
- The firmware uses this to:
  - Determine work vs rest days
  - Derive opening-time-based alarms: start time minus lead, bounded by earliest/latest and minimum rest after previous day’s close
- Labels in the settings popup reflect today’s work hours or “rest”

**Section sources**
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)
- [alarm_popup.yaml:457-491](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L457-L491)

## Dependency Analysis
Key dependencies and coupling:
- tab5-alarm.yaml orchestrates entities, scripts, rtttl, and media_player; it calls into alarm_clock.cpp functions for scheduling, labels, and gain
- alarm_clock.cpp depends on local time (SNTP), calendar cache, and LVGL UI pointers injected by YAML scripts
- Home Assistant provides calendar data and optional custom sound URL; fallback to local RTTTL ensures reliability
- Voice assistant coordination is required to manage I2S bus contention between microphone and speaker

```mermaid
graph LR
HA["Home Assistant"] --> |Calendar push| FW["Firmware (alarm_clock)"]
FW --> |Labels/Gain| UI["LVGL Overlay/Popup"]
FW --> |Schedule| ESP["ESPHome Scripts"]
ESP --> |rtttl/media_player| Audio["Speaker"]
ESP --> |Interrupt| VA["Voice Assistant"]
VA --> |Wake word 'Stop'| ESP
```

**Diagram sources**
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

**Section sources**
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)
- [alarm_clock.cpp:155-230](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L230)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

## Performance Considerations
- One-second tick performs a single integer comparison; next ring is cached and recomputed only on changes or once per minute
- Grace window after restart avoids swallowing near-future alarms while preventing stale catch-up
- I2S bus mutex requires careful sequencing: microphone must be stopped before speaker plays and resumed afterward to avoid silent rings or stuck states
- Media player buffer and network pacing help prevent audio gaps during TTS/ring playback

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common audio issues and resolutions:
- Silent ring when wake word is active:
  - Cause: Microphone holds the I2S bus; speaker cannot acquire it
  - Resolution: Ensure the ring loop stops microphone capture before playing and waits for release; verify the relay sequence in the ring loop
- Speaker stuck in starting state after a ring:
  - Cause: Playback did not fully complete or was interrupted
  - Resolution: Wait for rtttl/media_player to finish; ensure timeouts are sufficient; re-run cleanup to restore volume and state
- No announcement during ring:
  - Cause: Announcements are suppressed while ringing to avoid overlap and wake-word interference
  - Resolution: This is expected; announcements occur outside ringing windows or when ringing is disabled
- Custom sound URL not playing:
  - Cause: Home Assistant unavailable or URL empty
  - Resolution: Verify HA connectivity and that the URL entity is set; fallback to local RTTTL automatically

**Section sources**
- [tab5-alarm.yaml:738-830](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L738-L830)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

## Conclusion
The alarm system combines a robust, offline-capable scheduler with a user-friendly full-screen ring overlay, flexible melody options, and intelligent announcements. It coordinates carefully with the voice assistant to ensure reliable audio output and responsive control. Configuration through the LVGL popup and Home Assistant enables customization of modes, schedules, snooze intervals, and sound sources, while safeguards like skip floors, grace windows, and max ring duration keep behavior predictable and safe.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Examples: Notification Customization
- Change alarm mode:
  - Fixed time, workdays, or opening-time based
  - Adjust lead time and earliest/latest bounds for opening-time mode
- Configure snooze:
  - Set snooze interval (1–30 minutes)
  - Observe repetition count in overlay
- Enable/disable crescendo:
  - Toggle progressive volume increase per cycle
- Add custom sound URL:
  - Provide a Home Assistant-hosted media URL; if unavailable, falls back to local RTTTL

**Section sources**
- [alarm_popup.yaml:257-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L257-L772)
- [tab5-alarm.yaml:259-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L259-L346)
- [tab5-alarm.yaml:738-815](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L738-L815)