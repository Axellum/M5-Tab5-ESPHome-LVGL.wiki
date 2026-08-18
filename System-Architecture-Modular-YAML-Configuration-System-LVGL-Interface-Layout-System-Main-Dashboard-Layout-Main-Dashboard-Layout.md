# Main Dashboard Layout

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
- [ui_design.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [switches_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml)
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
This document explains the main dashboard layout system for the Tab5 Home Assistant HMI. It focuses on the primary screen structure, gesture handling, crossfade animations, responsive layout strategies for the 1280x720 display, and the integration of climate control cards, moisture sensor displays, and a central rotating information carousel. It also covers the top-left control panel with Domo/Discu buttons, mute controls, and OK Nabu wake word activation.

The dashboard is a single LVGL page with three regions:
- Home area (always visible): clock/date, status icons, voice assistant controls, compact climate card, plant moisture card
- Central card: auto-rotating panels for planning, rain prediction, weather alerts, and info
- Bottom card region: either weather forecast pages or quick-action switch cards

## Project Structure
The dashboard is defined declaratively in LVGL YAML and orchestrated by ESPHome packages. The entry point includes all packages and defines boot behavior that initializes UI pointers, starts the central rotator, and prepares alarm/calendar prefetching. The LVGL page defines widgets, gestures, and layers; component files include reusable sub-panels like climate, switches, forecasts, and moisture sensors.

```mermaid
graph TB
A["Entry: tab5-ha-hmi.yaml"] --> B["LVGL Page: tab5-lvgl.yaml"]
A --> C["Globals: tab5-globals.yaml"]
B --> D["Components:<br/>climate_card.yaml<br/>moisture_sensors.yaml<br/>forecast_daily.yaml<br/>switches_card.yaml"]
B --> E["Overlays & Popups:<br/>console_sys.yaml<br/>assistant_popup.yaml<br/>calendar_popup.yaml<br/>pots_popup.yaml"]
C --> F["State shared across packages"]
A --> G["Scripts & API Logic:<br/>tab5-scripts.yaml<br/>tab5-api-logic.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-lvgl.yaml:12-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L37)
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)

**Section sources**
- [tab5-ha-hmi.yaml:66-162](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L162)
- [tab5-lvgl.yaml:12-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L37)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

## Core Components
- Clock roller display: A tile at top center with two-digit hour and minute rollers and a date label below. An invisible button overlays it to open alarm settings (short tap) or calendar (long press).
- Status icons: Top-left small icons for PC, phone, Wi-Fi, and alarm state.
- Voice assistant controls: Mic icon with pipeline state color, Domo/Discu mode toggle, Mute button, and OK Nabu wake word toggle.
- Central rotating information card: A wide card that cycles through planning, rain prediction, weather alerts, info, and HA alert slots. Tapping advances to the next panel.
- Bottom card region: Weather forecast pages (hourly/daily) navigated by swipe, or switch cards toggled via a top-right button. Crossfade animation swaps between forecast and switches layers.
- Climate control card: Compact card showing room/greenhouse temperatures and target temperature with +/- buttons; tapping target opens the climate popup.
- Moisture sensor display: Four slots dynamically mapped from up to five BLE soil moisture sensors, sorted by moisture level. Long press opens plant details popup.

**Section sources**
- [tab5-lvgl.yaml:40-141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L141)
- [tab5-lvgl.yaml:144-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L144-L241)
- [tab5-lvgl.yaml:243-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L243-L329)
- [tab5-lvgl.yaml:330-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L330-L630)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [switches_card.yaml:16-210](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/switches_card.yaml#L16-L210)

## Architecture Overview
The dashboard uses a push-only data flow: Home Assistant detects changes and calls ESPHome API services that parse payloads and update LVGL labels directly. The LVGL page declares all widgets and gestures; C++ handles complex logic such as swipe pagination, crossfades, and central panel rotation. Globals track state like current forecast page index, visibility of switches vs forecast, and central panel flags.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API Services"
participant LV as "LVGL Page"
participant Cpp as "C++ Logic"
participant UI as "Widgets"
HA->>API : "Service call with payload"
API->>Cpp : "Parse payload"
Cpp->>UI : "Update labels/values"
Note over LV,UI : "Surgical redraws; no full repaint"
participant User as "User"
User->>LV : "Swipe gesture"
LV->>Cpp : "handle_swipe_gesture()"
Cpp->>UI : "Animate crossfade / change page"
```

**Diagram sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

**Section sources**
- [architecture.md:191-221](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L191-L221)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

## Detailed Component Analysis

### Clock Roller Display
- Structure: Two-digit hour and minute rollers each have two labels (current and incoming), plus a fixed colon and date label.
- Interaction: Invisible overlay captures short tap to open alarm settings and long press to open monthly calendar.
- Behavior: Labels are managed by C++ via global roller pointers initialized at boot.

```mermaid
flowchart TD
Start(["Boot"]) --> Init["Initialize roller pointers<br/>and font sizes"]
Init --> Update["On time tick:<br/>animate digit roll"]
Update --> Overlay{"Tap detected?"}
Overlay --> |Short tap| OpenAlarm["Open alarm popup"]
Overlay --> |Long press| OpenCalendar["Open calendar popup"]
Overlay --> |None| Continue["Continue normal updates"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:121-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L121-L157)
- [tab5-lvgl.yaml:144-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L144-L241)

**Section sources**
- [tab5-lvgl.yaml:144-241](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L144-L241)
- [tab5-ha-hmi.yaml:121-157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L121-L157)

### Status Icons and Top-Left Control Panel
- Status icons: PC, phone, Wi-Fi, alarm state shown as small labels at top left.
- Domo/Discu buttons: Toggle conversation mode between Home Assistant agent and LLM-based conversation.
- Mute button: Toggles system mute and syncs mute icons across UI.
- OK Nabu wake word: Toggles wake-word detection; startup script sets assist mode and initializes central context.

```mermaid
classDiagram
class ControlPanel {
+btn_mode_domo()
+btn_mode_discu()
+btn_mute()
+btn_ok_nabu()
}
class State {
+conversation_mode : bool
+system_muted : bool
+boot_complete : bool
}
ControlPanel --> State : "reads/writes globals"
```

**Diagram sources**
- [tab5-lvgl.yaml:40-141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L141)
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)

**Section sources**
- [tab5-lvgl.yaml:40-141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L40-L141)
- [tab5-globals.yaml:63-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L74)

### Central Rotating Information Card
- Panels: Planning (always present), Rain prediction (when available), Weather alerts (when available), Info panel (when available), HA alert slots (up to 4).
- Rotation: Auto-cycles every 8 seconds when on default forecast window; paused when navigating other forecast windows.
- Interaction: Tap advances to next panel; some panels support dismiss actions.

```mermaid
stateDiagram-v2
[*] --> Planning
Planning --> Rain : "has_rain == true"
Planning --> Alerts : "has_alerts == true"
Planning --> Info : "has_info == true"
Planning --> HAAlerts : "HA alert slot active"
Rain --> Planning : "tap / timeout"
Alerts --> Planning : "tap / timeout"
Info --> Planning : "dismiss / timeout"
HAAlerts --> Planning : "dismiss / timeout"
```

**Diagram sources**
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)
- [tab5-globals.yaml:79-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L99)

**Section sources**
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)
- [tab5-globals.yaml:79-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L99)

### Gesture Handling for Swipe Navigation
- Forecast pages: Left/right swipe on lower band (y ≥ 333) paginates through 5 windows (2 hourly + 3 daily). Non-wrapping navigation.
- Implementation: Gesture handler delegates to C++ function which animates crossfades and updates page title wrapper.

```mermaid
sequenceDiagram
participant User as "User"
participant LV as "LVGL Page"
participant Cpp as "handle_swipe_gesture()"
participant UI as "Forecast Layers"
User->>LV : "Swipe left/right"
LV->>Cpp : "Gesture direction + Y position"
Cpp->>UI : "Animate crossfade / set page index"
Cpp-->>LV : "Update pagination bars & title"
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [architecture.md:155-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L158)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [architecture.md:155-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L155-L158)

### Crossfade Animations Between Content Layers
- Switches vs Forecast: Top-right HA button toggles bottom region between forecast and switches layers using crossfade animation. Active layer is animated out/in while inactive layer is hidden/reset.
- Console overlay: System console opens via dedicated button and moves to foreground immediately.

```mermaid
flowchart TD
Click["Tap HA button"] --> Check{"show_switches ?"}
Check --> |Yes| ShowSwitches["Animate crossfade to switches"]
Check --> |No| ShowForecast["Animate crossfade to forecast"]
ShowSwitches --> HideInactive["Hide inactive layer"]
ShowForecast --> HideInactive
```

**Diagram sources**
- [tab5-lvgl.yaml:243-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L243-L329)

**Section sources**
- [tab5-lvgl.yaml:243-329](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L243-L329)

### Responsive Layout Strategies for 1280x720 Display
- Single-page design: All dashboard content lives on one LVGL page; overlays and popups are layered on top.
- Global style system: Styles declared once and reused to minimize PSRAM usage and ensure consistent appearance.
- Vector icons: MDI fonts render glyphs at any size without separate assets; weather-specific icons use a second font.
- Efficient rendering: Avoid rounded corners on transparent containers; invalidate only changed areas; avoid unnecessary padding.

```mermaid
graph LR
A["Styles: tab5-styles.yaml"] --> B["Widgets: tab5-lvgl.yaml"]
B --> C["Fonts: MDI + IconeMeteo.ttf"]
C --> D["Render: LVGL at 60 FPS"]
```

**Diagram sources**
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)

