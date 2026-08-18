# Hourly Forecast Component

<cite>
**Referenced Files in This Document**
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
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
This document explains the hourly forecast component that displays 15 time slots across three swipeable pages (5 slots per page). It covers the card-based layout, temperature visualization with color coding, responsive design, data structure for hourly forecasts, swipe navigation and pagination bar behavior, performance optimizations when rendering multiple cards, configuration options, styling customization, and integration with Home Assistant weather entities.

## Project Structure
The hourly forecast is composed of:
- A container layer that holds five identical cards arranged horizontally.
- A reusable card template parameterized by position and index.
- C++ logic that parses bulk payloads from Home Assistant, updates internal data structures, and refreshes LVGL widgets.
- Global state for current forecast page and UI animations.
- Styles defining glassmorphism visuals and fonts.

```mermaid
graph TB
HA["Home Assistant<br/>weather entity"] --> |Bulk payload| ESP["ESPHome<br/>tab5_custom.cpp"]
ESP --> |Updates| Data["HourForecastData[15]"]
Data --> |Refresh| UI["LVGL Layer<br/>forecast_hourly.yaml"]
UI --> Cards["5x Card Template<br/>forecast_hour_card.yaml"]
Cards --> Labels["Time / Temp / Precip / Icons"]
Style["tab5-styles.yaml<br/>fonts & glass styles"] --> UI
Globals["tab5-globals.yaml<br/>forecast_page_index"] --> UI
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Core Components
- Hourly container: a hidden-by-default layer that becomes visible on the hourly pages (page indices 0–1), hosting five cards.
- Hourly card template: defines the visual structure (time tab, temp + precipitation tab, icon layers) and uses variables to place each card at a specific x position and bind labels to unique IDs.
- Data model: an array of 15 hourly entries containing time text, condition, temperature, and precipitation amount.
- Refresh function: maps the current page to the correct 5-slot window and updates labels, colors, and icons.
- Swipe handler: computes new page index, switches between hourly and daily layers, animates transitions, and updates pagination bars.
- Styles: glassmorphism backgrounds, borders, shadows, and fonts used by cards and tabs.

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)

## Architecture Overview
The hourly forecast integrates Home Assistant weather data into LVGL via ESPHome. The flow:
1. Home Assistant builds a bulk payload of up to 15 hourly records and pushes it to ESPHome.
2. ESPHome parses the payload into HourForecastData[15].
3. On user swipe or initial load, refresh_hourly_forecast() selects the appropriate 5-slot window based on forecast_page_index and updates LVGL widgets.
4. Temperature values are colored using a dedicated mapping; precipitation is shown with a distinct style.
5. Swipe navigation toggles between hourly and daily layers with horizontal swipe animation and updates pagination indicators.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome<br/>tab5_custom.cpp"
participant LV as "LVGL<br/>forecast_hourly.yaml"
participant UI as "Cards<br/>forecast_hour_card.yaml"
HA->>ESP : "Push bulk payload (15 hourly slots)"
ESP->>ESP : "parse_and_update_heures_bulk()"
ESP->>ESP : "Store in HourForecastData[15]"
Note over ESP : "Page selection uses forecast_page_index"
ESP->>LV : "refresh_hourly_forecast(page_index)"
LV->>UI : "Update labels/icons per slot"
UI-->>LV : "Rendered cards with temps & icons"
```

**Diagram sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

## Detailed Component Analysis

### Card-Based Layout System
- The hourly layer contains five cards positioned at fixed x offsets to fill the width. Each card is instantiated from a single template with variables for x position and index suffix.
- Each card includes:
  - Title tab showing the hour.
  - Bottom tab showing precipitation indicator and temperature.
  - Icon layers for weather conditions.
- The visual order left-to-right corresponds to decreasing data indices within the current page window, ensuring the rightmost card shows the latest hour.

