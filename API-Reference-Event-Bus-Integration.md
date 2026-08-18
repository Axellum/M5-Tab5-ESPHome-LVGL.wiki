# Event Bus Integration

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [ADR-0001: Push-only architecture, zero polling from the device](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md)
- [ADR-0006: Centralize LVGL logic in C++](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md)
- [ADR-0008: Single Home Assistant instance instead of a Deck failover](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md)
- [HomeAssistant_Config README](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md)
- [tab5_reveil.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_reveil.yaml)
- [demo_pusher.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains how Tab5 integrates an event bus between Home Assistant (HA), ESPHome, and internal C++ processing to update the UI without polling. The system is push-only: HA automations detect state changes and call ESPHome API services on the device; each service handler parses payloads and updates LVGL widgets via centralized C++ helpers. There are no device-side polls for displayed state.

Key principles:
- One-directional data flow: HA → ESPHome services → C++ handlers → LVGL UI.
- All non-trivial LVGL logic lives in C++; YAML only wires triggers and calls helpers.
- Robustness guards exist for boot state, connection state, payload sizes, and UTF-8 text.

**Section sources**
- [ADR-0001: Push-only architecture, zero polling from the device:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)
- [ADR-0006: Centralize LVGL logic in C++:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L1-L18)

## Project Structure
The event bus spans three layers:
- Home Assistant layer: automations/scripts that serialize state into payloads and call ESPHome services.
- ESPHome layer: `api: services:` definitions that receive payloads and invoke C++ lambdas.
- C++ layer: parsing, validation, and LVGL updates through helper functions.

```mermaid
graph TB
subgraph "Home Assistant"
A["Automations / Scripts"]
end
subgraph "ESPHome Device"
B["API Services<br/>tab5_maj_*"]
C["C++ Handlers<br/>tab5_custom.*"]
D["LVGL UI"]
end
A --> |"esphome.service calls"| B
B --> |"lambda calls"| C
C --> |"update helpers"| D
```

**Diagram sources**
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5_custom.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L13)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)

**Section sources**
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5_custom.h:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L13)
- [tab5_custom.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L13)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)

## Core Components
- ESPHome API services: Each `tab5_maj_*` service defines variables and a lambda that validates inputs and calls a C++ function to parse and apply updates.
- C++ handlers: Centralized in `tab5_custom.cpp`, with declarations in `tab5_custom.h`. They perform parsing, UTF-8 normalization, bounds checks, and LVGL updates.
- Globals: Shared state such as current panel, flags for alerts/rain/info, and view contexts live in `tab5-globals.yaml` and are synchronized by handlers before rendering.
- HA control surface: `tab5-ha-controls.yaml` exposes entities to observe and drive screens from HA, reusing the same paths as on-device actions.

Examples of event types and payloads:
- Weather bulk updates: `tab5_maj_previsions_heures_bulk`, `tab5_maj_previsions_jours_bulk` with serialized payloads parsed into forecast structs.
- Climate state: `tab5_maj_clim` with target/current/mode/preset/fan/swing strings.
- Shutter state: `tab5_maj_volet_etat` with physical state string; also toggles wake-word model while moving.
- Alerts: `tab5_maj_alerte_meteo_france` (11 pipe-delimited fields), `tab5_maj_alertes_ha_bulk` (up to 4 banners).
- Calendar: `tab5_maj_calendrier_mois` and `tab5_maj_calendrier_jour` with codes/hours/details.
- Voice assistant response: `tab5_assist_reponse` with Markdown text and optional image URL.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [tab5_custom.h:16-94](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L94)
- [tab5_custom.h:252-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L364)
- [tab5-globals.yaml:14-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L147)
- [HomeAssistant_Config README:23-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L23-L34)

