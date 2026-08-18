# Game Interface Pages

<cite>
**Referenced Files in This Document**
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [marble_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
- [pinball_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml)
- [lode_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml)
- [go_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml)
- [trivia_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml)
- [chess_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml)
- [draughts_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [pinball_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp)
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
- [trivia_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [draughts_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp)
- [0002-single-page-swipe-navigation.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md)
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
This document explains the arcade game interface system that provides a grid-based launcher for eight games, each running on its own LVGL page with swipe navigation disabled. It covers layout and navigation, input handling patterns (touch and tilt), portrait mode support for the pinball game, NVS-based state persistence, performance optimizations for real-time rendering on embedded hardware, and the modular structure that makes adding new games straightforward.

## Project Structure
The arcade system is composed of:
- A dedicated LVGL page for the game selector grid displaying eight consoles.
- One LVGL page per game, declared with skip enabled to isolate them from dashboard swipe navigation.
- YAML component files that declare minimal container shells; C++ modules build all runtime UI and logic.
- A decision document that formalizes the single-page swipe rule and why game pages are sandboxed.

```mermaid
graph TB
A["page_main (dashboard)"] --> B["page_arcade (selector grid)"]
B --> C1["page_marble"]
B --> C2["page_arkanoid"]
B --> C3["page_pinball"]
B --> C4["page_lode"]
B --> C5["page_go"]
B --> C6["page_trivia"]
B --> C7["page_chess"]
B --> C8["page_draughts"]
```

**Diagram sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)

**Section sources**
- [tab5-lvgl.yaml:679-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L746)
- [0002-single-page-swipe-navigation.md:23-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0002-single-page-swipe-navigation.md#L23-L27)

## Core Components
- Game selector grid: a full-screen page with a regular 4×2 grid of equal-sized cards. Each card closes any active game, navigates to the target game page, then opens that game’s console via scripts.
- Individual game pages: each declares a root container sized for landscape (1280×720) except pinball (portrait 720×1280). They expose HUD, field, and panel containers; C++ builds all dynamic content at open time.
- Navigation isolation: every game page sets skip so LVGL gesture pagination cannot enter or leave these pages accidentally.
- Orientation handling: most games run in landscape; pinball toggles rotation to portrait while playing and restores it on close.

Key responsibilities by file:
- tab5-lvgl.yaml: declares all game pages, marks them with skip, includes their UI components.
- game_selector.yaml: defines the 8-card grid and click actions.
- Per-game YAMLs: define root/HUD/field/panel containers and sizes.
- Per-game C++: implements game loop, input, rendering, and NVS persistence.

**Section sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [marble_game.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L1-L75)
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [pinball_game.yaml:22-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L70)
- [lode_game.yaml:1-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L1-L86)
- [go_game.yaml:1-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L1-L71)
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)
- [chess_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L1-L74)
- [draughts_game.yaml:1-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L1-L62)

## Architecture Overview
The architecture separates UI declaration (YAML) from runtime behavior (C++):
- YAML declares lightweight containers and page boundaries.
- C++ constructs widgets once, reuses them via show/hide and move operations, and drives a fixed-rate timer for updates.
- Input is handled consistently across games: touch events drive menus and gameplay; tilt/IMU data drives physics or movement where applicable.
- State persists to NVS using per-game keys and versioned magic values to guard against schema changes.

```mermaid
sequenceDiagram
participant User as "User"
participant Grid as "Game Selector"
participant LVGL as "LVGL Page Manager"
participant Game as "Game C++ Module"
participant NVS as "NVS Storage"
User->>Grid : Tap game card
Grid->>Game : Close any active game
Grid->>LVGL : Show target game page
LVGL-->>Game : Open callback
Game->>NVS : Load settings/scores
Game->>Game : Build UI once, start timers
loop Game Loop
Game->>Game : Process inputs (touch/tilt)
Game->>Game : Update simulation
Game->>LVGL : Render only changed elements
end
User->>Game : Exit via hub
Game->>NVS : Persist state
Game->>LVGL : Hide/close, return to grid
```

**Diagram sources**
- [game_selector.yaml:101-178](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L178)
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [marble_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1-L20)
- [arkanoid_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L20)
- [lode_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1-L20)
- [go_game.cpp:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L16)
- [trivia_game.cpp:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1-L22)
- [chess_game.cpp:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1-L27)
- [draughts_game.cpp:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1-L10)

## Detailed Component Analysis

### Game Selector Grid
- Layout: full-screen overlay sized 1280×720 with a 4×2 grid of identical cards.
- Interaction: each card executes a three-step sequence—close all games, navigate to the target page, open the game console.
- Visuals: icons and labels are defined declaratively; no C++ logic here.

```mermaid
flowchart TD
Start(["Card Click"]) --> CloseAll["Close active game"]
CloseAll --> Navigate["Show target game page"]
Navigate --> OpenGame["Open game console"]
OpenGame --> End(["Game Running"])
```

**Diagram sources**
- [game_selector.yaml:101-178](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L178)

**Section sources**
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)

### Individual Game Pages
Each game follows the same page pattern:
- Root container sized for the intended orientation.
- HUD bar at top for status.
- Field area for gameplay.
- Panel overlay for menus, hidden during play.

Examples:
- Marble: 1280×720 root, 48px HUD, 672px field, panel overlay.
- Arkanoid: 1280×720 root, 48px HUD, 672px field, panel overlay.
- Lode Runner: 1280×720 root, 48px HUD, 672px field, pad and panel overlays.
- Go: 1280×720 root, 60px HUD, 660px field, side panel.
- Trivia: 1280×720 root, 48px HUD, 672px board, panel overlay.
- Chess: 1280×720 root, 40px HUD, board + side panel.
- Draughts: 1280×720 root, 48px HUD, 672px field, panel overlay.

**Section sources**
- [marble_game.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L1-L75)
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [lode_game.yaml:1-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L1-L86)
- [go_game.yaml:1-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L1-L71)
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)
- [chess_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L1-L74)
- [draughts_game.yaml:1-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L1-L62)