**Section sources**
- [ui_design.md:21-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L21-L35)
- [ui_design.md:38-53](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L38-L53)
- [ui_design.md:85-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/ui_design.md#L85-L94)

### Climate Control Cards Integration
- Compact card: Shows indoor and greenhouse temperatures with target temperature and +/- buttons; tapping target opens climate popup.
- Popup: Near-fullscreen modal with mode selection, arc thermostat, presets, and options; controls debounced and optimistic updates.

```mermaid
classDiagram
class ClimateCard {
+val_temp_salon : label
+current_serre : label
+clim_target : label
+btn_clim_minus()
+btn_clim_plus()
+btn_clim_target_click()
}
class ClimatePopup {
+mode_selection()
+temp_arc()
+presets()
+options()
}
ClimateCard --> ClimatePopup : "opens on target tap"
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [screens.md:90-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L103)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [screens.md:90-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L90-L103)

### Moisture Sensor Displays
- Four slots dynamically map up to five BLE soil moisture sensors, sorted by moisture level (driest to wettest), with median slot labeled “Moy:”.
- Long press opens plant details popup showing per-sensor metrics and watering status.

```mermaid
flowchart TD
Update["Sensor update"] --> Sort["Sort sensors by moisture"]
Sort --> Map["Map to slots:<br/>driest, 2nd driest, median, wettest"]
Map --> Render["Update slot icons/text/colors"]
Render --> LongPress{"Long press?"}
LongPress --> |Yes| OpenDetails["Open plant details popup"]
LongPress --> |No| Idle["Wait for next update"]
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [screens.md:107-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L123)

**Section sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [screens.md:107-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L107-L123)

### Central Information Carousel
- Panels cycle automatically every 8 seconds when on default forecast window; paused when navigating other forecast windows.
- Panels include planning, rain prediction, weather alerts, info, and HA alert slots; taps advance or dismiss panels.

```mermaid
sequenceDiagram
participant Rot as "Central Rotator"
participant Panel as "Active Panel"
participant User as "User"
Rot->>Panel : "Show planning"
Rot->>Rot : "Timer 8s"
Rot->>Panel : "Next panel if available"
User->>Panel : "Tap to advance/dismiss"
Panel-->>Rot : "Update state"
```

**Diagram sources**
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)