## Architecture Overview
The event bus follows a strict contract:
- HA side: Automations serialize state into compact strings and call specific ESPHome services.
- ESPHome side: Service handlers validate and forward to C++ handlers; they avoid direct LVGL calls except trivial cases.
- C++ side: Parse payloads safely (stack buffers, strtok_r), normalize UTF-8, guard against null LVGL objects, and update UI deterministically.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "ESPHome API Service"
participant CPP as "C++ Handler"
participant LV as "LVGL UI"
HA->>ES : "call tab5_maj_* with payload"
ES->>CPP : "lambda invokes parser/update helper"
CPP->>CPP : "validate payload size, parse fields"
CPP->>LV : "update labels/icons/colors"
LV-->>ES : "UI reflects new state"
```

**Diagram sources**
- [tab5-api-logic.yaml:41-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L100)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)

**Section sources**
- [ADR-0001: Push-only architecture, zero polling from the device:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5_custom.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L13)

## Detailed Component Analysis

### Weather Forecast Events (Hourly and Daily)
- Trigger: HA pushes serialized hourly/daily forecasts via `tab5_maj_previsions_heures_bulk` and `tab5_maj_previsions_jours_bulk`.
- Processing: C++ parsers split payloads using stack buffers and delimiters, populate forecast arrays, then refresh UI slots with color-coded temperatures and icons.
- Ordering: Each service call updates its own dataset; subsequent UI refresh uses current page index to render the correct window.

```mermaid
flowchart TD
Start(["Service Received"]) --> Validate["Validate payload length"]
Validate --> |OK| Parse["Parse fields with strtok_r"]
Validate --> |Too long| Drop["Drop payload to avoid OOM"]
Parse --> UpdateData["Update forecast arrays"]
UpdateData --> RefreshUI["Refresh daily/hourly slots"]
RefreshUI --> End(["UI Updated"])
Drop --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

### Climate State Events
- Trigger: `tab5_maj_clim` receives target/current/mode/preset/fan/swing strings.
- Processing: Lambda converts strings to floats/strings, sets globals, and delegates recoloring to a central script.
- Result: UI shows updated temperature targets and mode indicators consistently.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ES as "tab5_maj_clim"
participant G as "Globals"
participant S as "Recolor Script"
HA->>ES : "target,current,mode,preset,fan,swing"
ES->>G : "set clim_target_temp, modes"
ES->>S : "execute tab5_clim_recolor"
S-->>ES : "icons colored based on modes"
```

**Diagram sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-globals.yaml:18-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L48)

**Section sources**
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5-globals.yaml:18-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L48)

### Shutter State Events
- Trigger: `tab5_maj_volet_etat` with physical state string.
- Processing: Updates icon/text colors and conditionally enables/disables a wake-word model while shutter moves.
- Result: UI reflects open/closed/moving states accurately.

```mermaid
flowchart TD
In["etat_physique"] --> Moving{"Is moving?"}
Moving --> |Yes| SetMoving["Set moving flag, update icon/color"]
Moving --> |No| SetState["Map to open/closed, update icon/color"]
SetMoving --> WWOn["Enable stop wake-word model"]
SetState --> WWOff["Disable stop wake-word model"]
WWOn --> Out["UI updated"]
WWOff --> Out
```

**Diagram sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)

**Section sources**
- [tab5-api-logic.yaml:80-161](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L80-L161)

### Météo-France Vigilance and Rain Events
- Trigger: `tab5_maj_alerte_meteo_france` (11 pipe-delimited fields) and `tab5_maj_pluie_1h` (per-bar updates).
- Processing: Parses vigilance levels, maps to colors, hides/shows alert slots; rain bars update intensity and aggregate `has_rain`.
- Result: Central rotator displays weather alerts and rain visualization.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant MF as "tab5_maj_alerte_meteo_france"
participant R as "tab5_maj_pluie_1h"
participant UI as "Central Rotator"
HA->>MF : "payload (11 fields)"
MF->>UI : "update date color, alert slots"
loop per bar
HA->>R : "index_5mn, intensite"
R->>UI : "update bar height/color, has_rain"
end
```

**Diagram sources**
- [tab5-api-logic.yaml:200-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L371)

**Section sources**
- [tab5-api-logic.yaml:200-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L371)

### HA Alert Queue Events
- Trigger: `tab5_maj_alertes_ha_bulk` with up to 4 banners.
- Processing: Builds slot structures, syncs context flags, parses and renders alerts; supports local dismiss tracking.
- Result: Central rotator cycles through active alerts with tap-to-dismiss behavior.

```mermaid
classDiagram
class HaAlertSlotUI {
+lv_obj_t* wrap
+lv_obj_t* lbl
+bool* has_flag
+string* id_store
}
class CentralPanelCtx {
+bool has_ha[4]
+int current_panel
}
HaAlertSlotUI --> CentralPanelCtx : "updates flags & panel"
```

