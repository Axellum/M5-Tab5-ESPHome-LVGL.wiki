# Light Popup Interface

<cite>
**Referenced Files in This Document**
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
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
This document explains the light popup interface component: a near-fullscreen modal that presents three glass cards for controlling lights on a 1280×720 display. It covers the modal header, the three-card layout (Ampoule, Luminosité, Couleurs), lifecycle and animation behavior, integration with the shared modal shell, responsive positioning, touch interactions, state synchronization with Home Assistant, and how it is opened from the main dashboard via long-press gestures.

## Project Structure
The light popup is composed of reusable UI components and scripts:
- The popup container defines a scrim, a centered modal card, and a shared header.
- Three glass cards are laid out horizontally inside the modal body.
- A color preset button template is reused to build a grid of color swatches.
- Opening/closing and state sync are coordinated by ESPHome scripts and C++ helpers.

```mermaid
graph TB
subgraph "Popup Container"
S["modal_scrim.yaml"]
H["modal_header.yaml"]
M["light_popup.yaml"]
end
subgraph "Cards"
C1["Ampoule Card"]
C2["Luminosity Card"]
C3["Colors Card"]
end
subgraph "Reusables"
P["light_color_preset_btn.yaml"]
end
subgraph "Control Flow"
F["forecast_daily.yaml"]
T["tab5-scripts.yaml"]
Cpp["tab5_custom.cpp"]
end
F --> T
T --> Cpp
M --> S
M --> H
M --> C1
M --> C2
M --> C3
C3 --> P
```

**Diagram sources**
- [light_popup.yaml:20-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L42)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)

**Section sources**
- [light_popup.yaml:1-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L19)
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)

## Core Components
- Modal shell:
  - Scrim: full-screen overlay with configurable opacity; tapping closes the popup.
  - Header: compact title bar with icon, dynamic title label, and close button; body starts below the header with reserved spacing.
  - Modal card: centered near-fullscreen container sized by tokens.
- Cards:
  - Ampoule: selects one of three lights, toggles power, and offers “turn all off”.
  - Luminosity: adjustable arc gauge with live percentage and four shortcut levels.
  - Colors: named white presets plus a 4×3 grid of color swatches using a reusable button template.
- Reusable elements:
  - Color preset button template renders a circular swatch and applies the selected color name to the current light entity.

Key behaviors:
- All actions target the currently selected light entity rather than hard-coded IDs, enabling reuse across multiple lights.
- Live brightness updates refresh both the arc and the percentage label; debouncing ensures a single Home Assistant call per gesture.

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [light_popup.yaml:20-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L42)
- [light_popup.yaml:43-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L140)
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

## Architecture Overview
The light popup integrates tightly with the shared modal shell and the dashboard’s gesture system:
- Dashboard triggers open via long-press on forecast day cards or internal selectors.
- A script sets the active light entity, reads HA state, and synchronizes UI elements before showing the popup.
- C++ animation helpers provide consistent open/close transitions.
- Closing can be triggered by the header close button or by tapping the scrim.

```mermaid
sequenceDiagram
participant U as "User"
participant D as "Dashboard (forecast_daily)"
participant S as "Script (tab5_light_popup_show)"
participant UI as "Popup UI (light_popup)"
participant A as "Animation (C++)"
participant HA as "Home Assistant"
U->>D : Long-press light tile
D->>S : Execute script with light_idx
S->>UI : Set current_light_entity<br/>Sync title, selection, power icon, arc
S->>A : animate_popup_open(card, scrim)
A-->>UI : Show scrim + card
U->>UI : Adjust brightness / choose color
UI->>HA : light.turn_on / light.toggle (debounced)
U->>UI : Tap scrim or Close
UI->>A : animate_popup_close(card, scrim)
A-->>UI : Hide scrim + card
```

**Diagram sources**
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:20-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L42)
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)

**Section sources**
- [architecture.md:123-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L123-L163)
- [0009-modal-shell-header.md:1-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L32)

## Detailed Component Analysis

### Modal Shell and Header
- Scrim:
  - Full-screen button with configurable opacity; short click executes a provided close lambda.
  - Supports stacking scenarios with lower opacity when nested.
- Header:
  - Compact 52 px title bar with icon, title label, and close button aligned vertically by LVGL.
  - Body starts at a token-defined y-offset to ensure consistent spacing.
  - Close button executes a provided close lambda.

```mermaid
flowchart TD
Start(["Header Render"]) --> Icon["Render icon"]
Icon --> Title["Render title label"]
Title --> CloseBtn["Render close button"]
CloseBtn --> Click{"Short click?"}
Click --> |Yes| ExecClose["Execute close_lambda"]
Click --> |No| End(["Idle"])
```

**Diagram sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

**Section sources**
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [0009-modal-shell-header.md:13-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L13-L20)

