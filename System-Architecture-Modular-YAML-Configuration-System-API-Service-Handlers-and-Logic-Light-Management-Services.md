# Light Management Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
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

## Introduction
This document explains the light management services that control brightness, color presets, and multi-light group operations on the Tab5 device. It covers how user interactions update light states via Home Assistant services, how brightness arcs are debounced and synchronized, how color selection is applied, and how multiple lights can be coordinated simultaneously. It also documents payload formats, state validation, and UI feedback mechanisms that provide real-time visual confirmation of light changes.

## Project Structure
The light management system spans several layers:
- UI components define the light popup, brightness arc, color swatches, and power controls.
- Scripts handle debounce logic and orchestrate opening/synchronizing the popup.
- Sensors bridge Home Assistant entities to the device UI, pushing live updates for state and brightness.
- C++ helpers render UI elements and synchronize values without duplicating logic across screens.
- The API layer defines service contracts; while light control uses native Home Assistant services, the same pattern applies to other features.

```mermaid
graph TB
subgraph "UI"
LP["light_popup.yaml"]
LCPB["light_color_preset_btn.yaml"]
end
subgraph "Scripts"
TS["tab5-scripts.yaml"]
end
subgraph "Sensors"
SD["tab5-sensors-domotique.yaml"]
end
subgraph "C++ Helpers"
TC["tab5_custom.cpp"]
end
subgraph "Home Assistant"
HA["Home Assistant Services<br/>light.toggle / light.turn_on / light.turn_off"]
end
LP --> TS
LP --> SD
LCPB --> HA
LP --> HA
SD --> TC
TS --> HA
TS --> TC
SD --> LP
TC --> LP
```

**Diagram sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

## Core Components
- Light Popup UI: A modal with three panels — Lamp selector (Chambre/Salon/LEDs), Brightness control (arc + % + shortcuts), and Colors (named whites and 12 preset swatches). All actions target a dynamic entity via a global current_light_entity.
- Debounce Script: Ensures only one brightness update is sent after a drag ends, preventing network spam.
- Sensor Bridges: Pushes real-time state and brightness from Home Assistant to the UI, updating icons and arcs accordingly.
- C++ Helpers: Centralize rendering logic for light cards, popup synchronization, and brightness arc updates.

Key responsibilities:
- Update light states (on/off) and reflect them instantly in UI.
- Manage brightness arcs with live percentage display and debounced application.
- Apply color presets by sending named colors to the selected light.
- Coordinate multiple lights via a “turn off all” action.

**Section sources**
- [light_popup.yaml:44-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L44-L139)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

