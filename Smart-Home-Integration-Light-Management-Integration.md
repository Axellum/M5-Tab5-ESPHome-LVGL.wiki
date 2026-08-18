# Light Management Integration

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
- [tab5_health.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml)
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
This document explains the light management integration for multi-light control, brightness adjustment, and color management across three lights: Bedroom, Living Room, and LEDs (Office). It covers how light groups are handled, individual light control within a shared popup interface, synchronized operations with Home Assistant, brightness arc implementation, color presets, shortcut buttons, state synchronization between Home Assistant and device, and examples of automations and presence-based behaviors. It also includes troubleshooting guidance for group membership issues, color calibration considerations, and optimizing update frequency for smooth user experience.

## Project Structure
The light management system spans UI components, ESPHome scripts, sensors, and Home Assistant automations:
- UI layer: A full-screen light popup provides per-light selection, power toggle, brightness arc, preset colors, and quick brightness shortcuts.
- State sync: ESPHome sensors subscribe to Home Assistant light states and brightness attributes to keep the UI in sync.
- Control flow: User interactions trigger Home Assistant services to change light state, brightness, or color. Debounce logic prevents excessive calls during continuous adjustments.
- Globals: A global variable tracks the currently selected light entity so all controls target the right device.

```mermaid
graph TB
UI["Light Popup UI<br/>light_popup.yaml"] --> Script["ESPHome Scripts<br/>tab5-scripts.yaml"]
UI --> Sensors["ESPHome Sensors<br/>tab5-sensors-domotique.yaml"]
Script --> HA["Home Assistant Services<br/>light.turn_on / light.toggle"]
Sensors --> HA
HA --> |State & Brightness Updates| Sensors
Sensors --> UI
Globals["Globals<br/>current_light_entity"] --> UI
Globals --> Script
```

**Diagram sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

## Core Components
- Light Popup Interface: Provides three panels—Ampoule (selection + power), Luminosité (arc + live % + shortcuts), and Couleurs (named whites + 12 color presets). All actions target the current light entity dynamically.
- Color Preset Buttons: Reusable circular buttons that send color_name to the current light via Home Assistant.
- ESPHome Sensors: Subscribe to each light’s on/off state and brightness attribute; when the popup is open for a specific light, they update the brightness arc and percentage label.
- ESPHome Scripts: Debounce brightness changes from the arc and provide a unified entry point to open the light popup with correct title, selection highlight, power icon, and brightness value.
- Globals: Maintain the currently selected light entity so all UI actions route correctly.

