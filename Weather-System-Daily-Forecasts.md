# Daily Forecasts

<cite>
**Referenced Files in This Document**
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the daily weather forecast system that displays 15 days across a swipeable 5-window interface (three pages of five days each). Each card shows:
- A title tab with the day label
- A temperature tab with min/max temperatures and a tap to show temporary planning
- An action area with weather icons and an actionable button for smart home controls

The system integrates with Home Assistant to control devices such as a PC, roller shutters, bedroom lights, living room lights, and desk LEDs. It also includes a robust weather icon rendering system with multiple layers for complex conditions, formatted temperature display, and automatic cycling back to the main forecast page after user interactions.

## Project Structure
The daily forecast UI is composed of reusable components and a central C++ logic layer:
- forecast_daily.yaml defines the 5-card row layout, including per-card actions and shared tabs
- forecast_day_title_tab.yaml and forecast_day_temp_tab.yaml are included templates for each card’s top and bottom tabs
- tab5_custom.cpp implements parsing, icon rendering, temperature formatting, swipe handling, and refresh logic
- tab5-globals.yaml holds shared state like the current forecast page index
- tab5-lvgl.yaml wires gesture events to the swipe handler
- docs/screens.md documents the per-card quick actions and shutter behavior

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>Gesture handler"] --> B["tab5_custom.cpp<br/>handle_swipe_gesture()"]
B --> C["refresh_daily_forecast()<br/>update_meteo_icon()"]
C --> D["forecast_daily.yaml<br/>5 cards + tabs"]
D --> E["Home Assistant services<br/>scripts / light.toggle"]
B --> F["tab5-globals.yaml<br/>forecast_page_index"]
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Core Components
- Swipeable 5-day windows: Three pages cycle through 15 days; left/right gestures navigate between hourly and daily pages with specific wrap rules
- Card-based layout: Each card has a dark body, three-layer weather icons, and an invisible action button overlaid on the icon area
- Three-tab system: Title tab (day label), Temperature tab (min/max temps and planning trigger), Action area (per-card HA control)
- Weather icon rendering: Multi-layer icons with background/foreground positioning and scaling for card vs. main views
- Temperature formatting: Color-coded min/max values using LVGL markup and pass/future/past styling
- Action button logic: Per-card Home Assistant service calls or scripts, including shutter direction toggling and light popups
- Data parsing: Compressed payloads parsed in-place to update 15-day and hourly forecasts without heap fragmentation
- Automatic cycling: Idle timeout returns to the main forecast page (daily J0–J4)

**Section sources**
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [forecast_daily.yaml:28-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L262)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Architecture Overview
The system uses a layered architecture:
- LVGL UI layer declares widgets and includes reusable templates
- Gesture input triggers C++ handlers that compute new pages and refresh data
- C++ logic parses compressed payloads into arrays and updates LVGL via helper functions
- Home Assistant integration occurs via service calls from YAML actions or scripts

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Layer"
participant Handler as "handle_swipe_gesture()"
participant Refresh as "refresh_daily_forecast()"
participant Icons as "update_meteo_icon()"
participant HA as "Home Assistant"
User->>LVGL : Swipe gesture (left/right)
LVGL->>Handler : Direction + Y position
Handler->>Handler : Compute new page (hourly/daily)
Handler->>Refresh : Apply page and slots
Refresh->>Icons : Render multi-layer icons
Refresh-->>LVGL : Update labels, colors, visibility
Note over Handler,Refresh : Page index stored in globals
User->>LVGL : Tap action button on card
LVGL->>HA : Service call/script execution
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [forecast_daily.yaml:48-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L255)

## Detailed Component Analysis

### Swipeable 5-Day Windows
- Pages: Hourly pages (0–1) and daily pages (2–4); daily pages show 5 days per window covering 15 days total
- Navigation: Left/right gestures adjust the page index with specific wrapping rules; daily pages loop within themselves when swiping left, and right traversal wraps to the start of daily pages
- Visibility: Only daily page 2 (J0–J4) shows action buttons; other daily pages hide them
- Auto-return: After idle time, the system resets to the main daily page

