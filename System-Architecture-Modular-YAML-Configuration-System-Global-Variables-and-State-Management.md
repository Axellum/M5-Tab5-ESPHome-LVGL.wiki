# Global Variables and State Management

<cite>
**Referenced Files in This Document**
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the global variables and state management system centered on tab5-globals.yaml. It covers persistent storage variables, runtime state tracking, cross-component communication mechanisms, variable lifecycle, synchronization strategies, relationship between global state and UI components, backup/restore behavior, default value handling, and best practices for managing application state across the Tab5 HMI.

## Project Structure
The state system is defined declaratively in YAML and consumed by LVGL UI, scripts, API services, and C++ logic:
- tab5-globals.yaml declares all shared globals (types, defaults, persistence flags).
- tab5-lvgl.yaml binds UI widgets to globals and triggers actions that update them.
- tab5-api-logic.yaml receives data from Home Assistant and updates globals/UI via lambdas and helpers.
- tab5-scripts.yaml orchestrates complex flows, debouncing, and coordinated state transitions.
- tab5-hardware.yaml configures low-level hardware and audio pipelines that interact with state (e.g., wake word, media player).
- tab5_custom.h/.cpp centralize UI helper functions and shared structures used by YAML and C++.

```mermaid
graph TB
A["tab5-globals.yaml<br/>Global state definitions"] --> B["tab5-lvgl.yaml<br/>UI bindings & events"]
A --> C["tab5-api-logic.yaml<br/>HA API services"]
A --> D["tab5-scripts.yaml<br/>Scripts & orchestration"]
A --> E["tab5_custom.h/.cpp<br/>Shared UI helpers & structs"]
F["tab5-hardware.yaml<br/>Audio & device config"] --> D
B --> E
C --> E
D --> E
```

**Diagram sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)
- [tab5_custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5-hardware.yaml:9-522](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L9-L522)
- [tab5_custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)

## Core Components
- Global state registry: tab5-globals.yaml defines typed variables with initial values and restore flags. These are the single source of truth read/written by multiple components.
- UI binding layer: tab5-lvgl.yaml reads/writes globals through ESPHome’s globals.set and conditionals; it also drives animations and visibility based on state.
- API integration: tab5-api-logic.yaml maps HA service calls into state updates and UI refreshes, often using lambdas that touch globals and call C++ helpers.
- Orchestration scripts: tab5-scripts.yaml implements debounced actions, timers, and multi-step flows that coordinate globals and UI.
- Shared C++ helpers: tab5_custom.h/.cpp provide centralized UI update functions and shared structures (e.g., CentralPanelCtx), ensuring consistent rendering and avoiding direct LVGL calls from scattered places.

Key categories of globals:
- Navigation and page state: active_page, forecast_page_index, current_central_panel
- Climate control: clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Shutter/volet: volet_target_open, volet_en_mouvement
- Voice assistant: conversation_mode, assist_popup_open, assist_text_size, va_stop_armed
- Alerts and info: has_alerts, has_rain, has_info, ha alert flags and IDs, temp_dismiss_alert_id, info_meteo_dismiss_id, tab5_dismissed_local
- System settings: system_volume, system_muted, volume_push_ts
- Planning: plan_ligne_1, plan_ligne_2, temp_planning_text, is_showing_temp_planning
- Calendar: cal_view_year, cal_view_month, cal_detail_date
- Alarm clock: alarm_ringing, alarm_ring_scheduled, alarm_ring_cycle, alarm_ring_started, alarm_days_mask, alarm_skip_before, alarm_rdv_speech, alarm_rdv_screen, alarm_ring_sub
- Misc: boot_complete, global_neige, global_humidite, current_light_entity

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)

