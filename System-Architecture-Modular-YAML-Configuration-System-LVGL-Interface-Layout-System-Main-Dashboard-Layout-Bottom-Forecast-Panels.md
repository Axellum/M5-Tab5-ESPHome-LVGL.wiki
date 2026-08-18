# Bottom Forecast Panels

<cite>
**Referenced Files in This Document**
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the bottom forecast panels system that presents a dual-panel layout: hourly forecasts on the left and daily forecasts on the right. It covers swipe gestures, navigation controls, color-coded temperatures, weather icons, precipitation indicators, data integration from Home Assistant, caching mechanisms, responsive scaling, configuration options, and performance optimizations for smooth scrolling and efficient rendering.

## Project Structure
The forecast UI is composed of LVGL YAML components under Tab5/ui_components, with runtime logic in C++ and shared globals/styles in YAML. The key files are:
- Hourly panel container and card template
- Daily panel cards and reusable tabs (title and temperature)
- Global state variables controlling page index and visibility
- Styles defining colors, fonts, and glassmorphism effects
- C++ logic for parsing forecast data, updating UI, handling swipes, and animations

```mermaid
graph TB
subgraph "Hourly Panel"
H0["forecast_hourly.yaml"]
HC["forecast_hour_card.yaml"]
end
subgraph "Daily Panel"
D0["forecast_daily.yaml"]
DT["forecast_day_title_tab.yaml"]
DD["forecast_day_temp_tab.yaml"]
end
G["tab5-globals.yaml"]
S["tab5-styles.yaml"]
C["tab5_custom.cpp"]
H0 --> HC
D0 --> DT
D0 --> DD
G --> C
S --> C
C --> H0
C --> D0
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)

## Core Components
- Hourly panel: A container layer showing five hour cards, each templated to display time, temperature, precipitation amount, and weather icon. Cards are positioned horizontally and updated by refresh_hourly_forecast().
- Daily panel: Five day cards with title and temperature tabs, plus per-card actions and side icons. Updated by refresh_daily_forecast().
- Shared templates: Title and temperature tabs are reused across daily cards to reduce duplication.
- Globals: forecast_page_index drives which panel/page is visible; other flags control visibility and behavior.
- Styles: Glassmorphism theme with consistent colors for temperatures (hot/cold), precipitation, and inactive states.

Key responsibilities:
- Rendering: LVGL widgets define layout and visual elements.
- Data binding: C++ functions map parsed forecast data to widget labels and icons.
- Interaction: Swipe gestures navigate between hourly/daily pages and within each group.
- Theming: Colors and fonts are centralized in styles.

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Architecture Overview
The system integrates Home Assistant forecast data into LVGL-based panels at the bottom of the screen. C++ parses bulk payloads into arrays, then updates UI slots via dedicated refresh functions. Swipes change pages and toggle between hourly and daily layers with animated transitions.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant FW as "ESP32 Firmware"
participant PARSER as "Data Parser"
participant RENDER as "Forecast Renderers"
participant LVGL as "LVGL UI"
HA->>FW : Push bulk payload (hours/days)
FW->>PARSER : parse_and_update_heures_bulk / parse_and_update_jours_bulk
PARSER-->>FW : cal_heures_data[] / cal_jours_data[]
FW->>RENDER : apply_forecast_page()
alt Switching layers (hourly <-> daily)
RENDER->>RENDER : refresh_hourly_forecast() or refresh_daily_forecast()
RENDER->>LVGL : animate_swipe_horizontal()
else Same layer
RENDER->>LVGL : refresh_*_forecast() directly
end
LVGL-->>User : Updated panels with temps, icons, precip
```

**Diagram sources**
- [tab5_custom.cpp:326-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L326-L388)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

## Detailed Component Analysis

### Hourly Panel (Left)
- Layout: Container with five identical cards placed at fixed x positions. Each card shows:
  - Time label
  - Temperature with color based on value
  - Precipitation indicator (amount in mm when > 0, otherwise dash)
  - Weather icon using layered labels for animation
