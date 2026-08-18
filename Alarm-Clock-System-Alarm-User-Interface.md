# Alarm User Interface

<cite>
**Referenced Files in This Document**
- [alarm_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml)
- [alarm_ring_overlay.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the alarm user interface components and their integration with the device’s alarm engine and Home Assistant entities. It covers:
- The alarm settings popup layout (enable/disable toggle, day chips, mode buttons, configuration sliders for lead time, earliest/latest times, rest period).
- The real-time preview system showing next alarm time and details.
- Melody selection with volume control and TTS notification preferences.
- Two-way data binding between ESPHome entities and the C++ alarm engine.
- The rendering system that updates UI elements based on alarm configuration.
- Responsive design patterns used across the alarm interface.
- Common workflows such as setting work-day alarms, configuring vacation modes, and adjusting notification preferences.

## Project Structure
The alarm UI is split into two LVGL screens and a central YAML/ESPHome layer that binds to a C++ engine:
- Settings popup: defines the modal card with all controls and labels.
- Ring overlay: full-screen overlay shown when an alarm rings.
- Alarm logic and state: defined in C++ and exposed via ESPHome entities and scripts.
- Globals and persistence: stored in globals for skip floor, days mask, and ring state.

```mermaid
graph TB
A["Settings Popup<br/>alarm_popup.yaml"] --> B["Alarm Engine<br/>alarm_clock.cpp/.h"]
C["Ring Overlay<br/>alarm_ring_overlay.yaml"] --> B
D["ESPHome Layer<br/>tab5-alarm.yaml"] --> A
D --> C
D --> B
E["Globals & Persistence<br/>tab5-globals.yaml"] --> D
```

**Diagram sources**
- [alarm_popup.yaml:24-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L772)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:425-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L731)
- [alarm_clock.cpp:15-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L15-L247)
- [alarm_clock.h:31-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L247)
- [tab5-globals.yaml:200-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L200-L235)

**Section sources**
- [alarm_popup.yaml:24-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L772)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:425-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L731)
- [alarm_clock.cpp:15-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L15-L247)
- [alarm_clock.h:31-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L247)
- [tab5-globals.yaml:200-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L200-L235)

## Core Components
- Alarm settings popup:
  - Enable/disable toggle with icon and label.
  - Fixed time adjustment with hour/minute up/down buttons.
  - Day-of-week chips for fixed-time mode.
  - Mode buttons: Fixed, Workdays, Before opening.
  - Configuration sliders/buttons: lead time, earliest/latest bounds, minimum rest after closing.
  - Next alarm preview panel with “rest day” toggle.
  - Melody selector with previous/next and volume slider; crescendo toggle.
  - Repetition (snooze), max ring duration, appointment reminder lead time.
  - TTS announcement toggle and appointment announcement toggle.
  - Action bar with test, stop, and close.
- Ring overlay:
  - Full-screen overlay with large clock, title, detail text, stop and snooze buttons.
  - Backdrop scrim acts as a tap-to-stop surface.
- Alarm engine:
  - Computes next ring time, handles snooze/dismiss, formats labels, renders UI.
  - Provides melody names, RTTTL scores, and gain/crescendo behavior.
  - Manages upcoming appointments and announcements.

**Section sources**
- [alarm_popup.yaml:47-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L47-L709)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [alarm_clock.cpp:257-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L257-L724)
- [alarm_clock.h:31-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L247)

