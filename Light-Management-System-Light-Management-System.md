# Light Management System

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document describes the light management system that provides a near-fullscreen popup for multi-light control and color management. The popup is organized into three glass cards:
- AMPOULE (left): 3-light selector (Chambre, Salon, LEDs), On/Off toggle for the selected light, and a “Turn all off” action affecting all three lights simultaneously.
- LUMINOSITÉ (center): a live brightness arc with percentage display and four shortcut buttons (10%, 35%, 65%, 100%).
- COULEURS (right): three named white presets (warm, cream, cool) plus a 4×3 grid of twelve round color swatches.

The system supports simultaneous control of multiple entities via group actions, maintains state synchronization between Home Assistant and the UI, and uses debounced updates to ensure smooth interactions and efficient service calls.

## Project Structure
The light management system spans UI components, scripts, globals, sensors, and C++ helpers:
- UI layer: modal popup and three glass cards defined in YAML.
- Control logic: scripts handle opening/syncing the popup and debouncing brightness changes.
- State: global variables track the currently selected light entity.
- Sensors: Home Assistant entity bindings push state changes back to the UI.
- C++ helpers: centralize LVGL updates, brightness sync, and popup rendering.

```mermaid
graph TB
subgraph "UI"
LP["light_popup.yaml"]
CP["light_color_preset_btn.yaml"]
end
subgraph "Logic"
S["tab5-scripts.yaml"]
G["tab5-globals.yaml"]
end
subgraph "State & Entities"
E["user_entities.yaml"]
D["tab5-sensors-domotique.yaml"]
end
subgraph "C++ Helpers"
H["tab5_custom.h/.cpp"]
end
LP --> S
CP --> LP
S --> G
S --> H
D --> H
D --> LP
E --> S
E --> D
```

**Diagram sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.h:456-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L484)
- [tab5_custom.cpp:1640-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1640-L1697)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.h:456-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L456-L484)
- [tab5_custom.cpp:1640-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1640-L1697)

## Core Components
- Popup container and modal shell: near-fullscreen overlay with header and scrim.
- Three glass cards:
  - AMPOULE: selector buttons for Chambre/Salon/LEDs; power toggle for current selection; “Tout éteindre” for all three.
  - LUMINOSITÉ: adjustable arc (0–255), live percentage label, and four preset shortcuts.
  - COULEURS: three named whites and twelve color swatches using a reusable button template.
- Scripted popup show/sync: sets title, highlights selected light, updates power icon and brightness arc from real HA state.
- Debounced brightness update: single service call after user interaction stabilizes.
- Entity mapping: configurable entity IDs for each light.
- Sensor-driven state sync: pushes state and brightness updates back to UI.

