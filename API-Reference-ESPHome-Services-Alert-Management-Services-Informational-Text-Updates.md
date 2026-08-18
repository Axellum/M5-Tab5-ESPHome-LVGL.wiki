# Informational Text Updates

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [scenarios.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the tab5_maj_info_texte service that updates the informational text panel in the central card area. It covers how multi-line content is supported with automatic line wrapping, color coding for critical and warning states, weather-specific dismissal persistence via IDs, and integration with weather systems to display forecasts, alerts, and seasonal information. It also provides examples of formatting multi-line text, implementing conditional styling based on content type, managing text overflow scenarios, and optimizing large payloads.

## Project Structure
The service is defined as an ESPHome API service and implemented in C++ to update LVGL UI elements:
- Service definition and payload contract: Tab5/tab5-api-logic.yaml
- UI rendering and logic: Tab5/tab5_custom.cpp
- Central card layout and info wrapper: Tab5/tab5-lvgl.yaml
- Home Assistant automation that pushes info text: HomeAssistant_Config/automations_examples.yaml.example
- Dismissal persistence and cleanup: HomeAssistant_Config/packages/tab5_alerts.yaml
- Demo scenarios illustrating multi-line and alert banners: tools/demo/scenarios.py
- Behavior notes for the info panel: docs/screens.md

```mermaid
graph TB
HA["Home Assistant Automation"] --> API["ESPHome Service<br/>tab5_maj_info_texte"]
API --> Logic["C++ Update Function<br/>update_info_text_ui()"]
Logic --> LVGL["LVGL Info Panel<br/>info_wrapper / lbl_info_text"]
Logic --> Rotator["Central Panel Rotator<br/>advance/sync visibility"]
Logic --> Dismiss["Dismiss Store<br/>tab5_dismissed_local"]
```

**Diagram sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

**Section sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [automations_examples.yaml.example:170-242](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L170-L242)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)
- [screens.md:44-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L44-L49)

## Core Components
- Service endpoint: tab5_maj_info_texte accepts texte, couleur, and meteo_id.
- Update function: update_info_text_ui handles trimming, UTF-8 normalization, multi-line detection, font selection, recolor markup, and color mapping (Rouge/Orange/Blanc).
- Weather banner override: When couleur indicates a vigilance level (Rouge/Orange), a fixed firmware banner is shown; otherwise, custom texte is used.
- Dismiss persistence: meteo_id is stored locally; dismissed items are hidden until a new push arrives.
- Central rotator integration: The info panel participates in the central card rotation and can be dismissed immediately on tap.

Key behaviors:
- Multi-line support: newline characters trigger smaller font and enable LVGL label wrapping.
- Conditional styling: Rouge maps to alert red, Orange to warning, Blanc remains primary text color.
- Weather-specific ID tracking: meteo_id enables per-alert dismissal; empty id means non-dismissable banner.
- Integration points: HA automations push info text; dismiss events persist to HA input_text and re-trigger updates.

**Section sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [automations_examples.yaml.example:170-242](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L170-L242)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

