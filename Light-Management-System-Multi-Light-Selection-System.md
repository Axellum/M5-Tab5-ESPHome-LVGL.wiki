# Multi-Light Selection System

<cite>
**Referenced Files in This Document**
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the multi-light selection system that provides a unified, context-aware light control popup for three lights: Chambre (Bedroom), Salon (Living Room), and LEDs (Office). It covers the three-light selector architecture, dynamic entity mapping via user configuration, selection highlighting with cyan borders, real-time icon recoloring based on Home Assistant states, and the synchronization performed by script.tab5_light_popup_show to keep titles, highlights, power icons, and brightness arcs consistent with actual device states.

## Project Structure
The system is composed of:
- A configurable entity map that binds logical names to actual Home Assistant entities
- A shared popup UI component that renders controls for all three lights without duplication
- Scripts that open and synchronize the popup state from Home Assistant
- Sensors that push live updates for light states and brightness attributes
- C++ helpers that update LVGL widgets consistently

```mermaid
graph TB
subgraph "Configuration"
UE["user_entities.yaml"]
end
subgraph "UI Layer"
LP["light_popup.yaml"]
end
subgraph "Logic Layer"
TS["tab5-scripts.yaml<br/>script.tab5_light_popup_show"]
SD["tab5-sensors-domotique.yaml"]
TC["tab5_custom.cpp"]
end
UE --> TS
UE --> SD
TS --> LP
TS --> TC
SD --> TC
SD --> LP
TC --> LP
```

**Diagram sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L18)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L18)

## Core Components
- Dynamic entity mapping: The file user_entities.yaml defines the three light entities used throughout the system. These are referenced as substitutions across scripts and sensors so you can customize per installation without changing logic code.
- Popup UI: light_popup.yaml defines the modal with three glass cards: AMPOULE (selector + power + “all off”), LUMINOSITÉ (brightness arc + % + shortcuts), and COULEURS (named whites + color swatches). All actions target id(current_light_entity) to operate on the currently selected light.
- Script integration: script.tab5_light_popup_show sets current_light_entity, reads HA states for each light, and calls show_light_popup_ui to render title, selection highlight, power icon, and brightness arc.
- Real-time updates: tab5-sensors-domotique.yaml listens to light state and brightness attribute changes and updates both card icons and popup elements via C++ helpers.
- C++ helpers: tab5_custom.cpp centralizes UI updates for selector icons, brightness arc, and popup rendering, ensuring consistent behavior across all triggers.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L18)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)

