# Entertainment and Game Components

<cite>
**Referenced Files in This Document**
- [game_selector.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml)
- [tab5-lvgl.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [draughts_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h)
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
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
This document describes the entertainment system for the Tab5 device, focusing on the arcade hub and eight embedded games: chess, arkanoid, draughts, go, lode runner, marble roguelite, trivia quiz, and pinball. It explains the shared module architecture, input handling (touch and IMU tilt), NVS persistence for states and high scores, consistent UI patterns across games, configuration options (difficulty, player preferences), and performance techniques to ensure smooth gameplay on embedded hardware.

## Project Structure
The entertainment system is composed of:
- A dedicated LVGL page for the arcade hub that lists all games as cards.
- One LVGL page per game, each including a minimal YAML with four empty containers plus fonts; all rendering and logic are implemented in C++.
- An IMU subsystem that routes acceleration data to active games.
- Per-game modules exposing a uniform API: open/close/is_open, on_imu, persist_save/persist_load, and optional calibration methods.

```mermaid
graph TB
Hub["Arcade Hub<br/>ui_components/game_selector.yaml"] --> PageMarble["page_marble"]
Hub --> PageArkanoid["page_arkanoid"]
Hub --> PagePinball["page_pinball"]
Hub --> PageLode["page_lode"]
Hub --> PageGo["page_go"]
Hub --> PageTrivia["page_trivia"]
Hub --> PageChess["page_chess"]
Hub --> PageDraughts["page_draughts"]
subgraph "IMU Input"
IMU["BMI270 sensors<br/>tab5-imu.yaml"]
end
subgraph "Games"
Marble["Marble::open/close/on_imu/persist_*"]
Arkanoid["Arkanoid::open/close/on_imu/persist_*"]
Lode["Lode::open/close/on_imu/persist_*"]
Go["Go::open/close/on_imu/persist_*"]
Trivia["Trivia::open/close/on_imu/persist_*"]
Chess["Chess::open/close/on_imu/persist_*"]
Draughts["Draughts::open/close/on_imu/persist_*"]
Pinball["Pinball::open/close/on_imu/persist_*"]
end
IMU --> Marble
IMU --> Arkanoid
IMU --> Lode
IMU --> Go
IMU --> Trivia
IMU --> Chess
IMU --> Draughts
IMU --> Pinball
```

**Diagram sources**
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:32-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L32-L74)

**Section sources**
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:1-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L1-L144)

## Core Components
Each game module exposes a consistent interface:
- UI struct with LVGL handles and fonts injected at open time.
- open(ui): constructs UI once, starts an lv_timer for gameplay, idempotent.
- close(): stops timer, persists state, hides overlay.
- is_open(): returns true while the game overlay is visible.
- on_imu(ax, ay, az): lightweight IMU callback used by tilt-based games or shake hints.
- persist_save()/persist_load(): read/write NVS structures with magic-versioning.

Common patterns:
- Full-screen 1280x720 pages with a HUD band and a field area.
- Menus built in C++ over a panel container provided by YAML.
- Local palettes defined per module to avoid global style conflicts.
- NVS save structs are trivially copyable with a magic constant to detect layout changes.

**Section sources**
- [chess_game.h:25-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L153)
- [arkanoid_game.h:23-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L93)
- [draughts_game.h:23-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L23-L170)
- [go_game.h:28-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L140)
- [lode_game.h:24-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L153)
- [marble_game.h:21-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L92)
- [trivia_game.h:23-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L23-L149)
- [pinball_game.h:42-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L126)

## Architecture Overview
The runtime flow is event-driven:
- The hub navigates to a game page and calls the corresponding open script.
- Each game builds its UI once and starts an lv_timer tick loop.
- IMU events are routed to all active games via tab5-imu.yaml callbacks.
- Games periodically persist state to NVS on key transitions.
- Closing a game stops timers, saves state, and returns to the hub.

