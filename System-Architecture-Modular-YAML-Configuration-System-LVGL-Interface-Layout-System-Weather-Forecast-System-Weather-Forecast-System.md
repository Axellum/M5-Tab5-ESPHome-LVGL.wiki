# Weather Forecast System

<cite>
**Referenced Files in This Document**
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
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
This document explains the weather forecast system that provides a dual-layer interface: an hourly view (15 time slots, 5 per page) and a daily view (15-day forecast, 5 days per page). Users swipe between forecast windows with smooth transitions and pagination indicators. The UI renders color-coded temperatures, weather icons, and precipitation amounts, while integrating with Home Assistant entities for actions and data. It also covers responsive card layouts, dynamic font scaling via LVGL fonts, and performance optimizations for rendering multiple cards simultaneously with careful memory management on constrained hardware.

## Project Structure
The forecast feature is composed of LVGL YAML components for layout and templated widgets, plus C++ logic for parsing bulk payloads, updating widgets, handling gestures, and managing animations.

- Hourly layer: container and five reusable hour cards
- Daily layer: five day cards with shared title and temperature tabs
- Styles: glassmorphism theme, fonts, and LVGL style definitions
- Globals: shared state including current forecast page index
- Logic: parsing, icon mapping, color mapping, swipe handling, and refresh functions

```mermaid
graph TB
subgraph "Hourly Layer"
H0["forecast_hourly.yaml"]
HC["forecast_hour_card.yaml x5"]
end
subgraph "Daily Layer"
D0["forecast_daily.yaml"]
DT["forecast_day_title_tab.yaml x5"]
DD["forecast_day_temp_tab.yaml x5"]
end
S["tab5-styles.yaml"]
G["tab5-globals.yaml"]
L["tab5_custom.cpp/.h"]
H0 --> HC
D0 --> DT
D0 --> DD
HC --> L
DT --> L
DD --> L
S --> HC
S --> D0
G --> L
L --> H0
L --> D0
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Core Components
- Hourly forecast layer: displays 5 cards at a time from a pool of 15 hourly slots; each card shows time, temperature (color-coded), and precipitation amount.
- Daily forecast layer: displays 5 cards at a time from a pool of 15 days; each card shows day label, min/max temperatures (color-coded), weather icons, and optional action buttons tied to Home Assistant services.
- Shared tabs: title and temperature tabs are reused across daily cards to reduce duplication.
- Styles and fonts: glassmorphism theme and multiple font sizes ensure readability and visual consistency.
- Global state: current forecast page index drives which window is visible and how data maps to widgets.

Key responsibilities:
- Parsing bulk payloads into in-memory structures
- Mapping weather conditions to layered icons
- Rendering color-coded temperatures and precipitation
- Handling swipe navigation and pagination bar updates
- Integrating with Home Assistant for data and actions

**Section sources**
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Architecture Overview
The system uses a two-layer architecture:
- Hourly layer: pages through 15 hourly slots by showing 5 at a time
- Daily layer: pages through 15 days by showing 5 at a time

Swipe gestures navigate between layers and within each layer. Data arrives as bulk payloads, parsed in-place to minimize memory usage, then mapped to LVGL widgets via helper functions.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layers"
participant Logic as "Forecast Logic (C++)"
participant HA as "Home Assistant"
User->>LVGL : Swipe gesture
LVGL->>Logic : handle_swipe_gesture(dir, y)
alt Change layer (hourly <-> daily)
Logic->>Logic : parse_and_update_heures_bulk() / parse_and_update_jours_bulk()
Logic->>LVGL : refresh_hourly_forecast() / refresh_daily_forecast()
Logic->>LVGL : animate_swipe_horizontal(out_layer, in_layer)
else Same layer
Logic->>LVGL : refresh_*_forecast() (instant update)
end
Logic->>LVGL : Update pagination bars and page title
Note over LVGL,HA : Day cards may trigger HA services via buttons
```

**Diagram sources**
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)
- [tab5_custom.cpp:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L435)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Detailed Component Analysis

