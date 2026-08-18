# Weather System

<cite>
**Referenced Files in This Document**
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_alerts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml)
- [tab5_calendar.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml)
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
This document explains the Tab5 weather system that provides a swipeable multi-window forecast display and alert management integrated with Home Assistant. It covers:
- A 5-window swipe interface: hourly forecasts (windows 1–2, each showing 5 time slots for a total of 15 hours) and daily forecasts (windows 3–5, each showing 5 days for a total of 15 days).
- Data structures for compressed weather payloads, temperature color-coding, rainfall visualization, and condition icon rendering.
- Integration with Home Assistant weather entities, Météo-France vigilance alerts, and automatic window cycling.
- The central rotating card that shows weather alerts, short-term rain graphs, and a 3-day calendar recap.
- Refresh mechanisms, caching strategies, and offline behavior when data is unavailable.
- Customization options for weather sources, alert thresholds, and display preferences.

## Project Structure
The weather UI is built from LVGL components and ESPHome YAML templates, with C++ logic handling parsing, state, and rendering.

- Hourly forecast container composes five identical cards via a template, positioned horizontally to show 5 time slots per page.
- Daily forecast defines five day cards with shared title and temperature tabs, plus per-card actions.
- C++ code parses bulk payloads, updates global slot arrays, renders icons and temperatures, and drives swipe navigation and central card rotation.
- Home Assistant packages provide alert queues, dismissal tracking, and calendar integration used by the central card and planning overlays.

```mermaid
graph TB
subgraph "LVGL UI"
H["Hourly Container<br/>forecast_hourly.yaml"]
HC["Hour Card Template<br/>forecast_hour_card.yaml"]
D["Daily Container<br/>forecast_daily.yaml"]
DT["Day Tabs<br/>forecast_day_temp_tab.yaml"]
end
subgraph "ESPHome Logic"
C["C++ Core<br/>tab5_custom.cpp"]
API["API Services<br/>tab5-api-logic.yaml"]
G["Globals<br/>tab5-globals.yaml"]
end
subgraph "Home Assistant"
A["Alerts & Dismiss<br/>tab5_alerts.yaml"]
CAL["Calendar Scripts<br/>tab5_calendar.yaml"]
end
H --> C
D --> C
HC --> C
DT --> C
API --> C
A --> C
CAL --> C
G --> C
```

**Diagram sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:200-600](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L200-L600)
- [tab5-api-logic.yaml:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L200)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:200-600](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L200-L600)
- [tab5-api-logic.yaml:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L200)
- [tab5-globals.yaml:1-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L1-L236)
- [tab5_alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)

## Core Components
- Swipeable forecast pages:
  - Hourly windows (page indices < 2): two pages × 5 cards = 15 hourly slots. Each card shows time, temperature, and precipitation probability or amount.
  - Daily windows (page indices ≥ 2): three pages × 5 cards = 15 daily slots. Each card shows day label, min/max temperatures, and weather icons.
- Central rotating card:
  - Displays weather alerts, short-term rain graphs, and a 3-day calendar recap.
  - Driven by globals and HA scripts; toggled by user interactions and timers.
- Alert management:
  - Aggregates Météo-France vigilance levels and other Home Assistant alerts.
  - Supports dismissal persistence and cleanup routines.
- Calendar integration:
  - Supplies work hours, holidays, school vacations, appointments, and anniversaries for planning overlays and central card summaries.

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [tab5-alerts.yaml:1-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L1-L172)
- [tab5_calendar.yaml:1-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L1-L342)

## Architecture Overview
The system uses a push-based architecture: Home Assistant pushes compact payloads to ESPHome services, which parse them into in-memory structures and update LVGL widgets through centralized C++ helpers.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant API as "ESPHome API<br/>tab5-api-logic.yaml"
participant CPP as "C++ Core<br/>tab5_custom.cpp"
participant LV as "LVGL UI"
participant GA as "Globals<br/>tab5-globals.yaml"
HA->>API : tab5_maj_previsions_heures_bulk(payload)
API->>CPP : parse_and_update_heures_bulk(payload)
CPP-->>GA : g_hour_slots[], cal_heures_data[]
API->>CPP : refresh_hourly_forecast(slots, page_index, fonts)
CPP->>LV : Update labels, icons, colors
HA->>API : tab5_maj_previsions_jours_bulk(payload)
API->>CPP : parse_and_update_jours_bulk(payload)
CPP-->>GA : g_day_slots[], cal_jours_data[]
API->>CPP : refresh_daily_forecast(slots, page_index, fonts)
CPP->>LV : Update labels, icons, colors
Note over HA,CPP : Alerts and calendar data are pushed separately and consumed by the central card.
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:338-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L569)
- [tab5-globals.yaml:63-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L144)

