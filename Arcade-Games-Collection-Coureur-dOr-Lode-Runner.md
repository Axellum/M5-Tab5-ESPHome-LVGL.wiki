# Coureur d'Or - Lode Runner

<cite>
**Referenced Files in This Document**
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [lode_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp)
- [lode_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml)
- [PATCH_LODE_A_APPLIQUER.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md)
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
10. Appendices

## Introduction
Coureur d’Or is a faithful, self-contained implementation of the classic Lode Runner platformer for the Tab5 device. It features tile-based movement, ladder and rope mechanics, gold collection objectives, enemy AI with pathfinding, hole digging, and a progressive 10-level campaign. The game runs full-screen at 1280x720, uses LVGL for rendering, and persists progress locally via NVS without requiring Home Assistant during gameplay.

Key highlights:
- Grid-locked movement model identical to the original Lode Runner
- Touch controls (D-pad + dig buttons) and IMU tilt control modes
- BFS-based guard AI that chases the player and steals gold
- Hole creation and closure with traps and hazards
- Save system storing scores, unlocked levels, and settings

**Section sources**
- [lode_game.h:1-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L1-L17)
- [lode_game.cpp:1-32](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1-L32)
- [PATCH_LODE_A_APPLIQUER.md:194-297](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L194-L297)

## Project Structure
The game is implemented as a standalone module integrated into the Tab5 HMI:
- UI containers are declared in YAML; all gameplay UI is built in C++
- Game logic, state machine, rendering, and persistence live in lode_game.cpp
- Public API and types are exposed in lode_game.h
- A documentation patch file summarizes usage and rules

```mermaid
graph TB
YAML["lode_game.yaml<br/>Defines 5 empty containers"] --> CPP["lode_game.cpp<br/>Builds HUD, field, pad, panels"]
H["lode_game.h<br/>Types, palette, API"] --> CPP
CPP --> LVGL["LVGL runtime<br/>(rendering, timers, events)"]
CPP --> NVS["NVS storage<br/>(esphome::global_preferences)"]
CPP --> IMU["IMU input<br/>(on_imu callback)"]
```

**Diagram sources**
- [lode_game.yaml:16-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L16-L86)
- [lode_game.cpp:697-843](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L697-L843)
- [lode_game.h:98-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L98-L150)

**Section sources**
- [lode_game.yaml:1-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L1-L86)
- [lode_game.h:98-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L98-L150)
- [lode_game.cpp:697-843](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L697-L843)

## Core Components
- Tile grid and level maps: 30x16 grid with brick, solid, ladder, bar, exit, gold, player start, and guard start
- Actors: Player and up to 4 guards with states (idle, fall, dig, trap, out, gone)
- Holes: Temporary pits that close after a duration, trapping or killing entities
- Gold: Collectibles that open the exit when all are gathered
- HUD: Score, lives, level name, remaining gold, best score
- Menus: Hub, level select, settings, pause, scores, confirm
- Persistence: Local NVS save for scores, unlocked levels, control mode, sensitivity, speed, calibration, assist mode

**Section sources**
- [lode_game.cpp:49-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L49-L102)
- [lode_game.cpp:136-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L350)
- [lode_game.cpp:356-429](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L356-L429)
- [lode_game.cpp:485-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L485-L521)

## Architecture Overview
The game runs on an LVGL timer loop. Each tick updates holes, player movement, guard AI, collision detection, and rendering. Input comes from touch zones or IMU tilt. Menus are overlays on top of the game field.

```mermaid
sequenceDiagram
participant Timer as "lv_timer"
participant Tick as "tick_cb()"
participant Player as "player_step()"
participant Guards as "guard_step()"
participant Render as "draw_actor()/update_hud()"
Timer->>Tick : every TICK_MS (playing) / IDLE_TICK_MS (menus)
Tick->>Tick : update_holes(now)
Tick->>Player : player_step(now)
Tick->>Tick : rebuild_dist() every 4 ticks
Tick->>Guards : guard_step(i, now)
Tick->>Render : draw actors + update HUD
```

**Diagram sources**
- [lode_game.cpp:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L903-L915)
- [lode_game.cpp:1648-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1648-L1697)

**Section sources**
- [lode_game.cpp:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L903-L915)
- [lode_game.cpp:1648-1697](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1648-L1697)

## Detailed Component Analysis

### Tile-Based Movement System
- Movement is locked to the grid: each actor commits to a step of one tile and advances pixel-by-pixel until reaching the next cell
- Horizontal movement requires support under the current cell; vertical movement depends on ladders or bars
- Falling occurs when unsupported; falling speed differs from running speed
- Ladder and bar interactions:
  - Ladders allow climbing up/down and can be stood on
  - Bars allow hanging and dropping down at falling speed
- Exit activation: once all gold is collected, exit ladders become climbable to row 0 to clear the level

