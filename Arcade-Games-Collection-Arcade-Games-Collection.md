# Arcade Games Collection

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
- [architecture.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
- [draughts_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h)
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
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
This document explains the embedded arcade games collection built as proof-of-concept prototypes on an ESP32-P4 device. It covers the shared game module architecture, input handling (touch and IMU), per-game characteristics, persistence via NVS, and performance strategies to sustain smooth gameplay. The eight consoles are:
- Fil d’Or (marble roguelite with tilt controls)
- Arkanoid (breakout clone with power-ups)
- Neon Apron (portrait-mode pinball)
- Coureur d’Or (Lode Runner)
- Go Tab (strategy game with AI)
- Trial Poursuite (trivia quiz)
- Dames Tab (draughts with AI)
- Roi Noir (FIDE chess with 5 AI levels)

All games run as standalone LVGL pages with skip:true, empty YAML containers, C++-built content, lv_timer lifecycle management, and NVS persistence for state. They operate fully offline with zero Home Assistant dependency during gameplay.

## Project Structure
The firmware is organized into modular ESPHome packages and C++ modules. The dashboard lives on a single LVGL page; the nine gaming pages (arcade selector plus one per console) are declared separately and skipped from swipe navigation. Each game has:
- A dedicated LVGL page entry with skip:true
- A minimal YAML component file declaring only container widgets
- A C++ namespace implementing open/close/is_open/on_imu and persistence
- An opening script that injects LVGL pointers and fonts

```mermaid
graph TB
A["tab5-lvgl.yaml<br/>Pages + Game Pages"] --> B["ui_components/*_game.yaml<br/>Empty containers"]
A --> C["tab5-scripts.yaml<br/>Open scripts"]
C --> D["Marble::open(...)"]
C --> E["Arkanoid::open(...)"]
C --> F["Pinball::open(...)"]
C --> G["Lode::open(...)"]
C --> H["Go::open(...)"]
C --> I["Trivia::open(...)"]
C --> J["Draughts::open(...)"]
C --> K["Chess::open(...)"]
L["tab5-imu.yaml<br/>BMI270 polling"] --> D
L --> E
L --> F
L --> G
L --> H
L --> I
L --> J
L --> K
```

**Diagram sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

**Section sources**
- [README.md:121-188](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L121-L188)
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)

## Core Components
- Shared game interface pattern: each game exposes open(ui), close(), is_open(), on_imu(ax, ay, az), calibrate()/calibrate_flat(), persist_save(), persist_load().
- UI struct injection: scripts build a UI struct with LVGL object pointers and font references, then call the game’s open().
- lv_timer lifecycle: created when a game opens, destroyed when closed; no CPU cost when idle.
- NVS persistence: each game defines a save struct with a magic constant; layout changes require bumping the magic to avoid reading stale data.
- Adaptive IMU polling: default 10 Hz at rest; increases to ~30 Hz when tilt-controlled games are active.

Key files defining these patterns:
- Open scripts centralize UI pointer injection and invocation
- IMU routing calls each game’s on_imu handler based on active consumers
- Page definitions ensure games are isolated and not reachable by swipe

**Section sources**
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [marble_game.h:32-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L89)
- [arkanoid_game.h:39-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L39-L90)
- [pinball_game.h:61-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L61-L123)
- [lode_game.h:46-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L46-L150)
- [go_game.h:34-137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L137)
- [trivia_game.h:61-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L61-L146)
- [draughts_game.h:30-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L30-L167)
- [chess_game.h:34-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L145)

