# Clock and Status Area

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-sensors-diagnostics.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml)
- [alarm_clock.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.h)
- [alarm_clock.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [0001-push-only-zero-polling.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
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
This document explains the clock and status area located in the top-left corner of the main dashboard on a 1280x480 display. It covers:
- The roller-style clock display implemented with LVGL labels and animations (not LVGL’s built-in roller widget).
- Time formatting, date display, and smooth rolling transitions for each digit.
- The status icons system showing device connectivity, alarm status, and related indicators.
- Positioning and responsive behavior within the top-left area.
- Configuration options for clock format customization and status icon visibility toggles.
- Integration with Home Assistant entities to keep status up to date using a push-only architecture.

## Project Structure
The clock and status area spans UI layout, styling, runtime logic, and Home Assistant integration:
- UI layout defines the status icons and the clock tile container in the top-left region.
- Styling configures fonts and initializes the clock roller context at runtime.
- C++ logic implements the rolling animation per digit and updates the date label.
- Diagnostics update WiFi indicator color based on connection state.
- Alarm status icon is rendered by dedicated alarm logic.

```mermaid
graph TB
A["LVGL Layout<br/>tab5-lvgl.yaml"] --> B["Clock Tile & Labels<br/>tab5-styles.yaml"]
B --> C["Roller Context Init<br/>tab5-styles.yaml"]
C --> D["Roll Animation Logic<br/>tab5_custom.cpp"]
A --> E["Status Icons<br/>tab5-lvgl.yaml"]
F["WiFi Indicator Update<br/>tab5-sensors-diagnostics.yaml"] --> E
G["Alarm Status Icon<br/>alarm_clock.cpp/.h"] --> E
```

**Diagram sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

**Section sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)

## Core Components
- Roller-style clock:
  - Four digit rollers (hours tens/hours units/minutes tens/minutes units), each backed by two LVGL labels that swap via vertical translation animations.
  - A colon label separates hours and minutes.
  - Date label shows day abbreviation, day-of-month, and short month name.
- Status icons:
  - Device icons (PC, phone, WiFi) positioned at fixed x offsets near the top-left.
  - Alarm status icon whose glyph and color reflect alarm configuration and next ring availability.
- Timers and triggers:
  - Periodic time sync updates the clock and date.
  - Interval-based WiFi indicator color changes.
  - Alarm status icon refreshes when alarm settings change or during ring overlays.

**Section sources**
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

## Architecture Overview
The system follows a push-only data flow from Home Assistant to the device. Time and status are updated via ESPHome timers and intervals, which call into LVGL to render UI changes. The clock uses a custom roller animation rather than LVGL’s roller widget.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant LVGL as "LVGL UI"
participant Cpp as "C++ Logic"
HA-->>ESP : Push state/services (push-only)
ESP->>ESP : on_time_sync / on_time (SNTP)
ESP->>Cpp : update_clock_date_ui(...)
Cpp->>LVGL : Animate digit rollers + set date label
ESP->>ESP : interval (WiFi check)
ESP->>LVGL : Set WiFi icon color (success/inactive)
ESP->>Cpp : alarm_render_status_icon(...)
Cpp->>LVGL : Update alarm icon glyph/color
```

**Diagram sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-sensors-diagnostics.yaml:240-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L240-L264)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

## Detailed Component Analysis

### Roller-style Clock Implementation
- Data structure:
  - A global roller context holds pointers to the colon label and four digit rollers. Each roller has two label handles and tracks the currently shown digit.
- Initialization:
  - At startup, an interval sets the roller context pointers and measures font metrics to compute the box height needed for rolling.
  - Immediately paints the current time to avoid showing placeholders until the first minute tick.
- Rolling animation:
  - When a digit changes, the outgoing label translates upward while the incoming label translates into place, both animated with ease-in-out timing.
  - If layout is not ready yet, digits are set immediately without animation to avoid flicker.
- Date display:
  - The date label formats day-of-week abbreviation, day-of-month, and short month name. It is updated on every minute tick and on initial sync.

```mermaid
flowchart TD
Start(["Time Update"]) --> BuildHHMM["Build HHMM string"]
BuildHHMM --> ForEachDigit{"Digit changed?"}
ForEachDigit --> |No| End(["Skip"])
ForEachDigit --> |Yes| Ready{"Layout ready?"}
Ready --> |No| Immediate["Set digit immediately on both labels"]
Ready --> |Yes| Roll["Animate out old label up<br/>Animate in new label down"]
Immediate --> End
Roll --> End
```

**Diagram sources**
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5_custom.cpp:2523-2559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2523-L2559)

**Section sources**
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5_custom.cpp:2523-2559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2523-L2559)

### Time Formatting and Date Display
- Time formatting:
  - Hours and minutes are formatted as two-digit pairs; each digit is handled by its own roller.
- Date formatting:
  - Uses localized short day names and a short month name function to produce a compact date line under the clock.
- Update cadence:
  - On every minute (seconds == 0) and on time synchronization events, the UI is refreshed.

**Section sources**
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:240-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L240-L264)

### Status Icons System
- WiFi connectivity:
  - An interval checks WiFi connection and sets the WiFi icon color to success or inactive accordingly.
- Alarm status:
  - The alarm status icon displays either enabled/disabled glyphs and colors based on alarm configuration and whether a next ring is calculated.
- Other device icons:
  - PC and phone icons are placed alongside WiFi in the top-left row.

```mermaid
sequenceDiagram
participant Diag as "Diagnostics Interval"
participant LVGL as "LVGL"
participant Alarm as "Alarm Logic"
Diag->>LVGL : Set WiFi icon color (connected/disconnected)
Alarm->>LVGL : Set alarm icon glyph/color (enabled/disarmed/armed-no-day)
```

**Diagram sources**
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

**Section sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

### Positioning and Responsive Behavior
- Placement:
  - Status icons are aligned to TOP_LEFT with explicit x offsets starting at 10px increments for PC, phone, WiFi, and alarm status.
  - The clock tile is initialized and laid out to measure font metrics and center the rollers appropriately.
- Responsiveness:
  - The roller layout computes box height from the active font to ensure consistent roll distance regardless of font size.
  - Animations use relative translations so the same logic works across different layouts.

**Section sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)

### Configuration Options
- Clock format customization:
  - The roller context binds specific LVGL label IDs for each digit and the colon. Changing these bindings alters how the clock renders digits and separators.
  - Font selection drives sizing and measurement; the large bold Roboto font is used for the clock digits.
- Status icon visibility toggles:
  - Visibility can be controlled by hiding/showing the corresponding LVGL objects in the YAML layout.
  - Colors and glyphs are set programmatically based on runtime state (e.g., WiFi connected vs disconnected, alarm armed vs disabled).
- Integration points:
  - The alarm status icon is refreshed via a service call path that reads alarm configuration and next-ring calculation.

**Section sources**
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-alarm.yaml:514-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L514-L535)

### Home Assistant Integration
- Push-only architecture:
  - The device does not poll for state; Home Assistant pushes updates via ESPHome services. This ensures low CPU/network usage and reactive UI updates.
- Real-time status updates:
  - Time sync events trigger clock/date updates.
  - Intervals update WiFi indicator color.
  - Alarm-related services refresh the alarm status icon and overlay content.

```mermaid
graph LR
HA["Home Assistant"] -- "Push services/state" --> Dev["ESPHome Device"]
Dev -- "on_time_sync/on_time" --> Clock["update_clock_date_ui()"]
Dev -- "interval" --> WiFi["icon_wifi color"]
Dev -- "alarm services" --> AlarmIcon["alarm_render_status_icon()"]
```

**Diagram sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-sensors-diagnostics.yaml:240-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L240-L264)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [tab5-alarm.yaml:514-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L514-L535)

**Section sources**
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-sensors-diagnostics.yaml:240-264](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L240-L264)
- [tab5-alarm.yaml:514-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L514-L535)

## Dependency Analysis
- UI layout depends on LVGL widgets defined in the YAML file.
- Styles initialize the roller context and perform layout measurements.
- C++ logic depends on LVGL APIs to animate and update labels.
- Diagnostics depend on ESPHome WiFi state and update LVGL styles.
- Alarm logic depends on alarm configuration and next-ring calculations to render the status icon.

```mermaid
graph TB
L["tab5-lvgl.yaml"] --> S["tab5-styles.yaml"]
S --> C["tab5_custom.cpp"]
D["tab5-sensors-diagnostics.yaml"] --> L
A["alarm_clock.cpp/.h"] --> L
```

**Diagram sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

**Section sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

## Performance Considerations
- Minimal updates:
  - Only changed digits animate; unchanged digits skip updates.
- Efficient animations:
  - Short durations and ease curves provide smooth motion without heavy redraws.
- Avoid unnecessary LVGL calls:
  - Early exits when layout is not ready prevent redundant operations.
- Push-only model:
  - Reduces network and CPU overhead by avoiding polling cycles.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Clock not updating:
  - Verify time sync events are firing and that the roller context is initialized with correct label IDs.
  - Check that the layout measurement has run so box height is known for animations.
- Flickering or jumping digits:
  - Ensure immediate setting is used before layout readiness; verify both labels hold the same text during initialization.
- WiFi icon always dim:
  - Confirm the diagnostics interval runs and that WiFi state is reported correctly.
- Alarm icon incorrect:
  - Validate alarm configuration and next-ring calculation; ensure the alarm status icon refresh is called after settings change.

**Section sources**
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)

## Conclusion
The clock and status area combines a custom roller-style clock with a compact set of status icons to deliver clear, real-time information in the top-left corner of the dashboard. The implementation leverages LVGL animations for smooth digit transitions, periodic time sync for accurate updates, and a push-only integration model to keep status indicators synchronized with Home Assistant. Configuration is centralized in YAML for layout and style, with runtime logic in C++ handling animations and state-driven rendering.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Key File Roles
- tab5-lvgl.yaml: Defines the top-left status icons and their positions.
- tab5-styles.yaml: Initializes the clock roller context and performs layout measurement.
- tab5_custom.cpp: Implements rolling animations and date/time updates.
- tab5-sensors-diagnostics.yaml: Updates WiFi indicator color based on connection state.
- alarm_clock.cpp/.h: Renders alarm status icon and supports alarm overlay UI.
- tab5-alarm.yaml: Triggers alarm status icon updates and manages alarm overlay.
- 0001-push-only-zero-polling.md: Documents the push-only architecture guiding data flow.

**Section sources**
- [tab5-lvgl.yaml:232-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L232-L241)
- [tab5-styles.yaml:450-477](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L450-L477)
- [tab5_custom.cpp:972-1000](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L972-L1000)
- [tab5-sensors-diagnostics.yaml:266-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-diagnostics.yaml#L266-L284)
- [alarm_clock.cpp:710-723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L710-L723)
- [tab5-alarm.yaml:514-535](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L514-L535)
- [0001-push-only-zero-polling.md:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)