## Detailed Component Analysis

### Swipeable Forecast Interface (Hourly and Daily)
- Hourly view:
  - Five cards per page, each representing one hour.
  - Left-to-right visual order corresponds to decreasing index mapping so the newest hour appears on the rightmost card.
  - Each card displays time, temperature (color-coded), and precipitation indicator.
- Daily view:
  - Five cards per page, each representing one day.
  - Shared title and temperature tabs factorized across cards.
  - Per-card action buttons trigger Home Assistant services (e.g., lights, shutters, devices).

```mermaid
flowchart TD
Start(["Forecast Page Render"]) --> CheckPage{"Page Index"}
CheckPage --> |< 2| Hourly["Render Hourly Cards<br/>forecast_hourly.yaml"]
CheckPage --> |≥ 2| Daily["Render Daily Cards<br/>forecast_daily.yaml"]
Hourly --> MapSlots["Map page*5 + (4-i) to data index"]
Daily --> MapSlots
MapSlots --> UpdateIcons["update_meteo_icon()"]
UpdateIcons --> ColorTemp["get_temperature_color()"]
ColorTemp --> ShowPrecip["Show precipitation if > 0"]
ShowPrecip --> End(["UI Updated"])
```

**Diagram sources**
- [forecast_hourly.yaml:18-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L26)
- [forecast_daily.yaml:27-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L27-L262)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Compressed Weather Payloads and Data Structures
- Hourly payload format:
  - Semicolon-separated records; each record contains fields separated by pipe characters.
  - Fields include index, time text, condition, temperature, and precipitation amount.
- Daily payload format:
  - Semicolon-separated records; each record contains fields separated by pipe characters.
  - Fields include day index, name, condition, min/max temps, flags (rest day, Sunday, past), and work hours range.
- In-memory structures:
  - Global arrays hold parsed data for 15 hourly and 15 daily slots.
  - Slot structs link LVGL widget references to enable efficient updates.

```mermaid
classDiagram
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
class HourForecastData {
+string heure_texte
+string condition
+float temp
+float pluvio
}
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
class WeatherHourSlot {
+lv_obj_t* time_lbl
+lv_obj_t* temp_lbl
+lv_obj_t* prob_lbl
+lv_obj_t* icon_l1
+lv_obj_t* icon_l2
}
WeatherDaySlot --> DayForecastData : "renders"
WeatherHourSlot --> HourForecastData : "renders"
```

**Diagram sources**
- [tab5_custom.cpp:162-166](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L162-L166)
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_custom.cpp:338-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L436)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Temperature Color-Coding Algorithm
- Temperature color mapping:
  - Very cold values map to red.
  - Sub-zero to near-zero transitions use blue-to-white gradients.
  - Comfortable ranges use white-to-green gradients.
  - Warm to hot ranges transition green to red.
- Humidity color mapping:
  - Low humidity maps to red.
  - Mid-range humidity uses desaturated tones.
  - High humidity maps to wet blue tones.