```mermaid
flowchart TD
Start(["Swipe Detected"]) --> CheckY["Check Y >= threshold"]
CheckY --> |No| Ignore["Ignore gesture"]
CheckY --> |Yes| Dir{"Direction"}
Dir --> |Left| CalcLeft["page = (page >= 4) ? 2 : page + 1"]
Dir --> |Right| CalcRight["page = (page <= 0) ? 2 : page - 1"]
CalcLeft --> SetPage["Set forecast_page_index"]
CalcRight --> SetPage
SetPage --> Apply["apply_forecast_page()"]
Apply --> Refresh["refresh_daily/hourly"]
Refresh --> End(["UI Updated"])
```

**Diagram sources**
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)

**Section sources**
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

### Card-Based Layout and Tabs
- Each card contains:
  - Dark body with weather icons and action button
  - Title tab (top): Day label updated dynamically
  - Temperature tab (bottom): Min/max temperatures and planning trigger
- Templates: Title and temperature tabs are reused via include with variables for index and labels
- Planning trigger: Tapping min/max shows temporary planning in the central panel for 6 seconds

```mermaid
classDiagram
class ForecastCard {
+string day_label
+float tmin
+float tmax
+string condition
+action_button()
+show_planning()
}
class TitleTab {
+label day_lbl
+update_text()
}
class TempTab {
+label max_lbl
+label min_lbl
+button toggle_btn
+on_short_click()
}
ForecastCard --> TitleTab : "includes"
ForecastCard --> TempTab : "includes"
```

**Diagram sources**
- [forecast_daily.yaml:28-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

**Section sources**
- [forecast_daily.yaml:28-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L28-L262)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

### Weather Icon Rendering System
- Multi-layer icons: Two label layers allow complex conditions (e.g., sun behind cloud, rain behind thunder)
- Mapping: Weather states map to icon glyphs and colors; partial conditions combine layers with offsets and scaling
- Card vs. main: Different font sizes and scaling ratios ensure pixel-perfect alignment
- Animation: Staggered roll-in animations for changing conditions

```mermaid
flowchart TD
Input["Weather State"] --> Map["Map to l1/l2 glyphs<br/>and colors"]
Map --> Scale["Apply ratio for card/main"]
Scale --> Position["Set offsets and z-order"]
Position --> Render["Update LVGL labels"]
Render --> Animate{"Condition changed?"}
Animate --> |Yes| RollIn["Animate roll-in"]
Animate --> |No| Done["Done"]
```

**Diagram sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:488-492](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L492)

**Section sources**
- [tab5_custom.cpp:235-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L235-L288)
- [tab5_custom.cpp:488-492](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L488-L492)

### Temperature Display Formatting
- Color coding: Temperatures mapped to color gradients based on ranges (cold to hot)
- Markup: LVGL markup used to embed colors within text strings
- Past days: Hidden or dimmed with placeholder text
- Early shift highlighting: Day labels colored orange for early workdays

```mermaid
flowchart TD
Temp["Temperature Value"] --> Range{"Range Check"}
Range --> |<= -12| Red["Alert Red"]
Range --> |-12..0| Blue["Blue Gradient"]
Range --> |0..14| Cyan["Cyan Gradient"]
Range --> |14..24| Green["Green Gradient"]
Range --> |>24| Orange["Orange Gradient"]
Red --> Format["Format with LVGL markup"]
Blue --> Format
Cyan --> Format
Green --> Format
Orange --> Format
Format --> Display["Update labels"]
```

**Diagram sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:478-487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L478-L487)

**Section sources**
- [tab5_custom.cpp:313-331](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L313-L331)
- [tab5_custom.cpp:478-487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L478-L487)

### Action Button Logic and Smart Home Integration
- Per-card actions:
  - Card 0: PC/TV toggle script
  - Card 1: Roller shutter control with stop/open/close logic and direction toggle
  - Card 2: Bedroom light toggle and long-press popup
  - Card 3: Living room light toggle and long-press popup
  - Card 4: Desk LED script and long-press popup