**Section sources**
- [light_popup.yaml:43-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

## Architecture Overview
The system uses a push-only architecture where Home Assistant pushes state updates to the device. The light popup reads real-time state from ESPHome sensors bound to Home Assistant entities. When users adjust brightness or select colors, the UI triggers Home Assistant services through ESPHome scripts. Debouncing ensures only one service call per gesture.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Light Popup UI"
participant Script as "ESPHome Script"
participant HA as "Home Assistant"
participant Sensor as "ESPHome Sensor"
User->>UI : Drag brightness arc
UI->>Script : Execute debounce script
Script->>HA : light.turn_on(entity_id=current_light_entity, brightness=arc_value)
HA-->>Sensor : Update brightness attribute
Sensor-->>UI : Update arc and % label
Note over UI,HA : Smooth UX via debounced writes and live sync
```

**Diagram sources**
- [light_popup.yaml:153-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L181)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)

## Detailed Component Analysis

### Light Popup Interface
- Three-panel layout: Ampoule (select light, toggle power, turn off all), Luminosité (adjustable arc with live %, four shortcut buttons), Couleurs (three named white presets plus 12 color dots).
- Actions always target id(current_light_entity) rather than hard-coded entities, enabling a single popup to control any of the three lights.
- Opening the popup sets the title, highlights the selected light, updates the power icon, and initializes the brightness arc from the real Home Assistant brightness attribute.

```mermaid
flowchart TD
Start(["Open Light Popup"]) --> Select["Set current_light_entity based on index"]
Select --> SyncTitle["Update popup title and selector highlight"]
SyncTitle --> ReadState["Read on/off and brightness for all lights"]
ReadState --> InitArc["Initialize brightness arc and % label"]
InitArc --> ShowPopup["Display popup"]
ShowPopup --> Interact{"User Action?"}
Interact --> |Toggle Power| Toggle["Call light.toggle on current_light_entity"]
Interact --> |Adjust Arc| Debounce["Debounce brightness change"]
Interact --> |Shortcuts| SetPct["Set brightness_pct and update UI"]
Interact --> |Color Presets| SetColor["Call light.turn_on with color_name"]
Debounce --> HAWrite["Send light.turn_on with brightness"]
SetPct --> HAWrite
SetColor --> HAWrite
HAWrite --> SyncBack["Brightness attribute updates via sensor"]
SyncBack --> UpdateUI["Refresh arc and % label"]
```

**Diagram sources**
- [light_popup.yaml:43-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L369)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)

**Section sources**
- [light_popup.yaml:43-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L369)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)

### Brightness Arc Implementation
- The arc has min/max values aligned with the light’s brightness range and updates the percentage label in real time.
- On value change, a debounce script delays the actual service call until the user stops dragging, preventing spamming Home Assistant.
- The brightness attribute from Home Assistant is pushed back to the UI via sensors, ensuring the arc reflects the true device state even if changes originate elsewhere.

```mermaid
sequenceDiagram
participant UI as "Arc Widget"
participant Script as "Debounce Script"
participant HA as "Home Assistant"
participant Sensor as "Brightness Sensor"
UI->>UI : on_value -> update % label
UI->>Script : Execute debounce
Script->>HA : light.turn_on(entity=current_light_entity, brightness=arc_value)
HA-->>Sensor : Publish brightness attribute
Sensor-->>UI : sync_light_popup_brightness() updates arc and %
```

**Diagram sources**
- [light_popup.yaml:153-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L181)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)

**Section sources**
- [light_popup.yaml:153-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L181)
- [tab5-scripts.yaml:370-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L370-L382)
- [tab5-sensors-domotique.yaml:158-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L158-L189)

### Color Management and Presets
- Named white presets (warmwhite, navajowhite, white) set color temperature using color_name.
- Twelve color preset buttons use a reusable template to send color_name to the current light.
- These actions call light.turn_on with color_name, allowing direct color selection without complex HSV/RGB conversions.

```mermaid
classDiagram
class LightPopup {
+Select Light
+Toggle Power
+Adjust Brightness
+Apply Color Preset
}
class ColorPresetButton {
+color_name
+on_short_click()
}
LightPopup --> ColorPresetButton : "includes 12 instances"
```

**Diagram sources**
- [light_popup.yaml:285-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:285-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L285-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Group Handling and Individual Control
- The popup supports turning off all three lights at once via a dedicated button that targets multiple entities.
- Individual control is achieved by setting current_light_entity before sending commands, ensuring all subsequent actions apply to the selected light only.
- Group membership is implicit through the list of entities referenced in the “turn off all” action; there is no explicit Home Assistant group entity used here.

```mermaid
flowchart TD
OpenPopup["Open Popup"] --> SetEntity["Set current_light_entity"]
SetEntity --> Control{"Action Type?"}
Control --> |Individual| TargetOne["Target current_light_entity"]
Control --> |Group| TargetAll["Target all three lights"]
TargetOne --> SendCmd["Send light service"]
TargetAll --> SendCmd
SendCmd --> Sync["Sync state back to UI"]
```

**Diagram sources**
- [light_popup.yaml:122-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L140)
- [light_popup.yaml:103-121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L121)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

**Section sources**
- [light_popup.yaml:103-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L140)
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)

### State Synchronization Between Home Assistant and Device
- ESPHome sensors subscribe to each light’s state and brightness attribute.
- When the popup is open for a specific light, brightness updates refresh the arc and percentage label.
- Power state changes update icons and labels consistently across cards and the popup.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Sensor as "ESPHome Sensor"
participant UI as "Popup UI"
HA-->>Sensor : State/Brightness update
Sensor->>UI : Update icons, arc, and % label
Note over UI : Live sync ensures accurate display
```

**Diagram sources**
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:103-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L181)

