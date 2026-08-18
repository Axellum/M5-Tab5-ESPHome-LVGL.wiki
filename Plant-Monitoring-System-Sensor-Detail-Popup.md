# Sensor Detail Popup

<cite>
**Referenced Files in This Document**
- [pots_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-sensors-domotique.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml)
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
This document explains the sensor detail popup that appears when long-pressing a moisture sensor card on the dashboard. It covers the modal architecture built from reusable components, the five fixed glass cards per sensor, data binding from BLE/Home Assistant entities to UI widgets, interactive behaviors (close, refresh), navigation across multiple sensors, error handling for disconnected sensors, performance optimizations for smooth scrolling, and accessibility and responsive design considerations.

## Project Structure
The popup is composed of:
- A full-screen modal container with a scrim overlay and a header bar
- Five fixed glass cards, one per sensor, each showing key metrics
- C++ logic that binds live sensor values to labels and status indicators

```mermaid
graph TB
A["pots_popup.yaml<br/>Modal shell"] --> B["modal_scrim.yaml<br/>Tap-to-close overlay"]
A --> C["modal_header.yaml<br/>Icon + title + close button"]
A --> D["pot_detail_card.yaml x5<br/>Fixed glass cards"]
D --> E["LVGL labels:<br/>moisture, status, EC, lux, temp, battery"]
F["tab5-sensors-domotique.yaml<br/>Sensor entities & on_value"] --> G["tab5_custom.cpp<br/>update_pots_popup_moisture_ui / update_pot_metric_ui"]
G --> E
```

**Diagram sources**
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:24-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L57)
- [pot_detail_card.yaml:10-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L81)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

**Section sources**
- [pots_popup.yaml:1-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L1-L46)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)

## Core Components
- Modal shell: Full-screen container with hidden state by default; includes a scrim and header; hosts five pot detail cards at fixed positions.
- Scrim: Full-screen button with configurable opacity; closes the popup on tap via a lambda callback.
- Header: Reusable header bar with icon, title label, and a close button wired to the same close lambda.
- Pot detail card: Template included five times with variables for index, position, name, and plant icon; contains labels for moisture percentage, watering status, fertility (EC µS/cm), light (lux), temperature (°C), and battery (%).

Key responsibilities:
- pots_popup.yaml composes the modal and instantiates the five cards.
- modal_scrim.yaml provides consistent tap-to-dismiss behavior.
- modal_header.yaml standardizes header chrome and close action.
- pot_detail_card.yaml defines the visual layout and widget IDs bound by C++.
- tab5_custom.cpp updates UI elements based on sensor values and handles states like offline/disconnected.

**Section sources**
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:24-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L57)
- [pot_detail_card.yaml:10-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L81)

## Architecture Overview
The popup follows a clear separation between declarative UI (YAML) and imperative updates (C++):
- YAML declares structure, styles, and event handlers (e.g., close button tap).
- C++ functions receive sensor values and push them into LVGL labels and colors.
- Data flows from Home Assistant/BLE entities through ESPHome triggers into C++ helpers that update the UI.

```mermaid
sequenceDiagram
participant User as "User"
participant Dashboard as "Dashboard Card"
participant Popup as "pots_popup.yaml"
participant Scrim as "modal_scrim.yaml"
participant Header as "modal_header.yaml"
participant Cards as "pot_detail_card.yaml x5"
participant Sensors as "tab5-sensors-domotique.yaml"
participant Logic as "tab5_custom.cpp"
User->>Dashboard : Long press moisture card
Dashboard->>Popup : Show modal (set visible, opaque)
Popup->>Scrim : Include scrim with close_lambda
Popup->>Header : Include header with close_btn_id and close_lambda
Note over Popup,Header : Header and Scrim share the same close action
loop Sensor updates
Sensors-->>Logic : on_value callbacks with values
Logic->>Cards : update_pots_popup_moisture_ui(values[])
Logic->>Cards : update_pot_metric_ui(label, value, metric)
end
User->>Scrim : Tap scrim
Scrim->>Popup : close_lambda -> animate_popup_close()
User->>Header : Tap close button
Header->>Popup : close_lambda -> animate_popup_close()
```

**Diagram sources**
- [pots_popup.yaml:26-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L45)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)

## Detailed Component Analysis

### Modal Shell and Navigation
- The modal container is centered, full-width/height, initially hidden, and styled as an invisible layer until opened.
- It includes:
  - A scrim overlay with configurable opacity and a tap handler that calls a close lambda.
  - A header bar with icon, title, and a close button wired to the same close lambda.
  - Five pot detail cards positioned horizontally at fixed X offsets, each representing a specific sensor (Pot 1..Pot 5).

Interactions:
- Opening: Triggered by a long press on the dashboard’s moisture card zone.
- Closing: Either tapping the scrim or pressing the header close button invokes the same animation helper to hide both card and scrim instantly for responsiveness.

**Section sources**
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)

### Glass Cards Layout and Metrics
Each of the five cards displays:
- Plant name and icon (colored by moisture level)
- Moisture percentage (large label)
- Watering status indicator (OK / Soon dry / Water now / Offline)
- Fertility measurement in EC µS/cm
- Light level in lux
- Temperature in °C with gradient coloring
- Battery percentage with color coding

Layout details:
- Fixed width and height, aligned top-left within the modal body area.
- Each metric section uses a transparent container with an icon, label, and value label.

**Section sources**
- [pot_detail_card.yaml:10-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L81)