**Section sources**
- [tab5-lvgl.yaml:353-630](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L630)
- [screens.md:36-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L52)

## Dependency Analysis
- Entry point includes all packages and defines boot sequence that initializes UI pointers and starts rotator.
- LVGL page depends on globals for state management and scripts for actions.
- Components are included by LVGL page and share styles and tokens.

```mermaid
graph TB
Entry["tab5-ha-hmi.yaml"] --> LVGL["tab5-lvgl.yaml"]
Entry --> Globals["tab5-globals.yaml"]
LVGL --> Components["ui_components/*.yaml"]
Components --> Styles["tab5-styles.yaml"]
Entry --> Scripts["tab5-scripts.yaml"]
Entry --> API["tab5-api-logic.yaml"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-lvgl.yaml:655-674](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L655-L674)

## Performance Considerations
- Push-only architecture minimizes network overhead and ensures last known state remains on screen during outages.
- Data packing reduces service calls and enables atomic LVGL updates.
- LVGL optimizations: vector fonts, global styles, avoiding expensive operations like rounded corners on transparent objects, and targeted invalidations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- False positives in swipe navigation: Swiping past the last forecast window does not loop back; see troubleshooting notes for false positives worth knowing about.
- Console access: Opens via dedicated button; no longer accessible by swipe after gesture rework.
- Volume sync: System volume and mute state synchronized across UI elements; check mute icons and media player state.

**Section sources**
- [screens.md:61-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L61-L62)
- [screens.md:193-201](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L193-L201)

## Conclusion
The main dashboard layout integrates a clock roller, status icons, voice assistant controls, and a central rotating information carousel into a cohesive single-page interface. Gesture handling enables smooth navigation between forecast pages, while crossfade animations provide seamless transitions between content layers. The responsive layout leverages LVGL’s efficient rendering and global styling to deliver a performant experience on the 1280x720 display. Climate control cards and moisture sensor displays enhance home automation capabilities, and the top-left control panel offers quick access to essential functions like mode toggling, mute controls, and wake word activation.

[No sources needed since this section summarizes without analyzing specific files]