## Architecture Overview
The flow starts from user interaction in the popup or preset buttons, which call Home Assistant services. State changes are reflected back into the UI through sensors and C++ helpers. The popup remains context-aware by tracking the currently selected light entity.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup UI"
participant S as "Script"
participant H as "Home Assistant"
participant SS as "Sensors"
participant C as "C++ Helpers"
U->>UI : Drag brightness arc / Tap color / Toggle power
UI->>H : light.turn_on / light.toggle / light.turn_off
Note over UI,H : Debounce ensures single request after drag ends
H-->>SS : State/brightness updates
SS->>C : update_light_card_ui / sync_light_popup_brightness
C-->>UI : Update icons, arc value, percentage label
```

**Diagram sources**
- [light_popup.yaml:114-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L139)
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [light_popup.yaml:202-270](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L202-L270)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

## Detailed Component Analysis

### Light Popup and Controls
- Lamp Selector: Three buttons switch the active light (Chambre/Salon/LEDs). Selection highlights the active card and updates icons based on on/off state.
- Power Control: Toggles the selected light using light.toggle.
- Group Control: A “Turn off all” button calls light.turn_off on all three entities at once.
- Brightness Arc: An adjustable arc displays live percentage and triggers debounced brightness updates. Shortcuts set common levels (10%, 35%, 65%, 100%).
- Color Presets: Named white tones and 12 color swatches send light.turn_on with color_name payloads.

Payloads and targets:
- All actions target id(current_light_entity) to keep the popup reusable across lights.
- Brightness updates use integer brightness (0–255) via the arc value.
- Color presets use string color_name values.

Validation and UX:
- The arc clamps values to 0–255 before applying.
- During drag, UI updates locally; actual service call happens after delay when the user releases.
- When the light is off or brightness attribute is missing/NaN, the arc shows 0%.

**Section sources**
- [light_popup.yaml:44-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L44-L139)
- [light_popup.yaml:141-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L271)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5_custom.cpp:1646-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1646-L1665)

### Brightness Arc and Debounce
- Live Percentage: The arc’s on_value handler updates the central percentage label immediately for responsiveness.
- Debounced Application: A script delays and then sends a single light.turn_on with the final brightness once the user stops dragging.
- Sync from HA: If brightness changes externally, the sensor bridge updates the arc and label unless the popup is closed or the user is actively dragging.

```mermaid
flowchart TD
Start(["Arc Value Change"]) --> UpdateLabel["Update % Label Immediately"]
UpdateLabel --> Debounce["Start 200ms Debounce Timer"]
Debounce --> |Timer Expires| SendHA["Send light.turn_on with brightness"]
Debounce --> |New Change Before Timeout| Restart["Restart Timer"]
SendHA --> End(["Done"])
Restart --> Debounce
```

**Diagram sources**
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

**Section sources**
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)

### Color Selection and Presets
- Named Whites: Buttons apply warmwhite, navajowhite, and white via color_name.
- Color Swatches: Each swatch sends light.turn_on with a specific color_name (e.g., gold, orange, red, blue, green).
- Targeting: All color actions target the current light entity dynamically.

Payload format:
- Service: light.turn_on
- Data:
  - entity_id: current_light_entity
  - color_name: string (e.g., "warmwhite", "gold")

**Section sources**
- [light_popup.yaml:285-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L339)
- [light_popup.yaml:341-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L341-L369)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)

### Multi-Light Group Operations
- Turn Off All: A single button calls light.turn_off on all three light entities simultaneously.
- Use Case: Quick “lights out” scenario without closing the popup.

Payload format:
- Service: light.turn_off
- Data:
  - entity_id: list of all three light entities

**Section sources**
- [light_popup.yaml:122-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L139)

### Popup Opening and Synchronization
- Opening: Long press on daily forecast cards opens the popup via a script that sets the current light entity and synchronizes title, selector highlight, power icon, and brightness arc.
- Synchronization: The script reads current states and brightness attributes and updates the UI accordingly.

```mermaid
sequenceDiagram
participant U as "User"
participant UI as "Popup UI"
participant S as "Script"
participant C as "C++ Helpers"
U->>UI : Long press light card
UI->>S : Execute tab5_light_popup_show(light_idx)
S->>C : show_light_popup_ui(titles, is_on[], brightness[])
C-->>UI : Set title, select card, update power icon, set arc/value
```

**Diagram sources**
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5_custom.cpp:1667-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1667-L1700)

**Section sources**
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5_custom.cpp:1667-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1667-L1700)

### Real-Time State Feedback
- On/Off State: Sensors push state changes to update icons and labels across cards and the popup.
- Brightness Updates: Sensors push brightness attribute changes to refresh the arc and percentage label when appropriate (popup open and not dragging).

Validation:
- Arc values are clamped to 0–255.
- If brightness is NaN or light is off, arc shows 0%.

**Section sources**
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1665)

## Dependency Analysis
- UI depends on scripts for debounce and popup orchestration.
- Scripts depend on Home Assistant services to change light states.
- Sensors depend on Home Assistant entities to push state updates.
- C++ helpers encapsulate UI rendering and synchronization logic used by both UI and sensors.

```mermaid
graph LR
UI["light_popup.yaml"] --> Script["tab5-scripts.yaml"]
UI --> HA["Home Assistant Services"]
Script --> HA
Sensors["tab5-sensors-domotique.yaml"] --> Cpp["tab5_custom.cpp"]
Sensors --> UI
Cpp --> UI
```

**Diagram sources**
- [light_popup.yaml:114-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L139)
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

**Section sources**
- [light_popup.yaml:114-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L114-L139)
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [light_color_preset_btn.yaml:20-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L26)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_custom.cpp:1600-1700](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1600-L1700)

## Performance Considerations
- Debouncing brightness updates reduces network traffic and prevents flicker during rapid drags.
- Live UI updates (percentage label) improve perceived responsiveness while deferring actual service calls.
- Avoiding UI updates during drag prevents knob jumping due to delayed HA responses.
- Clamping brightness values ensures safe ranges and consistent behavior.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Arc not updating: Ensure the popup is open and not being dragged; brightness updates are suppressed during drag to avoid conflicts.
- Brightness stuck at 0%: If the light is off or brightness attribute is missing/NaN, the arc shows 0%; turn the light on to see correct values.
- Multiple brightness requests: The debounce mechanism should prevent spam; verify the script is executing and the delay is configured.
- Color not applied: Confirm the selected light supports the requested color_name; check that current_light_entity points to the intended light.

**Section sources**
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)
- [tab5_custom.cpp:1656-1665](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1656-L1665)
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)

## Conclusion
The light management system provides a cohesive, responsive interface for controlling brightness, selecting colors, and managing multiple lights. It leverages debounced updates, real-time state synchronization, and centralized UI logic to deliver smooth interactions and reliable feedback. The modular design separates concerns between UI, scripts, sensors, and C++ helpers, making it maintainable and extensible.

[No sources needed since this section summarizes without analyzing specific files]