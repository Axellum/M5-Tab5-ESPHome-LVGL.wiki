# Game Module System and Dashboard Integration

<cite>
**Referenced Files in This Document**
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
- [trivia_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp)
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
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
This document explains the game module system that powers a collection of embedded games on the Tab5 device and how they integrate with the main dashboard. Each game follows a consistent interface pattern: a small C++ namespace exposing open/close/is_open, optional IMU callbacks, and NVS persistence helpers. The dashboard’s Arcade selector triggers a standardized sequence to close any running game, switch LVGL pages, and launch the chosen game via ESPHome scripts. Games run full-screen, manage their own timers, handle input (touch and IMU), track scores or progress, and return to the Arcade hub when closed.

## Project Structure
The game system is composed of:
- UI configuration for the Arcade selector and per-game LVGL pages
- Centralized scripts that orchestrate opening/closing games and injecting LVGL resources
- Per-game modules implementing a uniform API and using NVS for persistence
- An IMU subsystem that feeds tilt/shake events into active games

```mermaid
graph TB
subgraph "Dashboard"
A["LVGL Pages<br/>tab5-lvgl.yaml"]
B["Arcade Selector<br/>ui_components/game_selector.yaml"]
end
subgraph "Orchestration"
S["Scripts<br/>tab5-scripts.yaml"]
end
subgraph "Games"
G1["Marble<br/>marble_game.*"]
G2["Arkanoid<br/>arkanoid_game.*"]
G3["Lode Runner<br/>lode_game.*"]
G4["Go<br/>go_game.*"]
G5["Trivia<br/>trivia_game.*"]
G6["Chess<br/>chess_game.*"]
G7["Draughts<br/>draughts_game.*"]
end
subgraph "Hardware"
I["IMU BMI270<br/>tab5-imu.yaml"]
end
B --> S
A --> S
S --> G1
S --> G2
S --> G3
S --> G4
S --> G5
S --> G6
S --> G7
I --> G1
I --> G2
I --> G3
I --> G4
I --> G5
I --> G6
I --> G7
```

**Diagram sources**
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:1-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L1-L144)

**Section sources**
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:1-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L1-L144)

## Core Components
Each game exposes a common set of responsibilities through its header:
- UI container pointers and fonts injected at open time
- open(ui): builds UI once, starts a lv_timer for gameplay, shows hub/menu
- close(): stops timer, persists state/scores, hides overlay, returns to home page
- is_open(): used by the central “close all” script and IMU polling rate logic
- on_imu(...): lightweight IMU event handler (tilt or shake depending on game)
- persist_save()/persist_load(): read/write NVS structures with magic-versioning

Examples:
- Chess: defines Chess::UI, ChessSave, and functions open/close/is_open/on_imu/persist_*
- Marble: defines Marble::UI, MarbleSave, and lifecycle + IMU calibration
- Go: defines Go::UI, GoSave, and lifecycle + IMU hint handling
- Trivia: defines Trivia::UI, TriviaSave, and lifecycle + IMU dice roll
- Arkanoid: defines Arkanoid::UI, ArkanoidSave, and lifecycle + IMU control
- Lode: defines Lode::UI, LodeSave, and lifecycle + IMU/d-pad inputs

**Section sources**
- [chess_game.h:25-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L153)
- [marble_game.h:21-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L92)
- [go_game.h:28-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L140)
- [trivia_game.h:23-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L23-L149)
- [arkanoid_game.h:23-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L93)
- [lode_game.h:24-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L153)

