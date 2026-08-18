# Home Assistant Service Integration

<cite>
**Referenced Files in This Document**
- [tab5-ha-hmi.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml)
- [user_entities.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml)
- [user_entities.example.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [troubleshooting.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md)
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
This document explains the Home Assistant service integration layer for light control on the Tab5 device. It covers how user interactions trigger Home Assistant services, how entity IDs are resolved dynamically using lambda expressions, and how brightness and color presets are applied. It also documents the configuration of light entities, status synchronization between device and Home Assistant, error handling considerations, and common troubleshooting steps.

## Project Structure
The light control integration spans several files:
- The main ESPHome entry point includes packages and substitutions that bring in user-defined entity IDs.
- User-configurable entity mappings live in a local file to keep production IDs out of version control.
- The light popup UI defines service calls for toggle, turn_on with brightness_pct, and color_name presets.
- Scripts debounce brightness adjustments and centralize state synchronization logic.
- C++ helpers update UI elements based on current light states and selected targets.

```mermaid
graph TB
A["tab5-ha-hmi.yaml"] --> B["Tab5/user_entities.yaml"]
A --> C["Tab5/tab5-scripts.yaml"]
A --> D["Tab5/ui_components/light_popup.yaml"]
D --> E["Tab5/ui_components/light_color_preset_btn.yaml"]
C --> F["Tab5/tab5_custom.cpp"]
B --> D
B --> C
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

**Section sources**
- [tab5-ha-hmi.yaml:10-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [user_entities.example.yaml:18-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.example.yaml#L18-L21)

## Core Components
- Light popup UI: Provides controls to toggle lights, adjust brightness via an arc, set preset brightness levels, and select named colors. All actions target a dynamic entity stored in a global variable rather than hard-coded IDs.
- Debounce script: Ensures only one brightness adjustment is sent after the user stops dragging the brightness arc, preventing service call spam.
- Entity resolution: Uses lambda expressions to resolve the currently selected light entity at runtime, enabling a single popup to control multiple lights.
- Status synchronization: C++ functions update UI icons and labels based on real-time light states pushed from Home Assistant.

Key implementation highlights:
- Toggle uses the light.toggle service against the current entity.
- Brightness presets use light.turn_on with brightness_pct.
- Color presets use light.turn_on with color_name.
- Brightness arc triggers a debounced service call to avoid excessive updates.

**Section sources**
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_popup.yaml:201-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L201-L271)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

## Architecture Overview
The system follows a push-only architecture where Home Assistant pushes state changes to the device. Device interactions initiate service calls to Home Assistant, which then propagate back state updates to refresh the UI.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Light Popup (ESPHome)"
participant Script as "Debounce Script"
participant HA as "Home Assistant"
participant Device as "Light Entities"
User->>UI : Adjust brightness arc
UI->>Script : Execute debounce script
Script->>HA : Call light.turn_on<br/>entity_id=current_light_entity<br/>brightness=arc_value
HA-->>Device : Apply brightness
HA-->>UI : Push updated brightness/state
UI->>UI : Update arc and percentage label
```

**Diagram sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

**Section sources**
- [tab5-ha-hmi.yaml:10-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L189)
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

## Detailed Component Analysis

### Light Popup Controls and Service Calls
- Toggle: When the power button is pressed, the popup calls light.toggle on the current light entity.
- Brightness presets: Buttons send light.turn_on with brightness_pct values (e.g., 10%, 35%, 65%, 100%).
- Named colors: Preset buttons send light.turn_on with color_name values such as warmwhite, navajowhite, white, plus additional color presets via a reusable component.

All service calls resolve entity_id through a lambda that returns the current light entity, ensuring the same popup can control different lights without duplication.

```mermaid
flowchart TD
Start(["User Action"]) --> Choice{"Action Type?"}
Choice --> |Toggle| ToggleCall["Call light.toggle<br/>entity_id=current_light_entity"]
Choice --> |Brightness Preset| BrightnessCall["Call light.turn_on<br/>entity_id=current_light_entity<br/>brightness_pct=<value>"]
Choice --> |Color Preset| ColorCall["Call light.turn_on<br/>entity_id=current_light_entity<br/>color_name=<name>"]
ToggleCall --> End(["Done"])
BrightnessCall --> End
ColorCall --> End
```

**Diagram sources**
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_popup.yaml:201-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L201-L271)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)

**Section sources**
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_popup.yaml:201-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L201-L271)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)

### Dynamic Entity Resolution with Lambda Expressions
- The popup sets a global variable to the selected light entity when opened or when switching tabs.
- Every service call references this variable via a lambda expression, allowing a single UI to control multiple lights dynamically.
- This pattern avoids hard-coding entity IDs in the UI and supports reusing components across different contexts.

