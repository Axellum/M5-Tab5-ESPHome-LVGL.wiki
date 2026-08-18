# Central Card Display System

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the central card display system that rotates information panels on the Tab5 device, with a focus on how tab5_maj_info_texte processes formatted text with embedded color codes, manages the three-panel rotation (planning, rain, weather alerts), and coordinates with the central context structure to track which panel is currently displayed. It also covers the integration with dismissal tracking for weather alerts and calendar summaries, and provides examples of payload formats and color coding patterns used by the system.

## Project Structure
The central card display spans configuration, API services, C++ logic, and Home Assistant automation:
- API service definition and invocation live in the ESPHome YAML file.
- The core rendering and state management are implemented in C++.
- Global state variables (including current panel and dismissal lists) are declared in globals.
- Dismissal persistence and cleanup are handled in Home Assistant packages.

```mermaid
graph TB
HA["Home Assistant<br/>Automations & Scripts"] --> API["ESPHome API Service<br/>tab5_maj_info_texte"]
API --> Cpp["C++ Logic<br/>update_info_text_ui()"]
Cpp --> LVGL["LVGL UI<br/>info_wrap / lbl_info_text"]
Cpp --> Ctx["Central Panel Context<br/>g_central_ctx"]
Cpp --> Dismiss["Dismiss Store<br/>tab5_dismissed_local"]
HA --> Dismiss["Dismiss Store<br/>input_text.tab5_alerts_dismissed"]
```

**Diagram sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5-globals.yaml:112-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L112-L123)
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)

**Section sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5-globals.yaml:112-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L112-L123)
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)

## Core Components
- API service entry point: tab5_maj_info_texte receives texte, couleur, and meteo_id, then delegates to update_info_text_ui with UI handles and global state references.
- Central context: g_central_ctx aggregates visibility flags for planning, rain, weather alerts, info panel, and up to four HA alert slots, plus the index of the currently active panel.
- Info panel renderer: update_info_text_ui normalizes UTF-8, detects multi-line content, applies LVGL recolor markup, selects font size, sets color based on couleur, and updates has_info and current_panel accordingly.
- Dismissal tracking: dismissed IDs are stored locally in tab5_dismissed_local; HA maintains a parallel list in input_text.tab5_alerts_dismissed and prunes stale entries periodically.

Key responsibilities:
- Text formatting: supports LVGL inline color markup (#RRGGBB) and newline-based multi-line layout.
- Color mapping: couleur strings like "Rouge" or "Orange" map to semantic colors (ALERT_RED, WARNING).
- Rotation coordination: when info panel becomes empty, transitions back to planning; otherwise ensures info panel is visible and active.

**Section sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5-globals.yaml:112-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L112-L123)

## Architecture Overview
The central card display uses a rotating set of panels managed by g_central_ctx. Panels include:
- Planning (always active)
- Rain (active when rain data present)
- Weather alerts (active when Meteo-France vigilance present)
- Info panel (active when info text is non-empty)
- Up to four HA alert slots (active per slot)