## Architecture Overview
The system uses a unidirectional data flow from ESPHome entities to the C++ engine, then back to LVGL widgets via a render function. All user gestures call ESPHome scripts which update entities and trigger refresh/render.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup/Ring UI"
participant HA as "ESPHome Scripts<br/>tab5-alarm.yaml"
participant ENG as "Alarm Engine<br/>alarm_clock.cpp/.h"
participant G as "Globals<br/>tab5-globals.yaml"
U->>UI : Tap enable/day/mode/slider
UI->>HA : Execute script (e.g., shift_time, toggle_day)
HA->>G : Update globals (mask, skip floor, etc.)
HA->>ENG : g_alarm_cfg updated via refresh
HA->>ENG : alarm_invalidate()
HA->>UI : tab5_alarm_sync_ui -> alarm_render_settings()
Note over UI,ENG : UI reflects current config and computed next alarm
```

**Diagram sources**
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)
- [alarm_clock.cpp:98-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L98-L193)
- [alarm_clock.h:31-119](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L119)
- [tab5-globals.yaml:200-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L200-L235)

## Detailed Component Analysis

### Alarm Settings Popup Layout
- Enable/disable toggle:
  - Large button toggles the alarm enabled switch and updates icon/label.
  - Triggers refresh to recompute next alarm and status icon.
- Fixed time adjustment:
  - Hour and minute up/down buttons adjust the configured time by 60 minutes or 5 minutes respectively.
  - Uses modulo arithmetic to wrap around midnight safely.
- Day chips:
  - Seven chips for Monday through Sunday; only affect fixed-time mode.
  - Visual highlight indicates active days; inactive days are dimmed.
- Mode buttons:
  - Three modes: Fixed, Workdays, Before opening.
  - Each mode changes how the next alarm is computed and what hints are shown.
- Configuration sliders:
  - Lead time before opening (minutes).
  - Earliest/latest bounds (time pickers).
  - Minimum rest hours after closing (hours).
  - Rest mode toggle: silence vs fixed-time on rest days.
- Next alarm preview:
  - Shows next scheduled time and contextual detail (date, work hours, rest).
  - Includes a toggle to ring on rest days using fixed time.
- Melody and volume:
  - Previous/next cycle through built-in melodies.
  - Volume slider sets alarm-specific volume independently of system volume.
  - Crescendo toggle enables progressive volume increase during ringing.
- Repetition and reminders:
  - Snooze interval and maximum ring duration.
  - Appointment reminder lead time and next appointment indicator.
  - TTS announcement toggle and appointment announcement toggle.
- Action bar:
  - Test alarm triggers the full ring lifecycle without scheduling.
  - Stop halts ringing immediately.
  - Close hides the popup.

**Section sources**
- [alarm_popup.yaml:47-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L47-L709)

### Real-Time Preview System
- Next alarm label and detail:
  - Computed by the engine considering mode, calendar, bounds, rest, and snooze.
  - Displays friendly text like “Today HH:MM”, “Tomorrow HH:MM”, or weekday + time.
  - Detail includes date and work schedule context or rest indication.
- Status icon:
  - Shows armed/disarmed state and color-coded readiness (green if next ring is calculable, amber otherwise).

**Section sources**
- [alarm_clock.cpp:257-321](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L257-L321)
- [alarm_clock.cpp:710-724](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L724)
- [tab5-alarm.yaml:470-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L470-L535)

### Melody Selection and Volume Control
- Melody cycling:
  - Buttons cycle through predefined melodies; preview plays the selected melody at current alarm volume.
  - Playback temporarily stops microphone capture to avoid I2S bus conflicts.
- Volume:
  - Slider sets alarm volume percentage; applied to RTTTL gain or media player volume depending on source.
  - Independent from system volume; restored after preview/ring to avoid side effects.
- Crescendo:
  - Progressive volume ramp per cycle until reaching base volume.

**Section sources**
- [tab5-alarm.yaml:615-673](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L615-L673)
- [alarm_clock.cpp:358-405](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L358-L405)

### TTS Notification Preferences
- TTS toggle:
  - When enabled, spoken announcements accompany alarm events.
  - Controlled via entity and reflected in UI label/state.
- Appointment announcements:
  - Toggle to announce upcoming appointments with screen and speech outputs.
  - Lead time configurable; next appointment displayed in UI.

**Section sources**
- [alarm_popup.yaml:679-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L679-L709)
- [alarm_clock.cpp:408-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L408-L532)

### Integration with ESPHome Entities (Two-Way Data Binding)
- Entities:
  - Switches for enable, rest mode, crescendo, TTS, appointment announcements.
  - Datetime entities for fixed time, earliest/latest bounds.
  - Number entities for lead time, rest hours, snooze, max ring, volume, appointment lead.
  - Select entities for mode, melody, and day presets.
  - Text sensor for custom media URL.
- Binding:
  - Every entity change calls a refresh script that copies values into the C++ struct and invalidates cache.
  - Refresh also publishes preset day selections and updates diagnostic sensors.
  - UI sync builds a pointer map to LVGL widgets and calls the render function to repaint everything consistently.

**Section sources**
- [tab5-alarm.yaml:55-345](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L55-L345)
- [tab5-alarm.yaml:425-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L535)

### Rendering System
- Render function:
  - Takes a UI structure with widget pointers and current configuration/values.
  - Updates labels, toggles, highlights, and sliders to reflect the current state.
  - Generates next alarm labels and detail strings from the engine.
- Ring overlay rendering:
  - Shows current time, title, detail, and snooze button label with remaining duration.
  - Refreshed each cycle to keep snooze info accurate.

**Section sources**
- [alarm_clock.cpp:551-704](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L551-L704)
- [alarm_clock.h:191-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L191-L247)

### Responsive Design Patterns
- Absolute positioning with consistent margins:
  - Two-column layout with fixed widths ensures stable alignment regardless of state changes.
- Consistent styling:
  - Glass cards, modal header, and uniform button styles provide visual coherence.
- Accessibility:
  - Large targets for critical actions (enable toggle, stop/snooze).
  - Clear labels and icons; high contrast for important information.
- State-only visual changes:
  - Active states modify borders and colors without shifting layout, preventing reflow.

**Section sources**
- [alarm_popup.yaml:24-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L772)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)

## Dependency Analysis
```mermaid
graph LR
subgraph "UI"
P["alarm_popup.yaml"]
R["alarm_ring_overlay.yaml"]
end
subgraph "ESPHome"
S["tab5-alarm.yaml"]
G["tab5-globals.yaml"]
end
subgraph "Engine"
Cpp["alarm_clock.cpp/.h"]
end
P --> S
R --> S
S --> Cpp
S --> G
Cpp --> P
Cpp --> R
```

**Diagram sources**
- [alarm_popup.yaml:24-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L24-L772)
- [alarm_ring_overlay.yaml:33-95](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_ring_overlay.yaml#L33-L95)
- [tab5-alarm.yaml:425-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L731)
- [alarm_clock.cpp:15-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L15-L247)
- [alarm_clock.h:31-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L247)
- [tab5-globals.yaml:200-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L200-L235)

**Section sources**
- [tab5-alarm.yaml:425-731](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L425-L731)
- [alarm_clock.cpp:15-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L15-L247)
- [alarm_clock.h:31-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h#L31-L247)

## Performance Considerations
- Cached next ring computation:
  - Next alarm timestamp is cached and recalculated only on configuration changes or once per minute for safety.
- Minimal tick overhead:
  - One-second tick performs simple comparisons; heavy calculations are avoided.
- I2S bus management:
  - Microphone and speaker share a single bus; careful start/stop sequencing prevents silent playback or blocking states.
- Efficient UI updates:
  - Render function rebuilds pointer maps on demand and avoids static references to prevent null pointers early in boot.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Alarm does not ring:
  - Ensure the alarm is enabled and at least one day is selected for fixed-time mode, or calendar data is available for workday/opening modes.
  - Verify earliest/latest bounds do not exclude the desired time.
  - Check that the skip floor has not advanced past the intended time due to recent dismissals.
- No sound during preview or ring:
  - If microphone wake word is active, it may block the speaker bus; the system stops microphone capture before playing audio.
  - Confirm alarm volume is above minimum and crescendo is not masking low initial volumes.
- Unexpected repeated ringing:
  - Max ring duration will auto-stop long rings; verify snooze intervals and counts.
- Appointment announcements not appearing:
  - Ensure appointment list is pushed and lead time is set appropriately; check TTS and appointment announcement toggles.

**Section sources**
- [alarm_clock.cpp:155-247](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L155-L247)
- [tab5-alarm.yaml:635-673](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L635-L673)
- [alarm_clock.cpp:408-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L408-L532)

## Conclusion
The alarm UI combines a clear, responsive settings popup with a robust ring overlay, backed by a precise C++ engine and seamless ESPHome entity binding. Users can configure alarms for various schedules, enjoy customizable sounds and notifications, and rely on reliable timing even without Home Assistant connectivity. The architecture ensures consistency between UI and engine state, with efficient caching and careful resource management for optimal performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Common User Workflows

#### Setting Up Work-Day Alarms
- Choose the Workdays mode so the alarm rings on workdays according to the calendar.
- Set earliest/latest bounds to constrain when the alarm can ring.
- Optionally set minimum rest hours after closing to avoid too-early alarms.
- Adjust lead time before opening to wake up earlier than work starts.
- Confirm next alarm preview shows the correct day/time and work context.

**Section sources**
- [alarm_popup.yaml:258-455](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L258-L455)
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)

#### Configuring Vacation Modes
- Switch to Fixed mode and select only desired days (or none) for fixed-time ringing.
- Use rest mode Silence to avoid ringing on rest days, or Fixed to ring at the configured time.
- Verify next alarm preview indicates rest or no alarms as expected.

**Section sources**
- [alarm_popup.yaml:142-256](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L142-L256)
- [alarm_popup.yaml:258-455](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L258-L455)
- [alarm_clock.cpp:108-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L108-L153)

#### Adjusting Notification Preferences
- Toggle TTS announcements to include spoken alerts with alarms.
- Toggle appointment announcements to receive reminders before meetings.
- Set appointment lead time to control how early reminders appear.
- Use the next appointment indicator to confirm upcoming events.

**Section sources**
- [alarm_popup.yaml:679-709](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/alarm_popup.yaml#L679-L709)
- [alarm_clock.cpp:408-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L408-L532)