```mermaid
flowchart TD
Start(["Actor step"]) --> CheckMove{"Moving?"}
CheckMove --> |Yes| Advance["Advance sub by speed"]
Advance --> Reached{"Reached next cell?"}
Reached --> |No| End(["Wait next tick"])
Reached --> |Yes| EnterCell["Enter cell effects (gold, exit)"]
CheckMove --> |No| Gravity{"Supported?"}
Gravity --> |No| Fall["Set state FALL, move down if passable"]
Gravity --> |Yes| Idle["State IDLE"]
Idle --> DigWant{"Dig requested?"}
DigWant --> |Yes| TryDig["try_dig(d)"]
DigWant --> |No| ChooseDir["Choose direction (input)"]
ChooseDir --> End
```

**Diagram sources**
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:615-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L615-L646)

**Section sources**
- [lode_game.cpp:1228-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1228-L1317)
- [lode_game.cpp:615-646](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L615-L646)

### Ladder and Rope Mechanics
- Ladders:
  - Climb up if above cell is passable
  - Stand on ladders as platforms
  - Exit ladders activate only after all gold is collected
- Bars (ropes):
  - Hang below bars; can drop down at falling speed
  - Cannot dig while on a bar or ladder

**Section sources**
- [lode_game.cpp:610-618](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L610-L618)
- [lode_game.cpp:1296-1317](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1296-L1317)
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)

### Gold Collection Objectives
- Gold tiles spawn visible objects; collecting gold removes the object and decrements remaining count
- When all gold is collected, exit ladders become active and a toast notifies the player
- Guards may steal gold temporarily and drop it later, forcing strategic retrieval

```mermaid
sequenceDiagram
participant Player as "Player"
participant Cell as "Enter cell"
participant Gold as "Gold map/object"
participant Exit as "Exit check"
Player->>Cell : Move into cell
Cell->>Gold : If gold present, collect and hide object
Cell->>Exit : If gold_left == 0, open_exit()
Exit-->>Player : Show exit ladders + toast
```

**Diagram sources**
- [lode_game.cpp:1246-1258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1246-L1258)
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)

**Section sources**
- [lode_game.cpp:1246-1258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1246-L1258)
- [lode_game.cpp:1097-1108](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1097-L1108)

### Enemy AI Patterns
- Guards use inverse BFS from the player to compute distance fields, then choose moves that reduce distance
- Guards move slightly slower than the player (skip 1 tick every 5), maintaining consistent difficulty across speeds
- Guards can pick up gold and occasionally drop it; trapped guards cannot kill the player and can be walked over
- Respawn logic places guards near the top, avoiding immediate proximity to the player

```mermaid
classDiagram
class Actor {
+int8_t cx, cy
+int8_t mdx, mdy
+int16_t sub
+uint8_t st
+bool carry
+lv_obj_t* body, head
}
class GuardAI {
+rebuild_dist()
+guard_choose(Actor&)
+guard_step(Actor&, int, uint32_t)
+guard_respawn(Actor&)
}
Actor <.. GuardAI : "moves and decisions"
```

**Diagram sources**
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1359-1388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1359-L1388)
- [lode_game.cpp:1416-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1416-L1458)

**Section sources**
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:1359-1388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1359-L1388)
- [lode_game.cpp:1416-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1416-L1458)

### Hole Digging Mechanics
- Digging is allowed only when standing on solid ground (not on ladders or bars)
- Target must be a brick tile directly below and diagonally adjacent; the space above must be passable
- Holes last a fixed duration, blink before closing, and trap or kill entities inside
- Trapped guards die when holes close; players die if inside when closing

```mermaid
flowchart TD
Start(["Try dig"]) --> ValidPos{"On solid ground?"}
ValidPos --> |No| Abort["Abort"]
ValidPos --> |Yes| CheckTarget{"Below is brick?"}
CheckTarget --> |No| Abort
CheckTarget --> |Yes| AboveClear{"Above target passable?"}
AboveClear --> |No| Abort
AboveClear --> |Yes| CreateHole["Create hole, set animation, add to list"]
CreateHole --> UpdateTiles["Hide tile object"]
UpdateTiles --> End(["Wait for closure"])
```

**Diagram sources**
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1143-1156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1143-L1156)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

**Section sources**
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1143-1156](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1143-L1156)
- [lode_game.cpp:1170-1193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1170-L1193)

### Level Design Principles
- 10 handcrafted levels with increasing complexity
- Maps encoded as character grids with specific symbols for bricks, solids, ladders, bars, gold, exits, player start, and guard starts
- Levels are validated to ensure all gold is reachable and the exit remains accessible from any gold position after activation
- Maximum limits enforced for LVGL objects and gold to maintain performance

**Section sources**
- [lode_game.cpp:136-350](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L350)
- [PATCH_LODE_A_APPLIQUER.md:246-271](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L246-L271)

### Touch Controls and Interaction
- D-pad and two dig buttons rendered as semi-transparent touch zones
- Control modes:
  - Buttons: D-pad + dig buttons
  - Tilt: IMU-based 4-directional movement + dig buttons
  - Mixed: Tilt and D-pad combined, with touch taking priority
