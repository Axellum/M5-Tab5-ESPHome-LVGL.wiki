# LVGL Interface Layout System

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [forecast_day_title_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml)
- [forecast_day_temp_tab.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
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
This document explains the LVGL interface layout system centered on tab5-lvgl.yaml. It covers screen definitions, widget hierarchies, component composition patterns, and the modal popup system. It also documents swipe navigation between forecast views, the central rotating information card, weather forecast windows, climate control interfaces, and game selection screens. Finally, it outlines performance considerations for LVGL rendering and memory optimization techniques used across the UI.

## Project Structure
The main page defines a single LVGL page with multiple layers and reusable components:
- Top area: status icons, voice assistant controls, Home Assistant toggle, console, TV remote
- Center: clock tile with roller animation, central rotating card (alerts, rain, planning, info), pagination dots
- Bottom: forecast layers (daily/hourly), switches, popups, and game pages
- Game pages: separate LVGL pages with skip enabled to avoid swipe interference

```mermaid
graph TB
A["page_main<br/>tab5-lvgl.yaml"] --> B["Clock Tile<br/>tab5-lvgl.yaml"]
A --> C["Central Card<br/>tab5-lvgl.yaml"]
A --> D["Forecast Daily Layer<br/>forecast_daily.yaml"]
A --> E["Forecast Hourly Layer<br/>forecast_hourly.yaml"]
A --> F["Climate Card<br/>climate_card.yaml"]
A --> G["Popups & Overlays<br/>modal_*.yaml + others"]
A --> H["Game Pages<br/>game_selector.yaml + per-game pages"]
C --> I["Pagination Dots<br/>pbar_0..pbar_4"]
D --> J["Day Title/Temp Tabs<br/>forecast_day_*_tab.yaml"]
E --> K["Hour Cards Template<br/>forecast_hour_card.yaml"]
```

**Diagram sources**
- [tab5-lvgl.yaml:14-677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L677)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)
- [forecast_hour_card.yaml:4-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L4-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [game_selector.yaml:28-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L28-L289)

**Section sources**
- [tab5-lvgl.yaml:14-677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L14-L677)

## Core Components
- Page container and gesture handling: page_main defines an on_gesture handler that delegates swipe logic to C++ for forecast pagination and central panel rotation.
- Clock tile: roller-style digits with two labels per digit for smooth transitions; date label below.
- Central rotating card: containers for alerts, rain bars, vocal response, planning, info, and HA alerts; invisible tap buttons route to next panel or dismiss actions.
- Forecast layers: daily (5 cards) and hourly (5 cards) layers toggled by swipe; each card uses shared title/temp tabs or hour card template.
- Climate card: compact dashboard showing room temperatures and target control zone; opens full-screen climate popup.
- Popups and modals: consistent header and scrim pattern via modal_header.yaml and modal_scrim.yaml; climate popup demonstrates three glass cards (mode, temperature, options).
- Game selector and pages: dedicated LVGL pages for arcade grid and individual games; navigation uses lvgl.page.show and scripts to open/close games.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:145-231](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L145-L231)
- [tab5-lvgl.yaml:353-631](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L631)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)
- [forecast_hour_card.yaml:4-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L4-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [game_selector.yaml:28-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L28-L289)

## Architecture Overview
The UI is declarative YAML with minimal logic delegated to C++. The page handles gestures and coordinates cross-fades and animations through LVGL APIs invoked from lambdas. Data refresh and complex state changes are centralized in C++ functions called from YAML handlers.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "page_main.on_gesture<br/>tab5-lvgl.yaml"
participant Cpp as "handle_swipe_gesture()<br/>tab5_custom.cpp"
participant Daily as "layer_forecast_daily<br/>forecast_daily.yaml"
participant Hourly as "layer_forecast_hourly<br/>forecast_hourly.yaml"
participant Bars as "pagination pbar_0..pbar_4<br/>tab5-lvgl.yaml"
User->>Page : Swipe left/right (y >= 333)
Page->>Cpp : handle_swipe_gesture(dir, pt.y, page_index, layers, fonts, pbars, title_wrap, ctx)
Cpp->>Cpp : compute new page (0-4)<br/>apply_forecast_page()
alt Cross-layer change
Cpp->>Daily : hide/show based on layer
Cpp->>Hourly : hide/show based on layer
Cpp->>Daily/Hourly : animate_swipe_horizontal(out,in,dir)
else Same layer
Cpp->>Daily/Hourly : refresh data instantly
end
Cpp->>Bars : update active dot
Cpp-->>Page : page updated
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-lvgl.yaml:631-653](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L631-L653)
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)

## Detailed Component Analysis