```mermaid
sequenceDiagram
participant Popup as "Light Popup"
participant Script as "Show Popup Script"
participant Global as "current_light_entity"
participant HA as "Home Assistant"
Popup->>Script : Open popup with light_idx
Script->>Global : Set current_light_entity = selected entity
Popup->>HA : Service call with entity_id=lambda(current_light_entity)
HA-->>Popup : State updates reflected in UI
```

**Diagram sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_popup.yaml:201-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L201-L271)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)

**Section sources**
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [light_popup.yaml:201-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L201-L271)
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)

### Brightness Arc Debouncing and Service Calls
- Dragging the brightness arc updates the UI immediately and triggers a debounce script.
- The debounce script waits until the user stops adjusting before sending a single light.turn_on service call with the final brightness value.
- This reduces network traffic and prevents rapid repeated service calls during interaction.

```mermaid
flowchart TD
DragStart["Arc Value Changed"] --> UpdateUI["Update % Label"]
UpdateUI --> Debounce["Execute Debounce Script"]
Debounce --> Wait["Wait for Idle"]
Wait --> SendCall["Send light.turn_on<br/>with brightness"]
SendCall --> End(["Service Sent"])
```

**Diagram sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

**Section sources**
- [light_popup.yaml:154-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L154-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

### Color Name Specifications
- Preset buttons send light.turn_on with color_name values like warmwhite, navajowhite, white, and additional colors via a reusable component.
- These names map to supported color presets in Home Assistant integrations.

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)

### Handling Multiple Light Entities Simultaneously
- The popup supports three lights: bedroom, living room, and LEDs.
- A “turn off all” action sends a single light.turn_off service call targeting multiple entities by listing their IDs separated by commas.
- This allows users to control all configured lights at once.

**Section sources**
- [light_popup.yaml:122-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L136)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)

### Status Synchronization Between Device and Home Assistant
- The device receives state updates from Home Assistant and updates UI elements accordingly.
- C++ functions update icons, labels, and brightness arcs based on real-time state.
- The system relies on push-based updates; if automations fail to push, the UI may become stale.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Device as "ESPHome Device"
participant UI as "Light UI"
HA->>Device : Push light state/brightness
Device->>UI : Update icons, labels, arc
Note over Device,UI : UI reflects latest known state
```

**Diagram sources**
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

**Section sources**
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

## Dependency Analysis
- The main entry point includes user entity substitutions and packages that wire up scripts, UI components, and hardware.
- The light popup depends on the debounce script and the global current light entity.
- The C++ code depends on LVGL widgets and state variables to render UI updates.

```mermaid
graph LR
Entry["tab5-ha-hmi.yaml"] --> Subs["user_entities.yaml"]
Entry --> Scripts["tab5-scripts.yaml"]
Entry --> Popup["light_popup.yaml"]
Popup --> Debo["Debounce Script"]
Popup --> Globals["current_light_entity"]
Scripts --> CPP["tab5_custom.cpp"]
```

**Diagram sources**
- [tab5-ha-hmi.yaml:10-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

**Section sources**
- [tab5-ha-hmi.yaml:10-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tab5-ha-hmi.yaml#L10-L189)
- [user_entities.yaml:13-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/user_entities.yaml#L13-L16)
- [light_popup.yaml:114-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L136)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5_custom.cpp:1595-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1595-L1665)

## Performance Considerations
- Debouncing brightness adjustments reduces unnecessary service calls and network usage.
- Push-only architecture minimizes polling overhead; however, it requires reliable automation flows to keep the UI synchronized.
- Using a single popup with dynamic entity resolution avoids duplicating service calls and keeps UI logic centralized.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- If service calls appear rejected by Home Assistant, ensure the ESPHome integration allows service calls for this device.
- If the UI becomes stale, check that push automations are enabled and not blocked by shared flags or conditions.
- If brightness adjustments do not apply, verify the debounce script is executing and the current light entity is correctly set.
- For multi-entity operations, confirm all entity IDs are valid and reachable in Home Assistant.

**Section sources**
- [troubleshooting.md:43-49](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L43-L49)
- [troubleshooting.md:23-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/troubleshooting.md#L23-L29)

## Conclusion
The light control integration leverages a clean separation between UI, scripting, and state synchronization. Dynamic entity resolution via lambda expressions enables flexible control of multiple lights through a single interface. Debouncing ensures efficient service calls, while push-based updates maintain UI consistency. Proper configuration of entity IDs and attention to Home Assistant service permissions are essential for reliable operation.

[No sources needed since this section summarizes without analyzing specific files]