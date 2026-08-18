# Alarm Clock Services

<cite>
**Referenced Files in This Document**
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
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
This document explains the alarm clock services with a focus on upcoming appointment notifications via the tab5_maj_rdv_prochains service. It covers how the device processes appointment payloads containing epoch timestamps and titles, stores them locally, triggers announcements at precise times, prevents duplicate announcements after restarts, and remains robust when Home Assistant is disconnected during scheduled announcements.

## Project Structure
The alarm system spans firmware logic (C++), ESPHome configuration (YAML), and Home Assistant scripts:
- Firmware core: Tab5/alarm_clock.cpp and Tab5/alarm_clock.h implement the alarm engine and appointment management.
- ESPHome integration: Tab5/tab5-alarm.yaml exposes entities, scripts, and UI wiring; Tab5/tab5-api-logic.yaml wires the HA service to the firmware; Tab5/tab5-globals.yaml provides persistent storage for the skip floor; tab5-ha-hmi.yaml restores state at boot.
- Home Assistant: HomeAssistant_Config/packages/tab5_reveil.yaml builds and pushes the next appointments list to the device every 5 minutes.

```mermaid
graph TB
HA["Home Assistant<br/>tab5_reveil.yaml"] --> |Pushes payload| API["ESPHome Service<br/>tab5_api_logic.yaml"]
API --> FW["Firmware Core<br/>alarm_clock.cpp"]
FW --> UI["LVGL UI & Status<br/>tab5-alarm.yaml"]
FW --> NVS["Persistent State<br/>tab5-globals.yaml + tab5-ha-hmi.yaml"]
FW --> TTS["TTS / Speaker<br/>tab5-alarm.yaml"]
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [tab5-alarm.yaml:425-476](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L476)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)
- [tab5-alarm.yaml:425-476](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L476)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)

## Core Components
- Appointment storage and matching: In-memory array of up to 8 appointments, each storing start time (epoch), title, and announced flag. The store function parses payloads, preserves already-announced items by epoch, and marks new ones as not yet announced.
- Announcement trigger: A per-second check identifies due appointments within a configurable lead time window, generates screen and speech text, and marks them announced.
- Persistence: The alarm’s “skip floor” timestamp is persisted across reboots to prevent re-announcing or re-ringing shortly after dismissal.
- Robustness: Because the device holds the schedule and runs its own countdown, Home Assistant disconnections between push and deadline do not cause missed announcements.

**Section sources**
- [alarm_clock.cpp:410-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L520)
- [alarm_clock.h:168-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L168-L189)
- [tab5-alarm.yaml:425-476](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L476)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)

## Architecture Overview
The system separates concerns cleanly:
- Home Assistant gathers calendar events, filters out work entries, formats them into a compact payload, and pushes it periodically.
- ESPHome receives the payload via a service and forwards it to the firmware.
- The firmware maintains local state, computes due announcements, and renders UI and speech without depending on Home Assistant being available at announcement time.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant FW as "Firmware (alarm_clock)"
participant UI as "UI/TTS"
HA->>ESP : Push payload "epoch|title~..."
ESP->>FW : rdv_store(payload)
loop Every second
FW->>FW : rdv_due(now, lead_min, out_screen, out_speech)
alt Due appointment found
FW->>UI : Update banner + TTS
FW-->>FW : Mark announced
else Not due
FW-->>FW : No action
end
end
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

## Detailed Component Analysis

### Appointment Payload Processing (rdv_store)
- Input format: A string of records separated by tilde (~). Each record has an epoch timestamp and title separated by a pipe (|). Titles are sanitized by Home Assistant before sending.
- Duplicate prevention: Before clearing the list, the function captures epochs of already-announced appointments. After parsing the new list, it matches by epoch to preserve the announced status. This avoids repeated announcements when Home Assistant resends the same list every 5 minutes.
- Capacity: Up to ALARM_RDV_MAX (8) entries.

```mermaid
flowchart TD
Start(["Receive payload"]) --> SaveDone["Save epochs of already announced"]
SaveDone --> Clear["Clear current list"]
Clear --> ParseLoop{"Parse next record"}
ParseLoop --> |Valid| MatchAnnounced{"Epoch was previously announced?"}
MatchAnnounced --> |Yes| SetAnnounced["Mark announced = true"]
MatchAnnounced --> |No| KeepUnannounced["Mark announced = false"]
SetAnnounced --> NextRecord["Next record"]
KeepUnannounced --> NextRecord
ParseLoop --> |End| End(["Store complete"])
```

**Diagram sources**
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)

**Section sources**
- [alarm_clock.cpp:431-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L463)
- [alarm_clock.h:175-178](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L175-L178)

### Announcement Triggering (rdv_due)
- Lead time: Announcements occur lead_min minutes before the appointment start.
- Matching algorithm: Iterates stored appointments, skips past or already announced ones, and checks if now is within the lead window. If discovered late (more than one minute past start), it marks as announced without triggering.
- Outputs: Generates screen text (“HH:MM · Title (in N min)” or “now”) and speech text optimized for French TTS.

```mermaid
flowchart TD
Entry(["Check now, lead_min"]) --> Iterate["Iterate appointments"]
Iterate --> Skip{"Already announced or passed?"}
Skip --> |Yes| NextA["Next appointment"]
Skip --> |No| CheckLead{"Within lead window?"}
CheckLead --> |No| NextA
CheckLead --> |Yes| LateCheck{"More than 1 min past start?"}
LateCheck --> |Yes| MarkRead["Mark announced, no alert"]
LateCheck --> |No| Generate["Generate screen + speech"]
Generate --> MarkAnnounced["Mark announced"]
MarkAnnounced --> ReturnTrue["Return true"]
MarkRead --> NextA
NextA --> Iterate
Iterate --> |None| ReturnFalse["Return false"]
```

**Diagram sources**
- [alarm_clock.cpp:473-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L473-L520)

**Section sources**
- [alarm_clock.cpp:473-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L473-L520)

### Local Storage and Persistence
- In-memory storage: Appointments are held in a fixed-size array with fields for start time, announced flag, and title.
- Persistent skip floor: To avoid re-announcing or re-ringing immediately after dismissal or reboot, the device persists a “skip before” timestamp. At boot, this value is restored from NVS and applied before any calculations.

```mermaid
classDiagram
class Rdv {
+time_t start
+bool announced
+string titre
}
class AlarmState {
+time_t s_skip_before
+time_t s_last_tick
+time_t s_next_ts
+int s_next_offset
+int s_next_min
}
Rdv <.. AlarmState : "used by"
```

**Diagram sources**
- [alarm_clock.cpp:410-418](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L418)
- [alarm_clock.cpp:77-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L77-L104)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)

**Section sources**
- [alarm_clock.cpp:410-418](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L418)
- [alarm_clock.cpp:77-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L77-L104)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)

### Home Assistant Integration
- Script tab5_rdv_prochains: Gathers events from configured calendars over the next 24 hours, excludes all-day and “Work” events, sanitizes titles, sorts chronologically, truncates to 8 entries, and sends the payload to the device.
- Automation tab5_rdv_push: Runs every 5 minutes and also on calendar changes or device connection to ensure the device always has the latest list.

```mermaid
sequenceDiagram
participant Auto as "Automation"
participant Script as "Script"
participant Cal as "Calendars"
participant ESP as "ESPHome Service"
participant FW as "Firmware"
Auto->>Script : Execute tab5_rdv_prochains
Script->>Cal : Get events (next 24h)
Cal-->>Script : Events
Script->>Script : Filter, sanitize, sort, limit to 8
Script->>ESP : esphome.tab5_ha_hmi_tab5_maj_rdv_prochains(payload)
ESP->>FW : rdv_store(payload)
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)

