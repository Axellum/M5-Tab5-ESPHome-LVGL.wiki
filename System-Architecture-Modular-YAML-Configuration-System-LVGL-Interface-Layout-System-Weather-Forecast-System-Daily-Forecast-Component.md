# Daily Forecast Component

<cite>
**Referenced Files in This Document**
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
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
This document explains the daily forecast system that displays 15-day weather predictions with a tabbed interface and swipe navigation. It covers:
- The separation of title and temperature tabs for optimal information density
- Swipe navigation between forecast windows (hourly vs. daily, and multi-page daily views)
- Day selection mechanism via temporary planning overlay
- Responsive grid layout across five cards per page
- Weather icon system, temperature range visualization, and precipitation indicators
- Configuration options for display formats and integration points to Home Assistant
- Performance considerations for large forecast datasets

## Project Structure
The daily forecast UI is composed of LVGL YAML components and C++ logic:
- forecast_daily.yaml defines five daily forecast cards (J0–J4), each with a dark body, action buttons, side icons, and two reusable tabs: title and temperature
- forecast_day_title_tab.yaml and forecast_day_temp_tab.yaml are included templates parameterized by index and labels
- forecast_hourly.yaml defines the hourly view container with five hour cards
- tab5-globals.yaml holds shared state such as the current forecast page index
- tab5-ui-tokens.yaml provides geometry tokens used across modals and layouts
- tab5_custom.cpp implements data parsing, icon rendering, refresh functions, swipe handling, and temporary planning overlay

```mermaid
graph TB
A["forecast_daily.yaml"] --> B["forecast_day_title_tab.yaml"]
A --> C["forecast_day_temp_tab.yaml"]
D["forecast_hourly.yaml"] --> E["forecast_hour_card.yaml"]
F["tab5_custom.cpp"] --> A
F --> D
G["tab5-globals.yaml"] --> F
H["tab5-ui-tokens.yaml"] --> A
```

**Diagram sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

## Core Components
- Daily forecast cards: Five cards per page (J0–J4), each containing:
  - Dark body area for weather icons and action buttons
  - Title tab showing day label or date
  - Temperature tab showing min/max temperatures and a toggle button to show temporary planning
- Hourly forecast container: Five cards representing upcoming hours, ordered right-to-left by time index
- Shared globals: forecast_page_index controls which layer (daily/hourly) and which daily page is visible
- UI tokens: Geometry substitutions ensure consistent spacing and sizing

Key responsibilities:
- Rendering: update_meteo_icon sets weather glyphs and colors; refresh_daily_forecast updates titles, temperatures, and visibility
- Interaction: handle_swipe_gesture navigates between layers/pages; show_temporary_planning overlays planning info on tap
- Data: parse_and_update_jours_bulk and parse_and_update_heures_bulk populate global arrays for 15 days and 15 hours

**Section sources**
- [forecast_daily.yaml:28-261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L261)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

