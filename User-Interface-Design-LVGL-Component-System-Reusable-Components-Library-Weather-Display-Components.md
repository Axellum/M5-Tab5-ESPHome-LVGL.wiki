# Weather Display Components

<cite>
**Referenced Files in This Document**
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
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
This document explains the weather display components that render real-time weather information on the Tab5 interface. It covers:
- 15-day forecast cards with swipe navigation (daily view)
- Hourly temperature and precipitation cards (hourly view)
- Supporting tabs for day titles and temperature ranges
- Weather data parsing from Home Assistant entities
- Color-coded temperature displays and weather icon rendering
- Alert systems for severe weather conditions
- Configuration options, customization, and integration points
- Examples of how components compose the complete weather interface

## Project Structure
The weather UI is composed of LVGL YAML component files under ui_components, plus a C++ logic layer that parses bulk payloads and updates widgets. The daily and hourly views are sibling layers toggled by swipe gestures.

```mermaid
graph TB
A["forecast_daily.yaml"] --> B["forecast_day_title_tab.yaml"]
A --> C["forecast_day_temp_tab.yaml"]
D["forecast_hourly.yaml"] --> E["forecast_hour_card.yaml"]
F["tab5_custom.cpp"] --> A
F --> D
F --> B
F --> C
F --> E
```

**Diagram sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Core Components
- Daily forecast container: Displays five 15-day forecast cards per page with swipe navigation across three pages (0–4, 5–9, 10–14). Each card includes weather icons, a title tab, and a temperature range tab. Cards also embed device actions for days 0–4.
- Hourly forecast container: Displays five hourly cards showing time, temperature, and precipitation amount/probability.
- Title tab: Shows the day label; dynamically colored based on context (today, weekend, workday, past).
- Temperature tab: Shows max/min temperatures with color coding; tapping triggers a temporary planning overlay for the selected day.
- Hour card: Shows time, temperature, and precipitation indicator with color-coded values.

Key behaviors:
- Swipe gesture toggles between hourly and daily views and paginates within daily view.
- Bulk payloads are parsed into in-memory arrays and then rendered to LVGL widgets via helper functions.
- Weather icons are layered and animated when conditions change.

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Architecture Overview
The system separates presentation (YAML) from logic (C++). YAML defines widget trees and includes reusable templates. C++ receives serialized payloads, parses them efficiently, and updates LVGL labels and icons.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "tab5-api-logic.yaml"
participant CPP as "tab5_custom.cpp"
participant LV as "LVGL Widgets"
HA->>API : "Push bulk payload (days/hours)"
API->>CPP : "parse_and_update_jours_bulk / parse_and_update_heures_bulk"
CPP->>CPP : "Store into cal_jours_data[] / cal_heures_data[]"
CPP->>LV : "refresh_daily_forecast() / refresh_hourly_forecast()"
LV-->>User : "Updated weather cards"
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Detailed Component Analysis

### Daily Forecast (forecast_daily.yaml)
- Layout: Five cards arranged horizontally, each containing:
  - Weather icon layers (three labels for layered icons)
  - Action button(s) for device control on days 0–4
  - Included title tab and temperature tab templates
- Navigation: Visible when the daily page index is active; swipe gesture switches between hourly and daily views and paginates through 15 days.
- Actions: Each card binds to different Home Assistant services/scripts (e.g., lights, shutters, scripts), demonstrating per-card action binding.

```mermaid
flowchart TD
Start(["Daily Card Render"]) --> LoadData["Load Day Data (index)"]
LoadData --> UpdateIcons["Update Icon Layers"]
UpdateIcons --> UpdateTitle["Update Title Tab"]
UpdateTitle --> UpdateTemp["Update Temp Tab"]
UpdateTemp --> ShowActions{"Page == 0?"}
ShowActions --> |Yes| RevealActions["Reveal Action Buttons"]
ShowActions --> |No| HideActions["Hide Action Buttons"]
RevealActions --> End(["Done"])
HideActions --> End
```

**Diagram sources**
- [forecast_daily.yaml:28-261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L261)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

### Hourly Forecast (forecast_hourly.yaml + forecast_hour_card.yaml)
- Layout: Five identical hour cards reused via template inclusion, varying only by horizontal position and index suffix.
- Data mapping: Visual order left-to-right corresponds to decreasing time indices; the rightmost card shows the next hour.
- Content: Time label, temperature with color coding, precipitation amount or probability indicator.

