# Global Variables

<cite>
**Referenced Files in This Document**
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-alarm.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml)
- [tab5-ha-controls.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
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

## Introduction
This document catalogs all global variables defined for the Tab5 system, explains their purpose, data types, default values, and restore behavior. It also documents naming conventions, categorizes variables by functional area (UI state, climate control, weather alerts, alarm system, voice assistant), shows how they are accessed and modified across the codebase, discusses memory implications, and provides troubleshooting guidance for persistence and state synchronization issues.

## Project Structure
Global state is centralized in a single ESPHome globals section and consumed by UI scripts, API logic, alarm logic, and Home Assistant controls. The main entrypoint includes packages and initializes boot-time state that depends on these globals.

```mermaid
graph TB
A["tab5-ha-hmi.yaml<br/>Boot & package inclusion"] --> B["tab5-globals.yaml<br/>Global definitions"]
B --> C["tab5-scripts.yaml<br/>UI scripts using globals"]
B --> D["tab5-api-logic.yaml<br/>HA services update globals"]
B --> E["tab5-alarm.yaml<br/>Alarm state uses globals"]
B --> F["tab5-ha-controls.yaml<br/>Remote HA controls read/write globals"]
B --> G["tab5-lvgl.yaml<br/>LVGL gestures update globals"]
B --> H["ui_components/*.yaml<br/>Cards use globals"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-globals.yaml:12-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L235)
- [tab5-scripts.yaml:205-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L303)
- [tab5-api-logic.yaml:41-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L198)
- [tab5-alarm.yaml:675-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L730)
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)
- [tab5-lvgl.yaml:29-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L29-L29)

**Section sources**
- [tab5-ha-hmi.yaml:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L176-L192)
- [tab5-globals.yaml:12-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L235)

## Core Components
The Tab5 system defines a cohesive set of global variables to coordinate UI state, device control, and cross-package communication. They are declared in one place and referenced from multiple modules to ensure consistency.

Key categories and representative variables:
- UI state: active_page, forecast_page_index, current_central_panel, show_switches, assist_popup_open, assist_text_size, conversation_mode, is_showing_vocal_response, is_showing_temp_planning
- Climate control: clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Weather alerts: has_alerts, has_rain, has_info, has_ha_alert_0..3, ha_alert_id_0..3, temp_dismiss_alert_id, info_meteo_dismiss_id, tab5_dismissed_local, global_neige, global_humidite
- Alarm system: alarm_ringing, alarm_ring_scheduled, alarm_ring_cycle, alarm_ring_started, alarm_days_mask, alarm_skip_before, alarm_rdv_speech, alarm_rdv_screen, alarm_ring_sub
- Voice assistant: va_stop_armed, assist_popup_open, assist_text_size, conversation_mode, is_showing_vocal_response
- System and media: system_volume, system_muted, volume_push_ts, boot_complete, plan_ligne_1, plan_ligne_2, plan_cycle_counter, current_light_entity, temp_planning_text

Naming conventions:
- snake_case identifiers with clear semantic prefixes:
  - clim_* for climate-related settings
  - volet_* for shutter/blind state
  - has_* flags for presence of alerts or conditions
  - ha_alert_* for Home Assistant alert slots
  - alarm_* for alarm engine state
  - assist_* for voice assistant UI/state
  - system_* for device/system settings
  - forecast_* for forecast page navigation
  - plan_* for planning banner text and counters

Restore behavior:
- restore_value: true means the variable survives reboots and is restored from NVS; false means it resets to initial_value at boot.
- Examples:
  - conversation_mode: restore_value: true (user preference persists)
  - active_page: restore_value: false (transient UI page)
  - assist_text_size: restore_value: true (user preference)
  - alarm_days_mask: restore_value: true (alarm configuration)
  - Most transient runtime flags (e.g., alarm_ringing, assist_popup_open) have restore_value: false.

Memory implications:
- int, float, bool, uint8_t, uint32_t: small footprint, suitable for frequently updated state.
- std::string: dynamic heap allocation; used for IDs, messages, and temporary buffers. Prefer short-lived strings for transient payloads (e.g., temp_dismiss_alert_id).
- Frequent writes to std::string can cause fragmentation; keep them minimal and reuse where possible.
- Persisted globals (restore_value: true) consume NVS space; limit the number and size of persistent strings.

When to use restore_value: true vs false:
- Use true for user preferences and configuration that should survive reboot (conversation_mode, assist_text_size, alarm_days_mask, alarm_skip_before).
- Use false for transient runtime flags that must reset on boot (active_page, assist_popup_open, alarm_ringing, boot_complete, volume_push_ts).

Examples of access and modification patterns:
- UI scripts read/write globals to reflect and drive LVGL state (e.g., forecast_page_index, current_central_panel).
- API logic updates globals based on Home Assistant pushes (e.g., clim_target_temp, clim modes, alert flags).
- Alarm scripts toggle alarm-specific globals during ring cycles and snooze.
- HA controls expose system_volume and mirror changes back to the device.

**Section sources**
- [tab5-globals.yaml:14-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L235)
- [tab5-scripts.yaml:205-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L303)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-alarm.yaml:675-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L730)
- [tab5-ha-controls.yaml:19-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L19-L40)

## Architecture Overview
The global variables act as the shared contract between UI, automation, and hardware layers. Boot sequence initializes critical globals and ensures consistent state before rendering.

```mermaid
sequenceDiagram
participant Boot as "Boot (tab5-ha-hmi.yaml)"
participant Globals as "Globals (tab5-globals.yaml)"
participant Scripts as "Scripts (tab5-scripts.yaml)"
participant API as "API Logic (tab5-api-logic.yaml)"
participant Alarm as "Alarm (tab5-alarm.yaml)"
participant HA as "HA Controls (tab5-ha-controls.yaml)"
Boot->>Globals : Initialize globals (initial_value)
Boot->>Boot : Set boot_complete = true
Boot->>Alarm : Restore skip floor from NVS
Boot->>Scripts : Start rotator/auto behaviors
HA-->>Globals : Read system_volume, forecast_page_index
API-->>Globals : Update clim_target_temp, modes, alert flags
Scripts-->>Globals : Update UI state (forecast_page_index, panels)
Alarm-->>Globals : Toggle alarm_ringing, alarm_ring_cycle
```

**Diagram sources**
- [tab5-ha-hmi.yaml:66-158](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L158)
- [tab5-globals.yaml:14-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L235)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)
- [tab5-api-logic.yaml:41-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L198)
- [tab5-alarm.yaml:431-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L475)

## Detailed Component Analysis

### UI State Globals
- active_page: Tracks the top-level page index. Default 0. Not restored. Used when switching pages via LVGL.
- forecast_page_index: Current forecast subpage (hourly/daily). Default 2. Not restored. Updated by swipe gestures and auto-rotator.
- current_central_panel: Index of central panel within forecast page 2. Default 0. Not restored. Updated by rotation and dismiss actions.
- show_switches: Boolean flag to show HA switches panel. Default false. Not restored.
- assist_popup_open: Boolean indicating if voice assistant popup is open. Default false. Not restored.
- assist_text_size: Font size preference for assistant popup. Default 1. Restored.
- conversation_mode: Boolean toggling discussion mode. Default false. Restored.
- is_showing_vocal_response: Boolean while vocal response overlay is displayed. Default false. Not restored.
- is_showing_temp_planning: Boolean while temporary planning banner is shown. Default false. Not restored.

Access and modification examples:
- Swipe gesture updates forecast_page_index and triggers UI refresh.
- Rotator script advances current_central_panel and syncs UI context.
- Assistant popup sets assist_popup_open and adjusts assist_text_size.

```mermaid
flowchart TD
Start(["User swipe"]) --> CheckPage{"forecast_page_index == 2?"}
CheckPage --> |Yes| Advance["Advance central panel"]
CheckPage --> |No| UpdateForecast["Update hourly/daily view"]
Advance --> SyncUI["Sync central panel UI"]
UpdateForecast --> RefreshTitle["Refresh page title"]
SyncUI --> End(["Done"])
RefreshTitle --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:29-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L29-L29)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)
- [tab5-api-logic.yaml:41-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L66)

