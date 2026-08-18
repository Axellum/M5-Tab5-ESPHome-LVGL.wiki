# Climate Control Popup

<cite>
**Referenced Files in This Document**
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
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
This document explains the climate control popup system used by the Tab5 dashboard to interact with a Home Assistant climate entity. It covers:
- The arc thermostat (320px radius) and temperature adjustment gestures
- HVAC mode selection buttons (cool/heat/dry/fan/off)
- Preset toggles (eco/boost) and airflow controls (quiet fan, swing/windnice)
- Visual feedback and optimistic UI updates
- Debounced update mechanisms to prevent excessive API calls
- Integration with Home Assistant climate entities via ESPHome services
- Configuration options for appearance and behavior

## Project Structure
The climate popup is composed of LVGL YAML components that define the modal layout and interactions, scripts that debounce actions and recolor icons, and an API logic layer that pushes state from Home Assistant back to the device.

```mermaid
graph TB
subgraph "UI Layer"
A["climate_popup.yaml"]
B["climate_card.yaml"]
C["climate_hvac_mode_btn.yaml"]
D["climate_preset_toggle_btn.yaml"]
end
subgraph "Behavior Layer"
E["tab5-scripts.yaml<br/>debounce + recolor"]
end
subgraph "Integration Layer"
F["tab5-api-logic.yaml<br/>tab5_maj_clim service"]
end
subgraph "State & Styling"
G["tab5-globals.yaml<br/>clim_* globals"]
H["tab5-styles.yaml<br/>glass theme"]
end
B --> A
A --> C
A --> D
A --> E
B --> E
E --> F
F --> A
A --> G
A --> H
```

**Diagram sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)

**Section sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)

## Core Components
- Arc thermostat: 320x320 adjustable arc with min/max range and visual indicator; updates target temperature optimistically and triggers debounced HA call.
- HVAC mode buttons: Four modes plus off using a shared template; each sets the global mode and calls the appropriate HA service.
- Preset toggles: Toggle between preset and none; icon color reflects active preset.
- Airflow controls: Quiet fan toggle and swing/windnice toggles; each updates global and calls HA service.
- Visual feedback: Centralized recolor script highlights active modes/presets and colors the target based on HVAC mode.
- Debounce: Temperature changes are grouped into a single HA call after user interaction ends.
- State sync: Home Assistant pushes current state via tab5_maj_clim to keep UI authoritative.

**Section sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Architecture Overview
The system uses an optimistic UI pattern:
- User action updates local globals immediately and refreshes UI instantly
- A debounced script sends one consolidated request to Home Assistant
- Home Assistant pushes back the authoritative state via tab5_maj_clim
- A centralized recolor script ensures consistent visuals across all climate controls

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup/Card UI"
participant S as "Scripts<br/>tab5_debounce_clim_temp / tab5_clim_recolor"
participant HA as "Home Assistant"
participant API as "API Logic<br/>tab5_maj_clim"
U->>UI : Adjust temp (arc or +/-)
UI->>UI : Update clim_target_temp (optimistic)
UI->>S : Execute debounce
S->>HA : climate.set_temperature (after delay)
HA-->>API : Push state (target/current/mode/preset/fan/swing)
API->>UI : Update labels, arc, and values
API->>S : Recolor icons and target
```

**Diagram sources**
- [climate_popup.yaml:132-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L132-L136)
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Arc Thermostat (320px radius)
- Defines a 320x320 adjustable arc with min 16°C and max 30°C
- Updates clim_target_temp and calls update_clim_target_ui for immediate visual feedback
- Triggers debounced temperature update to avoid flooding HA during continuous adjustments
- Center label shows target; bottom displays current room temperature pushed by HA

```mermaid
flowchart TD
Start(["Arc value change"]) --> UpdateGlobal["Set clim_target_temp = new value"]
UpdateGlobal --> UpdateUI["update_clim_target_ui(target_label, arc, value)"]
UpdateUI --> Debounce["Execute tab5_debounce_clim_temp"]
Debounce --> Delay{"Wait 250ms"}
Delay --> |Timeout| CallHA["Call climate.set_temperature with hvac_mode and temperature"]
CallHA --> End(["Done"])
```

**Diagram sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_popup.yaml:112-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L198)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

### HVAC Mode Buttons (Cool/Heat/Dry/Fan/Off)
- Shared template renders four modes plus a separate Off button
- Each click sets clim_hvac_mode globally, executes recolor, then calls the corresponding HA service
- Off uses climate.turn_off; others use climate.set_hvac_mode

```mermaid
sequenceDiagram
participant U as "User"
participant Btn as "HVAC Button"
participant S as "Recolor Script"
participant HA as "Home Assistant"
U->>Btn : Tap mode
Btn->>Btn : Set clim_hvac_mode
Btn->>S : Execute tab5_clim_recolor
Btn->>HA : climate.set_hvac_mode or turn_off
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_popup.yaml:60-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L60-L99)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

**Section sources**
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_popup.yaml:60-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L60-L99)

### Preset Toggles (Eco/Boost)
- Toggle behavior: tapping an active preset returns it to none
- Updates clim_preset_mode, runs recolor, and calls climate.set_preset_mode
- Icons reflect active presets; eco maps to “away” for certain devices

```mermaid
flowchart TD
Tap["Tap preset"] --> CheckActive{"Is preset already active?"}
CheckActive --> |Yes| SetNone["Set clim_preset_mode = none"]
CheckActive --> |No| SetPreset["Set clim_preset_mode = selected preset"]
SetNone --> Recolor["Execute tab5_clim_recolor"]
SetPreset --> Recolor
Recolor --> CallHA["Call climate.set_preset_mode"]
```