- Data binding: refresh_hourly_forecast maps cal_heures_data entries to slot labels and icons. Visual order is reversed relative to data indices to show nearest hours first.
- Visibility: Hidden/shown via apply_forecast_page depending on current page.

```mermaid
flowchart TD
Start(["refresh_hourly_forecast"]) --> Loop["For i in 0..4"]
Loop --> MapIdx["idx = page*5 + (4-i)"]
MapIdx --> BindTime["Set time label"]
BindTime --> TempColor["Compute temp color"]
TempColor --> SetTemp["Set temp label with markup"]
SetTemp --> Precip{"pluvio > 0?"}
Precip --> |Yes| ShowPrecip["Show amount 'X.Xmm' with precip color"]
Precip --> |No| HidePrecip["Show '-' with inactive color"]
ShowPrecip --> Icon["Update weather icon"]
HidePrecip --> Icon
Icon --> Next["Next i"]
Next --> |More| Loop
Next --> |Done| End(["Done"])
```

**Diagram sources**
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

### Daily Panel (Right)
- Layout: Five day cards with:
  - Title tab (day name/date)
  - Temperature tab (min/max with color coding)
  - Action buttons and side icons specific to each card
  - Weather icons with layered labels for animation
- Data binding: refresh_daily_forecast sets titles, min/max labels, colors, and icons. Day names are colored based on context (today, weekend, early shift, past).
- Interactions: Temperature tab buttons open temporary planning overlays for the selected day.

```mermaid
classDiagram
class WeatherDaySlot {
+label day_lbl
+label max_lbl
+label min_lbl
+label icon_l1
+label icon_l2
+button action_btn
+label action_icon1
+label action_icon2
+button extra_btn
}
class WeatherHourSlot {
+label time_lbl
+label temp_lbl
+label prob_lbl
+label icon_l1
+label icon_l2
}
class DayForecastData {
+string nom_jour
+float tmin
+float tmax
+bool est_repos
+bool est_dimanche
+bool est_passe
+string heures_ouverture
}
class HourForecastData {
+string heure_texte
+float temp
+float pluvio
+string condition
}
WeatherDaySlot --> DayForecastData : "binds"
WeatherHourSlot --> HourForecastData : "binds"
```

**Diagram sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

### Navigation and Swipe Gestures
- Pages:
  - Hourly pages: 0 and 1 (two groups of 5 hours)
  - Daily pages: 2, 3, 4 (three groups of 5 days)