**Diagram sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.h:338-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L338-L346)
- [tab5_custom.h:252-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L252-L276)

**Section sources**
- [tab5-api-logic.yaml:426-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L426-L451)
- [tab5_custom.h:338-346](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L338-L346)

### Calendar Events
- Trigger: `tab5_maj_calendrier_mois` and `tab5_maj_calendrier_jour`.
- Processing: Stores month codes/hours/details; renders month grid locally and enriches with HA details if visible; day detail updates ignored if date changed.
- Result: Calendar popup shows workdays, holidays, school vacations, appointments, birthdays with embedded details.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant CM as "tab5_maj_calendrier_mois"
participant CJ as "tab5_maj_calendrier_jour"
participant UI as "Calendar Popup"
HA->>CM : "annee, mois, codes, heures, details"
CM->>UI : "cache month data"
Note over CM,UI : "re-render only if month matches view"
HA->>CJ : "date, payload"
CJ->>UI : "render day detail if still visible"
```

**Diagram sources**
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

**Section sources**
- [tab5-api-logic.yaml:481-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L481-L528)
- [tab5_custom.h:537-589](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L537-L589)

### Voice Assistant Response Events
- Trigger: `tab5_assist_reponse` with Markdown text and optional image URL.
- Processing: Formats Markdown for monospace display, sets font size, optionally loads online image, opens assistant popup automatically.
- Result: Rich voice responses appear in assistant popup with aligned tables and images when provided.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant AR as "tab5_assist_reponse"
participant UI as "Assistant Popup"
HA->>AR : "texte, image_url"
AR->>UI : "format markdown, set font"
alt image_url not empty
AR->>UI : "show loading hint, set image URL"
else
AR->>UI : "hide image area"
end
AR->>UI : "open popup"
```

**Diagram sources**
- [tab5-api-logic.yaml:387-425](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L425)
- [tab5_custom.h:501-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L501-L528)

**Section sources**
- [tab5-api-logic.yaml:387-425](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L425)
- [tab5_custom.h:501-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L501-L528)

### Alarm/Rendez-vous Events
- Trigger: `tab5_maj_rdv_prochains` pushes upcoming appointments; firmware stores and announces locally at exact time.
- Processing: Deduplicates announcements by epoch to avoid loops; updates next-alarm sensor.
- Result: Reliable alarm announcements even if HA goes down between push and trigger.

```mermaid
flowchart TD
In["payload: epoch|titre~..."] --> Store["rdv_store(payload)"]
Store --> Announce{"Next appointment due?"}
Announce --> |Yes| Ring["Announce locally"]
Announce --> |No| Wait["Wait for tick"]
Ring --> Update["Update next sensor"]
Wait --> Update
```

**Diagram sources**
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:410-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L451)

**Section sources**
- [tab5-api-logic.yaml:465-479](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L465-L479)
- [alarm_clock.cpp:410-451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/alarm_clock.cpp#L410-L451)

## Dependency Analysis
- HA to ESPHome: Automations call `esphome.tab5_ha_hmi_tab5_maj_*` services with typed payloads.
- ESPHome to C++: Lambdas in `tab5-api-logic.yaml` call functions declared in `tab5_custom.h` and implemented in `tab5_custom.cpp`.
- C++ to LVGL: Helpers update widgets; all non-trivial LVGL logic is centralized to ensure consistency and testability.
- Globals synchronization: Handlers update shared flags and indices before rendering to keep UI state coherent.

```mermaid
graph LR
HA["HA Automations"] --> SVC["ESPHome Services"]
SVC --> HLP["C++ Helpers"]
HLP --> LV["LVGL Widgets"]
HLP --> GLB["Globals (tab5-globals.yaml)"]
```

**Diagram sources**
- [HomeAssistant_Config README:23-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L23-L34)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5_custom.h:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L13)
- [tab5-globals.yaml:14-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L147)

**Section sources**
- [HomeAssistant_Config README:23-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L23-L34)
- [tab5-api-logic.yaml:11-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L38)
- [tab5_custom.h:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L13)
- [tab5-globals.yaml:14-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L147)

