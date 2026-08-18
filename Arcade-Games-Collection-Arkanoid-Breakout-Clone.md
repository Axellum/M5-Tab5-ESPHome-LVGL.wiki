# Arkanoid - Breakout Clone

<cite>
**Referenced Files in This Document**
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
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

## Introduction
Arkanoid is a breakout-style arcade game implemented for the Tab5 platform using LVGL and ESPHome. It features progressive difficulty across eight levels, a robust ball physics engine with sub-stepping to prevent tunneling, paddle controls via IMU tilt and/or touch buttons, brick destruction with multiple brick types, and a power-up system that includes expand/shrink paddle, slow/fast ball, multi-ball, glue (launch on tap), and extra life. The game persists high scores and settings in NVS, provides a compact HUD, and uses a retro Atari-inspired color palette.

## Project Structure
The Arkanoid implementation is split across:
- A C++ module implementing game logic, physics, UI construction, and persistence
- A minimal YAML page declaring four containers (root, field, HUD, panel)
- Integration points for IMU input, scripts to open/close the game, and style tokens

```mermaid
graph TB
A["LVGL Page<br/>arkanoid_game.yaml"] --> B["Game UI Containers<br/>field / hud / panel"]
B --> C["C++ Game Module<br/>arkanoid_game.cpp/.h"]
D["IMU Input<br/>tab5-imu.yaml"] --> C
E["Scripts & Navigation<br/>tab5-scripts.yaml"] --> C
F["Style Tokens<br/>tab5-styles.yaml"] --> C
```

**Diagram sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [tab5-styles.yaml:95-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L95-L102)

**Section sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [arkanoid_game.cpp:479-593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L479-L593)
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [tab5-styles.yaml:95-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L95-L102)

## Core Components
- Game state machine and screens: hub, settings, playing, paused, level clear, game over, high scores
- Physics loop at ~30 Hz with sub-steps for collision stability
- Paddle control via IMU tilt and/or touch buttons
- Ball management with glued launch, multi-ball support, speed normalization
- Brick grid with multiple types and per-level layouts
- Power-up spawning, falling, and application
- HUD updates with caching to minimize redraws
- NVS persistence for top scores and user settings

**Section sources**
- [arkanoid_game.cpp:270-339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L270-L339)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [arkanoid_game.cpp:862-875](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L862-L875)
- [arkanoid_game.cpp:1088-1115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1088-L1115)
- [arkanoid_game.cpp:370-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L417)

## Architecture Overview
The game runs as a full-screen LVGL page. The YAML declares only four containers; all gameplay objects are created once in C++ and reused by moving/hiding them each frame. An LVGL timer drives the tick loop while the game is open. IMU data flows into the game via a callback. Settings and scores persist in NVS.

```mermaid
sequenceDiagram
participant User as "User"
participant Scripts as "tab5-scripts.yaml"
participant LVGL as "LVGL Timer"
participant Game as "Arkanoid : : tick_cb()"
participant IMU as "tab5-imu.yaml"
participant NVS as "NVS Persistence"
User->>Scripts : Open Arkanoid
Scripts->>Game : open(ui)
Game->>LVGL : lv_timer_create(tick_cb, 33ms)
LVGL->>Game : tick_cb() every ~33ms
IMU->>Game : on_imu(ax, ay, az)
Game->>Game : update paddle/balls/bricks/power-ups
Game->>NVS : persist_save() on key moments
Game-->>LVGL : move LVGL objects (no allocations)
```

**Diagram sources**
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [arkanoid_game.cpp:1406-1426](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1426)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)
- [arkanoid_game.cpp:383-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L383-L388)

## Detailed Component Analysis

### Ball Physics Engine
- Fixed timestep loop at approximately 30 Hz with three sub-steps per frame to reduce tunneling through thin bricks.
- Ball speed is normalized each step to maintain a constant magnitude equal to the current game speed setting.
- Wall bounces clamp position and reflect velocity components.
- Paddle collision checks downward-moving balls and reflects based on relative hit position to vary angle.
- Glue mechanic allows balls to stick to the paddle until tapped to launch.

```mermaid
flowchart TD
Start(["Tick Step"]) --> Normalize["Normalize ball speed"]
Normalize --> Substeps{"For each sub-step"}
Substeps --> Move["Move ball by vx*SDT, vy*SDT"]
Move --> Walls{"Hit walls?"}
Walls --> |Yes| ReflectWalls["Clamp position and reflect velocity"]
Walls --> |No| PaddleCheck{"Downward and near paddle?"}
ReflectWalls --> PaddleCheck
PaddleCheck --> |Yes| PaddleReflect["Compute angle from hit offset<br/>Set new vx/vy"]
PaddleCheck --> |No| Bricks["Check brick collisions"]
PaddleReflect --> Bricks
Bricks --> Floor{"Below floor?"}
Floor --> |Yes| LoseBall["lose_ball()"]
Floor --> |No| NextStep["Next sub-step or next ball"]
LoseBall --> End(["End Step"])
NextStep --> End
```