### Pinball Portrait Mode and Rotation Handling
Pinball is the only game that changes screen orientation:
- On open, it switches LVGL to portrait (720×1280).
- On close, it restores landscape (rotation 270).
- Touch coordinates follow rotation automatically through LVGL’s input transformation.

```mermaid
stateDiagram-v2
[*] --> Landscape
Landscape --> Portrait : "Open Pinball"
Portrait --> Landscape : "Close Pinball"
```

**Diagram sources**
- [pinball_game.h:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L22)
- [pinball_game.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1-L25)
- [pinball_game.yaml:22-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L70)

**Section sources**
- [pinball_game.h:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L22)
- [pinball_game.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1-L25)
- [pinball_game.yaml:22-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L70)

### Input Handling Patterns
Across games, input is handled consistently:
- Touch: taps and drags drive menu selection, piece placement, and gameplay actions.
- Tilt/IMU: used for physics-driven movement (e.g., marble acceleration, arkanoid paddle control).
- Timers: fixed-frequency lv_timer ticks update simulation and render only what changed.

Patterns observed:
- Marble uses tilt deadzone, smoothing, and clamping to derive acceleration and dash impulses.
- Arkanoid supports both touch buttons and IMU-driven paddle movement with friction and speed limits.
- Lode Runner uses discrete grid movement with configurable speed and optional tilt direction thresholds.
- Go, Trivia, Chess, and Draughts primarily use touch for precise selections and moves.

**Section sources**
- [marble_game.cpp:28-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L28-L59)
- [arkanoid_game.cpp:28-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L28-L75)
- [lode_game.cpp:45-115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L45-L115)
- [go_game.cpp:37-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L37-L60)
- [trivia_game.cpp:34-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L34-L64)
- [chess_game.cpp:38-66](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L38-L66)
- [draughts_game.cpp:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1-L10)

### Game State Persistence with NVS
Every game persists settings and progress to NVS:
- Each module defines a unique save magic and preference key to detect schema changes and avoid incompatible loads.
- Writes are often deferred or batched to reduce flash wear and keep the UI responsive.

Highlights:
- Marble, Arkanoid, Lode, Go, Trivia, Chess, and Draughts all define SAVE_MAGIC and PREF_KEY constants.
- Go explicitly delays NVS writes with a dirty flag and time window, forcing sync at safe points (menu, end, close).

**Section sources**
- [marble_game.cpp:64-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L64-L69)
- [arkanoid_game.cpp:83-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L83-L86)
- [lode_game.cpp:112-115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L112-L115)
- [go_game.cpp:41-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L41-L43)
- [trivia_game.cpp:63-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L63-L64)
- [chess_game.cpp:68-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L68-L70)
- [draughts_game.cpp:40-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L40-L42)
- [go_game.cpp:9-12](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L9-L12)