```mermaid
flowchart TD
TStart(["Input Temperature"]) --> CheckNaN{"Is NaN?"}
CheckNaN --> |Yes| NAN["Return NaN color"]
CheckNaN --> |No| Cold{"≤ -12°C?"}
Cold --> |Yes| Red["Return ALERT_RED"]
Cold --> |No| Zero{"≤ 0°C?"}
Zero --> |Yes| BlueWhite["Interpolate blue→white"]
Zero --> |No| Comfort{"≤ 14°C?"}
Comfort --> |Yes| WhiteGreen["Interpolate white→green"]
Comfort --> |No| Hot{"≤ 24°C?"}
Hot --> |Yes| GreenRed["Interpolate green→red"]
Hot --> |No| HotMax["Cap and interpolate to red"]
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

**Section sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)

### Rainfall Visualization
- Precipitation display:
  - If precipitation value is greater than zero, show the amount in millimeters with a dedicated color.
  - Otherwise, show a neutral placeholder.
- Probability vs amount:
  - The hourly card shows either a percentage or an amount depending on source data; current implementation favors amount when present.

```mermaid
flowchart TD
PStart(["Hourly Slot"]) --> ReadPrecip["Read pluvio"]
ReadPrecip --> HasPrecip{"pluvio > 0?"}
HasPrecip --> |Yes| ShowAmount["Format 'X.Xmm' and set precipitation color"]
HasPrecip --> |No| ShowPlaceholder["Set '-' and neutral color"]
ShowAmount --> PEnd(["Update Label"])
ShowPlaceholder --> PEnd
```

**Diagram sources**
- [forecast_hour_card.yaml:50-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L50-L73)
- [tab5_custom.cpp:555-563](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L555-L563)

**Section sources**
- [forecast_hour_card.yaml:50-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L50-L73)
- [tab5_custom.cpp:555-563](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L555-L563)

### Condition Icon Rendering
- Mapping of Home Assistant weather states to layered icons:
  - Clear night, cloudy, fog, sunny, partly cloudy (with sun/moon overlay), hail/snowy-rain, lightning/thunder, pouring/rainy/snowy, windy variants.
- Layering and sizing:
  - Primary icon always visible; secondary icon optionally overlaid behind or offset.
  - Scaling ratio applied for card vs main contexts to maintain pixel-perfect alignment.
- Animation:
  - Staggered roll-in animation triggered only when the condition changes since last render.

```mermaid
flowchart TD
IStart(["Weather State"]) --> MapState["Map to primary/secondary icons"]
MapState --> SetPrimary["Set primary icon text, color, font"]
SetPrimary --> Secondary{"Has secondary?"}
Secondary --> |Yes| Overlay["Position, scale, and set secondary icon"]
Secondary --> |No| HideSecondary["Hide secondary layer"]
Overlay --> Animate{"Condition changed?"}
HideSecondary --> Animate
Animate --> |Yes| RollIn["Animate roll-in with stagger"]
Animate --> |No| Skip["Skip animation"]
```

**Diagram sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:442-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L442-L452)
- [tab5_custom.cpp:488-493](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L493)
- [tab5_custom.cpp:565-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L567)

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:442-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L442-L452)
- [tab5_custom.cpp:488-493](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L493)
- [tab5_custom.cpp:565-567](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L565-L567)

### Integration with Home Assistant Weather Entities and Alerts
- Weather data ingestion:
  - ESPHome services receive bulk payloads and call C++ parsers to update global slot arrays.
  - After parsing, refresh functions update LVGL widgets and central card titles.
- Alert processing:
  - Météo-France vigilance levels are included in alert aggregation.
  - Dismissal persists across sessions and cleans up obsolete entries periodically.
- Calendar integration:
  - Scripts compute bitmask codes and work hours for calendar months and detailed day views.
  - Central card uses this data to build planning overlays and recaps.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant AL as "Alerts Package<br/>tab5_alerts.yaml"
participant CL as "Calendar Package<br/>tab5_calendar.yaml"
participant API as "ESPHome API<br/>tab5-api-logic.yaml"
participant CPP as "C++ Core<br/>tab5_custom.cpp"
HA->>AL : Push alerts / dismiss events
AL-->>HA : Persist dismissed IDs and triggers
HA->>CL : Request month/day details
CL-->>HA : Build codes/heures/details
HA->>API : tab5_maj_previsions_heures_bulk / jours_bulk
API->>CPP : Parse and refresh forecasts
CPP-->>HA : Central card updates (alerts, rain, calendar)
```

**Diagram sources**
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

**Section sources**
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:454-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L569)

### Automatic Window Cycling and Swipe Navigation
- Swipe gesture handling:
  - Swipes within the forecast area toggle between hourly and daily pages.
  - Default return page is the daily main page (J0–J4).
- Globals:
  - forecast_page_index controls visibility and active window group.
  - Planning overlay state and central panel context manage temporary overlays and rotations.

