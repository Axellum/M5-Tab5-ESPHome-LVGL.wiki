# Game Module Architecture

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [pinball_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the shared arcade game module architecture that enables eight games to run as fullscreen LVGL pages on ESP32-P4 hardware. It covers:
- The skip:true declaration pattern for dedicated game pages
- Empty YAML containers with C++-built content
- lv_timer lifecycle management per game
- NVS persistence for scores and settings
- Common UI patterns (fullscreen rendering at 1280x720, modal navigation without standard chrome, autonomous modules)
- Input handling (touch controls, tilt sensing via BMI270 IMU, adaptive polling)
- Performance considerations for maintaining smooth gameplay and memory management under embedded constraints

## Project Structure
The arcade system is composed of:
- A main dashboard page and a dedicated Arcade selector page
- Eight fullscreen game pages, each declared with skip:true to opt out of swipe navigation
- Per-game YAML files that declare only minimal empty containers
- Per-game C++ modules that build all runtime UI and logic
- Shared configuration for display, touch, audio, and IMU
- Global state and animation helpers used across the UI

```mermaid
graph TB
Main["Main Dashboard Page"] --> Selector["Arcade Selector Page<br/>page_arcade"]
Selector --> Marble["Marble Page<br/>page_marble"]
Selector --> Arkanoid["Arkanoid Page<br/>page_arkanoid"]
Selector --> Pinball["Pinball Page<br/>page_pinball"]
Selector --> Lode["Lode Page<br/>page_lode"]
Selector --> Go["Go Page<br/>page_go"]
Selector --> Trivia["Trivia Page<br/>page_trivia"]
Selector --> Chess["Chess Page<br/>page_chess"]
Selector --> Draughts["Draughts Page<br/>page_draughts"]
```

**Diagram sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)

**Section sources**
- [tab5-lvgl.yaml:12-677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L12-L677)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)

## Core Components
- Dedicated game pages: Each game has its own LVGL page with skip:true so swipe gestures do not navigate away during gameplay.
- Minimal YAML shells: Game YAML files define only root containers and fonts; all gameplay UI is built in C++.
- Autonomous modules: Each game encapsulates its own state, input, rendering, and persistence.
- Shared infrastructure: Display/touch/audio/IMU configuration, global state, and animation utilities are centralized.

Key responsibilities:
- Navigation: YAML selectors trigger close-all, page show, and open scripts.
- Rendering: Fullscreen 1280x720 (or portrait for pinball), no standard chrome, modal overlays for menus.
- Input: Touch zones and IMU-driven tilt; adaptive polling rate based on active game.
- Persistence: Local NVS storage for high scores and settings without Home Assistant dependency.

**Section sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)

## Architecture Overview
The arcade subsystem follows an autonomous-module-per-game model:
- YAML declares lightweight page shells and a grid-based selector
- C++ builds the full UI once, reuses objects, and drives a per-game lv_timer loop
- Input flows from LVGL events and IMU callbacks into each game’s namespace
- Settings and scores persist to NVS using ESPHome preferences

```mermaid
sequenceDiagram
participant User as "User"
participant Selector as "Game Selector (YAML)"
participant LVGL as "LVGL Pages"
participant Game as "Game Module (C++)"
participant IMU as "BMI270 IMU"
participant NVS as "NVS Preferences"
User->>Selector : Tap game card
Selector->>LVGL : lvgl.page.show(page_<game>)
Selector->>Game : script.execute(tab5_<game>_open)
Game->>Game : Build UI once (if needed)
Game->>Game : Start lv_timer (tick loop)
IMU-->>Game : on_imu(ax,ay,az) (adaptive poll)
Game->>Game : Update physics/state
Game->>LVGL : Move/Show/Hide widgets
Game->>NVS : Save scores/settings on key events
User->>Game : Exit via hub/menu
Game->>Game : Stop lv_timer, persist, hide overlay
```

**Diagram sources**
- [game_selector.yaml:101-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L129)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [arkanoid_game.cpp:297-305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L297-L305)
- [tab5-imu.yaml:52-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L75)

## Detailed Component Analysis

### Skip:true Declaration Pattern
- Each game page is declared with skip:true to disable swipe navigation while playing.
- Navigation uses explicit lvgl.page.show calls from the selector and C++ page switching.
- This ensures immersive fullscreen gameplay without accidental page changes.

**Section sources**
- [tab5-lvgl.yaml:686-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L686-L747)
- [game_selector.yaml:101-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L129)

### Empty YAML Containers with C++-Built Content
- Game YAML files provide only root containers and fonts; all gameplay elements are created in C++.
- This keeps YAML declarative and avoids complex logic there, while allowing rich dynamic UI in C++.

Example: Arkanoid page shell defines HUD, field, and panel containers; C++ constructs bricks, balls, paddles, and menus.

**Section sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)

### lv_timer Lifecycle Management
- Each game starts an lv_timer when opened and stops it when closed, ensuring zero CPU usage when hidden.
- The timer drives the game tick at a fixed step (e.g., ~30 Hz for many games), with substeps for collision stability.
- Pinball adjusts tick frequency between menu and gameplay modes.

```mermaid
flowchart TD
Start([Open Game]) --> BuildUI["Build UI once if needed"]
BuildUI --> StartTimer["Create lv_timer (tick)"]
StartTimer --> TickLoop{"lv_timer callback"}
TickLoop --> |Update| Physics["Physics & State"]
Physics --> Render["Move/Show/Hide LVGL objects"]
Render --> TickLoop
TickLoop --> |Close| StopTimer["Delete lv_timer"]
StopTimer --> End([Idle])
```

**Diagram sources**
- [arkanoid_game.cpp:297-305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L297-L305)
- [pinball_game.cpp:146-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L146-L150)

