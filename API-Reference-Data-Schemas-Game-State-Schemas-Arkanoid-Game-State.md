# Arkanoid Game State

<cite>
**Referenced Files in This Document**
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [arkanoid_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp)
- [arkanoid_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml)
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
This document details the Arkanoid breakout-style game state schema and runtime behavior as implemented in the Tab5 project. It covers ball physics, paddle positioning, brick layouts, power-ups, level progression, scoring with combo multipliers, life management, high score persistence, collision detection states, power-up activation effects, level completion criteria, and serialization for pause/resume and crash recovery via NVS.

## Project Structure
The Arkanoid game is a self-contained LVGL page built at runtime from C++ code. The YAML declares only four containers (root, HUD, field, panel), while all gameplay objects (paddle, balls, bricks, power-ups, menus) are created and managed in C++. A dedicated timer drives the game loop at approximately 30 Hz.

```mermaid
graph TB
YAML["LVGL Page YAML<br/>4 containers"] --> CPP["Arkanoid C++ Module"]
CPP --> UI["LVGL Objects<br/>Paddle, Balls, Bricks, Power-ups, Menus"]
CPP --> IMU["IMU Input<br/>on_imu()"]
CPP --> TOUCH["Touch Buttons<br/>Left/Right"]
CPP --> TIMER["lv_timer tick_cb()<br/>~30 Hz"]
CPP --> NVS["NVS Persistence<br/>persist_save/load()"]
```

**Diagram sources**
- [arkanoid_game.yaml:14-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L14-L74)
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

**Section sources**
- [arkanoid_game.yaml:1-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/arkanoid_game.yaml#L1-L74)
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)

## Core Components
- Ball physics state: position, velocity, active flag, glued flag; speed normalization per frame; sub-stepped movement to reduce tunneling.
- Paddle positioning: center X, width, velocity (for IMU mode), clamped within field bounds; supports IMU acceleration + friction and direct button speed modes.
- Brick layout configurations: 8 predefined levels using a grid of brick types; includes normal, tough, indestructible, and bonus bricks.
- Power-up inventories: pool of up to 8 simultaneous items falling down; types include expand/shrink paddle, slow/fast ball, multi-ball, glue, extra life.
- Level progression: 8 levels with increasing difficulty via higher base ball speed and tougher brick counts; boss level concludes the run.
- Scoring system: points per brick type, combo multiplier windowed by time, lives starting at 3, high scores persisted locally.
- Collision detection: AABB vs circle for bricks, wall bounces, paddle reflection with angle based on hit position, floor loss handling.
- Serialization: NVS-backed save structure with magic versioning; loads on open, saves on key transitions and close.

**Section sources**
- [arkanoid_game.h:29-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L29-L48)
- [arkanoid_game.cpp:27-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L27-L86)
- [arkanoid_game.cpp:106-123](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L106-L123)
- [arkanoid_game.cpp:143-259](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L143-L259)
- [arkanoid_game.cpp:275-338](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L275-L338)
- [arkanoid_game.cpp:901-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L901-L993)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)
- [arkanoid_game.cpp:1166-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1278)
- [arkanoid_game.cpp:370-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L417)

## Architecture Overview
The game runs inside an LVGL full-screen page. On open, it builds UI once, sets up event handlers, and starts a timer that calls the main tick function each frame. Input comes from IMU or touch buttons; the tick updates physics, collisions, power-ups, and HUD. Menus overlay the playfield for hub, settings, pause, level clear, game over, and high scores.

```mermaid
sequenceDiagram
participant User as "User"
participant LVGL as "LVGL Timer"
participant Tick as "tick_cb()"
participant Physics as "Ball/Paddle Update"
participant Coll as "Collision Detection"
participant PU as "Power-Up Logic"
participant HUD as "HUD Update"
participant Save as "NVS Persist"
User->>LVGL : Open game
LVGL->>Tick : Start timer (~30 Hz)
loop Each Frame
Tick->>Physics : Move paddle/balls (substeps)
Physics->>Coll : Check walls/paddle/bricks
Coll-->>Physics : Reflect/Hit/Bonus spawn
Tick->>PU : Update falling items & pickup
Tick->>HUD : Refresh labels if changed
alt Level complete / Game over
Tick->>Save : persist_save()
Tick-->>LVGL : Show menu panels
end
end
User->>LVGL : Close game
LVGL->>Save : persist_save()
```