Rotation advances to the next active panel using a consistent algorithm and animates transitions between panels.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API<br/>tab5_maj_info_texte"
participant Cpp as "C++ Logic<br/>update_info_text_ui()"
participant Ctx as "Central Panel Context<br/>g_central_ctx"
participant UI as "LVGL UI<br/>info_wrap / lbl_info_text"
HA->>API : Call service with {texte, couleur, meteo_id}
API->>Cpp : update_info_text_ui(lbl_info_text, info_wrapper, planning_wrapper,<br/>texte, couleur, meteo_id, dismissed_local, has_info,<br/>current_central_panel, fonts...)
Cpp->>Cpp : Normalize UTF-8, detect multi-line, parse #RRGGBB markup
Cpp->>UI : Set label text, enable recolor if needed, apply font size
Cpp->>Ctx : Update has_info, current_panel, and visibility
Cpp-->>API : Return
API-->>HA : Done
```

**Diagram sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)

## Detailed Component Analysis

### API Service: tab5_maj_info_texte
- Receives:
  - texte: string (supports multi-line and LVGL recolor markup)
  - couleur: string ("Rouge", "Orange", or default)
  - meteo_id: string (used for dismissal tracking)
- Delegates to update_info_text_ui with UI object references and global state pointers.

Payload examples:
- Multi-line calendar summary with inline colors:
  - "Du lundi 5 ao\xC3\xBBt au vendredi 9 ao\xC3\xBBt\n#FFD700 Travail\n#38BDF8 Repos"
- Weather alert banner:
  - "" (empty) with couleur "Rouge" triggers firmware-provided banner text
  - Non-empty texte with couleur "Orange" renders custom text with warning color

Color code implementation:
- LVGL inline markup: #RRGGBB segments within texte are detected and enabled via lv_label_set_recolor.
- Couleur mapping:
  - "Rouge" -> ALERT_RED
  - "Orange" -> WARNING
  - Default -> TEXT_PRIMARY

Integration with dismissal tracking:
- meteo_id is stored in info_meteo_dismiss_id and checked against tab5_dismissed_local to decide whether to show the user-provided texte or the firmware banner for vigilance alerts.

**Section sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5-globals.yaml:112-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L112-L123)

### Central Panel Context: g_central_ctx
- Aggregates:
  - planning_wrap, rain_wrap, alert_cont, info_wrap, ha_wrap[4]
  - has_rain, has_mf_alerts, has_info, has_ha[4]
  - current_panel (index of active panel)
- Provides helpers:
  - central_panel_wrapper(panel) returns the LVGL wrapper for a given panel index
  - central_panel_is_active(panel, ctx) checks visibility flags
  - sync_central_ctx(ctx, ...) synchronizes flags from globals before rotation
  - advance_central_panel_rotator(ctx) moves to next active panel with animation
  - sync_central_panel_visibility(ctx) hides all panels and shows the active one

Panel indices:
- 0: planning (always active)
- 1: rain (active when has_rain)
- 2: weather alerts (active when has_mf_alerts)
- 3: info panel (active when has_info)
- 4-7: HA alert slots (active per slot)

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
class Helpers {
+central_panel_wrapper(panel, ctx) lv_obj_t*
+central_panel_is_active(panel, ctx) bool
+sync_central_ctx(ctx, rain, alerts, info, ha0, ha1, ha2, ha3, panel) void
+advance_central_panel_rotator(ctx) void
+sync_central_panel_visibility(ctx) void
}
CentralPanelCtx <.. Helpers : "used by"
```

**Diagram sources**
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

**Section sources**
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_custom.cpp:680-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L764)

### Info Panel Renderer: update_info_text_ui
Processing steps:
1. Vigilance banner handling:
   - If couleur indicates Red/Orange, select firmware banner text unless meteo_id is dismissed and texte is provided.
2. UTF-8 normalization:
   - Ensures correct display of accented characters.
3. Multi-line detection:
   - Uses newline presence to choose small vs large font.
4. LVGL recolor markup:
   - Detects #RRGGBB sequences and enables recoloring.
5. Color application:
   - Maps couleur to semantic color constants.
6. Visibility and rotation:
   - Updates has_info and current_panel; transitions back to planning if info becomes empty.

```mermaid
flowchart TD
Start(["Function Entry"]) --> CheckBanner["Check vigilance couleur<br/>and meteo_id dismissal"]
CheckBanner --> Normalize["Normalize UTF-8 text"]
Normalize --> DetectMulti{"Contains newline?"}
DetectMulti --> |Yes| SelectSmallFont["Select small font"]
DetectMulti --> |No| SelectLargeFont["Select large font"]
SelectSmallFont --> DetectMarkup["Detect #RRGGBB markup"]
SelectLargeFont --> DetectMarkup
DetectMarkup --> ApplyColor["Map couleur to semantic color"]
ApplyColor --> UpdateInfo["Update has_info and label text"]
UpdateInfo --> EmptyCheck{"Text empty?"}
EmptyCheck --> |Yes| TransitionToPlanning["Transition to planning panel<br/>reset current_panel"]
EmptyCheck --> |No| EnsureVisible["Ensure info panel visible"]
TransitionToPlanning --> End(["Function Exit"])
EnsureVisible --> End
```