**Diagram sources**
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

**Section sources**
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

### Paddle Controls
- Two modes supported: IMU tilt and touch buttons, or both simultaneously.
- IMU path applies deadzone, smoothing, sensitivity scaling, and clamps to max tilt; then integrates acceleration with friction to compute paddle velocity and position.
- Touch mode moves paddle directly at a fixed speed when left/right buttons are pressed.
- Paddle width can be modified by power-ups within min/max bounds.

```mermaid
flowchart TD
Inp["Input Frame"] --> IMUPart{"IMU enabled?"}
IMUPart --> |Yes| Tilt["Read raw Y, subtract calibration<br/>Smooth, deadzone, scale, clamp"]
IMUPart --> |No| Buttons{"Buttons enabled?"}
Tilt --> Combine["Combine with button input"]
Buttons --> |Yes| Dir["Left/Right direction"]
Buttons --> |No| NoDir["No direct input"]
Combine --> Mode{"Mode?"}
Mode --> |IMU or Mixed| Accel["Accumulate accel + friction<br/>Integrate to position"]
Mode --> |Buttons Only| Direct["Move by speed * DT"]
Accel --> Clamp["Clamp to playfield bounds"]
Direct --> Clamp
Clamp --> Update["Update paddle LVGL object"]
```

**Diagram sources**
- [arkanoid_game.cpp:1121-1164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1121-L1164)

**Section sources**
- [arkanoid_game.cpp:1121-1164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1121-L1164)

### Brick Destruction Mechanics
- Grid-based layout per level with constants for columns, rows, spacing, margins, and brick dimensions.
- Brick types: normal, tough (multi-hit), indestructible, bonus (drops power-up).
- Collision uses AABB vs circle: find closest point on rectangle to ball center, check distance against radius.
- Reflection chooses axis based on overlap to avoid corner artifacts.
- Scoring uses combo window to multiply points; bonus bricks drop power-ups; normal bricks have a chance to drop power-ups.

```mermaid
flowchart TD
Hit["Ball hits brick area"] --> Closest["Closest point on rect to ball center"]
Closest --> Dist{"Distance < radius?"}
Dist --> |No| Miss["No hit"]
Dist --> |Yes| Overlap["Compute overlap X/Y"]
Overlap --> Axis{"X overlap < Y overlap?"}
Axis --> |Yes| ReflectX["Reflect VX, adjust X"]
Axis --> |No| ReflectY["Reflect VY, adjust Y"]
ReflectX --> Type{"Brick type?"}
ReflectY --> Type
Type --> |Normal/Tough| Damage["Decrease HP"]
Type --> |Indestructible| NoDmg["No damage"]
Damage --> Dead{"HP == 0?"}
Dead --> |Yes| Remove["Hide, decrement alive, score+combo, maybe spawn PU"]
Dead --> |No| Color["Update color for remaining HP"]
Remove --> End(["Done"])
Color --> End
NoDmg --> End
Miss --> End
```

**Diagram sources**
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

**Section sources**
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

### Power-Up System
- Power-ups spawn from bonus bricks or randomly from normal bricks with weighted probabilities.
- Types include expand/shrink paddle, slow/fast ball, multi-ball, glue, and extra life.
- Power-ups fall at a constant speed and are collected by the paddle via simple AABB checks.
- Effects are applied immediately and may change paddle size, ball speed, active ball count, or lives.

```mermaid
sequenceDiagram
participant Brick as "Brick"
participant Spawn as "spawn_powerup()"
participant World as "PowerUp Pool"
participant Paddle as "Paddle"
participant Apply as "apply_powerup()"
Brick->>Spawn : On destroy (bonus or random)
Spawn->>World : Allocate slot, set type/color/position
World-->>Spawn : Active power-up
loop Each frame
World->>World : Fall down by speed*DT
World->>Paddle : AABB overlap?
alt Collected
Paddle->>Apply : apply_powerup(type)
Apply-->>World : Hide and deactivate
else Offscreen
World->>World : Deactivate
end
end
```

**Diagram sources**
- [arkanoid_game.cpp:900-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L900-L941)
- [arkanoid_game.cpp:943-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L943-L993)
- [arkanoid_game.cpp:1238-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1238-L1257)

**Section sources**
- [arkanoid_game.cpp:900-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L900-L941)
- [arkanoid_game.cpp:943-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L943-L993)
- [arkanoid_game.cpp:1238-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1238-L1257)

### Level Progression and Scoring
- Eight predefined levels with distinct patterns: solid wall, pyramid, columns, checkerboard, corridors with indestructible pillars, fortress with tough/bonus mix, zigzag, and boss row.
- Difficulty increases via higher base ball speed per level and tougher brick configurations.
- Scoring awards more points for tough bricks and benefits from combos within a time window.
- High scores are stored locally with level reached and control mode used.