### Hourly Forecast Cards
- Layout: Five identical cards included via template with varying x positions and indices
- Data binding: Time, temperature, precipitation probability/amount, and weather icons updated by refresh function
- Color coding: Temperature rendered with gradient colors based on value ranges
- Precipitation: Shows amount when present; otherwise placeholder

```mermaid
flowchart TD
Start(["Refresh Hourly"]) --> MapIdx["Map screen slot i to data index<br/>page_index*5 + (4-i)"]
MapIdx --> BindTime["Bind time label"]
BindTime --> TempColor["Compute temp color"]
TempColor --> RenderTemp["Render temperature with markup"]
RenderTemp --> Precip{"Has precipitation?"}
Precip --> |Yes| ShowPrecip["Show mm value in precipitation color"]
Precip --> |No| HidePrecip["Show placeholder and dim color"]
ShowPrecip --> IconUpdate["Update weather icons (layered)"]
HidePrecip --> IconUpdate
IconUpdate --> End(["Done"])
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_hour_card.yaml:12-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L12-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

### Daily Forecast Cards
- Layout: Five cards with dark body, title tab, temperature tab, and optional action elements
- Data binding: Day label, min/max temperatures, condition icons, and action bindings
- Actions: Each card can call different Home Assistant services or scripts
- Tabs: Title and temperature tabs are factorized and reused across cards

```mermaid
classDiagram
class WeatherDaySlot {
+lv_obj_t* day_lbl
+lv_obj_t* max_lbl
+lv_obj_t* min_lbl
+lv_obj_t* icon_l1
+lv_obj_t* icon_l2
+lv_obj_t* action_btn
+lv_obj_t* action_icon1
+lv_obj_t* action_icon2
+lv_obj_t* extra_btn
}
class DayForecastData {
+string nom_jour
+string condition
+float tmin
+float tmax
+bool est_repos
+bool est_dimanche
+bool est_passe
+string heures_ouverture
}
WeatherDaySlot --> DayForecastData : "renders"
```

**Diagram sources**
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.h:70-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L70-L81)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.h:16-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L16-L35)
- [tab5_custom.h:70-81](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L70-L81)

### Swipe Navigation and Pagination Bar
- Gesture handling: Detects swipe direction and vertical region to paginate forecast views
- Page mapping: Pages 0–1 for hourly, pages 2–4 for daily; left/right navigation loops within daily pages and crosses layers with animation
- Pagination bar: Updates width and opacity to indicate current page
- Central panel title: Updates page title contextually

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL"
participant Logic as "handle_swipe_gesture"
participant Apply as "apply_forecast_page"
participant UI as "Pagination & Title"
User->>LVGL : Swipe
LVGL->>Logic : dir, pt_y
Logic->>Logic : Compute new page (wrap rules)
Logic->>Apply : old_page, new_page, dir
Apply->>UI : Update pbars[i] width/opacity
Apply->>UI : Update central page title
Note over Logic,UI : If layer changes, animate horizontal swipe
```

**Diagram sources**
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

**Section sources**
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

### Color-Coded Temperature Visualization
- Temperature color mapping: Uses thresholds and gradients to map values to colors (cold blues, neutral purples, warm reds)
- Markup rendering: Uses LVGL markup to embed color codes directly in labels
- Past days: Dimmed and placeholders used for past dates

