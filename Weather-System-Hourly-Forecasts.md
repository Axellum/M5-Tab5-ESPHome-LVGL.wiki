# Hourly Forecasts

<cite>
**Referenced Files in This Document**
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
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
This document explains the hourly weather forecast system on the Tab5 device. It covers the swipeable interface that shows 15 hourly slots across two pages (pages 0 and 1), with each hour displaying time, temperature, precipitation amount, and a weather condition icon. It also documents the data structures for hourly forecasts, the color-coding algorithms for temperature and rainfall indicators, integration with Home Assistant weather entities, and the refresh mechanism that updates forecasts in real-time. Finally, it describes responsive design considerations and touch interactions for navigating between hours.

## Project Structure
The hourly forecast UI is composed of:
- A container layer that holds five reusable hourly cards per page
- A template card that renders time, temperature, precipitation, and icons
- C++ logic that parses bulk payloads from Home Assistant, stores them in arrays, and refreshes the UI
- Global state variables that track the current forecast page and visibility

```mermaid
graph TB
HA["Home Assistant<br/>weather entity"] --> |Bulk payload| ESP["ESPHome<br/>tab5_custom.cpp"]
ESP --> |Parses into cal_heures_data[]| DATA["HourForecastData[15]"]
DATA --> |refresh_hourly_forecast()| LVGL["LVGL UI"]
LVGL --> Cards["5x forecast_hour_card.yaml<br/>per page"]
Cards --> Page0["Page 0: Slots 0-4"]
Cards --> Page1["Page 1: Slots 5-9"]
Cards --> Page2["Page 2: Slots 10-14 (daily)"]
```

**Diagram sources**
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)

## Core Components
- Hourly container: Defines a layer with five hourly cards, each instantiated via a template with different x positions and indices. The visual order is left-to-right corresponding to decreasing index within the page.
- Hourly card template: Renders time label, temperature label, precipitation indicator, and weather icons using layered labels.
- Data storage: Arrays hold 15 hourly forecast entries; each entry includes time text, condition, temperature, and precipitation.
- Refresh function: Updates visible slots based on the current page index, applying colors and icons.
- Globals: Track active forecast page and visibility toggles for daily vs hourly views.

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.h:27-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L35)
- [tab5_custom.h:62-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L62-L68)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Architecture Overview
The system integrates Home Assistant weather data into the LVGL-based UI through a bulk payload mechanism. Home Assistant formats 15 hourly records into three chunks of five, sending them via an ESPHome service call. The firmware parses these payloads into in-memory arrays and then refreshes the UI by mapping page indices to slot indices. Swipe gestures switch between hourly and daily forecast layers and update the displayed content accordingly.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome tab5_custom.cpp"
participant DATA as "cal_heures_data[]"
participant UI as "LVGL forecast_hourly.yaml"
participant CARD as "forecast_hour_card.yaml"
HA->>ESP : "esphome.tab5_ha_hmi_tab5_maj_previsions_heures_bulk(payload)"
ESP->>DATA : "parse_and_update_heures_bulk()"
Note over ESP,DATA : "Stores idx, heure_texte, condition, temp, pluvio"
ESP->>UI : "refresh_hourly_forecast(page_index)"
UI->>CARD : "Instantiate 5 cards per page"
ESP->>CARD : "Update time, temp, prob, icons"
Note over UI,CARD : "Temperature colored via get_temperature_color()<br/>Precipitation shown if > 0mm"
```

**Diagram sources**
- [automations_examples.yaml.example:260-285](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L285)
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

## Detailed Component Analysis

### Hourly Forecast UI Layout
- The hourly layer contains five cards arranged horizontally. Each card is a template instance with unique x position and index suffix.
- The visual order maps to decreasing index within the page: leftmost card corresponds to the highest index in the data array for that page.
- Each card displays:
  - Time label at the top
  - Weather icons in the center (layered for animation)
  - Temperature and precipitation indicators at the bottom

```mermaid
flowchart TD
Start(["Render Hourly Page"]) --> LoadCards["Load 5x forecast_hour_card.yaml"]
LoadCards --> MapIndices["Map visual slot i -> data index = page*5 + (4-i)"]
MapIndices --> UpdateTime["Set time label"]
UpdateTime --> UpdateTemp["Apply temperature color and value"]
UpdateTemp --> UpdatePrecip{"Precipitation > 0?"}
UpdatePrecip --> |Yes| ShowPrecip["Show mm value with rain color"]
UpdatePrecip --> |No| HidePrecip["Show '-' with inactive color"]
ShowPrecip --> UpdateIcons["Update weather icons"]
HidePrecip --> UpdateIcons
UpdateIcons --> End(["Complete"])
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:24-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L24-L74)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)