```mermaid
classDiagram
class HourCard {
+string time
+float temp
+float precip
+void updateUI()
}
class HourlyContainer {
+renderCards()
+mapIndexToSlot()
}
HourlyContainer --> HourCard : "instantiates x5"
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

### Title and Temperature Tabs
- Title tab: Renders the day label; dynamic coloring reflects context (today, weekend, workday, early shift, past).
- Temperature tab: Renders max/min temperatures with color-coded values; tap opens a temporary planning overlay for the selected day.

```mermaid
sequenceDiagram
participant User as "User"
participant TempTab as "Temperature Tab"
participant Logic as "tab5_custom.cpp"
User->>TempTab : "Tap min/max"
TempTab->>Logic : "show_temporary_planning(day_index, ...)"
Logic-->>User : "Overlay with schedule details"
```

**Diagram sources**
- [forecast_day_temp_tab.yaml:18-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L18-L37)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

**Section sources**
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

### Weather Data Parsing and Rendering
- Bulk parsing: Two parsers handle serialized payloads for days and hours, splitting tokens in-place to conserve memory.
- Data storage: Parsed results are stored in global arrays for quick access during rendering.
- Rendering: Dedicated refresh functions iterate over visible slots, compute colors, set labels, and update icons with optional animations.

```mermaid
flowchart TD
Ingest["Receive Payload"] --> SplitDays["Split Days Tokens"]
Ingest --> SplitHours["Split Hours Tokens"]
SplitDays --> StoreDays["Store in cal_jours_data[]"]
SplitHours --> StoreHours["Store in cal_heures_data[]"]
StoreDays --> RefreshDaily["refresh_daily_forecast()"]
StoreHours --> RefreshHourly["refresh_hourly_forecast()"]
RefreshDaily --> UpdateWidgets["Update LVGL Labels/Icons"]
RefreshHourly --> UpdateWidgets
```

**Diagram sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Weather Icons and Color-Coded Temperatures
- Icon mapping: Conditions map to layered icons (sun/moon/cloud/rain/snow/thunder/wind) with offsets and scaling for card vs. main contexts.
- Animation: When condition changes, icons roll in with staggered timing per slot.
- Temperature colors: A function maps temperature values to RGB colors, including special cases for NaN and extreme cold.

```mermaid
flowchart TD
Cond["Weather Condition"] --> MapIcon["Map to Icon Layers"]
MapIcon --> Scale["Scale Offsets for Card/Main"]
Scale --> SetLabels["Set Label Text & Colors"]
SetLabels --> Animate{"Changed?"}
Animate --> |Yes| RollIn["Animate Roll-In"]
Animate --> |No| Done["Skip Animation"]
RollIn --> Done
```

**Diagram sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Alerts and Severe Weather
- Alert banner text is generated based on alert severity strings (e.g., red/orange), returning localized messages.
- These alerts can be surfaced alongside weather content to inform users of severe conditions.

```mermaid
flowchart TD
AlertColor["Alert Color String"] --> CheckRed{"Contains 'Rouge'?"}
CheckRed --> |Yes| RedMsg["Return Red Alert Message"]
CheckRed --> |No| CheckOrange{"Contains 'Orange'?"}
CheckOrange --> |Yes| OrangeMsg["Return Orange Alert Message"]
CheckOrange --> |No| None["Return Null (no alert)"]
```

**Diagram sources**
- [tab5_custom.cpp:103-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L103-L111)

**Section sources**
- [tab5_custom.cpp:103-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L103-L111)

## Dependency Analysis
- YAML components depend on C++ helpers for dynamic updates (icons, colors, visibility).
- Daily and hourly containers include reusable templates for consistent layout and behavior.
- Swipe gestures drive page_index changes which select which subset of 15-day or hourly data to render.

```mermaid
graph LR
YAML_Daily["forecast_daily.yaml"] --> CPP_Update["tab5_custom.cpp::refresh_daily_forecast"]
YAML_Hourly["forecast_hourly.yaml"] --> CPP_Update2["tab5_custom.cpp::refresh_hourly_forecast"]
Templates["forecast_day_*_tab.yaml"] --> CPP_Update
Templates2["forecast_hour_card.yaml"] --> CPP_Update2
```

**Diagram sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Performance Considerations
- Memory efficiency: Parsing uses stack buffers and in-place tokenization to avoid heap fragmentation.
- Payload size guard: Rejects oversized payloads to prevent out-of-memory conditions.
- Conditional animation: Icon roll-in only triggers when condition actually changes, reducing unnecessary redraws.
- Efficient iteration: Refresh functions loop over visible slots only, minimizing LVGL calls.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No icons displayed: Ensure update_meteo_icon is called with valid label references and fonts; verify condition strings match expected states.
- Incorrect temperatures: Confirm get_temperature_color is applied and labels use recolor markup; check payload fields for correct numeric values.
- Stale data: Verify bulk payloads are being received and parsed; check logs for payload length rejections.
- Alert banners not shown: Validate alert color strings contain expected keywords; ensure banner rendering path is invoked.

**Section sources**
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:103-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L103-L111)

## Conclusion
The weather display system combines modular YAML components with a robust C++ logic layer to deliver responsive, visually rich forecasts. Daily and hourly views share common patterns for icons, colors, and interactions, while supporting device actions and alert messaging. The design emphasizes performance and maintainability through templating, efficient parsing, and conditional animations.

[No sources needed since this section summarizes without analyzing specific files]