```mermaid
flowchart TD
Start(["Build hourly layer"]) --> PlaceCard0["Place card at x=25, idx=4"]
PlaceCard0 --> PlaceCard1["Place card at x=275, idx=3"]
PlaceCard1 --> PlaceCard2["Place card at x=525, idx=2"]
PlaceCard2 --> PlaceCard3["Place card at x=775, idx=1"]
PlaceCard3 --> PlaceCard4["Place card at x=1025, idx=0"]
PlaceCard4 --> End(["Layer ready"])
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

### Temperature Visualization with Color Coding
- Temperature is rendered with dynamic color derived from the value. The refresh function computes a color code and applies it to the temperature label while keeping primary text color consistent.
- Precipitation is displayed with a dedicated color when present; otherwise, a neutral placeholder is shown.

```mermaid
flowchart TD
TStart(["Read temp"]) --> ComputeColor["Compute color from temp"]
ComputeColor --> ApplyText["Apply formatted temp with color markup"]
ApplyText --> SetPrimary["Set primary text color for readability"]
SetPrimary --> TEnd(["Label updated"])
```

**Diagram sources**
- [tab5_custom.cpp:549-553](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L549-L553)

**Section sources**
- [tab5_custom.cpp:549-563](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L549-L563)

### Responsive Design and Styling
- Cards use glassmorphism styles with semi-transparent gradients, subtle borders, and rounded corners to create depth and clarity.
- Fonts are defined centrally and reused across components to ensure consistent typography.
- The layout positions cards to fit the screen width, with spacing tuned for readability.

```mermaid
graph LR
S["Style tokens<br/>glass, borders, radius"] --> Card["Meteo card style"]
F["Fonts<br/>Roboto, MDI, Meteo"] --> Label["Labels & icons"]
Card --> UI["Hourly cards"]
Label --> UI
```

**Diagram sources**
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)

**Section sources**
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)

### Data Structure for Hourly Forecasts
- The system maintains an array of 15 hourly entries. Each entry includes:
  - Time text (e.g., “14:00”)
  - Weather condition string
  - Temperature (float)
  - Precipitation amount (float)
- These fields are populated from Home Assistant payloads and consumed by the refresh function to update the UI.

```mermaid
erDiagram
HOURLY_FORECAST {
string heure_texte
string condition
float temp
float pluvio
}
```

**Diagram sources**
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)

**Section sources**
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)

### Swipe Navigation Between Forecast Windows
- Swipe gestures in the forecast area compute a new page index based on direction and current page. Pages 0–1 show hourly forecasts; pages 2–4 show daily forecasts.
- When crossing between hourly and daily layers, the system refreshes both layers before animating a horizontal swipe transition. Within the same layer, it instantly refreshes the relevant view.
- Pagination bars are updated to highlight the current page.

```mermaid
sequenceDiagram
participant User as "User"
participant SW as "handle_swipe_gesture"
participant Page as "forecast_page_index"
participant Lyr as "Layers"
participant Ref as "refresh_*"
participant PB as "Pagination bars"
User->>SW : "Swipe LEFT/RIGHT"
SW->>Page : "Compute new page (wrap rules)"
alt Cross layer (hourly <-> daily)
SW->>Ref : "Refresh target layer"
SW->>Lyr : "Animate swipe horizontal"
else Same layer
SW->>Ref : "Instant refresh"
end
SW->>PB : "Highlight active page"
```

**Diagram sources**
- [tab5_custom.cpp:1158-1180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1158-L1180)
- [tab5_custom.cpp:1211-1235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1211-L1235)

**Section sources**
- [tab5_custom.cpp:1158-1180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1158-L1180)
- [tab5_custom.cpp:1211-1235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1211-L1235)

### Pagination Bar Showing Current Position
- After updating the page, the system sets the active pagination bar to a wider, fully opaque style and dims inactive bars. This provides clear feedback about the current forecast window.

**Section sources**
- [tab5_custom.cpp:1164-1172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1164-L1172)

### Performance Optimizations for Rendering Multiple Cards
- Bulk parsing: Home Assistant sends compact payloads for all 15 hourly slots, reducing network overhead and enabling efficient in-place parsing.
- Conditional icon roll animation: An icon roll-in animation only triggers when the weather condition actually changes, avoiding unnecessary repaints.
- Lightweight animations: Animation durations and offsets are tuned to minimize redraw cost and perceived latency.
- Immediate refresh within same layer: Avoids cross-layer animations when not needed, reducing processing.

```mermaid
flowchart TD
PStart(["Receive bulk payload"]) --> Parse["Parse into arrays"]
Parse --> Update{"Condition changed?"}
Update --> |Yes| Roll["Animate icon roll-in"]
Update --> |No| Skip["Skip animation"]
Roll --> Render["Render labels & icons"]
Skip --> Render
Render --> PEnd(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:565-568](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L568)

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:565-568](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L568)