**Section sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:24-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L24-L74)

### Data Structures for Hourly Forecasts
Each hourly forecast entry contains:
- Time text: Formatted hour string
- Condition: Weather condition identifier used for icon selection
- Temperature: Numeric value in degrees Celsius
- Precipitation: Amount in millimeters

These fields are stored in an array of 15 entries, representing the next 15 hours from the current time.

**Section sources**
- [tab5_custom.h:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L27-L32)
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)

### Color-Coding Algorithms
Temperature visualization uses a gradient algorithm that maps temperature values to specific colors:
- Very cold temperatures trigger alert colors
- Cold range uses blue tones
- Moderate temperatures use cyan-blue gradients
- Warm temperatures transition to yellow-orange
- Hot temperatures use red tones

Rainfall indicators display precipitation amounts when present, using a dedicated rain color scheme. When no precipitation is forecast, a placeholder character is shown with an inactive color.

**Section sources**
- [tab5_custom.cpp:313-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L327)
- [tab5_custom.cpp:555-563](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L555-L563)

### Home Assistant Integration
The system receives hourly forecast data from Home Assistant through a bulk payload mechanism:
- Home Assistant extracts weather forecast data from a weather entity
- Data is formatted into chunks of five hourly entries
- Each chunk includes index, time, condition, temperature, and precipitation
- ESPHome parses the payload and updates internal arrays
- The UI refresh function reads from these arrays to render the forecast

**Section sources**
- [automations_examples.yaml.example:260-285](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L260-L285)
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)

### Refresh Mechanism and Real-Time Updates
The refresh process follows this sequence:
1. Home Assistant sends updated forecast data via bulk payload
2. Firmware parses and stores data in memory arrays
3. Current page index determines which 5-hour window to display
4. UI elements are updated with new values, colors, and icons
5. Icon animations play only when conditions actually change

The system optimizes performance by caching previous icon states and only triggering animations when weather conditions change.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)

### Touch Interactions and Navigation
Users navigate between forecast pages using swipe gestures:
- Horizontal swipes switch between hourly and daily forecast views
- Pages 0-1 show hourly forecasts (15 slots total)
- Pages 2-4 show daily forecasts
- The system tracks the current page index and updates UI accordingly
- Automatic return to main page occurs after inactivity

**Section sources**
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:1053-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1053-L1075)

## Dependency Analysis
The hourly forecast system has clear dependencies between components:

```mermaid
graph LR
HA["Home Assistant"] --> |Payload| Parse["parse_and_update_heures_bulk()"]
Parse --> Data["cal_heures_data[]"]
Data --> Refresh["refresh_hourly_forecast()"]
Refresh --> UI["LVGL Widgets"]
UI --> Cards["forecast_hour_card.yaml"]
Style["get_temperature_color()"] --> Temp["Temperature Labels"]
Icons["update_meteo_icon()"] --> Weather["Weather Icons"]
```

**Diagram sources**
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)
- [tab5_custom.cpp:313-327](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L327)

**Section sources**
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:483-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L483-L569)

## Performance Considerations
The system implements several optimizations:
- Bulk payload parsing minimizes network overhead
- In-memory data storage avoids repeated API calls
- Icon state caching prevents unnecessary animations
- Efficient string parsing using stack buffers instead of heap allocation
- Conditional rendering reduces UI updates to only changed elements

Memory usage is carefully managed with fixed-size arrays and stack-based parsing to avoid heap fragmentation on the constrained ESP32 hardware.

## Troubleshooting Guide
Common issues and their solutions:

**Missing or incorrect weather data:**
- Verify Home Assistant weather entity configuration
- Check that bulk payload format matches expected structure
- Ensure ESPHome service call is properly configured

**Display not updating:**
- Confirm parse_and_update_heures_bulk() is receiving valid payloads
- Verify refresh_hourly_forecast() is called with correct page index
- Check LVGL widget initialization during boot

**Animation issues:**
- Icon animations only play when conditions change
- First-time rendering does not trigger roll animations
- Animation suppression during layer transitions prevents visual conflicts

**Section sources**
- [tab5_custom.cpp:291-334](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L291-L334)
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:1053-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1053-L1075)

## Conclusion
The hourly weather forecast system provides a comprehensive, responsive interface for displaying 15-hour weather predictions across two swipeable pages. The architecture efficiently integrates Home Assistant weather data through bulk payloads, processes information in memory, and renders it using LVGL widgets with optimized animations and color coding. The system handles touch navigation, automatic page transitions, and real-time updates while maintaining performance on embedded hardware constraints.