```mermaid
sequenceDiagram
participant User as "User"
participant Hub as "Arcade Hub"
participant LVGL as "LVGL Pages"
participant Game as "Game Module"
participant IMU as "IMU System"
participant NVS as "NVS Storage"
User->>Hub : "Tap game card"
Hub->>LVGL : "Show page_<game>"
Hub->>Game : "open(UI)"
Game->>Game : "Build UI once, start lv_timer"
loop Gameplay
IMU-->>Game : "on_imu(ax,ay,az)"
Game->>Game : "tick() update physics/logic"
Game->>NVS : "persist_save() on milestones"
end
User->>Game : "Quit / Close"
Game->>NVS : "persist_save()"
Game->>LVGL : "Hide overlay"
```

**Diagram sources**
- [game_selector.yaml:101-277](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L277)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [chess_game.h:122-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L153)
- [arkanoid_game.h:67-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L67-L93)
- [lode_game.h:120-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L120-L153)
- [marble_game.h:66-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L66-L92)
- [trivia_game.h:126-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L149)
- [pinball_game.h:99-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L99-L126)

## Detailed Component Analysis

### Arcade Hub (Game Selector)
- A full-page LVGL grid of 8 game cards, each triggering:
  - Close any running game.
  - Navigate to the target page.
  - Execute the game’s open script.
- Cards include iconography, titles, and short descriptions.

```mermaid
flowchart TD
Start(["User taps card"]) --> CloseAll["Close current game"]
CloseAll --> ShowPage["Show page_<game>"]
ShowPage --> OpenGame["Execute tab5_<game>_open"]
OpenGame --> RunGame["Game builds UI + starts timer"]
```

**Diagram sources**
- [game_selector.yaml:101-277](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L277)

**Section sources**
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)

### IMU Input Routing
- Acceleration samples from BMI270 are delivered to all games via internal motion sensors.
- Active games receive on_imu; some use it for tilt control, others for shake-to-hint or nudge.
- Polling rate adapts dynamically based on which games are open.

```mermaid
flowchart TD
Accel["Accelerometer sample"] --> Route["Callback chain"]
Route --> Marble["Marble::on_imu"]
Route --> Arkanoid["Arkanoid::on_imu"]
Route --> Lode["Lode::on_imu"]
Route --> Go["Go::on_imu"]
Route --> Trivia["Trivia::on_imu"]
Route --> Chess["Chess::on_imu"]
Route --> Draughts["Draughts::on_imu"]
Route --> Pinball["Pinball::on_imu"]
```

**Diagram sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)

**Section sources**
- [tab5-imu.yaml:1-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L1-L144)

### Chess (Roi Noir)
- Full FIDE rules engine separated from rendering; AI runs in slices via ai_step driven by lv_timer.
- UI uses preallocated LVGL objects; two-layer piece rendering via Unicode font layers.
- NVS stores settings, stats, and resume state (FEN, clocks).
- IMU shake can request a hint when enabled.

```mermaid
classDiagram
class Chess_UI {
+root
+hud
+board
+panel
+lvgl
+home_idx
+f_small
+f_mid
+f_big
+f_piece
}
class ChessSave {
+magic
+elo
+games
+level
+mode
+human_side
+clock_opt
+gestures
+rule50
+show_eval
+demo_speed
+resume fields...
}
Chess_UI <.. Chess : "constructed by open()"
ChessSave <.. Chess : "persisted by persist_*"
```

**Diagram sources**
- [chess_game.h:34-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L120)
- [chess_game.h:122-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L153)

**Section sources**
- [chess_game.h:1-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L1-L153)
- [chess_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1-L200)

### Arkanoid (Arcanoïde)
- Breakout-style game with 8 levels, power-ups, combo scoring, and lives.
- Physics uses fixed timestep with substeps to prevent tunneling.
- NVS stores top scores, control mode, sensitivity, and IMU calibration offsets.
- IMU controls paddle movement; buttons also supported.

```mermaid
flowchart TD
Tick["lv_timer tick"] --> Update["Update ball/paddle/power-ups"]
Update --> Collide["Collision detection (substeps)"]
Collide --> Score["Score & combos"]
Score --> Persist["persist_save() on milestones"]
```

**Diagram sources**
- [arkanoid_game.cpp:24-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L24-L100)
- [arkanoid_game.h:23-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L93)

**Section sources**
- [arkanoid_game.h:1-93](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L1-L93)
- [arkanoid_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1-L200)