**Section sources**
- [light_popup.yaml:20-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

## Architecture Overview
The system follows a clear separation of concerns:
- UI defines widgets and events in YAML.
- Scripts orchestrate popup lifecycle and debounced actions.
- Globals hold shared state (current light entity).
- Sensors bridge Home Assistant states to UI updates.
- C++ functions encapsulate LVGL updates and complex UI logic.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Popup UI"
participant Script as "Scripts"
participant Global as "Globals"
participant HA as "Home Assistant"
participant Sensors as "Sensors"
participant Cpp as "C++ Helpers"
User->>UI : Long press light card or select light
UI->>Script : Execute tab5_light_popup_show(light_idx)
Script->>Global : Set current_light_entity
Script->>Cpp : show_light_popup_ui(...)
Cpp-->>UI : Update title, selector highlight, power icon, arc
UI->>HA : light.toggle / light.turn_on / light.turn_off
HA-->>Sensors : State/brightness updates
Sensors->>Cpp : sync_light_popup_brightness(...)
Cpp-->>UI : Update arc and % if popup open and not dragging
```

**Diagram sources**
- [light_popup.yaml:67-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L67-L98)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

## Detailed Component Analysis

### Multi-Light Control and Group Management
- Selector: Three buttons switch the active light without closing the popup. Each triggers script.tab5_light_popup_show with an index.
- Power toggle: Targets id(current_light_entity) so the same UI controls any of the three lights.
- Group action: “Tout éteindre” sends light.turn_off to all three configured entities at once.
- Entity mapping: Configured in user_entities.yaml and referenced by scripts and sensors.

```mermaid
flowchart TD
Start(["Open Popup"]) --> Select["Select Light Index"]
Select --> SetEntity["Set current_light_entity"]
SetEntity --> SyncUI["Sync Title, Highlight, Power Icon, Arc"]
SyncUI --> Action{"User Action?"}
Action --> |Toggle| Toggle["light.toggle on current_light_entity"]
Action --> |All Off| AllOff["light.turn_off on all three entities"]
Action --> |Brightness| Bright["Debounced brightness update"]
Action --> |Color| Color["light.turn_on with color_name"]
Bright --> End(["Update UI via sensors"])
Color --> End
Toggle --> End
AllOff --> End
```

**Diagram sources**
- [light_popup.yaml:67-98](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L67-L98)
- [light_popup.yaml:113-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L113-L136)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

**Section sources**
- [light_popup.yaml:57-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L57-L136)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

### Brightness Arc Implementation
- Arc range: 0–255 mapped to percentage display.
- Live feedback: Percentage label updates immediately on value change.
- Debounce: A 200ms delay ensures only one light.turn_on is sent after the drag ends.
- Sync: If the popup is open and not being dragged, sensor updates adjust the arc to reflect actual brightness.

```mermaid
flowchart TD
DragStart["Arc value changed"] --> UpdateLabel["Update % label"]
UpdateLabel --> Debounce["Start 200ms debounce"]
Debounce --> Idle{"Still idle?"}
Idle --> |No| Debounce
Idle --> |Yes| SendService["Call light.turn_on with brightness"]
SendService --> WaitSync["Wait for sensor update"]
WaitSync --> SyncArc["sync_light_popup_brightness updates arc if not dragging"]
```

**Diagram sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

**Section sources**
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

### Color Picker Integration and Preset Management
- Named whites: Three buttons send light.turn_on with specific color_name values (warmwhite, navajowhite, white).
- Color swatches: Twelve round buttons use a reusable template, each sending light.turn_on with a distinct color_name.
- Reusability: The template reduces duplication and keeps consistent styling and behavior.

```mermaid
classDiagram
class LightPresetButton {
+string color_name
+on_short_click()
}
class LightPopup {
+showLightPreset(color_name)
}
LightPopup --> LightPresetButton : "includes 12 instances"
```

**Diagram sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:285-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L368)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Debounced Update Mechanisms
- Brightness debounce: Ensures a single service call per interaction, improving responsiveness and reducing network load.
- Volume debounce: Similar pattern used elsewhere to avoid spamming devices during continuous adjustments.
- Centralized helper: Uses a restartable script to reset delays on each tick.

```mermaid
sequenceDiagram
participant UI as "Arc"
participant Script as "Debounce Script"
participant HA as "Home Assistant"
UI->>Script : tab5_debounce_light_brightness
Script->>Script : delay(200ms)
Script->>HA : light.turn_on(entity_id=current_light_entity, brightness=arc_value)
```

**Diagram sources**
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)

**Section sources**
- [tab5-scripts.yaml:370-381](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L381)

### Entity Mapping Configuration
- Entity IDs are centralized in user_entities.yaml and referenced throughout scripts and sensors.
- This allows easy reconfiguration without changing UI or logic code.

**Section sources**
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5-scripts.yaml:640-644](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L640-L644)

### Service Call Patterns for Light Control
- Toggle: light.toggle on current_light_entity.
- Brightness: light.turn_on with brightness attribute.
- Color: light.turn_on with color_name.
- Group: light.turn_off targeting all three entities.

**Section sources**
- [light_popup.yaml:113-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L113-L136)
- [light_popup.yaml:191-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L191-L271)
- [light_popup.yaml:285-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L368)

## Dependency Analysis
- UI depends on scripts for lifecycle and debounced actions.
- Scripts depend on globals for current context and C++ helpers for UI updates.
- Sensors depend on Home Assistant entities and push updates to C++ helpers.
- C++ helpers encapsulate LVGL operations, ensuring no direct LVGL calls from YAML.

```mermaid
graph LR
UI["light_popup.yaml"] --> Script["tab5-scripts.yaml"]
Script --> Global["tab5-globals.yaml"]
Script --> Cpp["tab5_custom.cpp"]
Sensors["tab5-sensors-domotique.yaml"] --> Cpp
Sensors --> UI
Entities["user_entities.yaml"] --> Script
Entities --> Sensors
```

**Diagram sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1640-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1640-L1697)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [tab5_custom.cpp:1640-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1640-L1697)

## Performance Considerations
- Debounced brightness updates prevent excessive service calls during drags, improving responsiveness and reducing network overhead.
- Sensor-driven sync avoids UI jumps by skipping updates while the user is actively dragging the arc.
- Reusable templates reduce UI complexity and improve maintainability.
- Centralized C++ helpers minimize direct LVGL calls from YAML, keeping UI logic cohesive and efficient.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Popup not updating brightness: Ensure the popup is open and not currently being dragged; sensor updates will sync automatically otherwise.
- Incorrect light targeted: Verify current_light_entity is set correctly when opening the popup via script.tab5_light_popup_show.
- Color not applied: Confirm the light supports color_name and the entity is reachable.
- Group action not working: Check that all three entity IDs are valid and accessible in user_entities.yaml.

**Section sources**
- [tab5-sensors-domotique.yaml:156-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L189)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

## Conclusion
The light management system provides a robust, user-friendly interface for controlling multiple lights with precise brightness and color management. Its architecture separates UI, logic, state, and hardware integration, ensuring maintainability and performance. Debounced updates and sensor-driven synchronization deliver smooth interactions and accurate feedback, while reusable components simplify future enhancements.

[No sources needed since this section summarizes without analyzing specific files]