```mermaid
flowchart TD
T["Temperature value"] --> CheckNaN{"Is NaN?"}
CheckNaN --> |Yes| Nan["Return NaN color"]
CheckNaN --> |No| Range{"Range check"}
Range --> |<= -12| AlertRed["Alert red"]
Range --> |-12..0| BlueGrad["Blue gradient"]
Range --> |0..14| PurpleGrad["Purple gradient"]
Range --> |14..24| WarmGrad["Warm gradient"]
Range --> |>24| RedGrad["Red gradient"]
BlueGrad --> Render["Render with markup"]
PurpleGrad --> Render
WarmGrad --> Render
RedGrad --> Render
AlertRed --> Render
Nan --> Render
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:477-515](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L477-L515)
- [tab5_custom.cpp:549-553](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L549-L553)

**Section sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:477-515](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L477-L515)
- [tab5_custom.cpp:549-553](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L549-L553)

### Weather Icons and Alerts
- Icon mapping: Maps Home Assistant weather states to layered icons (e.g., sun behind cloud, rain under cloud)
- Animation: Optional roll-in animation for icon changes to provide subtle feedback
- Alerts: Vigilance alerts and info banners integrated into the central panel; dismissible locally

```mermaid
flowchart TD
State["Weather state"] --> Map{"Map to icon set"}
Map --> L1["Layer 1 icon"]
Map --> L2{"Overlay needed?"}
L2 --> |Yes| L2Icon["Layer 2 icon with offset"]
L2 --> |No| SkipL2["Hide layer 2"]
L1 --> Animate{"Condition changed?"}
L2Icon --> Animate
SkipL2 --> Animate
Animate --> RollIn["Animate roll-in if changed"]
```

**Diagram sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:488-493](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L493)
- [tab5_custom.cpp:565-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L567)

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:488-493](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L493)
- [tab5_custom.cpp:565-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L567)

### Responsive Card Layouts and Dynamic Font Scaling
- Glassmorphism theme: Semi-transparent backgrounds, gradients, and borders create depth without heavy resources
- Fonts: Multiple Roboto and icon fonts sized for readability across different content densities
- Templates: Reusable templates allow consistent spacing and sizing across cards

**Section sources**
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)

### Integration with Home Assistant Entities
- Actions: Day cards include buttons that call Home Assistant services/scripts (e.g., lights, shutters, devices)
- Data: Bulk payloads from Home Assistant populate daily and hourly forecasts
- Temporary planning: Tapping min/max shows a temporary planning overlay derived from daily data

**Section sources**
- [forecast_daily.yaml:48-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L255)
- [forecast_day_temp_tab.yaml:18-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L18-L38)
- [tab5_custom.cpp:339-435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L435)

## Dependency Analysis
- YAML components depend on styles and fonts defined in the styles file
- C++ logic depends on global state and LVGL widget references
- Daily and hourly layers share common refresh functions and icon/color utilities
- Gesture handling coordinates layer visibility, data refresh, and pagination updates

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> Hourly["forecast_hourly.yaml"]
Styles --> Daily["forecast_daily.yaml"]
Hourly --> HourCard["forecast_hour_card.yaml"]
Daily --> DayTitle["forecast_day_title_tab.yaml"]
Daily --> DayTemp["forecast_day_temp_tab.yaml"]
Globals["tab5-globals.yaml"] --> Logic["tab5_custom.cpp"]
HourCard --> Logic
DayTitle --> Logic
DayTemp --> Logic
Logic --> Hourly
Logic --> Daily
```

**Diagram sources**
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5-styles.yaml:300-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L300-L478)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Performance Considerations
- In-place parsing: Bulk payloads are parsed using stack buffers and strtok_r to avoid heap fragmentation and excessive string allocations
- Memory limits: Payloads are rejected if too large to prevent out-of-memory errors
- Conditional icon updates: Icon roll animations only trigger when the condition actually changes, reducing unnecessary repaints
- Short animations: Animation durations and offsets are tuned to minimize repaint cost and perceived latency
- Template reuse: Reusing templates reduces widget creation overhead and keeps layout consistent

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Swipe not paging: Ensure swipe occurs in the forecast region (y >= threshold); otherwise LVGL may consume it as scroll
- No data updates: Verify bulk payload length and parsing; oversized payloads are rejected to protect memory
- Icons not changing: Check condition change detection; identical conditions skip animations and redraws
- Pagination bar not updating: Confirm apply_forecast_page is called and pbars array is correctly referenced

**Section sources**
- [tab5_custom.cpp:1195-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1236)
- [tab5_custom.cpp:339-345](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L345)
- [tab5_custom.cpp:447-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L447-L452)
- [tab5_custom.cpp:1182-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1182-L1193)

## Conclusion
The weather forecast system delivers a responsive, visually rich interface with efficient data handling and smooth interactions. Its dual-layer design supports both hourly and daily forecasts with intuitive swipe navigation, color-coded temperatures, and integrated Home Assistant actions. Careful attention to memory usage, conditional updates, and optimized animations ensures reliable performance on constrained hardware while maintaining a polished user experience.