**Diagram sources**
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)
- [arkanoid_game.cpp:901-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L901-L993)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

## Detailed Component Analysis

### Ball Physics State
- Position and velocity in pixels per second; normalized each frame to maintain constant speed.
- Glued state allows launching from paddle; launch angle randomized slightly upward.
- Sub-stepping reduces tunneling through thin bricks.

```mermaid
flowchart TD
Start(["Frame Start"]) --> Normalize["Normalize ball speed"]
Normalize --> Substep{"For each substep"}
Substep --> MoveX["x += vx * SDT"]
MoveX --> MoveY["y += vy * SDT"]
MoveY --> Walls{"Wall bounce?"}
Walls --> |Yes| ReflectX["Reflect vx or vy"]
Walls --> |No| PaddleCheck{"Paddle collision?"}
ReflectX --> PaddleCheck
PaddleCheck --> |Yes| ReflectPaddle["Angle based on hit position"]
PaddleCheck --> |No| Bricks{"Brick collision?"}
ReflectPaddle --> Bricks
Bricks --> |Hit| HandleHit["Damage/Score/Bonus"]
Bricks --> |Miss| Floor{"Floor below?"}
HandleHit --> Floor
Floor --> |Yes| LoseBall["Lose ball / respawn or game over"]
Floor --> |No| End(["End Frame"])
LoseBall --> End
```

**Diagram sources**
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)
- [arkanoid_game.cpp:891-898](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L891-L898)
- [arkanoid_game.cpp:1001-1025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1001-L1025)

**Section sources**
- [arkanoid_game.cpp:275-280](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L275-L280)
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)
- [arkanoid_game.cpp:891-898](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L891-L898)
- [arkanoid_game.cpp:1001-1025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1001-L1025)

### Paddle Positioning and Control
- Center X tracked with optional velocity for IMU mode; width adjustable via power-ups.
- IMU input smoothed with deadzone and clamping; button mode uses direct speed.
- Clamped to field boundaries; visual update every frame.

```mermaid
flowchart TD
Input["Input: IMU tilt + Buttons"] --> Mode{"Control mode"}
Mode --> |IMU| Accel["Accumulate accel + friction"]
Mode --> |Buttons| Direct["Direct speed move"]
Accel --> ClampV["Clamp velocity"]
ClampV --> MovePad["Update x += vx * DT"]
Direct --> MovePad
MovePad --> Bound["Clamp within field"]
Bound --> Render["Set LVGL position"]
```

**Diagram sources**
- [arkanoid_game.cpp:1117-1165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1165)

**Section sources**
- [arkanoid_game.cpp:314-318](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L314-L318)
- [arkanoid_game.cpp:1117-1165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1165)

### Brick Layouts and Special Types
- Grid-based layouts define rows/columns of bricks; colors cycle per row for classic look.
- Types:
  - Normal: one-hit, row-colored.
  - Tough: multi-hit with color change on damage.
  - Indestructible: obstacle, no damage.
  - Bonus: drops power-ups when destroyed.
- Level progression increases difficulty via more tough/indestructible patterns and higher base ball speed.

```mermaid
classDiagram
class Brick {
+uint8_t type
+uint8_t hp
+uint8_t row
+bool alive
+lv_obj_t* obj
}
class BrickType {
<<enum>>
BT_EMPTY
BT_NORMAL
BT_TOUGH
BT_INDESTRUCT
BT_BONUS
}
Brick --> BrickType : "uses"
```

**Diagram sources**
- [arkanoid_game.cpp:289-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L289-L295)
- [arkanoid_game.cpp:106-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L106-L112)
- [arkanoid_game.cpp:143-259](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L143-L259)

**Section sources**
- [arkanoid_game.cpp:106-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L106-L112)
- [arkanoid_game.cpp:143-259](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L143-L259)
- [arkanoid_game.cpp:763-824](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L763-L824)

### Power-Up System
- Pool of up to 8 items; spawned at brick destruction positions with weighted probabilities.
- Effects:
  - Expand/Shrink: adjust paddle width within limits.
  - Slow/Fast: modify ball speed within bounds.
  - Multi: duplicate an active ball into additional slots (max 3).
  - Glue: next paddle hit glues ball until tap releases.
  - Life: add extra life (capped).
- Falling animation and pickup via paddle overlap; off-screen removal.