## Architecture Overview
The flow from selection to launch and back to the dashboard is orchestrated by LVGL pages and ESPHome scripts.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Page<br/>tab5-lvgl.yaml"
participant GS as "Game Selector<br/>game_selector.yaml"
participant Scripts as "Scripts<br/>tab5-scripts.yaml"
participant Game as "Game Module<br/>open()/close()"
participant IMU as "IMU<br/>tab5-imu.yaml"
User->>GS : Tap game card
GS->>Scripts : Execute tab5_games_close_all
Scripts->>Game : Close if open (is_open -> close)
GS->>LVGL : Show page_<game>
GS->>Scripts : Execute tab5_<game>_open
Scripts->>Game : Build UI + start lv_timer
Note over Game,IMU : Game runs loop; IMU polls at adaptive rate
User->>Game : Interact (touch / IMU)
Game-->>Scripts : On exit, close()
Scripts->>LVGL : Return to page_arcade
```

**Diagram sources**
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

## Detailed Component Analysis

### Standard Game Interface Pattern
All games implement a consistent interface:
- UI struct with root/field/hud/panel pointers and font references
- Lifecycle: open(ui), close(), is_open()
- Optional: on_imu(...) for tilt/shake, calibrate() for zeroing tilt
- Persistence: persist_save(), persist_load() with magic versioning

```mermaid
classDiagram
class GameInterface {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
+persist_save() void
+persist_load() void
}
class Chess {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
+ai_step() void
+perft_log(depth) void
}
class Marble {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
+calibrate() void
}
class Go {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
}
class Trivia {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
}
class Arkanoid {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
+calibrate() void
}
class Lode {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax,ay,az) void
+on_dir(dir,pressed) void
+on_dig(right) void
+calibrate() void
}
GameInterface <|.. Chess
GameInterface <|.. Marble
GameInterface <|.. Go
GameInterface <|.. Trivia
GameInterface <|.. Arkanoid
GameInterface <|.. Lode
```

**Diagram sources**
- [chess_game.h:101-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L101-L153)
- [marble_game.h:51-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L51-L92)
- [go_game.h:106-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L106-L140)
- [trivia_game.h:111-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L149)
- [arkanoid_game.h:52-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L52-L93)
- [lode_game.h:98-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L98-L153)

**Section sources**
- [chess_game.h:101-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L101-L153)
- [marble_game.h:51-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L51-L92)
- [go_game.h:106-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L106-L140)
- [trivia_game.h:111-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L149)
- [arkanoid_game.h:52-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L52-L93)
- [lode_game.h:98-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L98-L153)

### Game Selection and Launch Flow
- The Arcade selector defines buttons for each game. Each click executes:
  1) tab5_games_close_all
  2) lvgl.page.show: page_<game>
  3) tab5_<game>_open
- The open scripts construct a per-game UI struct, inject LVGL object IDs and fonts, then call the game’s open().

```mermaid
flowchart TD
Start(["Tap game card"]) --> CloseAll["Execute tab5_games_close_all"]
CloseAll --> SwitchPage["Show page_<game>"]
SwitchPage --> OpenScript["Execute tab5_<game>_open"]
OpenScript --> BuildUI["Build UI once + load fonts"]
BuildUI --> StartTimer["Start lv_timer for gameplay"]
StartTimer --> RunGame["Run game loop until close()"]
```

**Diagram sources**
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:36-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L36-L196)

**Section sources**
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:36-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L36-L196)

### Input Handling: Touch and IMU
- IMU data flows from the BMI270 sensor into each game’s on_imu callback. The polling rate adapts based on which games are open to balance responsiveness and power.
- Some games use tilt for movement (Marble, Arkanoid, Lode), while others use shake for hints or actions (Chess, Draughts, Go, Trivia). Pinball uses IMU for nudges.
- Touch input is handled within each game’s LVGL layer (buttons, board taps, d-pad overlays).

```mermaid
sequenceDiagram
participant IMU as "BMI270<br/>tab5-imu.yaml"
participant M as "Marble : : on_imu"
participant A as "Arkanoid : : on_imu"
participant L as "Lode : : on_imu"
participant G as "Go : : on_imu"
participant T as "Trivia : : on_imu"
participant C as "Chess : : on_imu"
participant P as "Pinball : : on_imu"
IMU->>M : ax, ay, az
IMU->>A : ax, ay, az
IMU->>L : ax, ay, az
IMU->>G : ax, ay, az
IMU->>T : ax, ay, az
IMU->>C : ax, ay, az
IMU->>P : ax, ay, az
```

**Diagram sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [marble_game.h:77-83](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L77-L83)
- [arkanoid_game.h:78-84](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L78-L84)
- [lode_game.h:132-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L132-L144)
- [go_game.h:131-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L131-L133)
- [trivia_game.h:138-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L138-L140)
- [chess_game.h:139-141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L139-L141)

**Section sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

### State Persistence Using NVS
- Each game defines a save structure with a magic constant to detect format changes. On mismatch, defaults are applied.
- Persist points:
  - On close(): save current session, stats, settings
  - On open(): load previous state and resume if valid
  - During gameplay: some games defer writes (e.g., Go) to reduce flash wear

```mermaid
flowchart TD
Open(["Game open()"]) --> Load["persist_load()<br/>read NVS + validate magic"]
Load --> Valid{"Magic OK?"}
Valid -- No --> Reset["Reset to defaults"]
Valid -- Yes --> Resume["Resume last session if available"]
Resume --> Run["Run game loop"]
Run --> Close(["Game close()"])
Close --> Save["persist_save()<br/>write NVS"]
Save --> End(["Return to Arcade"])
```

**Diagram sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [go_game.h:28-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L68)
- [trivia_game.h:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L79)
- [arkanoid_game.h:23-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L48)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)

**Section sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [go_game.h:28-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L68)
- [trivia_game.h:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L79)
- [arkanoid_game.h:23-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L48)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)

### Resource Management During Gameplay
- UI objects are preallocated once and reused via show/hide and style updates to avoid allocations during hot paths.
- lv_timer drives the game loop; it is created on open and deleted on close, ensuring zero CPU usage when the game is not active.
- Fonts and LVGL object pointers are injected at open time via scripts, keeping game code decoupled from UI IDs.

```mermaid
sequenceDiagram
participant Script as "tab5_<game>_open"
participant Game as "Game : : open(ui)"
participant LVGL as "LVGL Timer"
Script->>Game : Construct UI struct + pass ids/fonts
Game->>Game : build_ui() once (preallocate widgets)
Game->>LVGL : lv_timer_create(tick_cb, period, nullptr)
Note over Game,LVGL : tick_cb runs at fixed interval
Game->>LVGL : lv_timer_delete(g_timer) on close()
```

**Diagram sources**
- [tab5-scripts.yaml:36-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L36-L196)
- [lode_game.cpp:2043-2060](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2043-L2060)
- [chess_game.cpp:177-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L177-L180)

**Section sources**
- [tab5-scripts.yaml:36-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L36-L196)
- [lode_game.cpp:2043-2060](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2043-L2060)
- [chess_game.cpp:177-180](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L177-L180)

### Score Tracking and Statistics
- Each game tracks relevant metrics:
  - Chess: ELO-like local ranking, wins/draws/losses per level, longest game, total playtime
  - Marble: souls, runs, wins, best time, items owned, deepest room reached
  - Arkanoid: top scores with level and control mode
  - Lode: top scores with speed setting and unlock progression
  - Go: wins/draws/losses by size and AI level, total games/time
  - Trivia: global stats and team-specific progress

Persistence occurs via persist_save() at key moments (close, menu transitions, end-of-game).

**Section sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)
- [arkanoid_game.h:31-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L31-L48)
- [lode_game.h:34-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L34-L63)
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)

### Return Flow to Dashboard
- Closing a game deletes its timer, saves state, hides overlays, and navigates back to the Arcade page using the stored home index.
- The central close-all script ensures only one game runs at a time and restores screen orientation after special cases (e.g., pinball portrait mode).

```mermaid
sequenceDiagram
participant Game as "Game : : close()"
participant Scripts as "tab5_games_close_all"
participant LVGL as "LVGL"
Game->>Game : persist_save()
Game->>LVGL : lv_timer_delete()
Game->>LVGL : show_page(home_idx) // page_arcade
Scripts->>Game : Check is_open() for other games
```

**Diagram sources**
- [tab5-scripts.yaml:16-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L30)
- [lode_game.cpp:2050-2060](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2050-L2060)

**Section sources**
- [tab5-scripts.yaml:16-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L30)
- [lode_game.cpp:2050-2060](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2050-L2060)

## Dependency Analysis
- Orchestration dependency:
  - game_selector.yaml depends on tab5-scripts.yaml for open/close sequences
  - tab5-scripts.yaml depends on LVGL page IDs and per-game namespaces
- Runtime dependency:
  - tab5-imu.yaml calls each game’s on_imu when sensors update
  - Each game depends on LVGL for rendering and ESPHome preferences for NVS

```mermaid
graph LR
GS["game_selector.yaml"] --> TS["tab5-scripts.yaml"]
TS --> LV["tab5-lvgl.yaml"]
TS --> CH["Chess"]
TS --> MA["Marble"]
TS --> GO["Go"]
TS --> TR["Trivia"]
TS --> AR["Arkanoid"]
TS --> LO["Lode"]
IMU["tab5-imu.yaml"] --> CH
IMU --> MA
IMU --> GO
IMU --> TR
IMU --> AR
IMU --> LO
```

**Diagram sources**
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

**Section sources**
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

## Performance Considerations
- Adaptive IMU polling: increases frequency when games need responsive tilt/shake input, reduces otherwise
- Preallocated LVGL objects: avoids dynamic allocation in hot loops
- Time-sliced AI: chess/go/draughts advance AI in small slices via lv_timer to keep UI responsive
- Deferred NVS writes: Go batches saves to reduce flash wear during long sessions
- Minimal string work in hot paths: avoid std::string/to_string in tick loops

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Symptom: Multiple games overlapping or timers still running
  - Cause: Missing close() in new game or incomplete entry in tab5_games_close_all
  - Fix: Add the game’s is_open/close check to the central close-all script
- Symptom: IMU not responding in-game
  - Cause: Game not listed in adaptive poll condition or not calling on_imu
  - Fix: Ensure game’s is_open() participates in fast-poll logic and implements on_imu
- Symptom: Settings or scores reset unexpectedly
  - Cause: NVS magic mismatch due to layout change without bumping magic
  - Fix: Update SAVE_MAGIC and ensure persist_load validates magic before resuming
- Symptom: Screen stays in portrait after pinball
  - Cause: Orientation restore order incorrect in close-all
  - Fix: Keep pinball close last so it restores landscape rotation

**Section sources**
- [tab5-scripts.yaml:16-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L30)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [chess_game.h:25-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L30)
- [marble_game.h:21-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L26)
- [go_game.h:28-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L33)
- [trivia_game.h:37-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L42)
- [arkanoid_game.h:23-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L28)
- [lode_game.h:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L29)

## Conclusion
The game module system provides a clean, extensible framework where each game adheres to a standard interface for lifecycle management, input handling, and persistence. The Arcade selector and centralized scripts coordinate launching and closing games safely, while the IMU subsystem delivers consistent input across modules. By following the established patterns—preallocated UI, time-sliced processing, deferred NVS writes, and magic-versioned saves—you can add new games with minimal integration effort and maintain high performance on the device.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Adding a New Game Module: Step-by-Step
1. Define a namespace and UI struct with LVGL pointers and fonts
2. Implement open(ui), close(), is_open(), and optional on_imu()/calibrate()
3. Create a save structure with a unique magic constant and persist_save()/persist_load()
4. Add an LVGL page entry in tab5-lvgl.yaml under pages gaming section
5. Add a button in game_selector.yaml that:
   - Executes tab5_games_close_all
   - Shows page_<newgame>
   - Executes tab5_<newgame>_open
6. Add a tab5_<newgame>_open script in tab5-scripts.yaml to build UI and call open()
7. If using IMU, ensure is_open() participates in adaptive polling and implement on_imu()
8. Register the game in tab5_games_close_all to ensure proper cleanup

**Section sources**
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [game_selector.yaml:101-276](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L276)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)