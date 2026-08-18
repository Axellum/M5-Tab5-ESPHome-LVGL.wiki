# System Monitoring and Diagnostics

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_alerts_dismissed_input_text.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/snippets/tab5_alerts_dismissed_input_text.yaml)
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

## Introduction
This document explains the system monitoring services that power the Tab5 central card display and Home Assistant alert aggregation:
- tab5_maj_info_texte: pushes a central info panel (calendar recap or weather alert banner) with color coding and multi-line support, integrated into the rotating central card.
- tab5_maj_alertes_ha_bulk: aggregates multiple Home Assistant alerts into up to four rotator slots, with dismissal tracking and animated entry for new alerts.

It also documents the context management system that maintains state across panels and the dismissal tracking mechanism that keeps dismissed items hidden until refreshed by new data.

## Project Structure
The monitoring flow spans ESPHome firmware logic and Home Assistant configuration:
- ESPHome API layer defines services that receive payloads and call C++ UI functions.
- C++ core implements parsing, UTF-8 normalization, LVGL updates, rotation control, and dismissal handling.
- Home Assistant packages define scripts and automations to push alerts and manage dismissals.

```mermaid
graph TB
HA["Home Assistant<br/>packages/tab5_alerts.yaml"] --> API["ESPHome API<br/>tab5-api-logic.yaml"]
API --> Core["C++ Core<br/>tab5_custom.cpp/.h"]
Core --> LVGL["LVGL UI<br/>Rotator + Panels"]
Core --> Globals["Globals<br/>tab5-globals.yaml"]
HA --> Dismiss["Dismiss State<br/>input_text.tab5_alerts_dismissed"]
Core --> LocalDismiss["Local Dismiss Store<br/>tab5_dismissed_local"]
```

**Diagram sources**
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

**Section sources**
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

## Core Components
- Central Panel Context: A single struct holds all active panel flags and the current panel index, used to drive visibility and rotation.
- Info Text Service: tab5_maj_info_texte updates the central info panel with text, color, and optional dismissal ID.
- HA Alerts Bulk Service: tab5_maj_alertes_ha_bulk parses a batch payload, populates up to four alert slots, applies colors, and animates new alerts.
- Dismissal Tracking: Persistent list in Home Assistant plus local store on device to keep dismissed items hidden until refreshed.

Key responsibilities:
- Parse payloads efficiently using stack buffers and tokenizers.
- Normalize UTF-8 text and enable LVGL recolor markup when needed.
- Manage rotation among planning, rain, MF alerts, info, and HA alert slots.
- Provide immediate visual feedback on dismiss, then persist state.

**Section sources**
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

## Architecture Overview
The end-to-end flow for monitoring services:

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API<br/>tab5-api-logic.yaml"
participant Core as "C++ Core<br/>tab5_custom.cpp"
participant UI as "LVGL Rotator"
participant Store as "Dismiss Store"
HA->>API : Call service (info or HA alerts)
API->>Core : Invoke parser/update function
Core->>Core : Normalize text, parse payload
Core->>UI : Update labels, colors, visibility
Core->>Store : Prune/add dismissed IDs
Core->>UI : Rotate/advance panels if needed
UI-->>HA : Optional tap events trigger dismiss
HA->>Store : Persist dismissed IDs
```

**Diagram sources**
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

## Detailed Component Analysis

### Central Card Rotation and Context Management
The central card rotates through eight possible panels:
- Planning (always active)
- Rain (active when has_rain is true)
- Météo-France alerts (active when has_mf_alerts is true)
- Info panel (active when has_info is true)
- Up to four HA alert slots (active per slot flag)

Context synchronization ensures the rotator reflects current flags and avoids showing inactive panels. When a panel is dismissed, the rotator advances to the next active panel.

```mermaid
flowchart TD
Start(["Panel Change Request"]) --> CheckActive{"Is current panel active?"}
CheckActive --> |No| ResetIndex["Reset to first active panel"]
CheckActive --> |Yes| NextPanel["Compute next active panel"]
ResetIndex --> ShowPanel["Show selected panel"]
NextPanel --> ShowPanel
ShowPanel --> End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:722-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L722-L736)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)

