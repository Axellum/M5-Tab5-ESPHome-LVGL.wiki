# Lode Runner Game State

<cite>
**Referenced Files in This Document**
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
- [lode_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml)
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
This document explains the Lode Runner (Coureur d’Or) implementation’s game state schema, platformer mechanics, puzzle-solving systems, enemy AI, item interactions, and save system. It is based on the C++ module that drives a full-screen LVGL page with no modal chrome, using persistent storage for scores and progress.

## Project Structure
The game lives in a single C++ module with a minimal YAML shell:
- lode_game.h: Public API, persistent save layout, palette, UI handles, and enums.
- lode_game.cpp: All gameplay logic, rendering, menus, persistence, and tick loop.
- lode_game.yaml: Declares five empty containers (root, HUD, field, pad overlay, panel overlay). The C++ code builds all widgets at runtime.

```mermaid
graph TB
YAML["lode_game.yaml<br/>5 containers"] --> CPP["lode_game.cpp<br/>builds UI + game loop"]
H["lode_game.h<br/>API + Save layout"] --> CPP
CPP --> LVGL["LVGL objects<br/>(field, hud, pad, panel)"]
CPP --> NVS["NVS via esphome::global_preferences"]
```

**Diagram sources**
- [lode_game.yaml:16-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L16-L86)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)
- [lode_game.cpp:43-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L43-L116)

**Section sources**
- [lode_game.yaml:16-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L16-L86)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)
- [lode_game.cpp:43-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L43-L116)

## Core Components
- Grid and tiles: 30x16 grid of 42px tiles; tile types include brick, solid, ladder, bar, exit.
- Actors: Player and up to 4 guards with position, movement step, facing, state, carry flag, dig direction, and timers.
- Items: Gold pieces tracked per cell; collected by player or picked up/dropped by guards.
- Holes: Temporary holes created by digging; close after a duration, trapping guards or killing the player if inside.
- Exit: Becomes active when all gold is collected; reaching top row completes the level.
- Persistence: Top-10 scores, best score, unlocked levels, control mode, sensitivity, speed, assist mode, calibration offsets.

**Section sources**
- [lode_game.cpp:49-103](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L49-L103)
- [lode_game.cpp:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L150)
- [lode_game.cpp:356-386](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L356-L386)
- [lode_game.h:34-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L34-L63)

