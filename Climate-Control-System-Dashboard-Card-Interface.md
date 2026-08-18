# Dashboard Card Interface

<cite>
**Referenced Files in This Document**
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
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
This document explains the compact climate dashboard card component and its full-screen popup interface. The card provides a minimalist view of current room temperatures, target temperature, and HVAC mode status, with quick access to detailed controls via a modal popup. It integrates with Home Assistant entities, supports optimistic UI updates for responsive touch interactions, and synchronizes real-time state from Home Assistant without blocking the main UI thread.

## Project Structure
The climate feature is composed of:
- A compact dashboard card that shows current temperatures and a glassy control zone for target temperature adjustments.
- A full-screen popup offering detailed HVAC mode selection, temperature arc control, presets, fan mode, and airflow options.
- Shared templates for HVAC mode buttons and preset toggles.
- Scripts and API logic that handle debounced temperature changes, centralized recoloring based on HVAC state, and synchronization with Home Assistant.

```mermaid
graph TB
subgraph "Dashboard"
CC["Climate Card<br/>climate_card.yaml"]
end
subgraph "Popup"
CP["Climate Popup<br/>climate_popup.yaml"]
HVM["HVAC Mode Button Template<br/>climate_hvac_mode_btn.yaml"]
PRESET["Preset Toggle Template<br/>climate_preset_toggle_btn.yaml"]
end
subgraph "Logic"
API["API Logic<br/>tab5-api-logic.yaml"]
SCRIPTS["Scripts<br/>tab5-scripts.yaml"]
end
HA["Home Assistant<br/>(climate entity)"]
CC --> |opens| CP
CP --> |uses| HVM
CP --> |uses| PRESET
CC --> |debounced temp change| SCRIPTS
CP --> |debounced temp change| SCRIPTS
SCRIPTS --> |calls service| HA
HA --> |pushes state| API
API --> |updates UI globals & icons| CP
API --> |updates UI globals & icons| CC
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)

## Core Components
- Compact Climate Card: Displays current room temperatures (e.g., living room and greenhouse), a central target temperature label, and a glassy control area with minus and plus buttons to adjust the target. Tapping the target opens the full-screen climate popup.
- Full-Screen Climate Popup: Provides three panels:
  - Mode: Select HVAC modes (cool, heat, dry, fan-only, off).
  - Temperature: An adjustable arc with center target display and ± buttons; also shows current room temperature.
  - Options: Presets (eco/away, boost), quiet fan mode toggle, and airflow options (swing/windnice).
- Templates: Reusable button components for HVAC modes and presets reduce duplication and ensure consistent behavior.
- Scripts and API: Debounce scripts group rapid taps into a single Home Assistant call; a centralized recolor script updates icon colors based on current HVAC state; an API service pushes authoritative state back to the UI.

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Architecture Overview
The climate card acts as a gateway to the full-screen popup. User interactions are handled optimistically to keep the UI responsive, while Home Assistant pushes authoritative state updates through a dedicated API service.

```mermaid
sequenceDiagram
participant U as "User"
participant CC as "Climate Card"
participant CP as "Climate Popup"
participant S as "Scripts"
participant HA as "Home Assistant"
participant API as "API Logic"
U->>CC : Tap target or +/-
CC->>CP : Open popup (if tap target)
CC->>S : Debounce temp change (±)
CP->>S : Debounce temp change (arc/±)
S->>HA : climate.set_temperature / set_hvac_mode / set_preset_mode / set_fan_mode / set_swing_mode
HA-->>API : Push state update (target, current, mode, preset, fan, swing)
API-->>CC : Update labels and globals
API-->>CP : Update labels, arc, and icon colors
```

**Diagram sources**
- [climate_card.yaml:73-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L129)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)

## Detailed Component Analysis

### Compact Climate Card
- Layout: Transparent container with two top labels showing current temperatures for different zones, and a bottom glassy control zone containing the target temperature label and ± buttons.
- Interactions:
  - Minus/Plus buttons perform optimistic updates to the target temperature and schedule a debounced Home Assistant call to apply the change.
  - Tapping the target label opens the full-screen climate popup.
- Visuals: The control zone uses a glass style to visually separate it from the rest of the card.

```mermaid
flowchart TD
Start(["Card Interaction"]) --> Check{"Which element?"}
Check --> |Tap Target| OpenPopup["Open Climate Popup"]
Check --> |Tap Minus| DecTemp["Decrement target by 0.5°C<br/>Update UI immediately"]
Check --> |Tap Plus| IncTemp["Increment target by 0.5°C<br/>Update UI immediately"]
DecTemp --> Debounce["Schedule debounced set_temperature"]
IncTemp --> Debounce
Debounce --> End(["Done"])
OpenPopup --> End
```

**Diagram sources**
- [climate_card.yaml:73-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L129)
- [tab5-scripts.yaml:383-398](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L398)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)

### Full-Screen Climate Popup
- Panels:
  - Mode: Buttons for cool, heat, dry, fan-only, and off. Each sets the HVAC mode optimistically and calls the corresponding Home Assistant service.
  - Temperature: Arc-based thermostat with center target label and ± buttons; also displays current room temperature.
  - Options: Preset toggles (eco/away, boost), quiet fan mode toggle, and airflow options (swing/windnice).
- Behavior: All user actions update local globals first, then call Home Assistant services. A centralized recolor script updates icon states immediately for responsiveness.

```mermaid
classDiagram
class ClimatePopup {
+open()
+setHvacMode(mode)
+setTemperature(value)
+togglePreset(preset)
+toggleFanMode()
+toggleSwingMode()
}
class HVACModeButton {
+onShortClick()
}
class PresetToggle {
+onShortClick()
}
ClimatePopup --> HVACModeButton : "includes"
ClimatePopup --> PresetToggle : "includes"
```

**Diagram sources**
- [climate_popup.yaml:48-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L48-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

**Section sources**
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### State Synchronization and Recoloring
- Home Assistant pushes climate state updates via a dedicated API service, which updates UI labels, arc values, and global variables representing current HVAC settings.
- A centralized recolor script reads these globals and applies appropriate colors to icons and target labels based on HVAC mode, presets, fan mode, and swing mode.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "API Logic"
participant UI as "UI Labels & Globals"
participant R as "Recolor Script"
HA->>API : tab5_maj_clim(target, current, mode, preset, fan, swing)
API->>UI : Update labels, arc, and globals
API->>R : Execute recolor
R-->>UI : Apply colors to icons and target
```