## Architecture Overview
The popup is context-aware and shared across three lights. Opening or switching within the popup goes through a single script entry point that synchronizes UI with Home Assistant states. Live updates flow from Home Assistant back into the UI via sensor callbacks and C++ helpers.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "light_popup.yaml"
participant Script as "tab5-scripts.yaml<br/>script.tab5_light_popup_show"
participant HA as "Home Assistant"
participant Helpers as "tab5_custom.cpp"
participant Sensors as "tab5-sensors-domotique.yaml"
User->>UI : Long press / select light
UI->>Script : Execute with light_idx
Script->>HA : Read states (on/off, brightness)
Script->>Helpers : show_light_popup_ui(light_idx, titles, is_on[], brightness[])
Helpers-->>UI : Update title, selector border (cyan), power icon, arc
Note over UI,Helpers : Popup now reflects current light context
loop Live updates
HA-->>Sensors : State/brightness change
Sensors->>Helpers : update_light_card_ui / sync_light_popup_brightness
Helpers-->>UI : Recolor icons, update arc/percentage
end
```

**Diagram sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:103-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L180)

## Detailed Component Analysis

### Three-Light Selector Architecture
- The selector presents three options: Chambre, Salon, LEDs. Each option button executes script.tab5_light_popup_show with a specific index (0, 1, 2).
- The script maps indices to titles and entity IDs using arrays derived from user_entities.yaml substitutions. It sets a global current_light_entity to scope subsequent actions.
- The same popup handles all three lights; there is no duplicated logic per light.

Key behaviors:
- Title updates to match the selected light
- Selector buttons receive a cyan border when selected
- Power icon color reflects the selected light’s on/off state
- Brightness arc initializes from the selected light’s brightness attribute

**Section sources**
- [light_popup.yaml:55-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L55-L101)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

### Dynamic Entity Mapping
- user_entities.yaml defines the concrete Home Assistant entity IDs for the three lights. These are injected into scripts and sensors via ESPHome variable substitution.
- Changing these mappings allows customization per installation without touching logic files.

Example mapping keys:
- entity_light_chambre
- entity_light_salon
- entity_light_bureau

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

### Selection Highlighting Mechanism (Cyan Borders)
- When show_light_popup_ui is called, it iterates over the three selector buttons and applies:
  - Border width and opacity differences between selected and unselected
  - Border color set to an accent color for the selected item (cyan-like) and a neutral rim for others
- This visual cue clearly indicates which light is active in the popup.

**Section sources**
- [tab5_custom.cpp:1667-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1667-L1703)

### Real-Time Icon Recoloring Based on Light States
- For each light, a Home Assistant text_sensor monitors the on/off state. On change, it calls update_light_card_ui to:
  - Color room and light icons appropriately
  - Toggle icon glyph between on/off
  - Update switch label and color
  - If this light matches current_light_entity, also update the popup’s power icon color
- Additionally, update_light_selector_icon is called to recolor the corresponding selector icon in the popup.

**Section sources**
- [tab5-sensors-domotique.yaml:128-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L154)
- [tab5_custom.cpp:1413-1435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1413-L1435)
- [tab5_custom.cpp:1639-1644](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1644)

### Brightness Arc Synchronization
- At popup open, script.tab5_light_popup_show reads brightness values for all three lights and passes them to show_light_popup_ui, which sets the arc value and percentage label for the selected light.
- During interaction, the brightness arc triggers a debounced service call to adjust brightness after the user stops dragging.
- While the popup is open, brightness attribute updates from Home Assistant are pushed back to the UI via sync_light_popup_brightness, which avoids interfering with user drags.

```mermaid
flowchart TD
Start(["Arc Value Change"]) --> UpdateLabel["Update % label"]
UpdateLabel --> Debounce["Debounce delay"]
Debounce --> CallHA["Call light.turn_on with brightness"]
CallHA --> End(["Done"])
HAUpdate["Brightness attribute update from HA"] --> CheckPopup{"Popup visible?"}
CheckPopup --> |No| Skip["Skip update"]
CheckPopup --> |Yes| CheckDrag{"Arc being dragged?"}
CheckDrag --> |Yes| Skip
CheckDrag --> |No| SyncArc["sync_light_popup_brightness()"]
SyncArc --> SetArc["Set arc value and % label"]
SetArc --> End
```

**Diagram sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

**Section sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5_custom.cpp:1646-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1703)

### script.tab5_light_popup_show Integration
- Purpose: Centralized entry point to open or switch the light context inside the popup.
- Responsibilities:
  - Validate light_idx
  - Set current_light_entity to the chosen light
  - Read on/off states and brightness for all three lights
  - Call show_light_popup_ui to render title, selector highlights, power icon, and brightness arc
- Triggers:
  - Long press on daily forecast cards for each light
  - Internal selector buttons within the popup

**Section sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [screens.md:207-217](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L207-L217)

### Entity Configuration in user_entities.yaml
- Defines the three light entities used by the system:
  - entity_light_chambre
  - entity_light_salon
  - entity_light_bureau
- These IDs are substituted into scripts and sensors, enabling per-installation customization without modifying logic.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

### Handling Different Light Types and Capabilities
- The system operates on standard Home Assistant light entities and their common attributes:
  - State: on/off
  - Attribute: brightness (0–255)
- Actions sent to Home Assistant:
  - light.toggle on current_light_entity
  - light.turn_on with brightness_pct or brightness
  - light.turn_off for multiple entities at once
- Named white presets and color swatches use light.turn_on with color_name, allowing compatibility with lights supporting named colors.

**Section sources**
- [light_popup.yaml:103-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L139)
- [light_popup.yaml:191-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L191-L271)
- [light_popup.yaml:285-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L368)

## Dependency Analysis
The following diagram shows how components depend on each other to implement the multi-light selection system.

```mermaid
graph LR
UE["user_entities.yaml"] --> TS["tab5-scripts.yaml"]
UE --> SD["tab5-sensors-domotique.yaml"]
TS --> LP["light_popup.yaml"]
TS --> TC["tab5_custom.cpp"]
SD --> TC
SD --> LP
TC --> LP
```

**Diagram sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#LL13-L16)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L18)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:1-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L18)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)

## Performance Considerations
- Debounced brightness updates prevent flooding Home Assistant during slider drags, sending a single command after the gesture ends.
- Live brightness sync avoids updating while the user is dragging to prevent knob jumping.
- Reusing a single popup component reduces UI overhead and ensures consistent behavior across lights.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Popup not reflecting correct light:
  - Ensure current_light_entity is set by script.tab5_light_popup_show before actions.
  - Verify user_entities.yaml maps to valid Home Assistant light entities.
- Icons not recoloring:
  - Confirm light_*_state sensors are receiving updates and calling update_light_card_ui and update_light_selector_icon.
- Brightness arc not updating:
  - Check that light_*_brightness attribute sensors are present and trigger sync_light_popup_brightness only when the popup is visible and not being dragged.
- Actions applied to wrong light:
  - Ensure all actions target id(current_light_entity) rather than hardcoded entity IDs.

**Section sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:103-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L180)
- [tab5_custom.cpp:1639-1703](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1639-L1703)

## Conclusion
The multi-light selection system provides a robust, reusable interface for controlling three lights with a shared popup. Dynamic entity mapping enables easy customization per installation. The script.tab5_light_popup_show entry point ensures consistent synchronization of titles, selection highlights, power icons, and brightness arcs with Home Assistant states. Real-time updates keep the UI responsive and accurate, while debouncing and drag guards maintain smooth interactions.

[No sources needed since this section summarizes without analyzing specific files]