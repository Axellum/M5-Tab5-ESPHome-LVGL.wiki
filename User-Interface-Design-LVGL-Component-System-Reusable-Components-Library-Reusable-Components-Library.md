# Reusable Components Library

<cite>
**Referenced Files in This Document**
- [forecast_daily.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml)
- [forecast_hourly.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml)
- [forecast_hour_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml)
- [climate_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml)
- [climate_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml)
- [climate_hvac_mode_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml)
- [climate_preset_toggle_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml)
- [light_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml)
- [light_color_preset_btn.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml)
- [moisture_sensors.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml)
- [pot_detail_card.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml)
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [chess_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
- [trivia_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml)
- [modal_header.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [tab5-ui-tokens.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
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
10. [Appendices](#appendices)

## Introduction
This document describes the reusable LVGL components library used by the Tab5 HMI, focusing on the ui_components/ directory. It covers weather displays, climate controls, light management, plant monitoring, and entertainment systems. For each component category, it explains visual appearance, user interactions, configuration options, and integration with Home Assistant entities. It also documents the shared styling system (tokens and styles), composition patterns via includes and variables, data binding mechanisms through ESPHome globals and scripts, and guidelines for consistency, reuse, and performance optimization.

## Project Structure
The ui_components/ directory is organized by functional categories:
- Weather: forecast_daily.yaml, forecast_hourly.yaml, forecast_hour_card.yaml
- Climate: climate_card.yaml, climate_popup.yaml, climate_hvac_mode_btn.yaml, climate_preset_toggle_btn.yaml
- Lighting: light_popup.yaml, light_color_preset_btn.yaml
- Plants: moisture_sensors.yaml, pot_detail_card.yaml
- Entertainment: game_selector.yaml and per-game pages (e.g., chess_game.yaml, arkanoid_game.yaml, trivia_game.yaml)
- Shared modal chrome: modal_header.yaml, modal_scrim.yaml
- Global tokens and styles: tab5-ui-tokens.yaml, tab5-styles.yaml

```mermaid
graph TB
subgraph "Weather"
FD["forecast_daily.yaml"]
FH["forecast_hourly.yaml"]
FHC["forecast_hour_card.yaml"]
end
subgraph "Climate"
CC["climate_card.yaml"]
CP["climate_popup.yaml"]
CHV["climate_hvac_mode_btn.yaml"]
CPT["climate_preset_toggle_btn.yaml"]
end
subgraph "Lighting"
LP["light_popup.yaml"]
LCPB["light_color_preset_btn.yaml"]
end
subgraph "Plants"
MS["moisture_sensors.yaml"]
PDC["pot_detail_card.yaml"]
end
subgraph "Entertainment"
GS["game_selector.yaml"]
CG["chess_game.yaml"]
AG["arkanoid_game.yaml"]
TG["trivia_game.yaml"]
end
subgraph "Shared"
MH["modal_header.yaml"]
MSK["modal_scrim.yaml"]
TST["tab5-styles.yaml"]
TTOK["tab5-ui-tokens.yaml"]
end
FD --> FHC
FH --> FHC
CP --> MH
CP --> MSK
LP --> MH
LP --> MSK
CG --> TST
AG --> TST
TG --> TST
CC --> TST
MS --> TST
PDC --> TST
GS --> TST
```

**Diagram sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [chess_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L1-L74)
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-styles.yaml:1-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L1-L478)
- [tab5-ui-tokens.yaml:1-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L33)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)
- [tab5-ui-tokens.yaml:1-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L33)
- [tab5-styles.yaml:1-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L1-L478)

## Core Components
- Weather displays: daily cards with action buttons and hourly cards with time/temp/precipitation; both use shared tabs and templates to reduce duplication.
- Climate controls: compact card for quick adjustments and a full-screen popup with mode, temperature arc, presets, fan, and swing controls.
- Light management: full-screen popup with selector, power toggle, brightness arc with live %, named color presets, and a grid of color dots.
- Plant monitoring: dashboard slots that sort sensors by dryness/wetness and detail cards showing moisture, EC, lux, temperature, battery.
- Entertainment: arcade hub page launching dedicated game pages; each game page defines minimal containers while C++ builds the UI at runtime.

Key integration points:
- Home Assistant services are invoked directly from widget actions (e.g., light.toggle, climate.set_*, script.execute).
- Shared globals (e.g., clim_target_temp, current_light_entity) coordinate optimistic UI updates and debounced calls.
- Templates (!include with vars) enable consistent composition across repeated widgets.

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)

## Architecture Overview
The UI follows a layered architecture:
- Presentation layer: LVGL widgets defined in YAML, composed via includes and styled with shared styles.
- Interaction layer: Widget event handlers call ESPHome lambdas and Home Assistant services/scripts.
- State layer: ESPHome globals hold transient UI state (e.g., target temperatures, selected light entity).
- Integration layer: Scripts and C++ update UI labels/icons based on HA states and sensor pushes.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Widget"
participant Script as "ESPHome Script"
participant HA as "Home Assistant"
participant Cpp as "C++ Update Logic"
User->>LVGL : Tap control (e.g., + temp, light preset)
LVGL->>Script : Execute debounce/update script
Script->>HA : Call service (e.g., climate.set_temperature)
HA-->>Cpp : Push state updates
Cpp-->>LVGL : Update labels/arcs/icons
LVGL-->>User : Immediate visual feedback
```

**Diagram sources**
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [light_popup.yaml:153-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L153-L180)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [light_color_preset_btn.yaml:20-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L20-L25)

## Detailed Component Analysis

### Weather Displays
- Daily forecast: Five cards with weather icons, title tabs, temperature tabs, and per-card action buttons (e.g., PC, shutter, lights, LEDs). Each card composes shared title and temperature tabs via includes. Icons are updated by C++ logic rather than inline text.
- Hourly forecast: Container rendering five identical cards using a template; positions and index suffixes vary. Visual order is reversed relative to data indices.

Visual appearance:
- Glassmorphism cards with subtle gradients and borders.
- Compact tabs for titles and temperature/precipitation info.

User interaction:
- Short/long press actions on daily cards trigger HA services or open shared popups.
- No direct edits in hourly cards; values are pushed by C++.

Configuration:
- Variables include x/y positioning and index suffixes for IDs.
- Uses shared style tokens for consistent look.

Integration:
- Icons and values updated by C++ functions referenced in comments.
- Actions call HA services or scripts.

```mermaid
flowchart TD
Start(["Render daily/hourly"]) --> IncludeTabs["Include title & temp tabs"]
IncludeTabs --> PlaceIcons["Place icon layers (hidden until updated)"]
PlaceIcons --> BindActions["Bind short/long press actions"]
BindActions --> UpdateUI["C++ pushes icon/value updates"]
UpdateUI --> End(["Interactive weather cards"])
```

**Diagram sources**
- [forecast_daily.yaml:27-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L27-L262)
- [forecast_hourly.yaml:18-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L27)
- [forecast_hour_card.yaml:11-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L11-L74)

**Section sources**
- [forecast_daily.yaml:1-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L1-L262)
- [forecast_hourly.yaml:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L1-L27)
- [forecast_hour_card.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hour_card.yaml#L1-L74)

### Climate Controls
- Compact card: Shows room temps and a glassed zone around target temperature with +/- buttons and clickable target to open popup. Optimistic updates adjust global target and debounce HA calls.
- Full-screen popup: Three glass cards — Mode (HVAC modes and off), Temperature (arc, target label, +/-, room temp), Options (presets, quiet fan, swing modes). Uses shared header and scrim.

Visual appearance:
- Large arc for temperature selection with clear target label.
- Consistent button styling and modal chrome.

User interaction:
- Tap +/- or drag arc to set target; debounced HA call ensures single update after steady input.
- Mode/preset/fan/swing toggles update UI optimistically before HA response.

Configuration:
- Entity references passed via variables (e.g., climate entity ID).
- Modal dimensions sourced from shared tokens.

Integration:
- Calls climate.set_hvac_mode, climate.set_preset_mode, climate.set_fan_mode, climate.set_swing_mode, climate.turn_off.
- Recoloring script updates active mode icons.

```mermaid
sequenceDiagram
participant U as "User"
participant B as "Temp Button/Arc"
participant S as "Debounce Script"
participant HA as "Home Assistant"
participant R as "Recolor Script"
U->>B : Adjust target (+/- or arc)
B->>S : Execute debounce
S->>HA : Set temperature once
U->>B : Change HVAC mode/preset
B->>R : Update active icon immediately
B->>HA : Apply mode/preset
```

**Diagram sources**
- [climate_card.yaml:56-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L56-L129)
- [climate_popup.yaml:112-186](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L112-L186)
- [climate_hvac_mode_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L13-L22)
- [climate_preset_toggle_btn.yaml:13-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L13-L22)

**Section sources**
- [climate_card.yaml:1-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L1-L129)
- [climate_popup.yaml:1-310](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L1-L310)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)

### Light Management
- Popup: Left panel selects among three lights and toggles power; center panel shows brightness arc with live % and quick levels; right panel offers named white tones and a 4x3 grid of color dots.
- Color dot template: Circular button applying a color_name to the currently selected light entity.

Visual appearance:
- Brightness arc with percentage label and shortcut buttons.
- Color grid with distinct hues and glass borders.

User interaction:
- Select light, toggle power, adjust brightness (debounced), choose presets/colors.
- Long press on daily cards opens this popup.

Configuration:
- Targets current_light_entity dynamically to share one popup across multiple lights.
- Grid built from repeated includes with color_name and icon_color variables.

Integration:
- Calls light.toggle and light.turn_on with brightness_pct or color_name.
- Arc and label updated live; HA calls debounced.

```mermaid
classDiagram
class LightPopup {
+Selectors()
+PowerToggle()
+BrightnessArc()
+ColorPresets()
}
class ColorPresetBtn {
+ApplyColor(color_name)
}
LightPopup --> ColorPresetBtn : "uses template"
```

**Diagram sources**
- [light_popup.yaml:43-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L43-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

**Section sources**
- [light_popup.yaml:1-369](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L1-L369)
- [light_color_preset_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_color_preset_btn.yaml#L1-L26)

### Plant Monitoring
- Dashboard slots: Four fixed slots sorted by moisture level (driest to wettest) plus average; populated by C++ sorting function on any sensor update.
- Detail card: Template used multiple times to show per-pot metrics (moisture, status, EC, lux, temperature, battery); values pushed by C++ from sensors.

Visual appearance:
- Minimal slots with icons and labels; detail cards grouped into metric blocks with icons and values.

User interaction:
- Read-only display; no direct edits in these components.

Configuration:
- Slot IDs and detail card IDs use indexed suffixes for dynamic population.

Integration:
- Values and colors updated by C++ functions driven by sensor pushes.

```mermaid
flowchart TD
Sensors["Sensor Updates"] --> Sort["Sort by moisture"]
Sort --> Slots["Update dashboard slots"]
Sensors --> Details["Push metrics to detail cards"]
Details --> View["Render per-pot details"]
```

**Diagram sources**
- [moisture_sensors.yaml:14-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L14-L65)
- [pot_detail_card.yaml:10-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L10-L82)

**Section sources**
- [moisture_sensors.yaml:1-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/moisture_sensors.yaml#L1-L65)
- [pot_detail_card.yaml:1-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pot_detail_card.yaml#L1-L82)

### Entertainment Systems
- Arcade hub: Grid of eight game cards; each triggers closing any running game, navigating to the game’s page, and opening its console.
- Game pages: Minimal root containers; C++ constructs HUD, board/field, and panels at runtime.

Visual appearance:
- Distinct themed backgrounds and HUD bars per game.
- Hub uses dark overlay with labeled tiles.

User interaction:
- Tap a game tile to launch; exit via hub “Quit” flow.

Configuration:
- Page IDs and open scripts are wired per game.
- Backgrounds and HUD colors come from shared tokens.

Integration:
- Navigation via lvgl.page.show and scripts to manage lifecycle.

```mermaid
sequenceDiagram
participant U as "User"
participant Hub as "Game Selector"
participant Nav as "Page Router"
participant Game as "Game Page"
U->>Hub : Tap game tile
Hub->>Nav : Close current game
Hub->>Nav : Show page_<game>
Nav->>Game : Open and build UI
Game-->>U : Gameplay ready
```

**Diagram sources**
- [game_selector.yaml:86-280](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L86-L280)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)

**Section sources**
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [chess_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L1-L74)
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)

## Dependency Analysis
- Shared modal chrome: Popups include modal_header.yaml and modal_scrim.yaml for consistent headers and backdrop behavior.
- Styling: All components reference tab5-styles.yaml for fonts, colors, and LVGL style definitions; tab5-ui-tokens.yaml centralizes modal geometry.
- Composition: Heavy use of !include with vars to parameterize repeated structures (e.g., hourly cards, color presets, HVAC buttons).
- Data binding: C++ functions push values into LVGL labels/arcs; ESPHome globals mediate optimistic UI updates and debouncing.

```mermaid
graph LR
Styles["tab5-styles.yaml"] --> Widgets["ui_components/*"]
Tokens["tab5-ui-tokens.yaml"] --> Modals["Popups"]
Modals --> Header["modal_header.yaml"]
Modals --> Scrim["modal_scrim.yaml"]
Widgets --> HA["Home Assistant Services"]
Widgets --> Scripts["ESPHome Scripts"]
```

**Diagram sources**
- [tab5-styles.yaml:302-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L478)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [modal_header.yaml:24-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L24-L58)
- [modal_scrim.yaml:8-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L8-L17)

**Section sources**
- [tab5-styles.yaml:1-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L1-L478)
- [tab5-ui-tokens.yaml:1-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L1-L33)
- [modal_header.yaml:1-58](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_header.yaml#L1-L58)
- [modal_scrim.yaml:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L17)

## Performance Considerations
- Debounce critical updates: Temperature and brightness adjustments debounce HA calls to avoid redundant network traffic and ensure smooth UI.
- Avoid inline color codes: Use UIColor tokens to keep themes consistent and reduce reflows.
- Minimize layout changes: Use static containers and let C++ update labels/arcs instead of rebuilding widgets.
- Keep modals non-scrollable where possible to reduce redraw overhead.
- Reuse templates: Prefer !include with vars over duplicating large widget trees.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Weather icons not updating: Ensure C++ update functions are called and that icon layers remain hidden until updated; do not set text/color directly in YAML.
- Climate target not reflecting: Verify optimistic update sets the global target and that debounce script executes; confirm HA service returns expected state.
- Light brightness drift: Check that arc value and label are updated together and that debounced turn_on calls use the correct entity.
- Modal misalignment: Confirm modal dimensions and body_y tokens are unchanged; header height and spacing are enforced by shared tokens.
- Game navigation issues: Ensure close-all script runs before page switch and that the target page exists in LVGL pages.

**Section sources**
- [forecast_daily.yaml:13-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_daily.yaml#L13-L15)
- [climate_card.yaml:95-105](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_card.yaml#L95-L105)
- [light_popup.yaml:173-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L173-L180)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)
- [game_selector.yaml:16-21](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L16-L21)

## Conclusion
The ui_components/ library delivers a cohesive, reusable LVGL interface built on shared styles, tokens, and templates. Weather, climate, lighting, plants, and entertainment modules follow consistent composition and interaction patterns, integrating tightly with Home Assistant via services and scripts while maintaining responsive, optimistic UI updates. Adhering to the documented guidelines ensures maintainability, performance, and visual consistency across the entire HMI.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Styling System Summary
- Colors and fonts are centralized in tab5-styles.yaml; all components should reference these tokens.
- Modal geometry is controlled by tab5-ui-tokens.yaml; changing modal sizes affects all popups uniformly.
- Glassmorphism achieved via gradient backgrounds, subtle borders, and shadows defined in LVGL style_definitions.

**Section sources**
- [tab5-styles.yaml:19-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L19-L125)
- [tab5-styles.yaml:302-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L302-L478)
- [tab5-ui-tokens.yaml:13-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-ui-tokens.yaml#L13-L33)

### Inclusion and Configuration Examples
- Include a modal header and scrim in a popup, then add content starting at modal_body_y.
- Parameterize repeated widgets with !include and vars (e.g., hourly cards, color presets, HVAC buttons).
- Wire widget actions to Home Assistant services or ESPHome scripts for stateful operations.

**Section sources**
- [climate_popup.yaml:34-46](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_popup.yaml#L34-L46)
- [forecast_hourly.yaml:18-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/forecast_hourly.yaml#L18-L27)
- [light_popup.yaml:357-368](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/light_popup.yaml#L357-L368)
- [climate_hvac_mode_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_hvac_mode_btn.yaml#L1-L26)
- [climate_preset_toggle_btn.yaml:1-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/climate_preset_toggle_btn.yaml#L1-L26)