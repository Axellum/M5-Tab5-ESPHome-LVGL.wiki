# Central Information Carousel

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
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
This document explains the central rotating information card system that cycles through multiple content panels on the device’s main dashboard. The carousel displays planning schedules, rain predictions, weather vigilance icons, informational summaries, and up to four Home Assistant alert banners. It uses an invisible button overlay system to handle tap gestures for advancing to the next panel, smooth transition animations between content types, and automatic rotation timing. It also covers alert dismissal for individual HA notifications, markdown rendering for AI voice responses, integration with data sources, and performance optimizations for rapid content switching and memory management.

## Project Structure
The carousel spans three layers:
- LVGL layout defines the central card container and all panel wrappers (planning, rain, alerts, info, and four HA alert slots), each with an invisible full-width tap button.
- ESPHome scripts manage the auto-rotation timer, user taps, temporary overlays (like vocal response), and dismiss actions.
- C++ logic implements the central panel context, visibility synchronization, transitions, and UI helpers.

```mermaid
graph TB
LVGL["LVGL Layout<br/>Central Card + Panels"] --> Scripts["ESPHome Scripts<br/>Auto Rotate / Tap / Dismiss"]
Scripts --> Cpp["C++ Logic<br/>Context / Transitions / Visibility"]
Cpp --> LVGL
Scripts --> HA["Home Assistant<br/>Alerts / Dismissals"]
```

**Diagram sources**
- [tab5-lvgl.yaml:353-626](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L626)
- [tab5-scripts.yaml:491-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L629)
- [tab5_custom.h:253-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L353)
- [tab5_custom.cpp:681-754](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L681-L754)

**Section sources**
- [tab5-lvgl.yaml:353-626](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L626)
- [tab5-globals.yaml:79-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L123)
- [tab5-scripts.yaml:491-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L629)
- [tab5_custom.h:253-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L353)
- [tab5_custom.cpp:681-754](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L681-L754)

## Core Components
- Central Panel Context: A single structure holds pointers to all panel wrappers and flags indicating which panels are active, plus the current panel index.
- Auto Rotation Timer: An 8-second restartable script advances the carousel when conditions are met (backlight on, correct page, no temporary overlays).
- Invisible Button Overlays: Each panel wrapper includes a full-width invisible button that triggers navigation or dismissal.
- Transition Animations: Smooth vertical slide + crossfade between panels using optimized durations and offsets.
- Alert Dismissal: Individual HA alerts can be dismissed by tapping; IDs are persisted locally and via Home Assistant to avoid re-displaying resolved issues.
- Markdown Rendering: AI voice responses are formatted into clean text suitable for LVGL display, including table alignment and inline markup stripping.

**Section sources**
- [tab5_custom.h:253-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L353)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)
- [tab5-lvgl.yaml:364-626](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L364-L626)
- [tab5_custom.cpp:2087-2143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2087-L2143)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)