**Diagram sources**
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

**Section sources**
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [climate_popup.yaml:212-232](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L212-L232)

### Airflow Controls (Quiet Fan, Swing, Windnice)
- Quiet fan toggles between quiet/auto; swing toggles between swing/stop; windnice toggles between windnice/stop
- Each updates its respective global, runs recolor, and calls the appropriate HA service
- Supports multiple swing values recognized by recolor logic

```mermaid
sequenceDiagram
participant U as "User"
participant Ctrl as "Airflow Control"
participant S as "Recolor Script"
participant HA as "Home Assistant"
U->>Ctrl : Tap control
Ctrl->>Ctrl : Toggle global (fan/swing)
Ctrl->>S : Execute tab5_clim_recolor
Ctrl->>HA : climate.set_fan_mode or set_swing_mode
```

**Diagram sources**
- [climate_popup.yaml:235-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L235-L309)
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

**Section sources**
- [climate_popup.yaml:235-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L235-L309)

### Temperature Adjustment Gestures (Card and Popup)
- Both the compact card and the popup support ± buttons and the arc
- Each tap updates clim_target_temp and calls update_clim_target_ui for instant feedback
- All taps trigger the same debounce script to consolidate HA calls

```mermaid
sequenceDiagram
participant U as "User"
participant Card as "Climate Card"
participant Popup as "Climate Popup"
participant S as "Debounce Script"
participant HA as "Home Assistant"
U->>Card : Tap +/-
Card->>Card : Update clim_target_temp
Card->>S : Execute debounce
U->>Popup : Drag arc or tap +/-
Popup->>Popup : Update clim_target_temp
Popup->>S : Execute debounce
S->>HA : climate.set_temperature (once per gesture)
```

**Diagram sources**
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [climate_popup.yaml:148-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L148-L186)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_card.yaml:94-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L94-L126)
- [climate_popup.yaml:148-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L148-L186)

### Visual Feedback System
- Centralized recolor script reads clim_hvac_mode, clim_preset_mode, clim_fan_mode, clim_swing_mode
- Applies active/inactive colors to icons and sets target color based on mode (cool=blue, heat=red, else white)
- Called both on user actions (optimistic) and on HA push (authoritative)

```mermaid
classDiagram
class ClimRecolor {
+Read globals()
+Color target()
+Color HVAC icons()
+Color presets()
+Color fan/swing()
}
class Globals {
+clim_hvac_mode
+clim_preset_mode
+clim_fan_mode
+clim_swing_mode
}
ClimRecolor --> Globals : "reads"
```

**Diagram sources**
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)

**Section sources**
- [tab5-scripts.yaml:399-489](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L489)

### Integration with Home Assistant Climate Entities
- Uses variables like entity_climate_salon to target the correct climate entity
- Calls climate.set_hvac_mode, climate.set_preset_mode, climate.set_fan_mode, climate.set_swing_mode, climate.turn_off, and climate.set_temperature
- Receives authoritative state via tab5_maj_clim which updates labels, arc, and triggers recolor

```mermaid
sequenceDiagram
participant UI as "UI"
participant HA as "Home Assistant"
participant API as "API Logic"
UI->>HA : Set HVAC mode / preset / fan / swing / temperature
HA-->>API : Push updated state (target/current/mode/preset/fan/swing)
API->>UI : Update labels, arc, and run recolor
```

**Diagram sources**
- [climate_hvac_mode_btn.yaml:18-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L18-L22)
- [climate_preset_toggle_btn.yaml:18-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L18-L22)
- [climate_popup.yaml:246-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L246-L309)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

**Section sources**
- [climate_hvac_mode_btn.yaml:18-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L18-L22)
- [climate_preset_toggle_btn.yaml:18-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L18-L22)
- [climate_popup.yaml:246-309](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L246-L309)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Dependency Analysis
- UI components depend on shared templates for consistency
- Scripts centralize behavior (debounce, recolor) to avoid duplication
- API logic provides a single source of truth for state synchronization
- Globals store shared state across components
- Styles provide a consistent glassmorphism theme

```mermaid
graph LR
UI["UI Components"] --> Templates["Templates"]
UI --> Scripts["Scripts"]
Scripts --> Globals["Globals"]
Scripts --> API["API Logic"]
API --> UI
UI --> Styles["Styles"]
```

**Diagram sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)

**Section sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-globals.yaml:18-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L18-L42)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)

## Performance Considerations
- Debouncing temperature changes prevents excessive API calls during rapid adjustments
- Optimistic UI updates ensure responsive feedback without waiting for HA responses
- Centralized recolor reduces redundant styling logic
- Glassmorphism styles are optimized for embedded display performance

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If temperature does not update: verify debounce script execution and HA connectivity
- If icons are not colored correctly: check globals and recolor script execution
- If popup does not open: ensure animation functions are available and modal is properly configured
- If HA push does not reflect: confirm tab5_maj_clim service is receiving data and updating UI

**Section sources**
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Conclusion
The climate control popup provides an intuitive, responsive interface for managing HVAC systems through Home Assistant. Its design emphasizes immediate visual feedback, efficient API usage through debouncing, and consistent styling across all controls. The modular architecture allows for easy customization and maintenance while ensuring reliable operation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options
- Entity configuration: Use entity_climate_salon variable to target specific climate entities
- Temperature range: Arc supports 16-30°C range with 0.5°C increments
- Style customization: Glassmorphism theme can be adjusted through style definitions
- Behavior tuning: Debounce timing and recolor logic can be modified in scripts

**Section sources**
- [climate_popup.yaml:112-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L136)
- [tab5-styles.yaml:322-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L322-L435)
- [tab5-scripts.yaml:383-498](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L498)