**Section sources**
- [tab5-globals.yaml:14-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L14-L75)
- [tab5-lvgl.yaml:29-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L29-L29)
- [tab5-scripts.yaml:491-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L491-L543)
- [tab5-api-logic.yaml:41-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L66)

### Climate Control Globals
- clim_target_temp: Target temperature (float). Default 20.0. Restored implicitly via entity state but not explicitly flagged here.
- clim_hvac_mode: HVAC mode string (off/cool/heat/dry/fan_only). Default "off".
- clim_preset_mode: Preset string (none/eco/away/boost). Default "none".
- clim_fan_mode: Fan mode string (auto/low/quiet/Silence). Default "auto".
- clim_swing_mode: Swing mode string (stop/vertical/horizontal/both/windnice/on/3d). Default "stop".

Access and modification examples:
- UI buttons increment/decrement clim_target_temp optimistically and debounce to send climate.set_temperature.
- HA push service tab5_maj_clim updates clim_target_temp and modes, then triggers recolor script.

```mermaid
sequenceDiagram
participant UI as "Climate Card"
participant Script as "Debounce Script"
participant HA as "Home Assistant"
participant API as "API Logic"
participant Globals as "Globals"
UI->>Globals : Update clim_target_temp (optimistic)
UI->>Script : Execute debounce
Script->>HA : climate.set_temperature(target, hvac_mode)
HA-->>API : Push new state
API->>Globals : Set clim_target_temp, clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
API->>Script : Execute recolor
```