**Diagram sources**
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)

**Section sources**
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)

### Dismissal Tracking Integration
- Local store:
  - tab5_dismissed_local holds pipe-separated IDs of dismissed items.
  - Functions: add, has, prune ensure efficient storage and cleanup.
- HA store:
  - input_text.tab5_alerts_dismissed persists dismissed IDs across restarts.
  - Scripts tab5_dismiss_alert and tab5_dismiss_info_panel update the store and trigger screen refresh.
- Cleanup:
  - Periodic automation removes obsolete IDs (e.g., resolved updates, restored sensors).

```mermaid
sequenceDiagram
participant User as "User Tap"
participant FW as "Firmware"
participant HA as "Home Assistant"
participant Store as "Dismiss Store"
User->>FW : Tap dismiss on info/alert
FW->>HA : Event esphome.tab5_alert_dismiss {alert_id}
HA->>Store : Append alert_id to input_text.tab5_alerts_dismissed
HA->>FW : Trigger automation.maj_ecran_tab5_esphome_push
FW->>FW : Re-render panels with updated dismissed state
```

**Diagram sources**
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

**Section sources**
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

## Dependency Analysis
- tab5_maj_info_texte depends on:
  - UI object references (lbl_info_text, info_wrapper, planning_wrapper)
  - Global state (has_info, current_central_panel, tab5_dismissed_local)
  - Font resources (roboto_32_b, roboto_45_b)
- update_info_text_ui depends on:
  - UTF-8 normalization utilities
  - LVGL recolor detection
  - Central panel context helpers for visibility and rotation
- Dismissal tracking depends on:
  - HA scripts and automations for persistence and cleanup
  - Firmware functions for local store management

```mermaid
graph LR
API["tab5_maj_info_texte"] --> Render["update_info_text_ui"]
Render --> Ctx["g_central_ctx"]
Render --> Dismiss["tab5_dismissed_local"]
Dismiss --> HAStore["input_text.tab5_alerts_dismissed"]
Ctx --> Rotation["advance_central_panel_rotator"]
```

**Diagram sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)

**Section sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_alerts.yaml:15-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L85)

## Performance Considerations
- UTF-8 normalization avoids mojibake and ensures correct rendering without excessive allocations.
- LVGL recolor markup detection prevents unnecessary reflow when no color codes are present.
- Dismissal store operations use stack buffers and strtok_r to minimize heap usage on constrained memory.
- Rotation animations use optimized timing and offsets to reduce repaint overhead.

## Troubleshooting Guide
- Text not displaying correctly:
  - Verify UTF-8 normalization; check for invalid byte sequences.
  - Ensure LVGL recolor markup is properly formatted (#RRGGBB).
- Info panel not appearing:
  - Confirm has_info is set to true after processing.
  - Check current_panel and visibility synchronization.
- Dismissal not persisting:
  - Verify HA script updates input_text.tab5_alerts_dismissed.
  - Ensure periodic cleanup does not remove active IDs prematurely.
- Rotation stuck:
  - Validate central_panel_is_active flags for all panels.
  - Check transition_widgets calls during panel changes.

**Section sources**
- [tab5_custom.cpp:973-1010](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L973-L1010)
- [tab5_custom.h:258-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L336)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)

## Conclusion
The central card display system provides a robust, animated rotation of information panels with careful attention to text formatting, color coding, and dismissal tracking. The tab5_maj_info_texte service integrates seamlessly with the central context structure to manage panel visibility and rotation, while Home Assistant automations ensure persistent dismissal states. This design balances performance, reliability, and user experience on resource-constrained hardware.