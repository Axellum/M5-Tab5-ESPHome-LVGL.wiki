# Weather Data Processing and Rendering

<cite>
**Referenced Files in This Document**
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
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
This document explains the weather data processing pipeline for hourly and daily forecasts on the Tab5 device. It covers how bulk payloads are parsed, how large forecast datasets are managed within tight memory constraints, how multiple weather cards are rendered efficiently, how temperature and humidity colors are mapped, how weather alerts are processed, and how responsive scaling is achieved across different screen contexts. It also documents error handling for malformed or oversized payloads, caching mechanisms that reduce redundant work, and performance monitoring techniques used to keep interactions smooth.

## Project Structure
The weather UI is defined declaratively with LVGL YAML components, while all logic (parsing, color mapping, animations, state management) lives in a single C++ module. The key files are:
- Forecast UI templates: hourly container, daily container, reusable hour card, and day tabs for title and temperature.
- Central logic: parsing, rendering, animation, and state coordination.

```mermaid
graph TB
subgraph "UI Templates"
H["forecast_hourly.yaml"]
D["forecast_daily.yaml"]
HC["forecast_hour_card.yaml"]
DT["forecast_day_title_tab.yaml"]
TT["forecast_day_temp_tab.yaml"]
end
subgraph "Core Logic"
Cpp["tab5_custom.cpp"]
Hdr["tab5_custom.h"]
end
H --> HC
D --> DT
D --> TT
H --> Cpp
D --> Cpp
Cpp --> Hdr
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)

## Core Components
- Data models for forecasts:
  - DayForecastData: stores day name, condition, min/max temperatures, flags (rest day, Sunday, past), and opening hours string.
  - HourForecastData: stores time label, condition, temperature, and precipitation amount.
- Global arrays hold up to 15 days and 15 hours of forecast data, enabling sliding windows across pages.
- Slot structures bind LVGL widgets to data:
  - WeatherDaySlot: labels for day, max/min temps, icons, and optional action widgets.
  - WeatherHourSlot: labels for time, temperature, probability/precipitation, and icons.
- Parsing functions:
  - parse_and_update_jours_bulk: parses daily payload into cal_jours_data[15].
  - parse_and_update_heures_bulk: parses hourly payload into cal_heures_data[15].
- Rendering functions:
  - refresh_daily_forecast: updates day cards (title, temps, icons, actions).
  - refresh_hourly_forecast: updates hour cards (time, temp, precip, icons).
- Color mapping:
  - get_temperature_color: maps temperature to a gradient color.
  - get_humidity_color: maps humidity to a gradient color.
- Icon composition:
  - update_meteo_icon: selects glyphs and positions for layered weather icons.
- Navigation and page titles:
  - handle_swipe_gesture and apply_forecast_page manage paging between hourly and daily views and update central page titles.
- Alert processing:
  - parse_and_update_ha_alerts_bulk: parses Home Assistant alert payloads and updates central panels.

**Section sources**
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.h:62-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L81)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

## Architecture Overview
The pipeline receives serialized payloads from upstream services, parses them in-place using stack buffers to avoid heap fragmentation, updates global forecast arrays, and then refreshes only the visible slots. Rendering uses LVGL helpers to minimize redraws and leverages icon roll-in animations with staggered delays for visual polish.

```mermaid
sequenceDiagram
participant API as "Upstream Service"
participant Parser as "parse_and_update_*_bulk"
participant Model as "cal_jours_data / cal_heures_data"
participant Renderer as "refresh_*_forecast"
participant LVGL as "LVGL Widgets"
API->>Parser : "Bulk payload (days/hours)"
Parser->>Model : "Update global arrays (in-place)"
Note over Parser : "Stack buffer + strtok_r; size limits"
Renderer->>LVGL : "Update labels, colors, icons"
Renderer-->>API : "Animated transitions (roll-in, swipe)"
```

**Diagram sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Detailed Component Analysis

### Daily Forecast Rendering
- Reads a window of 5 days from cal_jours_data based on the current page index.
- Updates day labels (short date or HA-provided name), min/max temperatures with colored markup, and weather icons via update_meteo_icon.
- Applies semantic coloring to day names (today, weekend, rest day, early shift, past).
- Shows/hides action buttons depending on the page context.

```mermaid
flowchart TD
Start(["refresh_daily_forecast"]) --> Loop{"For each of 5 cards"}
Loop --> |Yes| ReadData["Read DayForecastData by page*5+i"]
ReadData --> UpdateTitle["Set day label (short date or HA name)"]
UpdateTitle --> UpdateTemps["Format #RRGGBB temp text<br/>and set min/max labels"]
UpdateTemps --> UpdateIcons["update_meteo_icon(condition)"]
UpdateIcons --> Animate{"Icon changed?"}
Animate --> |Yes| RollIn["animate_icon_roll_in(stagger)"]
Animate --> |No| NextCard["Next card"]
RollIn --> NextCard
NextCard --> Loop
Loop --> |No| End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