## Architecture Overview
The arcade subsystem follows a strict separation between UI definition (minimal YAML) and logic (C++). Navigation uses lvgl.page.show or lv_scr_load. The adaptive IMU system routes acceleration samples to active games. Persistence is local and robust via NVS with magic validation.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Pages"
participant Scripts as "Open Scripts"
participant Game as "Game Namespace"
participant IMU as "BMI270"
participant NVS as "NVS Storage"
User->>LVGL : Tap game card
LVGL->>Scripts : Execute tab5_<game>_open
Scripts->>Game : Build UI struct and call open(ui)
Game->>Game : Create lv_timer, preallocate LVGL pool
Note over Game : Game loop runs until close()
IMU-->>Game : on_imu(ax, ay, az)
Game->>Game : Update input/filtering
Game->>NVS : persist_save() at key moments
User->>Game : Close game
Game->>Game : Destroy lv_timer, save state
```

**Diagram sources**
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [marble_game.h:66-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L66-L89)
- [arkanoid_game.h:67-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L67-L90)
- [pinball_game.h:99-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L99-L123)
- [lode_game.h:120-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L120-L150)
- [go_game.h:121-137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L121-L137)
- [trivia_game.h:126-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L146)
- [draughts_game.h:156-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L156-L167)
- [chess_game.h:122-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L145)

## Detailed Component Analysis

### Shared Game Module Architecture
Each game implements a consistent API:
- open(ui): constructs UI once, starts lv_timer
- close(): stops timer, saves state, hides overlay
- is_open(): used for IMU routing and closing all games
- on_imu(...): lightweight filtering and state update
- calibrate()/calibrate_flat(): sets flat reference offsets
- persist_save()/persist_load(): NVS read/write with magic validation

```mermaid
classDiagram
class Marble {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+calibrate() void
+persist_save() void
+persist_load() void
}
class Arkanoid {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+calibrate() void
+persist_save() void
+persist_load() void
}
class Pinball {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+calibrate_flat() void
+persist_save() void
+persist_load() void
}
class Lode {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+on_dir(dir, pressed) void
+on_dig(right) void
+calibrate() void
+persist_save() void
+persist_load() void
}
class Go {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+persist_save() void
+persist_load() void
}
class Trivia {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+persist_save() void
+persist_load() void
}
class Draughts {
+open(ui) void
+close() void
+is_open() bool
+on_imu(ax, ay, az) void
+ai_step() void
+persist_save() void
+persist_load() void
}
class Chess {
+open(ui) void
+close() void
+is_open() bool
+ai_step() void
+on_imu(ax, ay, az) void
+perft_log(depth) void
+persist_save() void
+persist_load() void
}
```

**Diagram sources**
- [marble_game.h:66-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L66-L89)
- [arkanoid_game.h:67-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L67-L90)
- [pinball_game.h:99-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L99-L123)
- [lode_game.h:120-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L120-L150)
- [go_game.h:121-137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L121-L137)
- [trivia_game.h:126-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L146)
- [draughts_game.h:156-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L156-L167)
- [chess_game.h:122-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L145)

**Section sources**
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [marble_game.h:66-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L66-L89)
- [arkanoid_game.h:67-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L67-L90)
- [pinball_game.h:99-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L99-L123)
- [lode_game.h:120-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L120-L150)
- [go_game.h:121-137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L121-L137)
- [trivia_game.h:126-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L146)
- [draughts_game.h:156-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L156-L167)
- [chess_game.h:122-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L145)

### Input Handling Mechanisms
- Touch controls: Each game handles taps, holds, and gestures through LVGL events injected via scripts and YAML containers.
- Tilt sensing via BMI270 IMU: Acceleration samples are routed to active games. For marble, arkanoid, lode, go, trivia, and pinball (nudge), this provides responsive control.
- Adaptive polling: Default 10 Hz at rest; increases to ~30 Hz when tilt-controlled games are open. This balances responsiveness and power efficiency.

```mermaid
flowchart TD
Start([IMU Sample]) --> CheckActive{"Any tilt game open?"}
CheckActive --> |Yes| FastPoll["Set interval 33ms<br/>Restart poller"]
CheckActive --> |No| SlowPoll["Set interval 100ms<br/>Restart poller"]
FastPoll --> Route["Route to Marble/Arkanoid/Lode/Go/Trivia/Pinball on_imu"]
SlowPoll --> Route
Route --> Filter["Lightweight filtering per game"]
Filter --> End([Update game state])
```

**Diagram sources**
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

**Section sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [README.md:191-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L191-L279)
- [README.md:282-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L282-L326)
- [README.md:329-420](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L329-L420)
- [README.md:423-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L423-L475)
- [README.md:477-579](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L477-L579)
- [README.md:581-622](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L581-L622)
- [README.md:624-670](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L624-L670)
- [README.md:672-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L672-L800)

### Per-Game Characteristics

#### Fil d’Or (Marble Roguelite)
- Tilt-controlled marble navigating themed rooms with traps, pickups, and bosses
- Meta-progression via souls, upgrades, and equipment slots
- NVS persistence for meta-state, difficulty, god mode, calibration offsets
- Physics at 30 Hz with sub-stepping for collision stability

**Section sources**
- [README.md:191-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L191-L279)
- [marble_game.h:32-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L89)

#### Arkanoid (Breakout Clone)
- Retro breakout with 8 levels, power-ups, combo scoring
- IMU or touch paddle control with sensitivity and calibration
- NVS top-10 scores with level reached and control mode

**Section sources**
- [README.md:282-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L282-L326)
- [arkanoid_game.h:39-90](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L39-L90)

#### Neon Apron (Portrait Pinball)
- Portrait orientation flip with automatic rotation switching
- Nudge-based physics with tilt detection and multiball modes
- NVS career stats, top scores, and nudge sensitivity

**Section sources**
- [README.md:329-420](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L329-L420)
- [pinball_game.h:61-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L61-L123)

#### Coureur d’Or (Lode Runner)
- Grid-based platformer with digging mechanics and guard AI
- 10 levels with unlock progression and speed settings
- NVS scores, best time, unlocked levels, and control mode

**Section sources**
- [README.md:423-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L423-L475)
- [lode_game.h:46-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L46-L150)

#### Go Tab (Strategy Game)
- Full Go rules with ko, handicap, Chinese scoring, and territory marking
- Time-sliced AI with depth limits and evaluation functions
- NVS settings, statistics, and ongoing game state

**Section sources**
- [README.md:477-579](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L477-L579)
- [go_game.h:34-137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L137)

#### Trial Poursuite (Trivia Quiz)
- Authentic wheel board with categories and team play
- 720 French questions across 6 categories
- NVS settings, stats, and ongoing game state

**Section sources**
- [README.md:581-622](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L581-L622)
- [trivia_game.h:61-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L61-L146)

#### Dames Tab (Draughts)
- International 10×10 and English 8×8 variants
- Time-sliced AI with alpha-beta pruning and quiescence search
- NVS settings, W/D/L stats, and ongoing game state

**Section sources**
- [README.md:624-670](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L624-L670)
- [draughts_game.h:30-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L30-L167)

#### Roi Noir (FIDE Chess)
- Complete FIDE rules including castling, en passant, promotion, and draws
- 5 AI levels with time-sliced search and evaluation
- Custom chess piece font with two-layer rendering
- NVS settings, stats, and ongoing game state with clock support

**Section sources**
- [README.md:672-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L672-L800)
- [chess_game.h:34-145](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L145)

## Dependency Analysis
The arcade system has clear dependencies:
- LVGL pages define structure but remain minimal
- Scripts inject UI context and trigger game lifecycle
- IMU routing depends on active game states
- Each game is self-contained with local NVS persistence

```mermaid
graph LR
LVGL["tab5-lvgl.yaml"] --> Scripts["tab5-scripts.yaml"]
Scripts --> Games["Game Namespaces"]
IMU["tab5-imu.yaml"] --> Games
Games --> NVS["NVS Persistence"]
Games --> LVGL
```

**Diagram sources**
- [tab5-lvgl.yaml:679-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L679-L747)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

**Section sources**
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)
- [tab5-scripts.yaml:16-196](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L16-L196)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

## Performance Considerations
- 60 FPS target on ESP32-P4 achieved through:
  - Pre-allocated LVGL pools with zero runtime allocation
  - lv_timer lifecycle management (create on open, destroy on close)
  - Adaptive IMU polling (10 Hz vs 30 Hz)
  - Minimal redraws (only changed values updated)
  - Efficient collision and physics with sub-stepping
- Memory management:
  - Static buffers for complex games (chess move history, Zobrist tables)
  - Local palettes to avoid global conflicts
  - NVS persistence with magic validation to prevent corruption
- Experimental nature:
  - AI-generated code prototypes focused on functionality over polish
  - Conservative design choices prioritize stability and performance

**Section sources**
- [README.md:272-279](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L272-L279)
- [README.md:318-326](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L318-L326)
- [README.md:395-420](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L395-L420)
- [README.md:467-475](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L467-L475)
- [README.md:562-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L562-L569)
- [README.md:719-732](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L719-L732)
- [architecture.md:224-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/architecture.md#L224-L239)

## Troubleshooting Guide
Common issues and solutions:
- Screen orientation problems in pinball: Ensure rotation switching works correctly and LVGL component pointer is properly injected
- IMU not responding: Check adaptive polling intervals and verify game is marked as open
- NVS corruption: Magic validation will reset to defaults if format mismatch detected
- Game not appearing: Verify page definition with skip:true and proper include in scripts
- Performance drops: Monitor lv_timer usage and ensure proper cleanup on game close

**Section sources**
- [pinball_game.h:94-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L94-L97)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)
- [marble_game.h:22-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L22-L28)
- [arkanoid_game.h:23-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L28)
- [pinball_game.h:42-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L50)
- [lode_game.h:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L29)
- [go_game.h:28-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L33)
- [trivia_game.h:37-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L42)
- [draughts_game.h:23-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L23-L28)
- [chess_game.h:25-30](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L30)

## Conclusion
The arcade games collection demonstrates a robust, modular approach to embedded game development on resource-constrained hardware. The shared architecture enables rapid prototyping while maintaining performance and reliability. Each game leverages local persistence, efficient input handling, and careful memory management to deliver engaging experiences on the ESP32-P4 platform. The experimental nature of the AI-generated code provides a foundation for future enhancements and refinements.