**Section sources**
- [arkanoid_game.cpp:297-305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L297-L305)
- [pinball_game.cpp:146-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L146-L150)

### NVS Persistence System
- Games use ESPHome preferences to store scores and settings locally without Home Assistant dependency.
- Each game defines a magic number and a dedicated preference key; mismatched formats reset to defaults.
- Persistence occurs at key moments (settings changes, game over, high score insertion).

```mermaid
classDiagram
class ArkanoidSave {
+uint32_t magic
+ArkScoreEntry[] scores
+uint8_t score_count
+uint8_t ctrl_mode
+uint8_t sensitivity
+uint8_t muted
+int16_t cal_x
+int16_t cal_y
}
class ArkScoreEntry {
+uint32_t score
+uint8_t level
+uint8_t ctrl_mode
+uint16_t pad
+uint32_t timestamp
}
ArkanoidSave --> ArkScoreEntry : "contains"
```

**Diagram sources**
- [arkanoid_game.h:29-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L29-L48)

**Section sources**
- [arkanoid_game.cpp:370-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L417)
- [arkanoid_game.h:29-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L29-L48)

### Common UI Patterns
- Fullscreen rendering at 1280x720 (except pinball portrait 720x1280)
- No standard chrome; modal overlays for menus/hub/pause/game-over
- Preallocated LVGL object pools reused via show/hide and move operations
- Semantic color palettes per game via UIColor namespaces

```mermaid
graph LR
Root["Root Container (YAML)"] --> HUD["HUD Bar (C++)"]
Root --> Field["Playfield (C++)"]
Root --> Panel["Menu Overlay (C++)"]
Panel --> Slots["Slot Items (C++)"]
Panel --> Labels["HUD Labels (C++)"]
```

**Diagram sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)

**Section sources**
- [tab5-custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)

### Input Handling Mechanisms
- Touch controls: Invisible or semi-transparent buttons mapped to left/right movement and actions
- Tilt sensing: BMI270 IMU provides acceleration axes; games implement deadzone, smoothing, and clamping
- Adaptive polling: IMU update interval switches between ~10 Hz (idle) and ~30 Hz (active games)

```mermaid
sequenceDiagram
participant IMU as "BMI270 IMU"
participant ESP as "ESPHome motion"
participant Game as "Game : : on_imu()"
participant Filter as "Tilt Filter"
participant UI as "LVGL Widgets"
IMU-->>ESP : Acceleration samples
ESP->>Game : on_imu(ax, ay, az)
Game->>Filter : Apply deadzone/smoothing/clamp
Filter-->>Game : Tilt value
Game->>UI : Update paddle/ball position
```

**Diagram sources**
- [tab5-imu.yaml:52-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L75)
- [tab5-imu.yaml:125-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L125-L144)
- [arkanoid_game.cpp:306-318](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L306-L318)

**Section sources**
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [arkanoid_game.cpp:306-318](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L306-L318)

### Autonomous Module Design
- Each game lives in its own namespace with open/close/is_open APIs
- Modules manage their own UI, timers, input, and persistence
- No shared stylesheets dependencies; colors and layouts are self-contained

**Section sources**
- [arkanoid_game.h:50-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L50-L90)
- [arkanoid_game.cpp:297-305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L297-L305)

## Dependency Analysis
- Display and touch configured in tab5-hardware.yaml (DSI display, ST7123 touchscreen)
- IMU configured in tab5-imu.yaml (BMI270 on I2C bus)
- Game pages declared in tab5-lvgl.yaml with skip:true
- Selector in game_selector.yaml orchestrates navigation
- Global state and animations in tab5-globals.yaml and tab5_custom.h

```mermaid
graph TB
HW["tab5-hardware.yaml"] --> LVGL["LVGL Pages"]
IMU["tab5-imu.yaml"] --> Games["Game Modules"]
LVGL --> Games
Selector["game_selector.yaml"] --> LVGL
Globals["tab5-globals.yaml"] --> UI["UI Helpers"]
Custom["tab5_custom.h"] --> UI
```

**Diagram sources**
- [tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L183)

**Section sources**
- [tab5-hardware.yaml:116-142](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L116-L142)
- [tab5-imu.yaml:17-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L17-L144)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-globals.yaml:12-236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L12-L236)
- [tab5_custom.h:97-183](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L97-L183)

## Performance Considerations
- Fixed timestep loops: Most games use ~30 Hz with substeps for stable collisions
- Object pooling: LVGL objects preallocated once and reused via show/hide/move
- Adaptive IMU polling: Switches between 10 Hz and 33 Hz depending on active games
- Portrait mode optimization: Pinball runs in portrait to avoid software rotation overhead
- Memory management: Avoid std::string/new/delete in hot paths; use static buffers and caches
- NVS writes: Throttled to key events to minimize flash wear

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Screen stays black after reboot: Ensure boot delay allows GPIO expander to stabilize before display reset
- IMU not responding: Verify I2C bus and address; check adaptive polling intervals
- Game not starting/stopping: Confirm lv_timer creation/destruction and page visibility flags
- NVS corruption: Magic mismatch resets to defaults; verify save/load functions

**Section sources**
- [tab5-hardware.yaml:37-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L37-L83)
- [tab5-imu.yaml:125-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L125-L144)
- [arkanoid_game.cpp:370-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L417)

## Conclusion
The arcade module architecture delivers a robust, scalable framework for running eight fullscreen games on ESP32-P4. By combining skip:true page isolation, minimal YAML shells, C++-driven UI, lv_timer lifecycle control, and NVS persistence, each game operates autonomously while sharing common infrastructure. Input handling leverages both touch and IMU with adaptive polling, and performance optimizations ensure smooth gameplay within embedded constraints.