**Diagram sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

**Section sources**
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:399-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L399-L490)

## Dependency Analysis
- UI Components depend on shared templates for consistency and reduced duplication.
- Scripts encapsulate debounce and recolor logic used by both the card and popup.
- API Logic bridges Home Assistant state changes to UI updates, ensuring a single source of truth.
- Entity mapping is externalized to a user-specific configuration file, enabling easy customization per deployment.

```mermaid
graph LR
CC["climate_card.yaml"] --> S["tab5-scripts.yaml"]
CP["climate_popup.yaml"] --> S
CP --> HVM["climate_hvac_mode_btn.yaml"]
CP --> PRESET["climate_preset_toggle_btn.yaml"]
S --> API["tab5-api-logic.yaml"]
API --> UI["LVGL UI"]
UI --> ENT["user_entities.yaml"]
```

**Diagram sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [user_entities.example.yaml:23-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L23-L25)

**Section sources**
- [user_entities.example.yaml:23-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L23-L25)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)

## Performance Considerations
- Optimistic UI Updates: Temperature adjustments and mode changes update the UI immediately before calling Home Assistant, improving perceived responsiveness.
- Debouncing: Rapid taps are grouped into a single Home Assistant call to avoid network overload and redundant operations.
- Centralized Recoloring: Icon color updates are centralized to prevent duplicated logic and ensure consistent visuals across components.
- Non-blocking Updates: Home Assistant pushes state updates via an API service, decoupling UI refresh from user actions and preventing main thread blocking.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Temperature not updating: Ensure the debounced script is triggered and that the Home Assistant entity ID is correctly mapped. Verify that the API service receives the push and updates UI labels.
- Icons not reflecting mode: Confirm that the recolor script executes after state updates and that all referenced icon IDs exist in the UI.
- Popup does not open: Check that the target click handler invokes the popup animation and that the popup object is present and not hidden.

**Section sources**
- [tab5-scripts.yaml:383-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L383-L490)
- [tab5-api-logic.yaml:162-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L162-L198)
- [climate_card.yaml:73-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L73-L83)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)

## Conclusion
The compact climate dashboard card offers a streamlined way to monitor and control HVAC systems with immediate visual feedback and seamless integration with Home Assistant. Its design emphasizes responsiveness through optimistic updates and debouncing, while centralized logic ensures consistent state synchronization and styling. Configuration is flexible via external entity mapping, making it adaptable to various deployments.

[No sources needed since this section summarizes without analyzing specific files]