## Architecture Overview
The carousel is driven by a combination of LVGL UI definitions, ESPHome scripts, and C++ runtime logic. The LVGL layer declares the central card and all panel wrappers with invisible tap buttons. Scripts handle user interactions and timers, while C++ manages state synchronization, visibility, and animations.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layout"
participant Script as "ESPHome Scripts"
participant Cpp as "C++ Logic"
participant HA as "Home Assistant"
User->>LVGL : Tap on panel overlay
LVGL->>Script : Execute tab5_central_panel_next
Script->>Cpp : sync_central_ctx()
Script->>Cpp : advance_central_panel_rotator()
Cpp-->>LVGL : transition_widgets(out, in)
Script->>Script : Restart auto rotator (8s)
Note over Script,HA : Dismiss flows
User->>LVGL : Tap HA alert overlay
LVGL->>Script : Execute tab5_dismiss_ha_alert(slot)
Script->>Cpp : dismiss_ha_alert_slot_immediate()
Script->>HA : Call script.tab5_dismiss_alert(alert_id)
HA-->>Script : Persist dismissed IDs
```

**Diagram sources**
- [tab5-lvgl.yaml:388-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L388-L396)
- [tab5-lvgl.yaml:555-564](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L555-L564)
- [tab5-scripts.yaml:545-559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L545-L559)
- [tab5-scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_custom.cpp:722-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L736)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

## Detailed Component Analysis

### Central Panel Context and Visibility
The central panel context aggregates all panel wrappers and activity flags. It ensures only one panel is visible at a time and supports dynamic skipping of inactive panels during rotation.

```mermaid
classDiagram
class CentralPanelCtx {
+lv_obj_t* planning_wrap
+lv_obj_t* rain_wrap
+lv_obj_t* alert_cont
+lv_obj_t* info_wrap
+lv_obj_t* ha_wrap[4]
+bool has_rain
+bool has_mf_alerts
+bool has_info
+bool has_ha[4]
+int current_panel
}
class RotatorLogic {
+sync_central_ctx(ctx, rain, alerts, info, ha0, ha1, ha2, ha3, panel)
+advance_central_panel_rotator(ctx)
+sync_central_panel_visibility(ctx)
}
RotatorLogic --> CentralPanelCtx : "reads/writes"
```

**Diagram sources**
- [tab5_custom.h:253-273](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L273)
- [tab5_custom.h:330-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L330-L336)
- [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736)

**Section sources**
- [tab5_custom.h:253-273](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L273)
- [tab5_custom.cpp:708-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L736)

### Auto Rotation Timing and Conditions
The auto-rotator runs every 8 seconds, advancing to the next active panel if the backlight is on, the forecast page is the central card page, and no temporary overlays (like vocal response or temporary planning) are shown.

```mermaid
flowchart TD
Start([Timer Tick]) --> CheckBacklight{"Backlight ON?"}
CheckBacklight --> |No| WaitNext["Wait Next Tick"]
CheckBacklight --> |Yes| CheckPage{"Forecast Page == Central?"}
CheckPage --> |No| WaitNext
CheckPage --> |Yes| CheckOverlay{"No Temp Overlay?"}
CheckOverlay --> |No| WaitNext
CheckOverlay --> |Yes| Advance["Advance Panel"]
Advance --> Restart["Restart Timer"]
WaitNext --> End([Idle])
Restart --> End
```

**Diagram sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)

### Invisible Button Overlay System
Each panel wrapper contains an invisible button spanning the full width of the central card. Taps trigger navigation or dismissal scripts without interfering with swipe gestures on other areas.

```mermaid
sequenceDiagram
participant User as "User"
participant Btn as "Invisible Button"
participant Script as "ESPHome Script"
participant Cpp as "C++ Logic"
User->>Btn : Short Click
Btn->>Script : Execute tab5_central_panel_next
Script->>Cpp : sync_central_ctx()
Script->>Cpp : advance_central_panel_rotator()
Cpp-->>User : Smooth transition to next panel
```

**Diagram sources**
- [tab5-lvgl.yaml:388-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L388-L396)
- [tab5-lvgl.yaml:453-460](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L453-L460)
- [tab5-lvgl.yaml:489-496](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L489-L496)
- [tab5-scripts.yaml:545-559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L545-L559)

**Section sources**
- [tab5-lvgl.yaml:388-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L388-L396)
- [tab5-lvgl.yaml:453-460](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L453-L460)
- [tab5-lvgl.yaml:489-496](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L489-L496)
- [tab5-scripts.yaml:545-559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L545-L559)

### Smooth Transition Animations
Transitions use vertical sliding with crossfade effects, optimized for speed and low CPU usage. Durations and offsets are centralized for consistency across the interface.

```mermaid
flowchart TD
OutPanel["Outgoing Panel"] --> SlideOut["Slide Down + Fade Out"]
InPanel["Incoming Panel"] --> SlideIn["Slide Up + Fade In"]
SlideOut --> Sync["Sync Visibility & State"]
SlideIn --> Sync
Sync --> Done([Transition Complete])
```

**Diagram sources**
- [tab5_custom.cpp:2087-2143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2087-L2143)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)

**Section sources**
- [tab5_custom.cpp:2087-2143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2087-L2143)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)

### Alert Dismissal System
Individual HA alerts can be dismissed by tapping their banner. The system immediately hides the alert, persists the ID locally and in Home Assistant, and advances to the next panel.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layout"
participant Script as "ESPHome Script"
participant Cpp as "C++ Logic"
participant HA as "Home Assistant"
User->>LVGL : Tap HA Alert Banner
LVGL->>Script : tab5_dismiss_ha_alert(slot)
Script->>Cpp : dismiss_ha_alert_slot_immediate()
Script->>HA : script.tab5_dismiss_alert(alert_id)
HA-->>Script : Update dismissed list
Script->>Script : Restart auto rotator
```