**Diagram sources**
- [climate_card.yaml:105-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L105-L128)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [tab5-globals.yaml:18-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L43)
- [climate_card.yaml:105-128](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L105-L128)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

### Weather Alerts Globals
- has_alerts, has_rain, has_info: Boolean flags for alert presence. Defaults false.
- has_ha_alert_0..3, ha_alert_id_0..3: Per-slot flags and IDs for HA alerts. Defaults false/empty.
- temp_dismiss_alert_id, info_meteo_dismiss_id: Temporary IDs for dismissal flow. Defaults empty.
- tab5_dismissed_local: Local list of dismissed alert IDs. Defaults empty.
- global_neige, global_humidite: Weather metrics (int/float). Defaults 0/50.0.

Access and modification examples:
- Meteo-France push updates has_alerts and slot icons/colors.
- Rain probability updates has_rain and icon color based on humidity.
- Dismiss flows set temp IDs, update local dismissed list, and call HA to permanently dismiss.

```mermaid
flowchart TD
Start(["Meteo-France payload"]) --> Parse["Parse fields"]
Parse --> SetFlags{"Active alerts > 0?"}
SetFlags --> |Yes| UpdateSlots["Update slots 0..3 with icons/colors"]
SetFlags --> |No| HideSlots["Hide slots"]
UpdateSlots --> SetHasAlerts["Set has_alerts = true"]
HideSlots --> SetHasAlertsFalse["Set has_alerts = false"]
SetHasAlerts --> End(["Done"])
SetHasAlertsFalse --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:200-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L278)
- [tab5-api-logic.yaml:281-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L320)

**Section sources**
- [tab5-globals.yaml:76-121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L121)
- [tab5-api-logic.yaml:200-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L320)

### Alarm System Globals
- alarm_ringing: True while alarm is actively ringing. Default false. Not restored.
- alarm_ring_scheduled: True only for scheduled alarms (not test). Default false. Not restored.
- alarm_ring_cycle: Cycle counter for crescendo volume. Default 0. Not restored.
- alarm_ring_started: Timestamp of ring start for max duration guard. Default 0. Not restored.
- alarm_days_mask: Bitmask of enabled days (bit 0 = Monday). Default 0x1F. Restored.
- alarm_skip_before: NVS mirror to prevent re-ringing shortly after stop. Default 0. Restored.
- alarm_rdv_speech, alarm_rdv_screen, alarm_ring_sub: Temporary strings for speech/screen payloads and next detail. Defaults empty. Not restored.

Access and modification examples:
- Ring start sets alarm_ringing, clears microphone, opens overlay, starts loop.
- Loop increments cycle, updates gain, refreshes overlay, waits for silence, repeats until stop/snooze/max.
- Refresh script restores skip floor from NVS and recalculates next alarm time.

```mermaid
sequenceDiagram
participant Alarm as "Alarm Script"
participant Globals as "Globals"
participant Speaker as "Speaker/Media"
participant Micro as "Microphone"
Alarm->>Globals : Set alarm_ringing = true
Alarm->>Micro : Stop capture
Alarm->>Speaker : Prepare rtttl/media
loop Until stop/snooze/max
Alarm->>Globals : Increment alarm_ring_cycle
Alarm->>Speaker : Play melody with gain
Alarm->>Micro : Stop capture before play
Alarm->>Globals : Refresh overlay state
end
Alarm->>Globals : Clear alarm_ringing
```

**Diagram sources**
- [tab5-alarm.yaml:675-730](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L730)
- [tab5-alarm.yaml:732-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L732-L800)
- [tab5-alarm.yaml:431-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L475)

**Section sources**
- [tab5-globals.yaml:177-233](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L177-L233)
- [tab5-alarm.yaml:431-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L475)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)

### Voice Assistant Globals
- va_stop_armed: Arms local stop interruption during pipeline. Default false. Not restored.
- assist_popup_open: Opens full-screen assistant popup. Default false. Not restored.
- assist_text_size: Font size preference for assistant popup. Default 1. Restored.
- conversation_mode: Discussion mode toggle. Default false. Restored.
- is_showing_vocal_response: Shows vocal response overlay temporarily. Default false. Not restored.

Access and modification examples:
- Tap mic arms/disarms va_stop_armed and manages voice_assistant lifecycle.
- Assistant responses set assist_popup_open and adjust font based on assist_text_size.
- Vocal response display sets is_showing_vocal_response and pauses rotator.

```mermaid
sequenceDiagram
participant User as "User"
participant Scripts as "Voice Scripts"
participant VA as "Voice Assistant"
participant Globals as "Globals"
User->>Scripts : Tap mic
Scripts->>Globals : Set va_stop_armed = true
Scripts->>VA : Start/Stop pipeline
VA-->>Scripts : Response text
Scripts->>Globals : Set assist_popup_open = true
Scripts->>Globals : Set is_showing_vocal_response = true
Scripts->>VA : Stop pipeline
Scripts->>Globals : Clear va_stop_armed, is_showing_vocal_response
```

**Diagram sources**
- [tab5-scripts.yaml:220-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L220-L303)
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)

**Section sources**
- [tab5-globals.yaml:27-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L27-L75)
- [tab5-scripts.yaml:220-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L220-L303)
- [tab5-api-logic.yaml:387-424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L387-L424)

### System and Media Globals
- system_volume: Device volume level (float). Default 1.0.
- system_muted: Mute flag (bool). Default false.
- volume_push_ts: Timestamp of last volume push to device (uint32_t millis). Default 0.
- boot_complete: Flag set after boot sequence completes. Default false. Not restored.
- plan_ligne_1, plan_ligne_2: Planning banner lines (std::string). Defaults empty.
- plan_cycle_counter: Counter for planning cycles (int). Default 0.
- current_light_entity: Selected light entity ID (std::string). Defaults empty.
- temp_planning_text: Temporary planning text buffer (std::string). Defaults empty.

Access and modification examples:
- Volume slider debounces and applies to media_player; interval syncs device volume back to system_volume.
- Boot sequence sets boot_complete and initializes LVGL pointers.
- Planning banners update plan_ligne_1/2 and trigger UI refresh.

```mermaid
flowchart TD
Start(["Volume slider change"]) --> Debounce["Debounce delay"]
Debounce --> Apply["Apply to media_player.volume_set"]
Apply --> MarkTS["Mark volume_push_ts = millis()"]
MarkTS --> SyncInterval{"Interval tick"}
SyncInterval --> |Device volume differs| UpdateGlobal["Update system_volume from device"]
SyncInterval --> |In push window| Skip["Skip to avoid overwrite"]
UpdateGlobal --> End(["Done"])
Skip --> End
```

**Diagram sources**
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5-ha-hmi.yaml:66-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L109)

**Section sources**
- [tab5-globals.yaml:121-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L121-L148)
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)
- [tab5-ha-hmi.yaml:66-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L66-L109)

## Dependency Analysis
Global variables create tight coupling between UI, API, and alarm modules. Changes to a global’s type or semantics require coordinated updates across consumers.

```mermaid
graph LR
G["tab5-globals.yaml"] --> S["tab5-scripts.yaml"]
G --> A["tab5-api-logic.yaml"]
G --> L["tab5-lvgl.yaml"]
G --> AL["tab5-alarm.yaml"]
G --> HC["tab5-ha-controls.yaml"]
S --> UI["ui_components/*.yaml"]
A --> UI
AL --> UI
```

**Diagram sources**
- [tab5-globals.yaml:12-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L235)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5-lvgl.yaml:29-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L29-L29)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [tab5-ha-controls.yaml:1-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L266)

Potential circular dependencies:
- UI scripts and API logic both read/write shared globals; ensure updates are idempotent and ordered (e.g., API updates precede UI recolor).
- Alarm loop reads globals and modifies UI overlays; ensure no direct LVGL calls in alarm core logic.

External dependencies:
- Home Assistant services push data into globals via API logic.
- LVGL components depend on globals for state synchronization.

**Section sources**
- [tab5-globals.yaml:12-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L235)
- [tab5-scripts.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L1-L800)
- [tab5-api-logic.yaml:1-529](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L529)
- [tab5-alarm.yaml:1-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L1-L800)
- [tab5-ha-controls.yaml:1-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L1-L266)

## Performance Considerations
- Minimize std::string allocations: Use temporary buffers for parsing and pass references to UI functions. Reuse globals like temp_dismiss_alert_id for short-lived payloads.
- Debounce frequent writes: Volume and climate targets use delays to reduce network and device load.
- Avoid redundant updates: Centralized recolor and sync functions prevent repeated UI mutations.
- NVS usage: Limit restore_value: true to essential preferences to conserve storage and reduce write wear.
- Interrupt handling: Ensure microphone and speaker bus coordination to avoid blocking and silent failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Persistence problems:
  - If a preference resets unexpectedly, verify restore_value: true is set (e.g., conversation_mode, assist_text_size, alarm_days_mask).
  - For transient flags (e.g., active_page, assist_popup_open), expect reset to initial_value on boot.
- State synchronization:
  - Volume drift: Ensure volume_push_ts is set on push and interval sync respects the 2-second guard to avoid overwriting ongoing gestures.
  - Climate target mismatch: Confirm optimistic UI updates and debounce script execute; check HA push via tab5_maj_clim to reconcile.
  - Alert dismissal: Verify temp_dismiss_alert_id is cleared after HA service call; ensure tab5_dismissed_local is updated.
- Alarm behavior:
  - Re-ringing after stop: Check alarm_skip_before restoration and alarm_invalidate calls; ensure skip floor is set before first calculation.
  - Silent ring: Confirm microphone is stopped before playing rtttl/media; verify I2S bus availability.
- Voice assistant:
  - Popup not closing: Ensure is_showing_vocal_response is cleared after display duration; confirm rotator restart.
  - Stop command ignored: Verify va_stop_armed is armed during pipeline and micro_wake_word.stop is called appropriately.

**Section sources**
- [tab5-scripts.yaml:324-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L324-L368)
- [tab5-api-logic.yaml:200-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L320)
- [tab5-alarm.yaml:431-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L431-L475)
- [tab5-alarm.yaml:675-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-alarm.yaml#L675-L800)
- [tab5-ha-controls.yaml:237-266](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ha-controls.yaml#L237-L266)

## Conclusion
The Tab5 system centralizes global variables to maintain consistent state across UI, API, alarm, and voice assistant modules. Proper naming, restore behavior, and disciplined access patterns ensure reliable operation. By following the documented conventions and troubleshooting steps, developers can extend and maintain the system effectively while preserving performance and user experience.

[No sources needed since this section summarizes without analyzing specific files]