## Architecture Overview
State flows across layers:
- UI events (LVGL) trigger scripts or lambdas that set globals and call helpers to update other UI elements.
- HA services push bulk data (weather, alerts, calendar) into globals and then refresh UI via helpers.
- Scripts implement debouncing and coordination (e.g., volume changes, climate target updates) to avoid redundant network calls and ensure consistent UI.
- C++ helpers encapsulate UI updates and shared context (CentralPanelCtx), reducing duplication and keeping YAML declarative.

```mermaid
sequenceDiagram
participant UI as "LVGL UI"
participant Script as "tab5-scripts.yaml"
participant Globals as "tab5-globals.yaml"
participant API as "tab5-api-logic.yaml"
participant Helper as "tab5_custom.h/.cpp"
UI->>Script : User action (e.g., mute toggle)
Script->>Globals : Set system_muted/system_volume
Script->>Helper : ui_sync_mute_icons / ui_sync_volume_widgets
Helper-->>UI : Update icons/sliders
API->>Globals : Update weather/alerts/climate via lambdas
API->>Helper : parse_and_update_* / refresh_*
Helper-->>UI : Render updated panels/cards
```

**Diagram sources**
- [tab5-lvgl.yaml:92-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L92-L123)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5-api-logic.yaml:162-199](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L199)
- [tab5_custom.h:385-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L385-L399)

## Detailed Component Analysis

### Global Registry and Persistence
- Types and defaults: Each global has a type and initial_value. Defaults ensure deterministic startup behavior.
- Restore semantics: restore_value controls whether ESPHome persists the variable across reboots. For example:
  - conversation_mode and assist_text_size persist across reboots.
  - active_page, boot_complete, forecast_page_index do not persist by default.
- Best practice: Only persist user preferences or meaningful long-lived state; transient runtime flags should not be restored to avoid stale states after crashes.

Examples of persisted vs non-persisted:
- Persisted: conversation_mode, assist_text_size, alarm_days_mask, alarm_skip_before
- Not persisted: active_page, boot_complete, forecast_page_index, assist_popup_open

**Section sources**
- [tab5-globals.yaml:14-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L75)
- [tab5-globals.yaml:149-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L160)
- [tab5-globals.yaml:177-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L177-L233)

### Runtime State Tracking and Cross-Component Communication
- Central panel rotation: Uses current_central_panel plus flags like has_rain, has_alerts, has_info, and per-slot HA alerts to decide which panel to show. The CentralPanelCtx aggregates references to LVGL objects and flags, synchronized before each advance/dismiss/show operation.
- Weather and alerts: Services update global_neige, global_humidite, has_alerts, has_rain, and per-alert flags; helpers render UI consistently.
- Calendar: cal_view_year, cal_view_month, cal_detail_date coordinate month view and detail popup; scripts manage cache eviction and rendering.
- Alarm clock: alarm_ringing, alarm_ring_scheduled, alarm_ring_cycle, alarm_ring_started, alarm_days_mask, alarm_skip_before coordinate ring lifecycle and scheduling.

```mermaid
flowchart TD
Start(["Service payload received"]) --> Parse["Parse payload in lambda"]
Parse --> UpdateGlobals["Update globals (flags, counters, strings)"]
UpdateGlobals --> SyncCtx["Sync CentralPanelCtx from globals"]
SyncCtx --> Render["Call C++ helpers to refresh UI"]
Render --> End(["UI reflects latest state"])
```

**Diagram sources**
- [tab5-api-logic.yaml:200-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L386)
- [tab5-scripts.yaml:491-560](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L560)
- [tab5_custom.h:330-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L330-L356)

**Section sources**
- [tab5-api-logic.yaml:200-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L386)
- [tab5-scripts.yaml:491-560](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L560)
- [tab5_custom.h:330-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L330-L356)

### Variable Lifecycle and Synchronization Strategies
- Initialization: Globals start at initial_value; some are restored from NVS if restore_value is true.
- Updates:
  - UI interactions set globals directly or via scripts (e.g., mute toggle sets system_muted and updates media player).
  - HA services push bulk updates and then call helpers to refresh UI.
  - Scripts debounce rapid changes (volume, brightness, climate target) to reduce network load and keep UI consistent.