- Shutter behavior: Title tap flips next action direction; action button sends stop if moving, else open/close based on target
- Light popups: Long-press opens a popup to select and control specific lights

```mermaid
sequenceDiagram
participant User as "User"
participant Card as "Forecast Card"
participant HA as "Home Assistant"
participant Script as "Scripts/Services"
User->>Card : Tap action button
alt Card 0
Card->>HA : script.allumer_pc_tv
else Card 1
Card->>Card : Check volet_en_mouvement
alt Moving
Card->>HA : script.tab5_volet_action(action=stop)
else Not Moving
Card->>HA : script.tab5_volet_action(action=open/close)
end
else Card 2/3/4
Card->>HA : light.toggle or script.allumer_leds
Card->>Card : Open light popup on long press
end
```

**Diagram sources**
- [forecast_daily.yaml:48-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L255)
- [screens.md:70-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L70-L85)

**Section sources**
- [forecast_daily.yaml:48-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L48-L255)
- [screens.md:70-85](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L70-L85)

### Data Parsing from Compressed Payloads
- Bulk parsing: Functions parse semicolon-delimited rows and pipe-delimited fields in-place to avoid heap allocation
- Arrays: 15-day and hourly forecasts stored in global arrays for efficient access
- Validation: Payload length checks prevent out-of-memory errors
- UTF-8 normalization: Text from Home Assistant is normalized to handle encoding issues

```mermaid
flowchart TD
Payload["Compressed Payload"] --> Split["Split by ';'"]
Split --> Row["For each row"]
Row --> Fields["Split by '|'"]
Fields --> Validate{"Fields >= 9?"}
Validate --> |Yes| Parse["Parse fields into arrays"]
Validate --> |No| Skip["Skip row"]
Parse --> Update["Update cal_jours_data/cal_heures_data"]
Skip --> Next["Next row"]
Update --> Next
```

**Diagram sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)

**Section sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)

### Automatic Cycling Through Forecast Windows
- Idle reset: After a period of inactivity, the system returns to the main daily page (J0–J4)
- Page tracking: Global variable tracks current page index
- Gesture handling: Swipes navigate between hourly and daily pages with specific wrap rules

**Section sources**
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)
- [tab5_custom.cpp:1208-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1208-L1236)

## Dependency Analysis
The system has clear dependencies between UI, logic, and external services:
- LVGL UI depends on C++ logic for dynamic updates
- C++ logic depends on Home Assistant for data and actions
- Reusable templates reduce duplication and improve maintainability

```mermaid
graph LR
UI["forecast_daily.yaml"] --> Logic["tab5_custom.cpp"]
Logic --> Globals["tab5-globals.yaml"]
Logic --> HA["Home Assistant"]
UI --> Templates["Title/Temp Tabs"]
Templates --> UI
```

**Diagram sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)
- [tab5-globals.yaml:63-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L63-L66)

## Performance Considerations
- Memory efficiency: In-place parsing avoids heap fragmentation on constrained memory
- Animation optimization: Icon roll-in animations are staggered and suppressed during layer transitions to avoid visual noise
- Conditional updates: Icon changes only trigger redraws when the condition actually changes
- UTF-8 handling: Normalization ensures correct display without repeated conversions

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Weather icons not updating: Ensure payload parsing is successful and icon condition cache is cleared on change
- Temperature colors incorrect: Verify temperature value mapping and LVGL markup usage
- Action buttons not responding: Check Home Assistant service availability and entity IDs
- Shutter direction not flipping: Confirm global state updates and arrow icon synchronization
- Planning not showing: Verify temporary planning function parameters and central panel context

**Section sources**
- [tab5_custom.cpp:447-452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L447-L452)
- [forecast_daily.yaml:92-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L92-L140)
- [forecast_day_temp_tab.yaml:28-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L28-L37)

## Conclusion
The daily weather forecast system provides a comprehensive 15-day view with intuitive swipe navigation, rich weather visualization, and integrated smart home controls. Its modular design separates UI, logic, and integration points while optimizing performance for embedded environments. The system balances information density with actionable controls, making it both informative and practical for daily use.

[No sources needed since this section summarizes without analyzing specific files]