### Preventing Duplicate Announcements After Restarts
- Epoch-based matching: When a new payload arrives, the firmware remembers which appointments were already announced by their epoch and preserves that state.
- Skip floor persistence: The device saves the last skipped timestamp to NVS. On boot, it restores this value before computing the next ring or announcement, preventing immediate re-triggering within the grace window.

```mermaid
flowchart TD
Boot(["Device Boot"]) --> RestoreNVS["Restore alarm_skip_before from NVS"]
RestoreNVS --> ApplyFloor["Apply floor to C++ state"]
ApplyFloor --> Compute["Compute next ring/announcement"]
Compute --> Safe["Safe against re-trigger in grace window"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)
- [tab5-alarm.yaml:434-440](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L434-L440)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [alarm_clock.cpp:83-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L83-L104)

**Section sources**
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)
- [tab5-alarm.yaml:434-440](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L434-L440)
- [tab5-globals.yaml:210-219](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L210-L219)
- [alarm_clock.cpp:83-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L83-L104)

### Robustness Against Home Assistant Disconnections
- Device-driven countdown: Once the device receives the appointment list, it independently tracks time and triggers announcements at the correct moment. A temporary loss of Home Assistant between push and deadline does not affect the announcement.
- Graceful fallback: If Home Assistant is unavailable when the device needs to play custom media or speak, the system falls back to local behavior where applicable (e.g., local melody for alarms).

**Section sources**
- [alarm_clock.h:168-173](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L168-L173)
- [tab5-alarm.yaml:11-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L11-L16)
- [tab5_reveil.yaml:15-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L15-L18)

## Dependency Analysis
- Home Assistant depends on:
  - Calendar entities to provide events.
  - ESPHome service endpoint to deliver payloads.
- ESPHome depends on:
  - Firmware functions (rdv_store, rdv_due) exposed via lambdas.
  - Persistent globals for state restoration.
- Firmware depends on:
  - SNTP for accurate time.
  - Calendar data cache for alarm scheduling (separate from appointments).
  - LVGL and speaker subsystems for UI and audio.

```mermaid
graph LR
HA_Cal["HA Calendars"] --> HA_Script["HA Script"]
HA_Script --> HA_Service["ESPHome Service"]
HA_Service --> FW_Store["Firmware rdv_store"]
FW_Store --> FW_Due["Firmware rdv_due"]
FW_Due --> UI_TTS["UI + TTS"]
```

**Diagram sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

**Section sources**
- [tab5_reveil.yaml:35-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L35-L93)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

## Performance Considerations
- Minimal CPU usage: The per-second tick performs simple comparisons; appointment scanning is bounded by a small constant (up to 8 entries).
- Efficient caching: The next alarm time is cached and recalculated only on changes or once per minute for safety.
- Payload size limits: Home Assistant truncates to 8 entries to keep processing lightweight and memory usage predictable.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Appointments not announcing:
  - Verify the payload format and that titles are sanitized (no |, ~, ;).
  - Ensure the automation runs every 5 minutes and triggers on calendar changes or device connection.
  - Confirm the lead time setting is appropriate and not too large.
- Duplicate announcements:
  - Check that epoch-based matching is working; duplicates should be prevented by preserving announced flags across pushes.
- Missed announcements after reboot:
  - Confirm the skip floor is restored from NVS at boot and applied before calculations.
- Home Assistant disconnection:
  - Announcements rely on local state; verify the device received the latest payload before the deadline.

**Section sources**
- [tab5_reveil.yaml:161-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml#L161-L199)
- [tab5-api-logic.yaml:470-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L470-L479)
- [tab5-ha-hmi.yaml:150-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L150-L157)
- [alarm_clock.cpp:431-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L431-L520)

## Conclusion
The alarm clock services provide reliable upcoming appointment notifications by pushing a compact payload from Home Assistant and handling timing, storage, and announcements locally on the device. The design ensures resilience to Home Assistant outages, prevents duplicate announcements through epoch-based matching, and maintains correctness across reboots using persistent state. The result is a robust, low-latency notification system that works independently of network availability at announcement time.