- Synchronization:
  - CentralPanelCtx is synced from globals before any navigation or dismissal to ensure consistency.
  - Helpers centralize UI updates (icons, sliders, panels) to avoid divergence between different sources of truth.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL"
participant Script as "tab5-scripts.yaml"
participant Media as "media_player"
participant Globals as "tab5-globals.yaml"
participant Helper as "tab5_custom.h/.cpp"
User->>UI : Toggle mute
UI->>Script : Execute script
Script->>Globals : Set system_muted
Script->>Media : Apply volume (if unmuted)
Script->>Helper : ui_sync_mute_icons()
Helper-->>UI : Update mute icons
```

**Diagram sources**
- [tab5-lvgl.yaml:92-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L92-L123)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5_custom.h:385-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L385-L399)

**Section sources**
- [tab5-lvgl.yaml:92-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L92-L123)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5_custom.h:385-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L385-L399)

### Backup and Restore Mechanisms
- ESPHome globals support restore_value to persist across reboots. Use this for user preferences and critical configuration (e.g., conversation_mode, assist_text_size, alarm_days_mask, alarm_skip_before).
- Non-persistent globals are suitable for transient runtime state (e.g., active_page, boot_complete, assist_popup_open).
- Avoid restoring volatile runtime flags to prevent inconsistent states after unexpected restarts.

Best practices:
- Mark only stable, user-facing or configuration-like state as persistent.
- Ensure defaults are sensible so the app behaves predictably on first boot.
- When restoring time-based state (e.g., alarm_skip_before), ensure C++ initialization aligns with stored values to avoid edge cases.

**Section sources**
- [tab5-globals.yaml:14-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L75)
- [tab5-globals.yaml:149-160](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L160)
- [tab5-globals.yaml:177-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L177-L233)

### Relationship Between Global State and UI Components
- UI components bind to globals via conditions and setters:
  - Mute button toggles system_muted and updates media player and icons.
  - Forecast pages use forecast_page_index and central panel flags to switch content.
  - Calendar popup uses cal_view_year/month/detail date to render and navigate.
- Helpers centralize UI updates to ensure consistency:
  - ui_sync_mute_icons ensures both dashboard and assistant popup mute icons match system_muted.
  - ui_sync_volume_widgets synchronizes sliders and labels across UI surfaces.
  - CentralPanelCtx sync consolidates visibility and content updates for the rotating central card.

**Section sources**
- [tab5-lvgl.yaml:92-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L92-L123)
- [tab5-lvgl.yaml:244-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L244-L310)
- [tab5-custom.h:385-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L385-L399)
- [tab5-custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)

### Debouncing and Concurrency Safeguards
- Volume changes: Debounce via tab5_debounce_volume_set to avoid spamming media_player.volume_set during drags; volume_push_ts timestamps pushes to prevent overwriting ongoing adjustments.
- Brightness and climate targets: Similar debouncing patterns reduce network chatter and ensure optimistic UI updates followed by authoritative server responses.
- Wake word and voice pipeline: va_stop_armed flags coordinate interruptions and re-listening without conflicting with alarm ringing or shutter movement.

**Section sources**
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5-scripts.yaml:370-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L398)
- [tab5-scripts.yaml:205-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L303)

### Calendar and Planning State
- Calendar: cal_view_year, cal_view_month, cal_detail_date coordinate month view and day detail; scripts manage cache eviction and rendering; services push monthly/day payloads to update UI.
- Planning: plan_ligne_1, plan_ligne_2 store derived planning lines; is_showing_temp_planning gates temporary planning overlays; services and scripts build and display planning text.

**Section sources**
- [tab5-globals.yaml:161-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L161-L176)
- [tab5-scripts.yaml:657-787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L787)
- [tab5-api-logic.yaml:453-464](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L453-L464)

### Alarm Clock State
- States: alarm_ringing, alarm_ring_scheduled, alarm_ring_cycle, alarm_ring_started track ring lifecycle and timing.
- Configuration: alarm_days_mask stores selected days; alarm_skip_before prevents immediate re-ring after stop within grace window.
- Integration: Services and scripts coordinate announcements and screen prompts via alarm_rdv_speech/screen/sub buffers.

**Section sources**
- [tab5-globals.yaml:177-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L177-L233)

## Dependency Analysis
- tab5-globals.yaml is the central dependency for all modules reading/writing shared state.
- tab5-lvgl.yaml depends on globals for UI state and triggers scripts/lambdas to modify globals.
- tab5-api-logic.yaml depends on globals to reflect incoming HA data and calls C++ helpers to update UI.
- tab5-scripts.yaml depends on globals to coordinate complex flows and debouncing.
- tab5_custom.h/.cpp provides shared structures and helpers consumed by both YAML and C++.

```mermaid
graph LR
G["tab5-globals.yaml"] --> L["tab5-lvgl.yaml"]
G --> A["tab5-api-logic.yaml"]
G --> S["tab5-scripts.yaml"]
H["tab5_custom.h/.cpp"] --> L
H --> A
H --> S
```

**Diagram sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5_custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)

**Section sources**
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5-lvgl.yaml:10-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L10-L747)
- [tab5-api-logic.yaml:11-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L11-L529)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5_custom.h:258-356](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L258-L356)

## Performance Considerations
- Debouncing reduces network calls and UI churn for frequent inputs (volume, brightness, climate target).
- Centralized helpers minimize repeated LVGL operations and ensure efficient updates.
- Stale-while-revalidate caching for calendar data avoids blocking UI while fetching fresh data.
- Avoid restoring volatile runtime flags to prevent unnecessary reflows or inconsistent states after reboot.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Mute icon mismatch: Ensure all paths that change system_muted call ui_sync_mute_icons to keep dashboard and assistant popup icons consistent.
- Volume drift: Use tab5_volume_apply as the single entry point; rely on volume_push_ts to prevent overwriting ongoing adjustments.
- Calendar rendering lag: Check cal_view_year/month and cache eviction; ensure services push monthly payloads and scripts trigger rendering.
- Alarm re-ring after stop: Verify alarm_skip_before restoration and alignment with C++ logic to avoid immediate re-triggering within grace window.

**Section sources**
- [tab5-custom.h:385-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L385-L399)
- [tab5-scripts.yaml:324-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L369)
- [tab5-scripts.yaml:657-787](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L657-L787)
- [tab5-globals.yaml:177-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L177-L233)

## Conclusion
The Tab5 state system centers on a well-defined set of globals that act as the single source of truth across UI, scripts, API services, and C++ helpers. By combining typed defaults, selective persistence, centralized helpers, and debounced flows, the system maintains consistency, responsiveness, and resilience. Following the documented best practices ensures predictable behavior, easy maintenance, and robust cross-component communication.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Key Global Categories and Roles
- Navigation: active_page, forecast_page_index, current_central_panel
- Climate: clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Volet: volet_target_open, volet_en_mouvement
- Voice: conversation_mode, assist_popup_open, assist_text_size, va_stop_armed
- Alerts/Info: has_alerts, has_rain, has_info, ha alert flags/IDs, temp_dismiss_alert_id, info_meteo_dismiss_id, tab5_dismissed_local
- System: system_volume, system_muted, volume_push_ts
- Planning: plan_ligne_1, plan_ligne_2, temp_planning_text, is_showing_temp_planning
- Calendar: cal_view_year, cal_view_month, cal_detail_date
- Alarm: alarm_ringing, alarm_ring_scheduled, alarm_ring_cycle, alarm_ring_started, alarm_days_mask, alarm_skip_before, alarm_rdv_speech/screen/sub

**Section sources**
- [tab5-globals.yaml:14-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L233)