## Architecture Overview
The flow from Home Assistant to LVGL involves:
1. HA automation builds texte and couleur, optionally includes meteo_id.
2. ESPHome receives the service call and invokes update_info_text_ui.
3. The function normalizes text, detects multi-line, selects font, applies color, and sets LVGL label text.
4. If it’s a weather vigilance banner, a fixed firmware message is used unless dismissed by meteo_id.
5. The central panel rotator integrates the info panel; tapping dismisses it and persists the id.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Service"
participant CPP as "update_info_text_ui()"
participant LV as "LVGL Label"
participant ROT as "Central Rotator"
participant DIS as "Dismiss Store"
HA->>ESP : "tab5_maj_info_texte(texte, couleur, meteo_id)"
ESP->>CPP : "Call update_info_text_ui(...)"
CPP->>CPP : "Normalize UTF-8, trim, detect newlines"
CPP->>LV : "Set font, color, text (recolor markup if any)"
alt "Vigilance banner"
CPP->>DIS : "Check dismissed by meteo_id"
CPP-->>LV : "Show fixed banner or hide if dismissed"
end
CPP->>ROT : "Update has_info and current panel"
Note over CPP,ROT : "Tap dismiss triggers immediate hide and rotation"
```

**Diagram sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)

## Detailed Component Analysis

### Service Definition and Payload Contract
- Service name: tab5_maj_info_texte
- Variables:
  - texte: string (multi-line supported via newline)
  - couleur: string ("Rouge", "Orange", "Blanc")
  - meteo_id: string (weather-specific ID for dismissal persistence)
- Behavior:
  - Stores meteo_id in a global for later dismissal checks.
  - Calls update_info_text_ui with UI references and globals.

**Section sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)

### Update Function: update_info_text_ui
Responsibilities:
- Trim whitespace and normalize UTF-8.
- Detect multi-line content and select appropriate font size.
- Apply LVGL recolor markup when present.
- Map couleur to colors: Rouge → alert red, Orange → warning, Blanc → primary.
- Handle weather vigilance banners: show fixed firmware message unless dismissed by meteo_id.
- Manage has_info flag and central panel visibility.

```mermaid
flowchart TD
Start(["Entry: update_info_text_ui"]) --> Normalize["Normalize UTF-8 and trim"]
Normalize --> CheckBanner{"Vigilance banner?"}
CheckBanner --> |Yes| BannerText["Use fixed firmware banner"]
CheckBanner --> |No| UseText["Use provided texte"]
BannerText --> CheckDismiss{"meteo_id dismissed?"}
UseText --> CheckDismiss
CheckDismiss --> |Yes| HideInfo["Hide info panel"]
CheckDismiss --> |No| MultiLine{"Contains newline?"}
MultiLine --> |Yes| SmallFont["Select small font"]
MultiLine --> |No| LargeFont["Select large font"]
SmallFont --> Recolor{"Has #RRGGBB markup?"}
LargeFont --> Recolor
Recolor --> |Yes| EnableRecolor["Enable LVGL recolor"]
Recolor --> |No| DisableRecolor["Disable LVGL recolor"]
EnableRecolor --> SetText["Set label text"]
DisableRecolor --> SetText
SetText --> UpdateRotator["Update has_info and panel visibility"]
HideInfo --> UpdateRotator
UpdateRotator --> End(["Exit"])
```

**Diagram sources**
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

**Section sources**
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

### UI Layout and Interaction
- Info wrapper: info_wrapper contains lbl_info_text and a transparent button for tap-to-dismiss.
- Tap behavior: Executes script to add meteo_id to local dismissed store, hides info panel immediately, and advances the central rotator.
- Rotation integration: The info panel participates in the central card rotation and is only active when has_info is true.

**Section sources**
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [tab5_custom.cpp:770-782](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L770-L782)
- [screens.md:44-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L44-L49)

### Home Assistant Integration
- Automation constructs texte and couleur based on weather alerts and system health.
- For weather alerts (Rouge/Orange), a fixed banner is shown; otherwise, custom messages are displayed.
- Dismissal persistence: On tap, the meteo_id is added to a persistent store and HA is notified to keep state consistent.

**Section sources**
- [automations_examples.yaml.example:170-242](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L170-L242)
- [automations_examples.yaml.example:298-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L298-L369)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

### Demo Scenarios and Examples
- Multi-line calendar recap: Uses newline-separated lines with Blanc color.
- Weather alert banner: Uses Orange or Rouge to trigger fixed firmware banner; texte is ignored in this case.
- These scenarios demonstrate formatting and conditional styling.

**Section sources**
- [scenarios.py:219-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L219-L271)

## Dependency Analysis
- Services depend on ESPHome YAML definitions and C++ implementations.
- UI components rely on LVGL widgets defined in tab5-lvgl.yaml.
- Dismissal persistence bridges ESPHome globals and Home Assistant input_text entities.
- Weather systems integrate via HA automations pushing info text and alerts.

```mermaid
graph LR
HA_Auto["HA Automation"] --> Service["tab5_maj_info_texte"]
Service --> Update["update_info_text_ui"]
Update --> LVGL_UI["LVGL info_wrapper / lbl_info_text"]
Update --> Rotator["Central Panel Rotator"]
Update --> Dismiss["tab5_dismissed_local"]
Dismiss --> HA_Input["HA input_text.tab5_alerts_dismissed"]
```

**Diagram sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

**Section sources**
- [tab5-api-logic.yaml:348-358](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L348-L358)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5-lvgl.yaml:496-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L496-L513)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

## Performance Considerations
- Multi-line text uses a smaller font to fit more content within the limited screen height.
- UTF-8 normalization ensures correct display of accents without extra allocations.
- Dismissal checks avoid unnecessary redraws by storing dismissed IDs and pruning obsolete entries.
- Weather banners bypass custom texte processing when applicable, reducing overhead.
- Central panel visibility sync prevents redundant animations and repaints.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Text not displaying: Ensure texte is non-empty after trimming and UTF-8 normalization.
- Wrong color: Verify couleur is one of "Rouge", "Orange", or "Blanc".
- Dismiss not working: Confirm meteo_id is provided and matches the pushed alert; check tab5_dismissed_local and HA input_text consistency.
- Weather banner always shows: If couleur indicates a vigilance level, the firmware banner overrides custom texte; use Blanc for custom messages.
- Overflow handling: Use multi-line format with newline characters to wrap content; ensure font selection is appropriate.

**Section sources**
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5_alerts.yaml:47-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L47-L85)

## Conclusion
The tab5_maj_info_texte service provides a robust mechanism for displaying informational text in the central card area, supporting multi-line content, conditional styling, and weather-specific dismissal persistence. Its integration with Home Assistant and LVGL ensures efficient updates and a responsive user experience. By following the documented patterns for formatting, styling, and managing text overflow, developers can effectively leverage this service for forecasts, alerts, and seasonal information.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Formatting Multi-Line Text
- Use newline characters to separate lines.
- Combine with Blanc color for neutral messages.
- Reference demo scenarios for concrete examples.

**Section sources**
- [scenarios.py:219-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/scenarios.py#L219-L271)

### Example: Conditional Styling Based on Content Type
- Rouge for critical alerts (maps to alert red).
- Orange for warnings (maps to warning color).
- Blanc for neutral messages (primary text color).

**Section sources**
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)
- [automations_examples.yaml.example:170-242](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L170-L242)

### Example: Managing Text Overflow Scenarios
- Switch to multi-line mode for longer content.
- Ensure font selection adapts to content length.
- Use LVGL recolor markup sparingly to avoid performance hits.

**Section sources**
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)

### Optimization Strategies for Large Text Payloads
- Keep texte concise; prefer multi-line over excessive single-line text.
- Avoid unnecessary recolor markup; let the system detect it automatically.
- Use meteo_id to prevent repeated displays of dismissed content.

**Section sources**
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)
- [tab5_custom.cpp:829-882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L829-L882)