```mermaid
flowchart TD
Start["Start Game"] --> Load["Load Level N"]
Load --> Play["Play until all destructible bricks cleared"]
Play --> Clear{"All destructible bricks gone?"}
Clear --> |No| Play
Clear --> |Yes| Last{"Level == 8?"}
Last --> |Yes| GameOver["Show Game Over with final score"]
Last --> |No| Next["Show Level Clear -> Next Level"]
Next --> Load
```

**Diagram sources**
- [arkanoid_game.cpp:763-860](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L763-L860)
- [arkanoid_game.cpp:1259-1269](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1259-L1269)
- [arkanoid_game.cpp:1056-1062](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1056-L1062)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

**Section sources**
- [arkanoid_game.cpp:763-860](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L763-L860)
- [arkanoid_game.cpp:1259-1269](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1259-L1269)
- [arkanoid_game.cpp:1056-1062](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1056-L1062)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

### Touch and Tilt Controls
- IMU tilt is mapped to horizontal paddle movement with deadzone, smoothing, sensitivity scaling, and maximum tilt clamping.
- Touch buttons provide direct left/right movement.
- Control mode can be switched between tilt-only, buttons-only, or both, and is persisted.

**Section sources**
- [arkanoid_game.cpp:1121-1164](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1121-L1164)
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)

### Collision Detection Algorithms
- Ball-to-wall: clamp position and invert relevant velocity component.
- Ball-to-paddle: only when moving downward and overlapping vertically; angle computed from relative hit position to vary bounce direction.
- Ball-to-brick: AABB vs circle using closest-point distance and reflection along the axis of least penetration.

**Section sources**
- [arkanoid_game.cpp:1186-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1186-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

### Visual Effects
- Retro palette derived from NTSC colors for brick rows; distinct styles for tough and indestructible bricks.
- Death vignette: four red border strips flash briefly on losing a life.
- Power-ups use colored rectangles with borders to indicate type.
- HUD labels are updated only when values change to reduce redraw overhead.

**Section sources**
- [arkanoid_game.cpp:125-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L125-L135)
- [arkanoid_game.cpp:541-552](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L541-L552)
- [arkanoid_game.cpp:995-999](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L995-L999)
- [arkanoid_game.cpp:1088-1115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1088-L1115)

## Dependency Analysis
- LVGL integration: The game constructs and manipulates LVGL objects created once and reused throughout gameplay.
- IMU integration: The device’s IMU component calls into the game to feed tilt data.
- Scripting: A script opens the game page and passes LVGL container handles to the game module.
- Styles: Colors and themes are defined as LVGL tokens referenced by the game code.

```mermaid
graph LR
IMU["tab5-imu.yaml"] --> |on_imu| GAME["arkanoid_game.cpp"]
SCRIPTS["tab5-scripts.yaml"] --> |open/close| GAME
YAML["arkanoid_game.yaml"] --> |containers| GAME
STYLES["tab5-styles.yaml"] --> |colors/tokens| GAME
```

**Diagram sources**
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [tab5-styles.yaml:95-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L95-L102)

**Section sources**
- [tab5-imu.yaml:60-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L60-L65)
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [tab5-styles.yaml:95-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L95-L102)

## Performance Considerations
- Fixed timestep with sub-steps ensures stable physics without heavy CPU spikes.
- Object pooling: All LVGL objects (bricks, balls, power-ups, buttons) are created once and reused by moving/hiding them each frame.
- Minimal allocations in hot path: No dynamic memory allocation during gameplay; HUD text is cached and only rewritten when changed.
- Efficient collision loops: Early exits for inactive bricks; sub-stepping reduces missed collisions.
- NVS persistence only at key moments (start, pause, quit) to avoid frequent writes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Game not starting: Ensure the LVGL page containers exist and are passed correctly via the script before opening the game.
- Paddle not responding to tilt: Verify IMU callback is wired and calibration is set; re-calibrate from settings if needed.
- Balls passing through bricks: Confirm sub-stepping is active and brick dimensions/margins match expectations; check for extreme speeds beyond configured caps.
- Power-ups not appearing: Check that bonus bricks are present in the level layout and that spawn slots are available.
- Scores not saving: Ensure NVS preference object is initialized and saved at appropriate times; verify permissions and storage availability.

**Section sources**
- [tab5-scripts.yaml:47-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L47-L62)
- [arkanoid_game.cpp:1391-1402](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1391-L1402)
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:900-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L900-L941)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

## Conclusion
Arkanoid delivers a polished breakout experience optimized for embedded display hardware. Its design emphasizes deterministic physics, efficient rendering, and accessible controls via tilt and touch. The modular structure separates UI containers from gameplay logic, enabling easy maintenance and extension. With persistent scoring, configurable settings, and a variety of power-ups and levels, it offers engaging progression while maintaining performance and responsiveness.