- Calibration adjusts tilt offsets; sensitivity adjusts dead zone and hysteresis
- Pause is triggered by tapping the HUD band

**Section sources**
- [lode_game.cpp:794-813](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L794-L813)
- [lode_game.cpp:1592-1615](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1592-L1615)
- [lode_game.cpp:1990-2013](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1990-L2013)
- [PATCH_LODE_A_APPLIQUER.md:208-227](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L208-L227)

### Puzzle-Solving and Strategic Planning
- Players must plan routes to collect all gold while avoiding guards
- Digging creates temporary paths and traps but risks entrapment
- Guards stealing gold require re-strategizing to retrieve items
- Efficient use of ladders and bars enables quick escapes and ambushes

**Section sources**
- [lode_game.cpp:1402-1414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1402-L1414)
- [PATCH_LODE_A_APPLIQUER.md:228-244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L228-L244)

### Nostalgic Pixel Art Style Implementation
- Retro palette defined locally in the module (no global style changes)
- Simple geometric shapes represent characters and tiles
- Animated flicker during digging and walking adds retro feel
- No external assets; everything drawn via LVGL primitives

**Section sources**
- [lode_game.h:67-96](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L67-L96)
- [lode_game.cpp:669-694](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L669-L694)

### Save System and Challenge Progression
- Persistent data includes:
  - Top 10 scores with timestamps, levels, control mode, flags, speed
  - Best score and play count
  - Unlocked levels (progressive unlock upon clearing)
  - Control mode, sensitivity, speed, calibration, assist mode
- Data stored in NVS with magic versioning; incompatible layouts reset to defaults
- Scores recorded on completion or abandonment; assist mode marks entries as off-rank

**Section sources**
- [lode_game.h:25-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L25-L63)
- [lode_game.cpp:485-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L485-L521)
- [lode_game.cpp:1464-1490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1464-L1490)
- [PATCH_LODE_A_APPLIQUER.md:273-278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L273-L278)

## Dependency Analysis
The game module depends on:
- LVGL for UI and timing
- ESPHome preferences for NVS persistence
- IMU callbacks for tilt input
- Tab5 custom fonts and UI containers provided by YAML

```mermaid
graph LR
LodeCPP["lode_game.cpp"] --> LVGL["LVGL"]
LodeCPP --> NVS["esphome::global_preferences"]
LodeCPP --> IMU["BMI270 IMU"]
LodeCPP --> Fonts["tab5-styles.yaml fonts"]
LodeCPP --> Containers["lode_game.yaml containers"]
```

**Diagram sources**
- [lode_game.cpp:33-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L33-L41)
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)
- [lode_game.yaml:16-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L16-L86)

**Section sources**
- [lode_game.cpp:33-41](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L33-L41)
- [lode_game.cpp:495-521](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L521)
- [lode_game.yaml:16-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/lode_game.yaml#L16-L86)

## Performance Considerations
- Preallocated LVGL object pools avoid allocations during gameplay
- Rendering cache prevents redundant updates to unchanged positions/colors
- Adaptive timer reduces CPU usage in menus (200ms vs 25ms during play)
- Guard AI distance field recalculated every 4 ticks to balance responsiveness and cost
- Solid tile runs merged into single LVGL objects to reduce draw calls

**Section sources**
- [lode_game.cpp:742-755](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L742-L755)
- [lode_game.cpp:903-915](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L903-L915)
- [lode_game.cpp:1669-1671](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1669-L1671)
- [lode_game.cpp:937-1004](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L937-L1004)

## Troubleshooting Guide
Common issues and resolutions:
- Stuck controls: Ensure calibration is performed in flat orientation; adjust sensitivity if too sensitive
- Digging not working: Verify standing on solid ground (not ladder/bar) and target is brick with clear space above
- Guards not moving: Check that distance field rebuild is occurring; verify no invalid grid access
- Save corruption: Magic mismatch resets to defaults; reconfigure settings and replay

**Section sources**
- [lode_game.cpp:1592-1615](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1592-L1615)
- [lode_game.cpp:1199-1222](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1199-L1222)
- [lode_game.cpp:1323-1347](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L1323-L1347)
- [lode_game.cpp:495-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L495-L513)

## Conclusion
Coureur d’Or delivers a polished, authentic Lode Runner experience optimized for the Tab5’s hardware constraints. Its grid-locked movement, robust AI, and careful resource management create a challenging yet fair puzzle-platformer. The modular design keeps the game self-contained while integrating seamlessly with the broader HMI ecosystem.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Level Map Legend
- Space: Empty
- #: Brick (diggable)
- @: Solid (indestructible)
- H: Ladder
- -: Bar (rope)
- $: Gold
- P: Player start
- G: Guard start
- S: Exit ladder (activates when all gold collected)

**Section sources**
- [lode_game.cpp:136-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.cpp#L136-L150)
- [PATCH_LODE_A_APPLIQUER.md:246-262](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/PATCH_LODE_A_APPLIQUER.md#L246-L262)