**Section sources**
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

### Hourly Forecast Rendering
- Maps visible slots to an inverted index so left-to-right order corresponds to decreasing time indices.
- Updates time label, temperature with color markup, and precipitation indicator.
- Uses the same icon composition and roll-in animation strategy as daily cards.

```mermaid
flowchart TD
StartH(["refresh_hourly_forecast"]) --> LoopH{"For each of 5 cards"}
LoopH --> |Yes| MapIdx["idx = page*5 + (4-i)"]
MapIdx --> UpdateTime["Set time label"]
UpdateTime --> UpdateTemp["Colorize temp label"]
UpdateTemp --> UpdatePrecip["Show mm or '-'"]
UpdatePrecip --> UpdateIconsH["update_meteo_icon(condition)"]
UpdateIconsH --> AnimateH{"Icon changed?"}
AnimateH --> |Yes| RollInH["animate_icon_roll_in(stagger)"]
AnimateH --> |No| NextH["Next card"]
RollInH --> NextH
NextH --> LoopH
LoopH --> |No| EndH(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

**Section sources**
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

### Temperature and Humidity Color Mapping
- Temperature color:
  - Ranges map to a continuous gradient from cold reds through neutral blues/greens to hot oranges/reds.
  - NaN values return a dedicated inactive color.
- Humidity color:
  - Low humidity triggers alert red; high humidity returns deep blue; mid-range interpolates between warm and cool tones.
  - NaN values return a dedicated inactive color.

```mermaid
flowchart TD
TStart(["get_temperature_color(t)"]) --> CheckNaN{"t is NaN?"}
CheckNaN --> |Yes| ReturnNan["Return TEMP_NAN"]
CheckNaN --> |No| Range1{"t <= -12?"}
Range1 --> |Yes| Red["Return ALERT_RED"]
Range1 --> |No| Range2{"t <= 0?"}
Range2 --> |Yes| ColdGrad["Interpolate blue->red"]
Range2 --> |No| Range3{"t <= 14?"}
Range3 --> |Yes| CoolGrad["Interpolate cyan->blue"]
Range3 --> |No| Range4{"t <= 24?"}
Range4 --> |Yes| WarmGrad["Interpolate green->yellow"]
Range4 --> |No| HotGrad["Interpolate yellow->red"]
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

**Section sources**
- [tab5_custom.cpp:290-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L290-L331)

### Weather Alert Processing
- Parses Home Assistant alert payloads into up to four slots.
- Normalizes UTF-8 text, applies semantic colors (red/orange/primary), and updates visibility flags.
- Detects new alerts and animates entry when appropriate.
- Maintains local dismissal lists to suppress previously dismissed alerts.

```mermaid
sequenceDiagram
participant API as "HA Alerts"
participant P as "parse_and_update_ha_alerts_bulk"
participant Slots as "HaAlertSlotUI[4]"
participant Ctx as "CentralPanelCtx"
API->>P : "Payload (id|color|text;...)"
P->>Slots : "Clear previous slots"
P->>P : "Parse tokens, normalize UTF-8"
P->>Ctx : "Update has_ha[] flags"
P->>Ctx : "sync_central_panel_visibility()"
alt New alert detected
P->>Ctx : "animate_alert_enter(slot)"
end
```

**Diagram sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

**Section sources**
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)

### Responsive Scaling and Layout
- Reusable templates:
  - forecast_hour_card.yaml is included five times with variables for horizontal position and index suffixes.
  - forecast_day_title_tab.yaml and forecast_day_temp_tab.yaml are reused per day card with parameters like idx and toggle_width.
- Dynamic sizing:
  - Card dimensions use template variables for width/height and vertical offsets, allowing consistent layout across screens.
  - Toggle button widths vary per card to accommodate different label lengths.