```mermaid
sequenceDiagram
participant Brick as "Brick Destroyed"
participant Spawn as "spawn_powerup()"
participant PU as "PowerUp Object"
participant Player as "Paddle"
Brick->>Spawn : Create item at brick center
Spawn->>PU : Set type, color, position
loop Each Frame
PU->>PU : y += fall_speed * DT
PU->>Player : Overlap check
alt Pickup
Player->>PU : apply_powerup(type)
PU->>PU : Deactivate & hide
else Off-screen
PU->>PU : Deactivate & hide
end
end
```

**Diagram sources**
- [arkanoid_game.cpp:901-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L901-L941)
- [arkanoid_game.cpp:943-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L943-L993)
- [arkanoid_game.cpp:1238-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1238-L1257)

**Section sources**
- [arkanoid_game.cpp:901-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L901-L941)
- [arkanoid_game.cpp:943-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L943-L993)
- [arkanoid_game.cpp:1238-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1238-L1257)

### Level Progression and Completion Criteria
- Levels indexed 0..7; load_level initializes bricks, paddle, single ball, resets power-ups, and sets base speed scaled by level index.
- Completion occurs when destructible bricks count reaches zero; final level triggers game over with saved score; otherwise shows level clear screen to proceed.

```mermaid
flowchart TD
Load["load_level(idx)"] --> Init["Init bricks, paddle, ball, power-ups"]
Init --> Play["Gameplay loop"]
Play --> Check{"Destructible bricks == 0?"}
Check --> |No| Continue["Continue playing"]
Check --> |Yes| Last{"Level == 7?"}
Last --> |Yes| GameOver["Show game over + save score"]
Last --> |No| Next["Show level clear -> next level"]
```

**Diagram sources**
- [arkanoid_game.cpp:763-860](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L763-L860)
- [arkanoid_game.cpp:1259-1269](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1259-L1269)

**Section sources**
- [arkanoid_game.cpp:763-860](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L763-L860)
- [arkanoid_game.cpp:1259-1269](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1259-L1269)

### Scoring, Combo, Lives, and High Scores
- Points awarded per brick type; combo multiplier increases within a time window and caps at a maximum.
- Lives start at three; losing last ball triggers death flash and either respawn or game over.
- High scores stored in NVS with top-10 list insertion and sorting; best score displayed in HUD.

```mermaid
flowchart TD
Hit["Brick destroyed"] --> Combo["Update combo window"]
Combo --> Score["Add points * combo"]
Score --> Bonus{"Bonus or random drop?"}
Bonus --> |Yes| Spawn["spawn_powerup()"]
Bonus --> |No| Next["Next"]
Next --> Lives{"All balls lost?"}
Lives --> |Yes| Death["Flash death + lose life"]
Lives --> |No| Continue["Respawn ball"]
Death --> Over{"Lives <= 0?"}
Over --> |Yes| GameOver["Game over + insert score"]
Over --> |No| Continue
```

**Diagram sources**
- [arkanoid_game.cpp:1056-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1056-L1082)
- [arkanoid_game.cpp:1001-1025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1001-L1025)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

**Section sources**
- [arkanoid_game.cpp:1056-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1056-L1082)
- [arkanoid_game.cpp:1001-1025](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1001-L1025)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

### Collision Detection States
- Wall bounces reflect appropriate velocity component and clamp position.
- Paddle collision reflects based on relative hit position to control angle; optionally glues ball if active.
- Brick collision uses AABB vs circle; determines primary axis of penetration to flip velocity; handles tough brick HP changes and bonus spawns.

```mermaid
flowchart TD
Entry["Ball step"] --> Walls{"Hit side walls or ceiling?"}
Walls --> |Yes| ReflectWalls["Reflect velocity + clamp pos"]
Walls --> |No| Paddle{"Hit paddle?"}
ReflectWalls --> Paddle
Paddle --> |Yes| ReflectPaddle["Compute angle + set vel"]
Paddle --> |No| Bricks{"Hit any brick?"}
ReflectPaddle --> Bricks
Bricks --> |Yes| Resolve["Resolve axis + damage/handle bonus"]
Bricks --> |No| Floor{"Below floor?"}
Resolve --> Floor
Floor --> |Yes| Lose["Lose ball logic"]
Floor --> |No| Next["Next step"]
```

**Diagram sources**
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

**Section sources**
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