**Section sources**
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5_custom.cpp:680-736](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L680-L736)
- [tab5_custom.cpp:745-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L745-L764)

### tab5_maj_info_texte: Central Info Panel
Purpose:
- Display either a 3-day calendar recap (multi-line, supports inline color markup) or a Météo-France alert banner (single line, colored by severity).
- Respect dismissal: if the same meteo_id was previously dismissed locally, hide the banner unless a new one arrives.

Processing:
- Receives texte, couleur, and meteo_id.
- Normalizes UTF-8 and detects LVGL recolor markup.
- Chooses font size based on multi-line content.
- Applies color mapping for Red/Orange; otherwise default.
- Updates has_info and toggles visibility; transitions back to planning if empty.

Dismissal integration:
- Stores meteo_id in local dismissed store to avoid re-displaying the same banner.
- Immediate dismissal clears label and hides wrapper; advances rotator if necessary.

```mermaid
flowchart TD
In(["Receive texte, couleur, meteo_id"]) --> Normalize["Normalize UTF-8"]
Normalize --> BannerCheck{"Is it a vigilance banner?"}
BannerCheck --> |Yes| DismissCheck{"Same meteo_id dismissed?"}
DismissCheck --> |Yes| UseText["Use provided texte"]
DismissCheck --> |No| UseBanner["Use fixed banner text"]
BannerCheck --> |No| ApplyColor["Apply color from couleur"]
UseText --> SetFont["Select font (multi-line vs single)"]
UseBanner --> SetFont
ApplyColor --> SetFont
SetFont --> UpdateUI["Update label, recolor, visibility"]
UpdateUI --> End(["Done"])
```

**Diagram sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

**Section sources**
- [tab5-api-logic.yaml:372-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L385)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

### tab5_maj_alertes_ha_bulk: HA Alert Aggregation
Purpose:
- Aggregate multiple Home Assistant alerts into up to four rotator slots.
- Each slot displays an alert ID, severity-based color, and message.
- Detect new alerts and animate entry when appropriate.

Processing:
- Parses a semicolon-separated payload where each segment contains id|couleur|texte.
- Skips entries already present in the local dismissed store.
- Updates slot flags, stores alert IDs, sets colors, and writes text.
- Prunes dismissed IDs not seen in the current batch.
- Syncs central panel visibility and advances rotator if needed.
- Animates entry for newly appeared alerts.

```mermaid
sequenceDiagram
participant API as "API Service"
participant Core as "parse_and_update_ha_alerts_bulk"
participant Slots as "Alert Slots [0..3]"
participant Store as "Dismissed Store"
participant Rot as "Central Rotator"
API->>Core : payload
Core->>Slots : Clear all slots
loop For each segment
Core->>Store : Check dismissed?
alt Not dismissed
Core->>Slots : Set id, color, text
Core->>Store : Add to ids_seen
else Dismissed
Core->>Core : Skip segment
end
end
Core->>Store : Prune ids not in ids_seen
Core->>Rot : Sync visibility / advance if needed
Core->>Rot : Animate new alert entry if applicable
```

**Diagram sources**
- [tab5-api-logic.yaml:426-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L446)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5-api-logic.yaml:426-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L446)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Weather Alert Integration and Date Coloring
Météo-France alerts are processed to:
- Update the rain phrase and hide numeric values when using alert banners.
- Color the date under the clock according to overall vigilance level (yellow/orange/red).
- Populate up to four alert icons with severity-based colors.

Integration points:
- The service splits a pipe-delimited payload and maps fields to UI elements.
- Global flags update the rotator’s active panels.

**Section sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)