## Architecture Overview
The system uses a layered approach:
- YAML defines static UI structure and includes reusable templates
- C++ handles dynamic updates, animations, and interactions
- Global variables coordinate state across components
- Home Assistant services are invoked from YAML actions for device control

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layer"
participant Handler as "handle_swipe_gesture"
participant Refresh as "refresh_daily_forecast"
participant Icons as "update_meteo_icon"
participant Planning as "show_temporary_planning"
User->>LVGL : Swipe gesture
LVGL->>Handler : dir, y, page_index
Handler->>Refresh : Update daily page
Refresh->>Icons : Set weather glyphs/colors
Refresh-->>LVGL : Labels updated (title, temps)
User->>LVGL : Tap min/max temp
LVGL->>Planning : Show planning overlay (6s)
Planning-->>LVGL : Restore previous panel after timeout
```

**Diagram sources**
- [tab5_custom.cpp:575-600](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L600)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5_custom.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1318-L1362)

## Detailed Component Analysis

### Tabbed Interface Architecture
- Title tab: Displays localized day name or short date ("Lun 16") based on page context
- Temperature tab: Shows min/max temperatures with color-coded values and a toggle button
- Reusability: Both tabs are included multiple times with parameters (index, label, width)

```mermaid
flowchart TD
Start(["Card Render"]) --> Title["Title Tab<br/>Day Label / Date"]
Start --> Temp["Temperature Tab<br/>Min/Max + Toggle"]
Temp --> Tap{"Tap Min/Max?"}
Tap --> |Yes| Planning["Show Temporary Planning<br/>6 seconds"]
Tap --> |No| End(["Idle"])
Planning --> End
```

**Diagram sources**
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1318-L1362)

**Section sources**
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

### Swipe Navigation Between Forecast Windows
- Two main layers: daily (page_index >= 2) and hourly (page_index < 2)
- Swipe gesture handler manages transitions with horizontal animations
- Daily pages support pagination across three windows (J0-J4, J5-J9, J10-J14)

```mermaid
stateDiagram-v2
[*] --> Hourly : "Initial State"
Hourly --> Daily : "Swipe Up"
Daily --> Hourly : "Swipe Down"
Daily --> DailyPage2 : "Swipe Left"
DailyPage2 --> DailyPage3 : "Swipe Left"
DailyPage3 --> Daily : "Swipe Right"
DailyPage2 --> Daily : "Swipe Right"
```

**Diagram sources**
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:575-600](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L600)

**Section sources**
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:575-600](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L575-L600)

### Day Selection Mechanism
- Tapping min/max temperature triggers temporary planning overlay
- Planning shows work hours and schedule information for selected day
- Overlay automatically restores previous state after 6 seconds

```mermaid
sequenceDiagram
participant User as "User"
participant Card as "Forecast Card"
participant Planning as "Temporary Planning"
participant Timer as "6s Timer"
User->>Card : Tap min/max temp
Card->>Planning : Show planning text
Planning->>Timer : Start 6-second timer
Timer-->>Planning : Timeout
Planning-->>Card : Restore previous panel
```

**Diagram sources**
- [forecast_day_temp_tab.yaml:28-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L28-L37)
- [tab5_custom.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1318-L1362)

**Section sources**
- [forecast_day_temp_tab.yaml:28-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L28-L37)
- [tab5_custom.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1318-L1362)

### Responsive Grid Layout
- Five cards per page with fixed positioning (x: 25, 275, 525, 775, 1025)
- Consistent card dimensions using template variables
- Adapts to screen orientation through LVGL's responsive layout system

```mermaid
grid-template-columns: repeat(5, 1fr)
grid-gap: 0px
card1[Card 0<br/>x: 25]
card2[Card 1<br/>x: 275]
card3[Card 2<br/>x: 525]
card4[Card 3<br/>x: 775]
card5[Card 4<br/>x: 1025]
```

**Diagram sources**
- [forecast_daily.yaml:28-261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L261)

**Section sources**
- [forecast_daily.yaml:28-261](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L261)

### Weather Icon System
- Multi-layer icon system with primary and secondary glyphs
- Dynamic color coding based on weather conditions
- Animated roll-in effects for icon changes
- Supports various weather states: clear, cloudy, rainy, snowy, thunderstorm, fog, wind

```mermaid
classDiagram
class MeteoIcon {
+WIND
+SNOW
+HAIL
+HEAVY_RAIN
+RAIN
+THUNDER
+MOON
+FOG
+SUNNY
+CLOUD
}
class WeatherCondition {
+clear-night
+cloudy
+fog
+Clear/sunny
+partlycloudy
+hail/snowy-rainy
+lightning/thunder
+pouring/rainy
+snowy
+windy
}
MeteoIcon --> WeatherCondition : "maps to"
```

**Diagram sources**
- [tab5_custom.h:409-422](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L409-L422)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)

**Section sources**
- [tab5_custom.h:409-422](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L409-L422)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)

### Temperature Range Visualization
- Color-coded temperature values using gradient algorithms
- Maximum temperature displayed in warm tones, minimum in cool tones
- Special handling for past days with reduced opacity
- Early shift detection affects day label coloring

```mermaid
flowchart TD
Temp["Temperature Value"] --> Check{"Value Type"}
Check --> |NaN| NaN["Gray Color"]
Check --> |<= -12| Red["Alert Red"]
Check --> |-12 to 0| BlueGrad["Blue Gradient"]
Check --> |0 to 14| PurpleGrad["Purple Gradient"]
Check --> |14 to 24| GreenGrad["Green Gradient"]
Check --> |> 24| OrangeGrad["Orange Gradient"]
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

**Section sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

### Precipitation Indicators
- Hourly forecasts show precipitation amounts in millimeters
- Color-coded based on intensity levels
- Hidden when no precipitation expected
- Integrated with weather condition icons for comprehensive weather display

**Section sources**
- [tab5_custom.cpp:555-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L555-L567)

## Dependency Analysis
The forecast system has clear dependency relationships:

```mermaid
graph LR
A["tab5_custom.cpp"] --> B["forecast_daily.yaml"]
A --> C["forecast_hourly.yaml"]
A --> D["tab5-globals.yaml"]
B --> E["forecast_day_title_tab.yaml"]
B --> F["forecast_day_temp_tab.yaml"]
C --> G["forecast_hour_card.yaml"]
D --> H["Shared State"]
```

**Diagram sources**
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:59-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L59-L61)
- [forecast_hourly.yaml:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L19-L26)

**Section sources**
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:59-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L59-L61)
- [forecast_hourly.yaml:19-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L19-L26)

## Performance Considerations
- Memory optimization: Uses stack-based parsing with strtok_r instead of std::string to avoid heap fragmentation
- Animation efficiency: Reduced animation durations and amplitudes for better performance
- Conditional updates: Icon change detection prevents unnecessary redraws
- Bulk data processing: Efficient parsing of large forecast datasets
- Resource management: Proper cleanup of timers and animations

Key optimizations:
- Buffer size limits prevent memory overflow (2048 bytes max)
- Staggered animations reduce simultaneous repaints
- Cached icon states prevent redundant updates
- Efficient UTF-8 handling avoids encoding issues

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.h:111-127](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L111-L127)

## Troubleshooting Guide
Common issues and solutions:

- **Weather icons not displaying**: Check if update_meteo_icon is called with correct font parameters
- **Temperature colors incorrect**: Verify get_temperature_color function receives valid float values
- **Swipe navigation not working**: Ensure handle_swipe_gesture is properly configured with correct Y thresholds
- **Temporary planning not appearing**: Check show_temporary_planning parameters and timer creation
- **Memory issues**: Monitor payload sizes and buffer limits in parsing functions

Debugging tips:
- Use ESP_LOGI statements to track data flow
- Check global variable states in tab5-globals.yaml
- Verify LVGL object references are properly initialized
- Test with smaller datasets first before scaling up

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1318-L1362)

## Conclusion
The daily forecast component provides a comprehensive weather prediction interface with:
- Intuitive tabbed design separating titles and temperatures
- Smooth swipe navigation between different forecast views
- Interactive day selection with temporary planning overlay
- Responsive layout adapting to various screen configurations
- Rich weather visualization with animated icons and color-coded data
- Optimized performance for handling large forecast datasets

The modular architecture allows for easy customization and extension while maintaining clean separation between UI definition (YAML) and business logic (C++).