### Data Binding and Update Flow
- Sensor entities are defined in the sensors configuration file and trigger on_value callbacks.
- C++ functions centralize all LVGL updates:
  - update_pots_popup_moisture_ui: Updates icon color, moisture percentage text, and status text/color based on thresholds.
  - update_pot_metric_ui: Formats and colors EC, lux, temperature, and battery values; handles NaN/disconnected states.
- These functions are called from on_value lambdas in the sensors configuration, ensuring continuous synchronization without manual refresh.

```mermaid
flowchart TD
Start(["Sensor value arrives"]) --> CheckNull{"Label pointer valid?"}
CheckNull --> |No| End(["Skip update"])
CheckNull --> |Yes| Metric{"Metric type"}
Metric --> |Moisture| MoistureUpdate["Set icon color, % text, status text/color"]
Metric --> |EC/Lux| FormatText["Format value string"]
Metric --> |Temperature| TempColor["Apply temperature gradient color"]
Metric --> |Battery| BatColor["Apply battery color scale"]
MoistureUpdate --> ApplyUI["lv_label_set_text + lv_obj_set_style_text_color"]
FormatText --> ApplyUI
TempColor --> ApplyUI
BatColor --> ApplyUI
ApplyUI --> End
```

**Diagram sources**
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)

**Section sources**
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)

### Interactive Elements
- Close button: Located in the header; invokes a lambda that calls the popup close helper.
- Scrim tap: Full-screen overlay also invokes the same close lambda.
- Refresh mechanism: No explicit refresh button; values are pushed continuously via on_value callbacks, keeping the UI up-to-date automatically.
- Navigation between sensors: The five cards are fixed to specific sensors (Pot 1..Pot 5); there is no horizontal paging within the popup.

**Section sources**
- [pots_popup.yaml:26-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L45)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)

### Error Handling for Disconnected Sensors
- When a sensor value is NaN (disconnected or invalid), the UI shows placeholder text and dims the label color to indicate inactive state.
- For moisture specifically, the status label indicates “Offline” when the value is missing.

Behavior highlights:
- Consistent fallbacks prevent crashes and provide clear user feedback.
- Colors and text are set atomically to avoid partial updates.

**Section sources**
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

### Performance Optimizations
- Instant open/close: The popup opens and closes immediately without fade animations to maximize responsiveness.
- Minimal reflows: Labels are updated in place; no heavy layout changes during updates.
- Centralized updates: All LVGL modifications go through dedicated C++ helpers, reducing redundant operations and ensuring consistent styling.
- Efficient formatting: Uses small stack buffers for string formatting to minimize heap usage.

**Section sources**
- [tab5_custom.cpp:2152-2177](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2152-L2177)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

### Accessibility and Responsive Design
- Accessibility:
  - Clear status text (OK / Soon dry / Water now / Offline) aids screen readers and users relying on textual cues.
  - Color-coded statuses complement text but do not replace it, supporting color-blind users.
- Responsive design:
  - The modal is full-screen and centers content; cards are fixed-width and arranged horizontally.
  - On different orientations, ensure the modal body Y offset respects header height so content does not overlap the header.
  - Keep scrollable disabled for the modal to avoid accidental scrolling; rely on fixed layout for predictability.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The popup depends on:
- UI composition files (popup shell, header, scrim, cards)
- C++ logic for updates and animations
- Sensor entity definitions that trigger updates

```mermaid
graph LR
P["pots_popup.yaml"] --> H["modal_header.yaml"]
P --> S["modal_scrim.yaml"]
P --> C["pot_detail_card.yaml x5"]
E["tab5-sensors-domotique.yaml"] --> L["tab5_custom.cpp"]
L --> C
H --> L
S --> L
```

**Diagram sources**
- [pots_popup.yaml:26-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L45)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [pot_detail_card.yaml:10-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L81)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

**Section sources**
- [pots_popup.yaml:17-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L17-L45)
- [tab5-sensors-domotique.yaml:156-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-sensors-domotique.yaml#L156-L200)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

## Performance Considerations
- Avoid unnecessary animations on open/close to keep interactions snappy.
- Batch updates where possible; currently, each sensor triggers independent updates, which is acceptable given the lightweight nature of label changes.
- Use stack-allocated buffers for formatting to reduce memory pressure.
- Ensure that on_value handlers guard against null pointers before updating UI to prevent runtime errors during boot or teardown.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Popup does not close:
  - Verify the close lambda is correctly passed to both header and scrim.
  - Confirm the animation helper is invoked and sets the hidden flags on both card and scrim.
- Values not updating:
  - Check that on_value lambdas call the correct update functions.
  - Ensure label pointers are non-null before updates; add guards if necessary.
- Incorrect status or colors:
  - Validate threshold logic in the moisture update function.
  - Confirm metric formatting and color selection paths are executed for each metric type.

**Section sources**
- [pots_popup.yaml:26-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pots_popup.yaml#L26-L45)
- [modal_header.yaml:45-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L45-L57)
- [modal_scrim.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L16)
- [tab5_custom.cpp:1805-1866](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1805-L1866)

## Conclusion
The sensor detail popup provides a consistent, performant, and accessible way to inspect detailed metrics for each moisture sensor. Its modular architecture—using reusable modal components and centralized C++ update logic—ensures maintainability and clarity. Continuous data binding keeps the UI current, while robust error handling and thoughtful UX patterns deliver a reliable experience across devices and orientations.

[No sources needed since this section summarizes without analyzing specific files]