### Dismissal Tracking Mechanism
Two-tier dismissal:
- Local store (device): tab5_dismissed_local tracks dismissed IDs for immediate hiding without round-trip latency.
- Persistent store (Home Assistant): input_text.tab5_alerts_dismissed persists across restarts and includes weather levels, update entities, problem sensors, and unavailable count.

Behavior:
- On dismiss tap, firmware immediately hides the panel and sends event to Home Assistant.
- Home Assistant script appends the alert ID to the persistent store and triggers a refresh automation.
- On next push, dismissed IDs are filtered out; pruning removes obsolete entries.

```mermaid
flowchart TD
Tap["User taps dismiss"] --> Hide["Immediate hide UI"]
Hide --> Event["Send dismiss event to HA"]
Event --> Persist["Append ID to input_text.tab5_alerts_dismissed"]
Persist --> Refresh["Trigger automation to refresh screen"]
Refresh --> Push["Push updated payload to device"]
Push --> Filter["Filter dismissed IDs on device"]
Filter --> Done(["Hidden until new content"])
```

**Diagram sources**
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

**Section sources**
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)
- [tab5_custom.cpp:113-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L113-L159)

### Multi-Line Text and Color Coding
Info panel supports:
- Multi-line text detection via newline presence.
- Inline color markup (#RRGGBB) enabled only when detected.
- Font selection based on line count (smaller font for multi-line).
- UTF-8 normalization to prevent mojibake and ensure correct accents.

Color mapping:
- Red and Orange map to semantic alert colors; others use primary text color.
- Weather alert banners override text with fixed UTF-8 messages when not dismissed.

**Section sources**
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

## Dependency Analysis
Key dependencies and relationships:
- tab5-api-logic.yaml defines services that call C++ functions in tab5_custom.cpp.
- tab5_custom.cpp depends on LVGL widgets referenced in YAML and uses globals from tab5-globals.yaml.
- Home Assistant packages provide scripts and inputs for dismissal persistence and trigger automations.

```mermaid
graph LR
API["tab5-api-logic.yaml"] --> CPP["tab5_custom.cpp"]
CPP --> H["tab5_custom.h"]
CPP --> G["tab5-globals.yaml"]
HA["tab5_alerts.yaml"] --> API
HA --> Store["input_text.tab5_alerts_dismissed"]
CPP --> Store
```

**Diagram sources**
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

**Section sources**
- [tab5-api-logic.yaml:372-446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L372-L446)
- [tab5_custom.h:258-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L276)
- [tab5-globals.yaml:79-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L79-L120)
- [tab5_alerts.yaml:8-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L8-L85)

## Performance Considerations
- Payload parsing uses stack buffers and strtok_r to avoid heap fragmentation and OOM risks.
- Icon roll animations are suppressed during layer changes to reduce repaint overhead.
- Dismissal pruning keeps local store compact and relevant.
- Unavailable entity counting is offloaded to a template sensor evaluated periodically to avoid hot-path scans.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Alerts not appearing after dismiss: Ensure the persistent dismissed store does not contain the ID; check Home Assistant script and automation triggers.
- Incorrect colors: Verify couleur field contains expected keywords (Rouge/Orange); confirm LVGL recolor markup is enabled only when needed.
- Multi-line text rendering: Confirm newline presence and that font selection matches content length.
- Date coloring mismatch: Validate overall vigilance level mapping in the Météo-France service handler.

**Section sources**
- [tab5_alerts.yaml:16-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L16-L85)
- [tab5_api_logic_yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5_custom.cpp:962-1015](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L962-L1015)

## Conclusion
The Tab5 monitoring system integrates Home Assistant alerts and weather information into a cohesive central card experience. Services tab5_maj_info_texte and tab5_maj_alertes_ha_bulk handle rich text, color coding, and rotation, while a robust dismissal mechanism ensures users can suppress repeated notifications. The centralized context and efficient parsing maintain performance and reliability across dynamic updates.

[No sources needed since this section summarizes without analyzing specific files]