**Section sources**
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [light_popup.yaml:103-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L181)

### Scene Creation, Automation Triggers, and Presence Detection
- Scenes can be created in Home Assistant to set brightness and color for one or more lights; these scenes can be triggered by automations.
- Automations can react to light states (e.g., turn on backlight when presence detected) and integrate with presence detection systems like device trackers or binary sensors.
- Example automation demonstrates toggling the Tab5 display backlight based on presence events.

```mermaid
sequenceDiagram
participant Presence as "Presence Sensor"
participant HA as "Home Assistant"
participant Light as "Backlight Light"
Presence-->>HA : State change (home/not_home)
HA->>Light : Turn on/off backlight
Note over HA,Light : Presence-driven lighting behavior
```

**Diagram sources**
- [automations_examples.yaml.example:420-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L420-L461)

**Section sources**
- [automations_examples.yaml.example:420-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L420-L461)

## Dependency Analysis
- The light popup depends on ESPHome scripts to initialize UI state and on sensors for live updates.
- ESPHome scripts depend on globals to know which light is currently selected.
- Sensors depend on Home Assistant entities for state and brightness attributes.
- Automations depend on presence sensors and light entities to drive device behavior.

```mermaid
graph LR
Globals["current_light_entity"] --> Scripts["tab5-scripts.yaml"]
Scripts --> UI["light_popup.yaml"]
UI --> HA["Home Assistant Services"]
HA --> Sensors["tab5-sensors-domotique.yaml"]
Sensors --> UI
Automations["automations_examples.yaml.example"] --> HA
```

**Diagram sources**
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [light_popup.yaml:103-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L181)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [automations_examples.yaml.example:420-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L420-L461)

**Section sources**
- [tab5-globals.yaml:76-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L76-L78)
- [tab5-scripts.yaml:631-656](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L656)
- [light_popup.yaml:103-181](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L103-L181)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [automations_examples.yaml.example:420-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L420-L461)

## Performance Considerations
- Debounce brightness changes to avoid flooding Home Assistant during continuous adjustments.
- Use push-only updates from Home Assistant to keep the UI responsive without polling.
- Keep sensor subscriptions minimal and targeted to the currently selected light to reduce unnecessary updates.
- Optimize automation triggers to avoid heavy processing on frequent events.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Light group membership issues: Ensure the “turn off all” button references the correct entities and that current_light_entity is set properly when opening the popup. Verify that each light’s state and brightness sensors are bound to the correct Home Assistant entity IDs.
- Color calibration: If color names do not produce expected results, verify the light platform supports the specified color_name values and consider mapping to device-specific RGB or HSV values if necessary.
- Update frequency: If the UI feels laggy, check that brightness updates are debounced and that sensors are only active for the selected light. Confirm that automations are not triggering excessive service calls.
- Health monitoring: Use health packages to detect disconnections or unexpected reboots that could interrupt light state synchronization.

**Section sources**
- [light_popup.yaml:122-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L122-L140)
- [tab5-sensors-domotique.yaml:128-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L128-L189)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)

## Conclusion
The light management integration provides a cohesive, user-friendly interface for controlling multiple lights with precise brightness and color adjustments. Through a combination of ESPHome scripts, sensors, and Home Assistant services, it ensures smooth, synchronized operation with robust debouncing and real-time state feedback. Automations enable presence-based behaviors and scene integrations, while health monitoring helps maintain reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Examples of automations integrating light states and presence detection are available in the example automation file.
- Health monitoring automations help detect connectivity issues and unexpected reboots that may affect light synchronization.

**Section sources**
- [automations_examples.yaml.example:420-461](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L420-L461)
- [tab5_health.yaml:43-176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_health.yaml#L43-L176)