## Performance Considerations
- Zero polling: Device never requests state; CPU/network usage stays near idle until events arrive.
- Payload sizing: Handlers reject oversized payloads to prevent out-of-memory conditions.
- Efficient parsing: Stack-based buffers and `strtok_r` minimize heap allocations during parsing.
- Animation costs: Short durations and reduced amplitudes reduce repaint overhead; roll effects are staged to avoid redundant redraws.
- Reuse of global slot pointers: Avoids reconstructing LVGL references in every handler.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Stale screen after missed pushes: Because the device does not poll, missing HA automations can leave UI stale. Use HA-side guards and `continue_on_error: true` to improve reliability.
- HA restarts causing NaN or crashes: Always check `boot_complete` and `api.connected()` before LVGL calls in lambdas.
- Duplicate or stuck flags in multi-instance setups: The project uses a single HA instance to avoid entity ID collisions and stuck flags.
- Demo tool mismatches: If expected services are absent, the demo logs warnings indicating firmware/automation mismatch.

Debugging techniques:
- Observe service calls in demo mode to verify touch and service routing.
- Use diagnostic entities exposed by `tab5-ha-controls.yaml` to monitor current screen and volume state from HA.
- Inspect logs for payload size rejections and parsing errors in C++ handlers.

**Section sources**
- [ADR-0001: Push-only architecture, zero polling from the device:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0001-push-only-zero-polling.md#L1-L18)
- [architecture.md:82-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L82-L100)
- [ADR-0008: Single Home Assistant instance instead of a Deck failover:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0008-single-ha-instance.md#L1-L18)
- [demo_pusher.py:171-211](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/demo/demo_pusher.py#L171-L211)
- [tab5-ha-controls.yaml:19-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L98)

## Conclusion
Tab5’s event bus is a robust, push-only integration that minimizes device resource usage while delivering near-real-time UI updates. By centralizing LVGL logic in C++, validating payloads, normalizing text, and synchronizing globals, the system maintains stability and performance. Extending the event system requires adding both HA-side automation and a corresponding ESPHome service handler that delegates to C++ helpers, ensuring consistent behavior and maintainability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Event Types and Payloads Summary
- Weather hourly: `tab5_maj_previsions_heures_bulk` — serialized hourly forecast chunks.
- Weather daily: `tab5_maj_previsions_jours_bulk` — serialized daily forecast window.
- Climate: `tab5_maj_clim` — target/current/mode/preset/fan/swing strings.
- Shutter: `tab5_maj_volet_etat` — physical state string.
- Météo-France: `tab5_maj_alerte_meteo_france` — 11 pipe-delimited fields.
- Rain chart: `tab5_maj_pluie_1h` — per-bar index/intensity.
- Info banner: `tab5_maj_info_texte` — text/color/dismiss id.
- Voice response: `tab5_assist_reponse` — Markdown text + optional image URL.
- HA alerts: `tab5_maj_alertes_ha_bulk` — up to 4 banners.
- Calendar month: `tab5_maj_calendrier_mois` — codes/hours/details.
- Calendar day: `tab5_maj_calendrier_jour` — date + detail lines.
- Appointments: `tab5_maj_rdv_prochains` — epoch|title entries.

**Section sources**
- [tab5-api-logic.yaml:41-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L529)
- [HomeAssistant_Config README:23-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/README.md#L23-L34)

### Guidelines for Extending the Event System
- Add a new HA-side automation/script that serializes state into a compact string and calls a new `tab5_maj_*` service.
- Define the service in `tab5-api-logic.yaml` with typed variables and a lambda that calls a C++ helper.
- Implement parsing and LVGL updates in `tab5_custom.cpp`, using stack buffers and avoiding heap churn.
- Update globals in `tab5-globals.yaml` only if cross-handler state is required; synchronize them before rendering.
- Guard LVGL calls with boot/connection checks; handle malformed payloads gracefully.
- Keep animations short and reuse existing helpers to maintain performance.

**Section sources**
- [ADR-0006: Centralize LVGL logic in C++:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0006-centralize-lvgl-logic-in-cpp.md#L1-L18)
- [tab5-custom.h:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L1-L13)
- [tab5-custom.cpp:1-13](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1-L13)
- [tab5-globals.yaml:14-147](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L147)