### Swipe Navigation and Forecast Rotation
- Gesture threshold: only swipes with y >= 333 affect forecast pagination.
- Page index mapping: 0–1 are hourly views; 2–4 are daily views. Left/right navigation wraps within daily range and crosses into hourly when appropriate.
- Cross-layer transitions trigger horizontal swipe animation and data refresh before animation to avoid visual artifacts.
- Pagination dots reflect current page; inactive layers are hidden or reset to prevent stale state bleeding.

```mermaid
flowchart TD
Start(["Gesture Received"]) --> CheckY["Check pt.y >= 333?"]
CheckY --> |No| End(["Ignore"])
CheckY --> |Yes| Dir{"Direction?"}
Dir --> |Left| CalcLeft["Increment page; wrap at 4 -> 2"]
Dir --> |Right| CalcRight["Decrement page; wrap at 0 -> 2"]
CalcLeft --> Apply["apply_forecast_page(old,new,dir,...)"]
CalcRight --> Apply
Apply --> LayerChange{"Cross-layer?"}
LayerChange --> |Yes| RefreshData["Refresh daily/hourly data"]
RefreshData --> Animate["animate_swipe_horizontal(out,in,dir)"]
LayerChange --> |No| InstantRefresh["Instant refresh same layer"]
Animate --> UpdateDots["Update pbar_0..pbar_4"]
InstantRefresh --> UpdateDots
UpdateDots --> End
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)

### Central Rotating Information Card
- Containers: alert_container, rain_wrapper, vocal_wrapper, planning_wrapper, info_wrapper, and HA alert wrappers.
- Each wrapper has an invisible tap button to advance to the next panel or perform specific actions (e.g., dismiss info or HA alerts).
- Rotation context is managed by C++ (CentralPanelCtx) and driven by intervals and user interactions; page_title_wrapper overlays during forecast pages to show family/rank and date ranges.

```mermaid
classDiagram
class CentralPanelCtx {
+lv_obj_t* planning_wrap
+lv_obj_t* rain_wrap
+lv_obj_t* alert_cont
+lv_obj_t* info_wrap
+lv_obj_t* ha_wrap[4]
+bool has_rain
+bool has_mf_alerts
+bool has_info
+bool has_ha[4]
+int current_panel
}
class PageMain {
+on_gesture()
+central_card widgets
}
PageMain --> CentralPanelCtx : "uses"
```

**Diagram sources**
- [tab5-lvgl.yaml:353-631](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L631)
- [tab5_custom.h:206-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L206-L235)

**Section sources**
- [tab5-lvgl.yaml:353-631](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L353-L631)
- [screens.md:36-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L36-L40)

### Weather Forecast Windows
- Daily view: five cards with dark body, icon layers, and shared title/temp tabs; each card binds to different Home Assistant actions (PC, shutters, lights, LEDs).
- Hourly view: five cards built from a template; visible when forecast_page_index < 2; order is right-to-left visually but indices map accordingly.
- Temperature and precipitation indicators are updated by C++ refresh functions; long-press on day temp tabs can show temporary planning in the central card.

```mermaid
graph LR
Daily["forecast_daily.yaml"] --> T1["forecast_day_title_tab.yaml"]
Daily --> T2["forecast_day_temp_tab.yaml"]
Hourly["forecast_hourly.yaml"] --> H1["forecast_hour_card.yaml x5"]
Daily --> Actions["HA services per card"]
Hourly --> Data["refresh_hourly_forecast()"]
```

**Diagram sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)
- [forecast_hour_card.yaml:4-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L4-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

**Section sources**
- [forecast_daily.yaml:17-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L17-L262)
- [forecast_hourly.yaml:8-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L8-L27)
- [forecast_hour_card.yaml:4-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L4-L74)
- [forecast_day_title_tab.yaml:1-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_title_tab.yaml#L1-L15)
- [forecast_day_temp_tab.yaml:1-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_day_temp_tab.yaml#L1-L38)

### Climate Control Interfaces
- Compact climate card shows room temps and a glass-bordered control zone with minus/target/plus; tapping target opens full-screen climate popup.
- Full-screen climate popup includes three glass cards: Mode (HVAC modes and off), Temperature (arc, target display, ± buttons), Options (presets, fan mode, swing/windnice).
- Optimistic UI updates set globals and recolor icons before calling Home Assistant services; debounce ensures a single service call after rapid taps.

```mermaid
sequenceDiagram
participant User as "User"
participant Card as "climate_card.yaml"
participant Popup as "climate_popup.yaml"
participant HA as "Home Assistant"
User->>Card : Tap target
Card->>Popup : animate_popup_open(clim_options_popup)
User->>Popup : Adjust arc / press +/-
Popup->>Popup : update_clim_target_ui(...)
Popup->>Popup : tab5_debounce_clim_temp()
Popup->>HA : climate.set_temperature / set_fan_mode / set_swing_mode
HA-->>Popup : State updates via tab5_maj_clim
```

**Diagram sources**
- [climate_card.yaml:57-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L57-L129)
- [climate_popup.yaml:100-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L100-L310)

**Section sources**
- [climate_card.yaml:17-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L17-L129)
- [climate_popup.yaml:25-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L310)

### Modal Popup System
- Consistent modal chrome via modal_header.yaml (icon, title, close button) and modal_scrim.yaml (full-screen backdrop with configurable opacity).
- Popups include a glass card container with scrollable:false; close behavior is injected via close_lambda.
- Climate popup demonstrates the pattern with three sub-cards and optimistic UI updates.

```mermaid
graph TB
Scrim["modal_scrim.yaml<br/>full-screen backdrop"] --> Header["modal_header.yaml<br/>icon/title/close"]
Header --> Body["Glass card content<br/>e.g., climate_popup.yaml"]
Body --> Controls["Mode/Temperature/Options"]
```

**Diagram sources**
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)

**Section sources**
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [climate_popup.yaml:25-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L25-L46)

### Game Selection Screens
- Arcade selector is a dedicated LVGL page (page_arcade) with skip:true to avoid swipe interference; grid layout 4x2 with uniform card sizes.
- Each game card triggers a sequence: close all games, navigate to the game page, then open the game’s console via scripts.
- Individual games have their own pages (marble, arkanoid, pinball, lode, go, trivia, chess, draughts) declared with skip:true.

```mermaid
sequenceDiagram
participant User as "User"
participant Selector as "game_selector.yaml"
participant Engine as "LVGL Page Manager"
participant Game as "per-game page"
User->>Selector : Tap game card
Selector->>Selector : script.execute(tab5_games_close_all)
Selector->>Engine : lvgl.page.show(page_<game>)
Engine-->>Game : Load game page
Selector->>Game : script.execute(tab5_<game>_open)
```

**Diagram sources**
- [game_selector.yaml:86-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L86-L182)
- [game_selector.yaml:187-280](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L187-L280)
- [tab5-lvgl.yaml:686-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L686-L746)

**Section sources**
- [game_selector.yaml:28-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L28-L289)
- [tab5-lvgl.yaml:686-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L686-L746)

## Dependency Analysis
- YAML UI declares structure; C++ provides gesture handling, data refresh, and animations.
- Globals coordinate state across components (forecast_page_index, show_switches, climate modes, alarm states, calendar view).
- Reusable templates reduce duplication (forecast_day_title_tab, forecast_day_temp_tab, forecast_hour_card, modal_header, modal_scrim).

```mermaid
graph TB
YAML["tab5-lvgl.yaml"] --> Cpp["tab5_custom.cpp"]
YAML --> Globals["tab5-globals.yaml"]
YAML --> Templates["ui_components/*_tab.yaml<br/>modal_*.yaml"]
Cpp --> Templates
Globals --> Cpp
Globals --> YAML
```

**Diagram sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)

**Section sources**
- [tab5-globals.yaml:12-148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L148)
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)

## Performance Considerations
- Declarative UI with minimal logic in YAML reduces runtime overhead; heavy logic is centralized in C++ for efficiency.
- Cross-layer swipe animations use LVGL object movement and opacity transitions to avoid redundant repaints; inactive layers are hidden/reset to prevent stale state.
- Debounce mechanisms (e.g., climate temperature adjustments) minimize unnecessary Home Assistant calls and UI flicker.
- Pre-baked backgrounds and avoiding alpha PNGs help reduce memory and rendering costs (as noted in project decisions).
- Using templates and shared styles limits duplicate widget creation and improves memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Swipe not triggering: ensure gesture occurs within the forecast region (y >= 333); verify no overlapping invisible buttons intercept events.
- Stale forecast data: confirm apply_forecast_page refreshes data before animation; check that inactive layers are hidden/reset.
- Climate popup not updating: verify optimistic UI sets globals and calls debounce; ensure Home Assistant service responses propagate via tab5_maj_clim.
- Game selector navigation issues: confirm tab5_games_close_all runs first; ensure lvgl.page.show targets the correct page id; verify game open scripts exist.

**Section sources**
- [tab5-lvgl.yaml:17-36](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L17-L36)
- [tab5_custom.cpp:1136-1262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1136-L1262)
- [climate_popup.yaml:100-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L100-L310)
- [game_selector.yaml:86-182](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L86-L182)

## Conclusion
The LVGL interface layout system in tab5-lvgl.yaml combines a clean, declarative UI with robust C++-driven logic for gestures, data refresh, and animations. The modular design—using templates, popups, and dedicated pages—supports responsive layouts across weather forecasts, climate controls, and games. Swipe navigation and the central rotating card provide intuitive interaction, while debouncing and efficient animations maintain performance on embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]