**Diagram sources**
- [tab5-lvgl.yaml:555-564](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L555-L564)
- [tab5-scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

**Section sources**
- [tab5-lvgl.yaml:555-564](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L555-L564)
- [tab5-scripts.yaml:598-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L598-L629)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)

### Markdown Rendering for AI Responses
AI voice responses are rendered as clean, readable text with support for tables, lists, and inline formatting stripped for LVGL compatibility.

```mermaid
flowchart TD
Input["Raw Text"] --> Normalize["Normalize UTF-8"]
Normalize --> ParseLines["Parse Lines"]
ParseLines --> DetectTables{"Table Detected?"}
DetectTables --> |Yes| AlignTables["Align Columns by Unicode Points"]
DetectTables --> |No| StripInline["Strip Inline Markdown"]
AlignTables --> Output["Formatted Text"]
StripInline --> Output
```

**Diagram sources**
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)

**Section sources**
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)

### Integration with Data Sources
The carousel integrates with Home Assistant for real-time alerts, weather data, and planning information. Data is pushed to the device and synchronized into the central panel context before rendering.

```mermaid
graph LR
HA["Home Assistant"] --> Push["Push Updates"]
Push --> Sync["sync_central_ctx()"]
Sync --> Render["Update Panel Content"]
Render --> Display["LVGL Display"]
```

**Diagram sources**
- [tab5_scripts.yaml:502-507](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L502-L507)
- [tab5_custom.cpp:708-720](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L720)

**Section sources**
- [tab5_scripts.yaml:502-507](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L502-L507)
- [tab5_custom.cpp:708-720](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L708-L720)

## Dependency Analysis
The carousel depends on LVGL for UI layout, ESPHome scripts for event handling and timing, and C++ for state management and animations. Home Assistant provides external data and persistence for dismissed alerts.

```mermaid
graph TB
LVGL["LVGL Layout"] --> Scripts["ESPHome Scripts"]
Scripts --> Cpp["C++ Logic"]
Cpp --> LVGL
Scripts --> HA["Home Assistant"]
HA --> Scripts
```

**Diagram sources**
- [tab5-lvgl.yaml:353-626](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L626)
- [tab5-scripts.yaml:491-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L629)
- [tab5_custom.h:253-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L353)

**Section sources**
- [tab5-lvgl.yaml:353-626](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L626)
- [tab5-scripts.yaml:491-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L629)
- [tab5_custom.h:253-353](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L253-L353)

## Performance Considerations
- Animation Optimization: Short durations (190ms panels, 200ms swipes) reduce repaint overhead and improve perceived responsiveness.
- Memory Management: Panel wrappers are preallocated and reused; visibility toggles avoid unnecessary object creation.
- Efficient State Sync: Centralized context synchronization minimizes redundant updates across scripts and C++.
- Local Dismissal Cache: Persisted dismissed IDs prevent repeated processing of resolved alerts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Carousel Not Advancing: Ensure backlight is on, forecast page is correct, and no temporary overlays are active.
- Alerts Reappear After Dismiss: Verify Home Assistant script execution and local dismissal storage.
- Poor Transition Quality: Check animation constants and ensure LVGL objects are properly initialized.
- AI Response Formatting Issues: Confirm UTF-8 normalization and markdown parsing functions are called correctly.

**Section sources**
- [tab5-scripts.yaml:491-508](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L508)
- [tab5_alerts.yaml:16-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L46)
- [tab5_custom.cpp:2087-2143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2087-L2143)
- [tab5_custom.cpp:1492-1559](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1559)

## Conclusion
The central rotating information card system provides a seamless, efficient way to present diverse information panels on the device. Through careful integration of LVGL, ESPHome scripts, and C++ logic, it delivers smooth transitions, responsive interaction, and robust alert management. The design prioritizes performance and maintainability, making it suitable for real-time home automation dashboards.

[No sources needed since this section summarizes without analyzing specific files]