- Default/main page: Page 2 (daily J0-J4)
- Gesture handling: handle_swipe_gesture updates forecast_page_index and calls apply_forecast_page to switch layers/pages with animations.
- Layer switching: Horizontal swipe animation with crossfade between hourly and daily layers; intra-layer paging updates instantly.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL gesture"
participant SWIPE as "handle_swipe_gesture"
participant PAGE as "apply_forecast_page"
participant R1 as "refresh_daily_forecast"
participant R2 as "refresh_hourly_forecast"
participant ANIM as "animate_swipe_horizontal"
User->>LVGL : Swipe
LVGL->>SWIPE : dir, pt_y, forecast_page_index
SWIPE->>PAGE : old_page, new_page, dir
alt Layer change
PAGE->>R1 or R2 : Refresh data
PAGE->>ANIM : Animate horizontal swipe
else Same layer
PAGE->>R1 or R2 : Refresh data immediately
end
PAGE-->>LVGL : Update pagination dots and central panel
```

**Diagram sources**
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)
- [tab5_custom.cpp:1195-1200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1200)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

**Section sources**
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)
- [tab5_custom.cpp:1195-1200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1195-L1200)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

### Color-Coded Temperatures and Precipitation Indicators
- Temperatures:
  - Max/min labels use dynamic color computed from values (hot vs cold).
  - Markup enables inline color spans; text color set to primary for contrast.
- Precipitation:
  - When pluvio > 0, displays amount in mm with a distinct precip color; otherwise shows a dash with an inactive color.
- Icons:
  - Weather conditions mapped to layered labels; roll-in animation triggered only when condition changes.

**Section sources**
- [tab5_custom.cpp:477-515](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L477-L515)
- [tab5_custom.cpp:549-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L549-L567)
- [tab5-styles.yaml:31-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L31-L34)

### Integration with Weather Data Sources
- Bulk payloads from Home Assistant are parsed into arrays:
  - Hours: idx, time, condition, temp, pluvio
  - Days: idx, day name, condition, tmin, tmax, flags, opening hours
- Parsing enforces payload size limits and uses stack buffers to avoid heap overhead.
- Data is consumed by refresh functions to update UI slots.

**Section sources**
- [tab5_custom.cpp:326-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L326-L388)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Forecast Caching Mechanisms
- Icon change cache:
  - Static caches track last condition per tile to avoid unnecessary icon updates and animations.
  - Animations are suppressed on initial boot fill to prevent redundant repaints.
- Roll suppression flag:
  - During layer transitions, icon roll animations are temporarily disabled to avoid visual noise and double repaints.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:1154-1165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1154-L1165)

### Responsive Scaling Across Screen Sizes
- Dimensions:
  - Panels and cards use fixed pixel sizes defined in YAML (width/height/x/y).
  - Fonts and icon glyphs are sized for the target resolution.
- Styling:
  - Glassmorphism style tokens ensure consistent visuals regardless of content width.
- Note: No dynamic resizing logic was found; layout relies on fixed dimensions appropriate for the device.

**Section sources**
- [forecast_hourly.yaml:8-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L16)
- [forecast_daily.yaml:17-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L25)
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)

### Configuration Options
- Forecast time ranges:
  - Pages are grouped in blocks of 5 (hours/days). Two hourly pages and three daily pages are supported.
  - Default main page is daily J0-J4.
- Temperature units:
  - Labels include degree symbols; no unit toggle found in referenced files.
- Panel visibility:
  - Layers hidden/shown via apply_forecast_page based on current page index.
  - forecast_page_index global controls active panel/page.

**Section sources**
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

## Dependency Analysis
- UI components depend on:
  - Styles for colors/fonts
  - Globals for page index and state
  - C++ renderers for data binding and interactions
- C++ depends on:
  - Parsed forecast data arrays
  - LVGL APIs for labels, buttons, animations
  - Home Assistant services for actions embedded in daily cards

```mermaid
graph LR
YAML_UI["YAML UI Components"] --> LVGL["LVGL Runtime"]
STYLES["tab5-styles.yaml"] --> LVGL
GLOBALS["tab5-globals.yaml"] --> LOGIC["tab5_custom.cpp"]
LOGIC --> LVGL
LOGIC --> YAML_UI
LOGIC --> DATA["Forecast Arrays"]
```

**Diagram sources**
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5-styles.yaml:321-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L321-L419)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

## Performance Considerations
- Efficient updates:
  - Icon change detection avoids redundant renders and animations.
  - Layer transitions disable icon rolls to prevent double repaints.
- Memory usage:
  - Parsing uses stack buffers and in-place tokenization to minimize heap allocations.
- Rendering:
  - Reusable templates reduce object count.
  - Inline markup used judiciously to enable selective recoloring.
- Interaction:
  - Intra-layer paging updates instantly without animations for responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Icons not animating:
  - Ensure condition strings differ; identical payloads skip animations by design.
- Incorrect page visibility:
  - Verify forecast_page_index and that apply_forecast_page toggles layer flags correctly.
- Precipitation not shown:
  - Check pluvio values; amounts are displayed only when > 0.
- Payload too large:
  - Parsing rejects oversized payloads to prevent memory issues; adjust upstream data size.

**Section sources**
- [tab5_custom.cpp:438-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L438-L452)
- [tab5_custom.cpp:336-347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L336-L347)
- [tab5_custom.cpp:555-563](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L555-L563)
- [tab5_custom.cpp:1141-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1141-L1193)

## Conclusion
The bottom forecast panels provide a clear, interactive view of hourly and daily weather information with smooth navigation and optimized rendering. The system leverages reusable UI templates, centralized styling, and efficient data binding to deliver responsive performance. Configuration is centered around page indexing and visibility, while caching and smart updates keep interactions fluid.