## Architecture Overview
The game runs in an LVGL timer-driven loop. On open, it loads settings from NVS, builds UI once, then shows the hub. During play, each tick updates input, physics, AI, items, holes, and rendering. Menus are overlays built from the same pool of LVGL objects.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL Page"
participant Game as "Game Loop (tick_cb)"
participant Input as "Input (buttons/IMU)"
participant AI as "Guard AI"
participant Persist as "NVS"
User->>UI : Open Lode Runner
UI->>Game : open(ui)
Game->>Persist : persist_load()
Game->>UI : build_ui()
Game-->>User : Show Hub
loop Every TICK_MS
Game->>Input : update IMU/buttons
Game->>Game : player_step()
alt All gold collected
Game->>Game : open_exit()
end
Game->>AI : guard_step()
Game->>Game : update_holes()
Game->>UI : draw actors + HUD
end
User->>UI : Close
UI->>Game : close()
Game->>Persist : record_score(), persist_save()
```

**Diagram sources**
- [lode_game.cpp:2017-2048](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2017-L2048)
- [lode_game.cpp:1648-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1648-L1697)
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

## Detailed Component Analysis

### Level Map Representation and Serialization
- Levels are defined as arrays of strings with a fixed legend: space (empty), # (brick), @ (solid), H (ladder), - (bar), $ (gold), P (player start), G (guard start), S (exit).
- At load, maps are parsed into a 2D tile array, gold map, and actor placements. Objects are pooled and reused across levels.
- Example serialization: each level is a 16-row string array; the engine reads rows left-to-right, padding missing columns with spaces.

```mermaid
flowchart TD
Start(["Load Level"]) --> Parse["Parse rows into g_tile[][], g_goldmap[][]"]
Parse --> PlaceActors["Place player and guards"]
PlaceActors --> BuildTiles["Build LVGL tile objects (pool)"]
BuildTiles --> PlaceGold["Spawn gold LVGL objects"]
PlaceGold --> CheckExit{"Any gold left?"}
CheckExit --> |No| OpenExit["open_exit()"]
CheckExit --> |Yes| Done(["Ready"])
```

**Diagram sources**
- [lode_game.cpp:1014-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1014-L1091)
- [lode_game.cpp:939-1004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L939-L1004)
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)

**Section sources**
- [lode_game.cpp:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L150)
- [lode_game.cpp:152-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L152-L350)
- [lode_game.cpp:1014-1091](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1014-L1091)

### Player Position Tracking and Movement
- Player state includes current cell, movement vector, sub-pixel progress, facing direction, animation state, and timers.
- Movement model: discrete steps aligned to the grid; horizontal movement uses run speed, falling uses fall speed. Gravity applies when unsupported.
- Inputs: buttons, tilt (with dead zone and hysteresis), or mixed mode where buttons override tilt.

```mermaid
flowchart TD
Enter(["Player Step"]) --> MoveCheck{"Moving?"}
MoveCheck --> |Yes| Advance["advance(speed)"]
Advance --> CellEnter{"Step complete?"}
CellEnter --> |No| End(["Return"])
CellEnter --> |Yes| Collect["Collect gold if any"]
Collect --> ExitCheck{"Exit active and at top?"}
ExitCheck --> |Yes| Clear["Level clear"]
ExitCheck --> |No| Gravity{"Supported?"}
MoveCheck --> |No| Gravity
Gravity --> |No| Fall["Set A_FALL, move down"]
Gravity --> |Yes| Idle["A_IDLE"]
Idle --> DigWant{"Dig requested?"}
DigWant --> |Yes| TryDig["try_dig()"]
DigWant --> |No| Input["Apply input direction"]
TryDig --> End
Input --> End
```

**Diagram sources**
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:1246-1258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1246-L1258)
- [lode_game.cpp:1592-1615](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1592-L1615)

**Section sources**
- [lode_game.cpp:363-384](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L363-L384)
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:1592-1615](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1592-L1615)

### Platformer Mechanics: Ladders, Bars, Holes, Wall Running
- Ladders: Climb up/down only on ladder cells; can descend off-ladder (drop) if supported below.
- Bars: Hang and move under bars; dropping off a bar falls.
- Holes: Created by digging bricks beneath the player; holes close after a duration, blinking near closure. Guards trapped in holes escape after a delay; players die if caught closing.
- Wall running: Not implemented; movement requires support or ladder/bar; lateral movement needs a passable neighbor and support at the current cell.

```mermaid
flowchart TD
Support{"Supported?"}
Support --> |No| Fall["Fall until supported"]
Support --> |Yes| Ladder{"On ladder?"}
Ladder --> |Yes| UpDown["Move vertically on ladder"]
Ladder --> |No| Bar{"On bar?"}
Bar --> |Yes| MoveUnder["Move horizontally under bar"]
Bar --> |No| Walk["Walk if neighbor passable"]
Walk --> Dig{"Dig request?"}
Dig --> |Yes| CreateHole["Create hole under target brick"]
Dig --> |No| Idle["Idle"]
```

**Diagram sources**
- [lode_game.cpp:615-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L615-L646)
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

**Section sources**
- [lode_game.cpp:615-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L615-L646)
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

### Puzzle-Solving State: Key Collection, Door Unlocking, Traps
- Keys and doors: Not present in this implementation. The “key” equivalent is collecting all gold; once all gold is collected, the exit becomes active (ladder to top row).
- Trap mechanisms: Guard traps occur when guards fall into holes; they remain trapped briefly, then climb out. If a hole closes while a guard is inside, the guard is eliminated and gold may drop.

```mermaid
sequenceDiagram
participant Player as "Player"
participant Gold as "Gold"
participant Exit as "Exit"
participant Guard as "Guard"
participant Hole as "Hole"
Player->>Gold : Collect last gold
Gold-->>Exit : open_exit()
Note over Exit : Exit visible; reach top row to clear level
Guard->>Hole : Fall into hole
Hole-->>Guard : Trap for TRAP_MS
Guard-->>Hole : Escape (climb out)
Note over Guard,Hole : If hole closes while occupied, guard dies and drops gold
```

**Diagram sources**
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)
- [lode_game.cpp:1158-1166](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1158-L1166)
- [lode_game.cpp:1448-1455](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1448-L1455)

**Section sources**
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)
- [lode_game.cpp:1158-1166](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1158-L1166)
- [lode_game.cpp:1448-1455](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1448-L1455)

### Enemy AI States and Pathfinding
- States: Idle, Falling, Digging (not used by guards), Trapped, Exiting hole, Gone (respawn timer).
- Pathfinding: Inverse BFS from the player computes distance to every reachable cell. Guards choose moves that reduce distance; if unreachable, they move horizontally toward the player to stay threatening.
- Respawn: After death, guards respawn near the top with constraints to avoid immediate overlap with the player.

```mermaid
classDiagram
class Actor {
+int8_t cx, cy
+int8_t mdx, mdy
+int16_t sub
+int8_t face
+uint8_t st
+bool carry
+int8_t digd
+uint32_t until
}
class GuardAI {
+rebuild_dist()
+guard_choose(a)
+guard_step(a, idx, now)
+guard_respawn(a)
}
Actor <|-- Guard : "inherits fields"
GuardAI --> Actor : "updates"
```

**Diagram sources**
- [lode_game.cpp:363-384](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L363-L384)
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1359-1388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1359-L1388)
- [lode_game.cpp:1416-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1416-L1458)
- [lode_game.cpp:1390-1400](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1390-L1400)

**Section sources**
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1359-1388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1359-L1388)
- [lode_game.cpp:1416-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1416-L1458)
- [lode_game.cpp:1390-1400](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1390-L1400)

### Item Interaction Logic
- Gold collection: When the player enters a cell with gold, it is removed and score increases; when the last piece is collected, the exit opens.
- Guard interaction: Guards may pick up gold randomly and later drop it nearby or on the ground; dropped gold must be retrieved by the player.
- Dropping: When a guard dies or escapes a trap, any carried gold is dropped onto a valid adjacent or supported cell.

```mermaid
flowchart TD
EnterCell["Actor enters cell"] --> HasGold{"Gold present?"}
HasGold --> |Yes| PickUp["Pick up gold (if guard)"]
PickUp --> DropLater{"Drop condition?"}
DropLater --> |Yes| Drop["drop_gold(cx,cy)"]
DropLater --> |No| Continue["Continue AI"]
HasGold --> |No| Continue
Continue --> End(["Done"])
```

**Diagram sources**
- [lode_game.cpp:1246-1258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1246-L1258)
- [lode_game.cpp:1402-1414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1402-L1414)
- [lode_game.cpp:1125-1141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1125-L1141)

**Section sources**
- [lode_game.cpp:1246-1258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1246-L1258)
- [lode_game.cpp:1402-1414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1402-L1414)
- [lode_game.cpp:1125-1141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1125-L1141)

### Save Game Functionality and Recovery
- Persistent data: Scores (top 10), best score, unlocked levels, control mode, sensitivity, speed, assist mode, calibration offsets.
- Load: On open, loads NVS; if magic mismatch or corrupt, resets to defaults and unlocks first level.
- Save: Periodically saved on key transitions; also saved on close.
- Corruption recovery: Invalid magic triggers reset; bounds checks clamp values to safe ranges.

```mermaid
flowchart TD
Open["open()"] --> Load["persist_load()"]
Load --> Valid{"Magic valid?"}
Valid --> |No| Reset["Reset to defaults"]
Valid --> |Yes| Apply["Apply speed & settings"]
Reset --> Apply
Apply --> Run["Run game"]
Run --> Save["persist_save() on events/close"]
```

**Diagram sources**
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)
- [lode_game.cpp:2017-2048](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2017-L2048)
- [lode_game.cpp:2050-2064](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2050-L2064)

**Section sources**
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)
- [lode_game.cpp:2017-2048](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2017-L2048)
- [lode_game.cpp:2050-2064](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L2050-L2064)

## Dependency Analysis
- UI layer: LVGL objects created once and reused; pools for tiles, gold, and actors minimize allocations during gameplay.
- Input: Buttons and IMU feed into a unified direction decision; mixed mode prioritizes buttons.
- Physics: Tile queries determine support, ladder access, and fall behavior.
- AI: Distance field computed via BFS; guards follow gradient with fallback heuristics.
- Persistence: NVS stores structured save; magic ensures compatibility.

```mermaid
graph LR
Input["Buttons / IMU"] --> Player["player_step()"]
Player --> Physics["tile_at(), supported(), can_step()"]
Player --> Items["collect gold, open exit"]
AI["guard_step()"] --> Dist["rebuild_dist()"]
Items --> Exit["open_exit()"]
Physics --> Holes["update_holes()"]
Holes --> Player
Holes --> AI
```

**Diagram sources**
- [lode_game.cpp:601-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L601-L646)
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

**Section sources**
- [lode_game.cpp:601-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L601-L646)
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

## Performance Considerations
- Fixed tick rate: 40 Hz during play, slower in menus to conserve CPU.
- Object pooling: Tiles, gold, and actors are preallocated; positions/colors updated only when changed.
- AI cost: Distance field recomputed every 4 ticks to balance responsiveness and performance.
- Speed scaling: Pixel-per-tick speeds ensure consistent difficulty across speed settings.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Stuck inputs: Ensure button release is handled; pad_sync clears held directions when leaving play state.
- Unresponsive tilt: Calibrate flat orientation; adjust sensitivity; verify IMU data is not NaN.
- Holes closing too fast/slow: Adjusted by constants; do not modify without retesting timing.
- Save corruption: If NVS magic mismatches, defaults are applied; verify magic constant and structure changes.

**Section sources**
- [lode_game.cpp:920-931](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L920-L931)
- [lode_game.cpp:1592-1615](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1592-L1615)
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)

## Conclusion
The Lode Runner implementation provides a compact, efficient platformer with robust state management, clear mechanics for climbing, digging, and exiting, and a simple but effective enemy AI. The save system ensures progression and scores persist across sessions with safe recovery paths.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Level Map Legend and Examples
- Characters define tiles and entities; examples exist for 10 levels with increasing complexity.
- The exit column appears on the right side in many levels; reaching the top row completes the level after all gold is collected.

**Section sources**
- [lode_game.cpp:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L150)
- [lode_game.cpp:152-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L152-L350)

### Save Schema Summary
- Magic number ensures format compatibility.
- Fields include scores, best score, unlocked levels, control mode, sensitivity, speed, assist, and calibration offsets.

**Section sources**
- [lode_game.h:34-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L34-L63)
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)