```mermaid
flowchart TD
SStart(["Swipe Gesture"]) --> DetectY{"Within forecast area?"}
DetectY --> |No| Ignore["Ignore gesture"]
DetectY --> |Yes| TogglePage["Toggle forecast_page_index"]
TogglePage --> UpdateUI["Refresh hourly/daily based on page"]
UpdateUI --> ReturnMain{"Auto-return to main?"}
ReturnMain --> |Yes| Main["Set to daily main page"]
ReturnMain --> |No| Keep["Keep current page"]
```

**Diagram sources**
- [tab5-globals.yaml:63-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L144)
- [tab5_custom.cpp:571-580](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L580)

**Section sources**
- [tab5-globals.yaml:63-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L144)
- [tab5_custom.cpp:571-580](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L571-L580)

### Central Rotating Card Functionality
- Displays:
  - Weather alerts (including Météo-France vigilance).
  - Short-term rain graphs derived from upcoming hourly data.
  - 3-day calendar recap using calendar scripts and bitmask codes.
- Interactions:
  - Temporary planning overlays triggered by tapping min/max on daily cards.
  - Dismiss actions propagate to Home Assistant to persist user choices.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL UI"
participant CPP as "C++ Core"
participant HA as "Home Assistant"
User->>UI : Tap min/max on daily card
UI->>CPP : show_temporary_planning(jour, ...)
CPP->>HA : Fetch calendar details (if needed)
HA-->>CPP : Return lines (holidays, work, RDV, anniv)
CPP->>UI : Update planning overlay
User->>UI : Dismiss alert
UI->>HA : Trigger tab5_dismiss_alert
HA-->>UI : Update rotator content
```

**Diagram sources**
- [forecast_day_temp_tab.yaml:18-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L18-L38)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

**Section sources**
- [forecast_day_temp_tab.yaml:18-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L18-L38)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:223-342](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L223-L342)

## Dependency Analysis
- UI components depend on C++ helpers for all LVGL updates.
- C++ core depends on globals for cross-component state.
- Home Assistant packages supply alert and calendar data consumed by the central card and planning overlays.
- API services act as the bridge between HA and C++ logic.

```mermaid
graph LR
UI["LVGL UI"] --> CORE["C++ Core"]
CORE --> GLOBALS["Globals"]
CORE --> API["ESPHome API"]
API --> CORE
HA_ALERTS["HA Alerts"] --> CORE
HA_CALENDAR["HA Calendar"] --> CORE
```

**Diagram sources**
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:63-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L144)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

**Section sources**
- [tab5_custom.cpp:27-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L27-L32)
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-globals.yaml:63-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L144)
- [tab5_alerts.yaml:15-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L15-L86)
- [tab5_calendar.yaml:34-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L34-L222)

## Performance Considerations
- Memory efficiency:
  - Parsing uses stack buffers and in-place tokenization to avoid heap fragmentation.
  - Payload length checks prevent out-of-memory conditions.
- Rendering optimization:
  - Icon change detection avoids unnecessary animations and redraws.
  - Staggered animations reduce perceived latency without excessive invalidation.
- HA load reduction:
  - Unavailable entity count computed once every 2 minutes instead of per push.
  - Calendar queries bounded to relevant date windows to minimize event retrieval.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No weather data displayed:
  - Verify ESPHome API connection and service calls are reaching the device.
  - Check payload lengths and logs for rejection due to size limits.
- Incorrect icons or colors:
  - Ensure Home Assistant weather states match expected mappings.
  - Confirm LVGL fonts and styles are initialized before updates.
- Alerts not dismissing:
  - Confirm Home Assistant automation triggers and input_text updates.
  - Check periodic cleanup job runs at scheduled times.
- Calendar overlay issues:
  - Validate calendar script outputs and payload formats.
  - Ensure firmware has received required keys and handles empty details gracefully.

**Section sources**
- [tab5_custom.cpp:338-344](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L338-L344)
- [tab5_alerts.yaml:120-172](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_alerts.yaml#L120-L172)
- [tab5_calendar.yaml:217-222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/packages/tab5_calendar.yaml#L217-L222)

## Conclusion
The Tab5 weather system combines a swipeable multi-window forecast interface with robust alert management and calendar integration. Its design emphasizes memory efficiency, minimal network overhead, and clear separation between UI, logic, and data sources. Users can customize weather sources, alert thresholds, and display preferences through Home Assistant configurations while relying on a resilient ESPHome backend to keep the interface responsive and informative.

[No sources needed since this section summarizes without analyzing specific files]