### Draughts (Dames Tab)
- International draughts (default 10x10) with English/checkers variant option.
- Time-sliced AI and move generation; persistent board state for resuming.
- NVS stores variants, modes, human color, AI level, and W/D/L stats.
- IMU shake triggers hint when enabled.

```mermaid
classDiagram
class Engine_Pos {
+sq[MAX_SQ]
+n
+side
+must_from
+variant
+no_progress
}
class Engine_Move {
+from
+to
+caps[]
+path[]
+promote
}
Engine_Move --> Engine_Pos : "applies to"
```

**Diagram sources**
- [draughts_game.h:99-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L99-L154)

**Section sources**
- [draughts_game.h:1-170](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L1-L170)

### Go (Go Tab)
- Supports 9x9, 13x13, 19x19 boards with local AI.
- NVS stores size, mode, human color, AI level, handicap, and various toggles.
- IMU shake can trigger hints; last-move marker and territory preview options available.

```mermaid
flowchart TD
Setup["Select size/mode/handicap"] --> Play["Place stones, passes"]
Play --> End{"Two consecutive passes?"}
End --> |Yes| Score["Scoring & results"]
End --> |No| Play
Score --> Persist["persist_save()"]
```

**Diagram sources**
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)
- [go_game.h:121-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L121-L140)

**Section sources**
- [go_game.h:1-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L1-L140)

### Lode Runner (Coureur d'Or)
- Classic platformer clone with digging mechanics, ladders, guards, and gold collection.
- NVS stores top scores, unlocked levels, control mode, sensitivity, assist mode, speed tier, and calibration.
- Touch pad zones provide directional and dig actions; IMU tilt supports movement.

```mermaid
sequenceDiagram
participant Player as "Player"
participant Pad as "Touch Pad"
participant Game as "Lode : : tick"
participant IMU as "IMU"
Player->>Pad : "Direction / Dig"
IMU-->>Game : "on_imu"
Game->>Game : "Move, dig, collision"
Game->>Game : "Collect gold / evade guards"
Game->>Game : "persist_save() on level change"
```

**Diagram sources**
- [lode_game.h:46-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L46-L153)

**Section sources**
- [lode_game.h:1-153](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L1-L153)

### Marble Roguelite (Fil d’Or)
- Tilt-controlled marble roguelite with meta-progression, upgrades, equipment slots, and difficulty modes.
- NVS stores souls, runs, wins, best time, items, deepest room reached, stat levels, equipment, skin, difficulty, god mode, and calibration.
- IMU tilt drives movement; calibration sets flat reference.

```mermaid
flowchart TD
StartRun["Start run"] --> Explore["Explore rooms"]
Explore --> Collect["Collect souls / items"]
Collect --> Upgrade["Upgrade stats / equip items"]
Upgrade --> Deeper{"Reach deeper room?"}
Deeper --> |Yes| Explore
Deeper --> |No| EndRun["End run"]
EndRun --> Persist["persist_save() meta-progress"]
```

**Diagram sources**
- [marble_game.h:32-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L92)

**Section sources**
- [marble_game.h:1-92](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L1-L92)

### Trivia Quiz (Trial Poursuite)
- Retro quiz with authentic wheel layout, categories, dice roll via IMU shake, and team play up to 6 teams.
- NVS stores stats, difficulty, timer, shake toggle, team roster, and in-progress game state.
- IMU shake rolls the die; touch selects answers and navigates menus.

```mermaid
sequenceDiagram
participant Team as "Team"
participant Wheel as "Wheel Board"
participant Game as "Trivia : : tick"
participant IMU as "IMU"
Team->>Wheel : "Move token"
IMU-->>Game : "on_imu -> roll dice"
Game->>Game : "Ask question, validate answer"
Game->>Game : "Award wedge / points"
Game->>Game : "persist_save() on milestones"
```

**Diagram sources**
- [trivia_game.h:23-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L23-L79)
- [trivia_game.h:126-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L149)

**Section sources**
- [trivia_game.h:1-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L1-L149)