### Configuration Options and Integration with Home Assistant Weather Entities
- Payload format: Home Assistant constructs a delimited string of hourly records and pushes it to ESPHome. Each record includes index, time text, condition, temperature, and precipitation.
- Automation example demonstrates chunking the 15-hour forecast into three batches of five, sending them sequentially to avoid oversized payloads.
- Entity reference: The automation targets a weather entity (placeholder name) and extracts forecast fields to build the payload.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant Auto as "Automation"
participant ESP as "ESPHome Service"
HA->>Auto : "Trigger (scheduled/state change)"
Auto->>HA : "Query weather forecast"
Auto->>ESP : "Push payload (chunked 5 slots)"
ESP-->>Auto : "Acknowledge"
```

**Diagram sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)

## Dependency Analysis
Key dependencies and relationships:
- forecast_hourly.yaml depends on forecast_hour_card.yaml for card templates.
- tab5_custom.cpp depends on tab5_custom.h for data structures and UI helpers.
- tab5-globals.yaml provides shared state such as forecast_page_index.
- tab5-styles.yaml supplies fonts and glassmorphism styles used by cards and tabs.
- automations_examples.yaml.example drives data ingestion from Home Assistant weather entities.

```mermaid
graph TB
H["forecast_hourly.yaml"] --> C["forecast_hour_card.yaml"]
C --> L["LVGL Labels & Icons"]
L --> R["tab5_custom.cpp<br/>refresh_hourly_forecast()"]
R --> D["tab5_custom.h<br/>HourForecastData"]
G["tab5-globals.yaml<br/>forecast_page_index"] --> R
S["tab5-styles.yaml<br/>fonts & styles"] --> C
A["automations_examples.yaml.example"] --> R
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-styles.yaml:302-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L436)
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)

## Performance Considerations
- Use bulk payloads to minimize network calls and parsing overhead.
- Avoid redundant animations by checking for actual condition changes before triggering icon roll effects.
- Keep animations short and lightweight to reduce repaint costs on constrained hardware.
- Prefer immediate refresh within the same layer to avoid expensive cross-layer transitions when possible.

## Troubleshooting Guide
Common issues and resolutions:
- No hourly data displayed: Verify that Home Assistant is pushing a valid bulk payload and that the service call succeeds. Check the payload format and entity references.
- Incorrect time alignment: Ensure the page index mapping aligns with the intended 5-slot window; the rightmost card should correspond to the latest hour in the current page.
- Stale icons or missing animations: Confirm that condition strings match expected values and that icon roll suppression is not inadvertently enabled during layer transitions.
- Pagination mismatch: Validate that the active pagination bar updates after swipe and that page wrapping rules behave as expected (hourly vs daily boundaries).

**Section sources**
- [automations_examples.yaml.example:260-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L288)
- [tab5_custom.cpp:1158-1180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1158-L1180)
- [tab5_custom.cpp:1211-1235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1211-L1235)

## Conclusion
The hourly forecast component delivers a responsive, visually rich display of 15 time slots through a card-based layout, dynamic temperature coloring, and smooth swipe navigation. Its architecture leverages bulk data ingestion, efficient parsing, and targeted UI updates to maintain performance on embedded hardware. With clear configuration points and robust integration with Home Assistant weather entities, it provides a reliable and customizable forecasting experience.