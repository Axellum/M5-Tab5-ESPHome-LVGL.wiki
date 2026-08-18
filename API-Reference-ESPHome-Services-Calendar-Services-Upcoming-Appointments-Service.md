# Upcoming Appointments Service

<cite>
**Referenced Files in This Document**
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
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
This document provides detailed API documentation for the upcoming appointments service that powers automatic announcements on the device. The service receives a compact payload of upcoming appointments, stores them locally, and triggers precise second-level announcements based on configurable lead time. It integrates with the alarm clock subsystem to produce both on-screen notifications and spoken announcements via the notification pipeline.

Key capabilities:
- Receives a payload of upcoming appointments from Home Assistant every 5 minutes.
- Stores appointments locally and prevents duplicate announcements across repeated pushes or after power outages using epoch-based matching.
- Triggers announcements at exact second precision when an appointment is due within a configured lead window.
- Produces synchronized screen text and speech output through the device’s notification pipeline.

## Project Structure
The feature spans Home Assistant (payload construction and scheduling) and ESPHome firmware (storage, timing, and announcement triggering).

```mermaid
graph TB
HA["Home Assistant<br/>tab5_reveil.yaml"] --> |Pushes payload| API["ESPHome API<br/>tab5-api-logic.yaml"]
API --> Store["Firmware Storage<br/>rdv_store() in alarm_clock.cpp"]
Store --> Timer["1s Tick Loop<br/>tab5-alarm.yaml"]
Timer --> Due["Due Check<br/>rdv_due() in alarm_clock.cpp"]
Due --> Notify["Notification Pipeline<br/>tab5-alarm.yaml scripts"]
Notify --> TTS["TTS / Media Player<br/>speaker_player"]
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

## Core Components
- Payload contract: "epoch|titre~epoch|titre~…" where epoch is a UTC Unix timestamp and titre is a cleaned title (separators removed on the Home Assistant side).
- Local storage: rdv_store() parses the payload into an internal list of up to ALARM_RDV_MAX entries, preserving previously announced items by matching epochs to avoid re-announcing.
- Due detection: rdv_due(now, lead_min) checks if any stored appointment is within the lead window and not yet announced; it returns formatted screen and speech strings.
- Integration: A 1-second tick loop calls rdv_due() and triggers the announcement script when due.

**Section sources**
- [alarm_clock.h:168-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L168-L189)
- [alarm_clock.cpp:431-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L521)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

## Architecture Overview
The system separates concerns between Home Assistant (data preparation and push scheduling) and the device firmware (persistence, timing, and audio/visual output).

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API"
participant FW as "Firmware (alarm_clock)"
participant LOOP as "1s Tick Loop"
participant NTF as "Notification Pipeline"
HA->>API : Push payload "epoch|titre~..."
API->>FW : rdv_store(payload)
Note over FW : Parse records, preserve announced epochs
LOOP->>FW : rdv_due(now, lead_min)
alt Appointment due
FW-->>NTF : {screen_text, speech_text}
NTF->>NTF : Play TTS via speaker_player
NTF-->>LOOP : Update UI state
else No appointment due
FW-->>LOOP : Continue
end
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L521)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

## Detailed Component Analysis

### API: tab5_maj_rdv_prochains
- Purpose: Accepts a payload string of upcoming appointments and persists them locally.
- Input:
  - payload: string in format "epoch|titre~epoch|titre~…", max 8 entries, epoch is UTC Unix timestamp, titles are pre-cleaned (no |, ~, ;).
- Behavior:
  - Parses each record by splitting on ~ and then |.
  - Converts epoch to time_t and stores start time and title.
  - Preserves previously announced appointments by epoch to prevent re-announcement on subsequent pushes.
  - Updates next appointment label sensor.

**Section sources**
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)
- [alarm_clock.h:168-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L168-L189)

### Local Storage: rdv_store()
- Data structure: Fixed-size array of Rdv entries with fields start (time_t), announced (bool), titre (string).
- Parsing logic:
  - Splits payload by ~ to get records.
  - For each record, splits by | to extract epoch and titre.
  - Validates epoch > 0 and stores entry.
  - Marks entries as already announced if their epoch was previously announced before clearing and repopulating.
- Memory management:
  - Clears previous list before repopulating to avoid memory growth.
  - Enforces maximum number of entries to bound memory usage.

**Section sources**
- [alarm_clock.cpp:410-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L463)
- [alarm_clock.h:168-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L168-L189)

### Due Detection: rdv_due()
- Inputs: current time (now), lead window in minutes (lead_min).
- Logic:
  - Iterates stored appointments.
  - Skips already announced or invalid entries.
  - Checks if now is within lead window before appointment start.
  - Handles late discovery: if appointment started more than 60 seconds ago, marks as announced without triggering.
  - Generates screen text (e.g., "HH:MM · Title (in X min)") and speech text (e.g., "Reminder: Title, at HH hours MM, in X minutes.").
- Output: Returns true if an appointment is due and sets output strings.

**Section sources**
- [alarm_clock.cpp:473-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L473-L521)
- [alarm_clock.h:182-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L182-L189)

### Notification Pipeline Integration
- Trigger: A 1-second interval loop checks for due appointments when the alarm is not ringing and RDV announcements are enabled.
- Action: When rdv_due() returns true, the system executes a script to announce the appointment via TTS using the media player.
- Audio handling: Ensures no overlap with alarm ringing or other announcements; uses media_player with announcement flag for proper bus management.

**Section sources**
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)
- [tab5-alarm.yaml:764-785](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L764-L785)

### Home Assistant Script: tab5_rdv_prochains
- Purpose: Builds the payload from calendar events and pushes it to the device.
- Data sources: Family and work calendars, excluding "Work" events.
- Processing:
  - Filters events with timestamps (not all-day events).
  - Cleans titles by replacing separators (| → /, ~ → -, ; → ,).
  - Formats epoch with zero-padding for lexicographic sorting.
  - Sorts chronologically, deduplicates, and limits to 8 entries.
- Schedule: Runs every 5 minutes and on calendar changes or device connection.

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)

## Dependency Analysis
The system has clear separation between data preparation (Home Assistant) and execution (firmware):

```mermaid
graph LR
HA_Script["HA Script<br/>tab5_reveil.yaml"] --> API_Service["ESPHome Service<br/>tab5-api-logic.yaml"]
API_Service --> RDV_Store["rdv_store()<br/>alarm_clock.cpp"]
RDV_Store --> RDV_Due["rdv_due()<br/>alarm_clock.cpp"]
RDV_Due --> Announce_Script["Announcement Script<br/>tab5-alarm.yaml"]
Announce_Script --> Media_Player["Media Player<br/>speaker_player"]
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L521)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:431-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L521)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