### Game State Serialization and Crash Recovery
- NVS-backed save structure includes magic number, top scores, control mode, sensitivity, mute flag, and IMU calibration offsets.
- Load validates magic; invalid or missing data resets defaults.
- Save called at key moments: settings changes, level clear/game over, and on close; ensures progress and preferences survive restarts.

```mermaid
sequenceDiagram
participant App as "App Lifecycle"
participant Save as "ArkanoidSave"
participant NVS as "esphome : : global_preferences"
App->>Save : persist_load()
Save->>NVS : read PREF_KEY
NVS-->>Save : bytes or fail
alt Invalid/missing
Save->>Save : reset defaults + set magic
end
App->>Save : persist_save()
Save->>NVS : write PREF_KEY + sync()
```

**Diagram sources**
- [arkanoid_game.h:29-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L29-L48)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

**Section sources**
- [arkanoid_game.h:29-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L29-L48)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)
- [arkanoid_game.cpp:390-417](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L390-L417)

## Dependency Analysis
- LVGL integration: UI creation and object pooling; timers drive the game loop; events handle pause, field taps, and menu interactions.
- IMU input: raw acceleration values feed tilt smoothing and paddle control; calibration offsets applied per session.
- NVS persistence: ESPHome global preferences store settings and high scores; versioned by magic to prevent corruption.
- No external dependencies beyond LVGL and ESPHome components; audio SFX are stubs ready for future integration.

```mermaid
graph TB
LVGL["LVGL"] --> Game["Arkanoid Game Loop"]
IMU["IMU Sensor"] --> Game
Touch["Touch Events"] --> Game
Game --> NVS["NVS Preferences"]
Game --> UI["LVGL Objects"]
```

**Diagram sources**
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

**Section sources**
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)
- [arkanoid_game.cpp:1117-1278](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1278)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

## Performance Considerations
- Fixed timestep ~30 Hz with sub-stepping improves collision accuracy without heavy CPU usage.
- Preallocated LVGL object pools avoid allocations during gameplay hot path.
- HUD label updates are cached to minimize text writes.
- IMU smoothing and deadzones reduce jitter and unnecessary paddle movements.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If the game does not start: ensure LVGL containers exist and are passed to open(); verify timer creation.
- If paddle does not respond: check control mode and IMU calibration; confirm event callbacks for buttons.
- If balls tunnel through bricks: verify sub-step configuration and ball speed scaling; consider reducing speed or increasing sub-steps.
- If power-ups do not appear: confirm spawn conditions and pool availability; check overlap detection and off-screen cleanup.
- If high scores are not saved: ensure persist_save is called on game over/close; verify NVS preference key and magic validation.

**Section sources**
- [arkanoid_game.cpp:1406-1446](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1406-L1446)
- [arkanoid_game.cpp:1117-1165](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1117-L1165)
- [arkanoid_game.cpp:1166-1236](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1166-L1236)
- [arkanoid_game.cpp:901-941](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L901-L941)
- [arkanoid_game.cpp:370-388](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L370-L388)

## Conclusion
The Arkanoid implementation provides a robust breakout-style experience with well-defined state structures for balls, paddles, bricks, and power-ups. It features progressive difficulty across eight levels, a responsive collision system, combo-driven scoring, and persistent high scores. The design emphasizes performance and reliability through fixed timesteps, object pooling, and NVS-backed serialization for seamless pause/resume and crash recovery.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Collision Detection State Snapshot
- Ball: position (x,y), velocity (vx,vy), active, glued.
- Paddle: center x, width, velocity (IMU), clamped bounds.
- Brick: type, hp, row, alive; grid indices map to screen coordinates.
- Power-up: position, type, active; falling speed constant.

**Section sources**
- [arkanoid_game.cpp:275-338](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L275-L338)
- [arkanoid_game.cpp:1027-1082](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1027-L1082)

### Example: Power-Up Activation Effects
- Expand: increase paddle width toward max.
- Shrink: decrease paddle width toward min.
- Slow/Fast: adjust ball speed within allowed range.
- Multi: duplicate active ball into available slot(s).
- Glue: next paddle hit attaches ball until tap release.
- Life: increment lives up to cap.

**Section sources**
- [arkanoid_game.cpp:943-993](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L943-L993)

### Example: Level Completion Criteria
- All destructible bricks removed; non-destructible obstacles remain.
- Final level completion triggers game over with score saved; intermediate levels show clear screen to advance.

**Section sources**
- [arkanoid_game.cpp:1259-1269](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.cpp#L1259-L1269)