- Page titles adapt to content availability:
  - If SNTP-derived dates are unavailable, fallback to HA-provided day names.
  - Time ranges spanning midnight include “next day” disambiguation.

**Section sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:624-672](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L624-L672)

### Memory Management Strategies
- In-place parsing:
  - Bulk payloads are copied into small stack buffers and tokenized with strtok_r to avoid std::string allocations inside loops.
  - Strict length checks reject oversized payloads to prevent out-of-memory conditions.
- Minimal heap usage:
  - Global arrays store forecast data once at boot; no per-frame allocations during refresh.
  - Temporary strings are avoided where possible; formatting uses fixed-size char buffers.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)

### Rendering Optimization Techniques
- Conditional icon updates:
  - A cache tracks the last condition per slot; icons are only re-painted when the condition changes, avoiding unnecessary invalidations.
- Staggered roll-in animations:
  - Icons enter with a wave effect using small delays per tile, improving perceived responsiveness without heavy repaints.
- Layered swipe transitions:
  - When switching between hourly and daily layers, a horizontal swipe crossfade is used; within the same layer, updates are instant.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

### Error Handling for Malformed or Oversized Data
- Payload size guards:
  - Heures and jours payloads are rejected if they exceed thresholds, logging an error and ignoring the data to protect memory.
  - Alerts payload is similarly bounded.
- Robust parsing:
  - Tokenization tolerates partial fields; only entries with sufficient parts are applied.
  - UTF-8 normalization handles mojibake and Latin-1 inputs before display.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:780-870](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L780-L870)
- [tab5_custom.cpp:38-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L38-L101)

### Caching Mechanisms
- Icon condition cache:
  - Per-slot caches prevent redundant icon painting when payloads repeat the same condition.
- Planning lines cache:
  - Temporary planning overlays restore previous content after a timed interval, avoiding repeated recomputation during short interactions.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:1289-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1289-L1362)

### Performance Monitoring
- Logging:
  - Received payload sizes are logged for diagnostics.
  - Swipe gestures log direction and page index for debugging navigation issues.
- Animation timing constants:
  - Centralized durations and offsets ensure consistent, lightweight animations that minimize repaint costs.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)

## Dependency Analysis
The following diagram shows how UI templates depend on the core logic for data binding and rendering.

```mermaid
graph LR
HC["forecast_hour_card.yaml"] --> Cpp["tab5_custom.cpp"]
DT["forecast_day_title_tab.yaml"] --> Cpp
TT["forecast_day_temp_tab.yaml"] --> Cpp
H["forecast_hourly.yaml"] --> HC
D["forecast_daily.yaml"] --> DT
D --> TT
Cpp --> Hdr["tab5_custom.h"]
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_daily.yaml:27-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L27-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:338-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L569)
- [tab5_custom.h:16-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L81)

**Section sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_daily.yaml:27-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L27-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:338-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L569)
- [tab5_custom.h:16-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L81)

## Performance Considerations
- Avoid heap allocations in hot paths:
  - Use stack buffers and strtok_r for parsing to prevent SRAM fragmentation.
- Minimize redraws:
  - Skip icon updates when conditions have not changed.
  - Use lightweight animations with reduced durations and amplitudes to limit repaints.
- Batch updates:
  - Parse entire payloads into global arrays first, then refresh only visible slots.
- Guard against oversized payloads:
  - Reject large messages early to prevent OOM and maintain responsiveness.

## Troubleshooting Guide
- Symptoms:
  - Weather icons not updating: check icon condition cache and ensure payload contains valid conditions.
  - Blank or garbled text: verify UTF-8 normalization path and ensure payloads are not truncated.
  - Out-of-memory errors: inspect payload size logs and reduce upstream payload size.
  - Swipe not paging: confirm gesture Y threshold and that LVGL gesture events are not consumed by scrollable objects under the finger.
- Actions:
  - Enable debug logging temporarily to capture swipe directions and payload sizes.
  - Validate payload structure (field counts and separators).
  - Ensure fonts and LVGL are initialized before calling update functions.

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:38-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L38-L101)

## Conclusion
The weather pipeline balances rich visualization with strict memory and performance constraints. By parsing payloads in-place, caching icon states, and using efficient LVGL updates with targeted animations, it delivers smooth interactions even with large forecast datasets. Robust error handling and clear logging help diagnose issues quickly, while reusable templates and adaptive page titles ensure a responsive, readable experience across different contexts.