## Performance Considerations
- Payload size: Limited to 8 entries to prevent excessive memory usage and parsing overhead.
- Parsing efficiency: Simple string operations with fixed delimiters (~ and |) for fast processing.
- Announcement frequency: Controlled by lead_min configuration to avoid frequent interruptions.
- Time handling: Uses UTC timestamps to ensure consistent behavior across timezones and daylight saving transitions.
- Memory management: Regular clearing and repopulation of appointment list prevents memory leaks during long-running sessions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and solutions:

1. **Duplicate announcements**: Ensure epoch values are unique and consistent. The system uses epoch-based matching to prevent re-announcements.
2. **Missed appointments**: Verify that Home Assistant is pushing updates every 5 minutes and that the device is connected.
3. **Timezone issues**: Confirm that epochs are in UTC and the device's timezone is correctly configured.
4. **Memory problems**: Check that the payload doesn't exceed 8 entries and that titles are properly truncated.
5. **Audio conflicts**: Ensure announcements don't overlap with alarm ringing or other media playback.

**Section sources**
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)
- [tab5-alarm.yaml:1080-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1080-L1091)

## Conclusion
The upcoming appointments service provides a robust, efficient mechanism for managing and announcing scheduled events. By separating data preparation from execution and using epoch-based persistence, the system ensures reliable operation even during network interruptions or power cycles. The integration with the alarm clock system enables precise timing and seamless user experience through synchronized visual and audio notifications.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Payload Format Examples
- Basic format: "1704067200|Meeting~1704070800|Dentist"
- With cleaned titles: "1704067200|Team Meeting~1704070800|Doctor Visit"
- Sorted chronologically with zero-padded epochs for proper ordering

### Configuration Parameters
- Lead time: Configurable in minutes (default 15 minutes)
- Maximum appointments: 8 entries
- Timezone: UTC timestamps with local time conversion for display

### Edge Cases Handling
- Overlapping appointments: Each appointment is processed independently based on its start time
- Past appointment cleanup: Automatically handled by marking appointments as announced when discovered late
- Memory management: Fixed-size array with regular clearing prevents memory growth

[No sources needed since this section provides general guidance]