### Ampoule Card (Left)
- Light selector: three buttons for Chambre, Salon, LEDs; selecting one calls the show script with the corresponding index.
- Power toggle: toggles the currently selected light entity.
- “Turn all off”: turns off all three lights simultaneously.

Behavioral notes:
- Selection highlight and icon colors are synchronized by the show script and HA sensors.
- All actions target the dynamic current light entity to keep the popup reusable.

**Section sources**
- [light_popup.yaml:43-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L140)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)

### Luminosity Card (Center)
- Arc gauge:
  - Range 0–255; indicator and knob styled consistently.
  - Live value updates the percentage label and triggers debounced brightness control.
- Percentage label:
  - Displays the current brightness as a percentage.
- Shortcuts:
  - Four buttons set quick brightness levels and update the arc and label immediately.

Debouncing:
- Brightness changes are debounced so only one Home Assistant call is sent after the user stops interacting.

**Section sources**
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)

### Colors Card (Right)
- Named whites: warmwhite, navajowhite, white mapped to color_name.
- Color grid:
  - 12 circular swatches built from a reusable template.
  - Each swatch applies its color_name to the current light entity.

Template usage:
- The color preset button template encapsulates size, border, pressed state, and service call, ensuring consistent look and behavior across all swatches.

**Section sources**
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Lifecycle and Animation
- Open:
  - Script sets the active light entity and synchronizes UI state.
  - Animation helper fades in scrim and card with an ease-out curve.
- Close:
  - Either header close button or scrim tap triggers fade-out and hides elements.

Timing characteristics:
- Open duration uses a tuned constant for responsiveness.
- Close duration is shorter to make dismissal feel snappy.

```mermaid
stateDiagram-v2
[*] --> Hidden
Hidden --> Visible : "animate_popup_open"
Visible --> Hidden : "animate_popup_close"
```

**Diagram sources**
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)

**Section sources**
- [tab5_scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)

### Integration with Main Dashboard
- Entry points:
  - Long-press on forecast day cards triggers the light popup for specific lights.
  - Internal selectors within the popup also call the same script to switch context.
- State synchronization:
  - On open, the script reads HA states (on/off, brightness) and updates the popup’s labels, icons, and arc accordingly.

```mermaid
sequenceDiagram
participant G as "Forecast Day Card"
participant S as "Show Script"
participant P as "Popup UI"
G->>S : long_press -> execute tab5_light_popup_show(light_idx)
S->>P : Sync title, selection, power icon, arc
P-->>G : Popup visible
```

**Diagram sources**
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)

**Section sources**
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)

## Dependency Analysis
- UI composition:
  - light_popup.yaml includes modal_scrim.yaml and modal_header.yaml, and composes three card containers.
  - Colors card includes light_color_preset_btn.yaml twelve times.
- Control flow:
  - forecast_daily.yaml invokes the show script on long-press.
  - The show script prepares state and calls into C++ for animations.
  - C++ provides open/close animation helpers used by popups.

```mermaid
graph LR
FD["forecast_daily.yaml"] --> TS["tab5-scripts.yaml"]
TS --> TC["tab5_custom.cpp"]
LP["light_popup.yaml"] --> MH["modal_header.yaml"]
LP --> MS["modal_scrim.yaml"]
LP --> CPB["light_color_preset_btn.yaml"]
```

**Diagram sources**
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)
- [light_popup.yaml:20-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L42)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:20-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L20-L42)
- [light_popup.yaml:273-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L273-L369)
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [tab5_custom.cpp:1939-2002](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1939-L2002)

## Performance Considerations
- Debounced brightness updates reduce unnecessary Home Assistant calls during continuous adjustments.
- Shared modal chrome avoids duplicate style allocations and keeps rendering efficient.
- Using a single scrim and header template minimizes object creation and simplifies layout calculations.
- Live updates are limited to necessary widgets (arc and label), avoiding full redraws.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Popup does not open:
  - Verify long-press handlers on forecast cards are present and call the show script with a valid light index.
  - Ensure the show script receives a valid index and that the current light entity is set before UI sync.
- Incorrect light controlled:
  - Confirm the current light entity is updated by the show script before any action is executed.
- Brightness not updating:
  - Check that the arc value change triggers the debounce script and that the percentage label is updated.
- Header close not working:
  - Ensure the close lambda is correctly passed to the header include and that the animation helper is available.

**Section sources**
- [forecast_daily.yaml:170-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L170-L262)
- [tab5-scripts.yaml:631-655](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L631-L655)
- [light_popup.yaml:141-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L141-L272)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)

## Conclusion
The light popup delivers a cohesive, near-fullscreen control surface for lights using a consistent modal shell and three focused glass cards. Its design emphasizes reusability (shared header/scrim, templated color swatches), responsiveness (debounced controls, optimized animations), and tight integration with the dashboard through long-press gestures and centralized state synchronization. The architecture keeps configuration modular while ensuring a uniform user experience across different lights and contexts.