### Responsive Design and Orientation Adaptation
- Most games assume landscape 1280×720 and size HUD/field accordingly.
- Pinball overrides this by switching to portrait 720×1280 for the duration of play.
- The LVGL page definitions ensure each game runs in isolation with scrollbars off and skip enabled.

**Section sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [pinball_game.yaml:22-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L70)
- [pinball_game.h:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L22)

### Modular Game Component Structure
Adding a new game follows a consistent pattern:
- Create a new LVGL page entry with skip enabled in tab5-lvgl.yaml.
- Add a minimal YAML component defining root/HUD/field/panel containers.
- Implement C++ module to build UI at open, handle input, run a timer-driven loop, and persist state to NVS.
- Wire the new game into the selector grid with a card that closes other games, navigates, and opens the new game.

**Section sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [game_selector.yaml:101-178](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L178)

## Dependency Analysis
The following diagram shows how pages include their UI components and how C++ modules depend on LVGL and NVS APIs.

```mermaid
graph LR
LVGL["tab5-lvgl.yaml"] --> GSel["ui_components/game_selector.yaml"]
LVGL --> GMarble["ui_components/marble_game.yaml"]
LVGL --> GArkanoid["ui_components/arkanoid_game.yaml"]
LVGL --> GPinball["ui_components/pinball_game.yaml"]
LVGL --> GLode["ui_components/lode_game.yaml"]
LVGL --> GGo["ui_components/go_game.yaml"]
LVGL --> GTrivia["ui_components/trivia_game.yaml"]
LVGL --> GChess["ui_components/chess_game.yaml"]
LVGL --> GDraughts["ui_components/draughts_game.yaml"]
GMarble --> MCpp["marble_game.cpp"]
GArkanoid --> ACpp["arkanoid_game.cpp"]
GPinball --> PCpp["pinball_game.cpp/.h"]
GLode --> LCpp["lode_game.cpp"]
GGo --> GOCpp["go_game.cpp"]
GTrivia --> TRiv["trivia_game.cpp"]
GChess --> CCpp["chess_game.cpp"]
GDraughts --> DCpp["draughts_game.cpp"]
```

**Diagram sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [marble_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1-L20)
- [arkanoid_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L20)
- [pinball_game.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1-L25)
- [pinball_game.h:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L22)
- [lode_game.cpp:1-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1-L20)
- [go_game.cpp:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L16)
- [trivia_game.cpp:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1-L22)
- [chess_game.cpp:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1-L27)
- [draughts_game.cpp:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1-L10)

**Section sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)

## Performance Considerations
- Preallocate LVGL widgets once and reuse via show/hide and move operations to avoid allocations in the hot path.
- Use fixed-frequency timers (typically 25–33 ms) to decouple simulation from rendering; idle states can slow tick rates to conserve CPU.
- Minimize redraws by caching last-rendered states and updating only changed regions or labels.
- Avoid heavy string operations in hot paths; format numbers directly into buffers when needed.
- Defer NVS writes to reduce flash wear and latency spikes; force sync at safe points like menu transitions or game exit.
- For pinball, account for software rotation overhead; limit heavy work during orientation changes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Swipe navigation into/out of games: Ensure each game page has skip enabled so gestures do not interfere. If a game appears unreachable or unresponsive, verify its page definition includes skip.
- Pinball orientation issues: Confirm the game toggles rotation on open/close and that the display config includes rotation support; otherwise set_rotation calls will be no-ops.
- Stuttering or lag: Check that widget creation happens only at open time and that the timer tick avoids allocations and heavy computations. Validate that only changed UI elements are updated.
- Lost progress: Verify NVS keys and magic versions match current code; mismatched magic indicates a schema change requiring a reset or migration.

**Section sources**
- [tab5-lvgl.yaml:685-746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L746)
- [pinball_game.h:1-22](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L22)
- [pinball_game.cpp:1-25](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1-L25)
- [marble_game.cpp:64-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L64-L69)
- [arkanoid_game.cpp:83-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L83-L86)
- [lode_game.cpp:112-115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L112-L115)
- [go_game.cpp:41-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L41-L43)
- [trivia_game.cpp:63-64](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L63-L64)
- [chess_game.cpp:68-70](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L68-L70)
- [draughts_game.cpp:40-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L40-L42)

## Conclusion
The arcade interface system cleanly separates UI layout from runtime logic, isolates each game on its own LVGL page, and standardizes input and persistence patterns. The grid-based launcher provides a consistent entry point, while the modular design enables easy addition of new games. With careful attention to orientation handling, NVS-backed persistence, and performance-conscious rendering, the system delivers responsive gameplay on embedded hardware.