### Pinball (Neon Apron)
- Portrait-oriented pinball table unique among games; switches LVGL rotation to portrait during play and restores landscape on exit.
- NVS stores career stats, top scores, nudge sensitivity, SFX toggle, flip orientation, invert nudge, and calibration.
- IMU provides nudge; tilt does not drive gravity.

```mermaid
sequenceDiagram
participant Hub as "Hub"
participant Pinball as "Pinball : : open"
participant LVGL as "LVGL Rotation"
Hub->>Pinball : "open(UI)"
Pinball->>LVGL : "set_rotation(PORTRAIT)"
Note over Pinball,LVGL : "Gameplay in portrait"
Pinball->>LVGL : "set_rotation(270)"
Pinball->>Pinball : "close() restore landscape"
```

**Diagram sources**
- [pinball_game.h:4-35](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L4-L35)
- [pinball_game.h:79-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L79-L126)

**Section sources**
- [pinball_game.h:1-126](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L1-L126)

## Dependency Analysis
- All games depend on LVGL for rendering and ESPHome components for persistence and timers.
- IMU routing is centralized in tab5-imu.yaml; games expose on_imu to receive acceleration data.
- NVS persistence is per-module using ESPPreferences/global_preferences with magic-versioned structs.
- The hub depends on LVGL pages and scripts to orchestrate navigation and lifecycle.

```mermaid
graph LR
IMU["tab5-imu.yaml"] --> G1["chess_game.*"]
IMU --> G2["arkanoid_game.*"]
IMU --> G3["draughts_game.*"]
IMU --> G4["go_game.*"]
IMU --> G5["lode_game.*"]
IMU --> G6["marble_game.*"]
IMU --> G7["trivia_game.*"]
IMU --> G8["pinball_game.*"]
Hub["game_selector.yaml"] --> Pages["tab5-lvgl.yaml pages"]
Pages --> G1
Pages --> G2
Pages --> G3
Pages --> G4
Pages --> G5
Pages --> G6
Pages --> G7
Pages --> G8
```

**Diagram sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [game_selector.yaml:101-277](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L101-L277)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)

**Section sources**
- [tab5-imu.yaml:1-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L1-L144)
- [game_selector.yaml:1-289](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/game_selector.yaml#L1-L289)
- [tab5-lvgl.yaml:685-747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-lvgl.yaml#L685-L747)

## Performance Considerations
- Preallocate LVGL objects once and reuse them to avoid allocations in hot paths.
- Use lv_timer for game loops; do not call heavy logic directly from ESPHome lambdas.
- Keep IMU callbacks lightweight; perform filtering and store values for later processing.
- Use fixed timestep physics with substeps where needed to reduce artifacts without excessive CPU usage.
- Persist state sparingly: write NVS on meaningful milestones rather than every frame.
- Avoid dynamic memory operations (new/delete, std::string) in tick loops.
- For orientation-sensitive games (pinball), minimize rotation changes and only switch when necessary.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- NVS mismatch: If a saved game fails to load, check the magic constant in the module’s header; a bumped magic indicates a layout change and will reset to defaults.
- IMU not responding: Ensure the game reports is_open() correctly so the IMU polling rate switches to fast mode; verify callbacks are registered in tab5-imu.yaml.
- Stuttering gameplay: Confirm no heavy work is done in on_imu or LVGL callbacks; move logic into the lv_timer tick.
- Orientation issues (pinball): Verify open/close properly set and restore LVGL rotation; confirm the LvglComponent pointer is passed through UI.

**Section sources**
- [chess_game.h:25-33](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L33)
- [arkanoid_game.h:23-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L28)
- [lode_game.h:24-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L29)
- [marble_game.h:21-26](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L26)
- [trivia_game.h:37-42](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L42)
- [pinball_game.h:42-50](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L50)
- [tab5-imu.yaml:117-144](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L117-L144)

## Conclusion
The entertainment system provides a cohesive arcade experience with consistent architecture across diverse games. Shared patterns simplify development and maintenance: uniform open/close lifecycle, centralized IMU routing, robust NVS persistence with versioning, and LVGL-driven UI built in C++. These design choices enable smooth gameplay on embedded hardware while supporting rich features like AI opponents, tilt controls, and persistent progress.

[No sources needed since this section summarizes without analyzing specific files]