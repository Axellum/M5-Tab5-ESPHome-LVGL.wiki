# Pinball Game State

<cite>
**Referenced Files in This Document**
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
- [pinball_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp)
- [pinball_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml)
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
This document describes the pinball game state schema and runtime behavior for the “Neon Apron” table implemented in the project. It covers flipper mechanics, ball trajectory and collision resolution, bumper and target interactions, scoring with combos and multipliers, table layout including ramps and rollovers, multiball sequences, special modes (Frenzy), and persistence via NVS. It also provides examples of physics state serialization, ball collision detection, mode transitions, mid-game save/recovery, and error handling around physics calculations.

## Project Structure
The pinball feature is composed of:
- A header defining persistent state structures and public API
- A large implementation file containing all game logic, physics, rendering, UI construction, and input handling
- A YAML page that declares four empty containers used by the C++ code to build the full table at runtime

```mermaid
graph TB
YAML["UI Page (pinball_game.yaml)<br/>Defines 4 containers"] --> CPP["Game Logic (pinball_game.cpp)<br/>Builds table, runs physics, renders"]
H["Header (pinball_game.h)<br/>Persistent structs + API"] --> CPP
CPP --> LVGL["LVGL Runtime<br/>Drawing & Timers"]
CPP --> NVS["NVS Preferences<br/>Persist Save/Load"]
```

**Diagram sources**
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)
- [pinball_game.h:42-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L125)
- [pinball_game.cpp:77-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L77-L82)

**Section sources**
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)
- [pinball_game.h:42-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L125)
- [pinball_game.cpp:77-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L77-L82)

## Core Components
- Persistent save schema: compact, trivially copyable structures for career stats, top scores, and settings
- Game state machine: hub, playing, paused, game over, scores, settings
- Physics subsystem: gravity, friction, sub-stepping, collisions against walls/arches/flippers/bumpers/slingshots/targets/rollovers
- Scoring system: base points, multiplier, Frenzy bonus, Multiball jackpot, skill shot, lane rollovers, drop targets, banks
- Modes: Frenzy (time-limited bumpers), Multiball (extra balls, multiplier), Skill Shot (targeted rollover)
- Input: touch zones for flippers and plunger; IMU-based nudge and tilt
- Rendering: static table geometry built once; dynamic actors updated per frame
- Persistence: load/save to NVS with magic versioning

**Section sources**
- [pinball_game.h:42-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L125)
- [pinball_game.cpp:358-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L358-L414)
- [pinball_game.cpp:476-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L476-L520)
- [pinball_game.cpp:686-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L686-L814)
- [pinball_game.cpp:1647-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1647-L1818)
- [pinball_game.cpp:1960-2034](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1960-L2034)

## Architecture Overview
High-level flow:
- Open: set portrait orientation, build UI once, start timer, show hub
- Tick loop: handle inputs, update physics (sub-steps), resolve collisions, score events, render updates, HUD sync
- Close: persist career stats, stop timer, restore landscape orientation, navigate back

```mermaid
sequenceDiagram
participant User as "Player"
participant UI as "LVGL Timer"
participant Game as "Pinball : : tick_cb"
participant Phys as "Physics Step"
participant Render as "Render/HUD"
participant NVS as "NVS"
User->>UI : Start game
UI->>Game : open()
Game->>Game : screen_portrait(true)
Game->>Game : build_ui()
Game->>UI : lv_timer_create(tick_cb)
UI-->>Game : tick_cb() every TICK_MS
Game->>Phys : step_flippers(), collide_*(), add_score()
Phys-->>Game : state changes (modes, multiball, drain)
Game->>Render : render_flippers(), render_balls(), effects, hud_sync
alt End or Exit
Game->>NVS : persist_save()
Game->>UI : screen_portrait(false), navigate back
end
```

**Diagram sources**
- [pinball_game.cpp:2143-2175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2143-L2175)
- [pinball_game.cpp:1974-2034](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1974-L2034)
- [pinball_game.cpp:476-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L476-L501)

## Detailed Component Analysis

### Flipper Mechanics
- Two flippers with rest and active angles, angular speed, and a punch boost when pressed
- Collision uses segment distance and relative velocity at contact point, applying impulse based on flipper angular motion
- Flippers are disabled during TILT penalty window

```mermaid
flowchart TD
Start(["Flipper Update"]) --> SetTarget["Set target angle<br/>(rest or active if not tilted)"]
SetTarget --> MoveAngle["Advance angle toward target<br/>by FLIP_SPEED * dt"]
MoveAngle --> Collide["For each ball:<br/>point-segment distance to flipper"]
Collide --> Hit{"Collision?"}
Hit -- No --> NextBall["Next ball"]
Hit -- Yes --> Resolve["Penetration fix<br/>reflect relative velocity<br/>apply punch if pressed"]
Resolve --> NextBall
NextBall --> End(["Done"])
```

**Diagram sources**
- [pinball_game.cpp:1651-1661](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1651-L1661)
- [pinball_game.cpp:1663-1699](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1663-L1699)

**Section sources**
- [pinball_game.cpp:112-132](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L112-L132)
- [pinball_game.cpp:1651-1699](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1651-L1699)

### Ball Trajectory and Collision Detection
- Gravity pulls ball down; friction reduces velocity each sub-step
- Sub-stepping (4 steps per tick) prevents tunneling through thin rails
- Collisions:
  - Walls/rails: capsule collision against segments with restitution
  - Arch: circular constraint above center line
  - Flippers: moving segment with angular velocity
  - Bumpers: circle-circle push and kick
  - Slingshots: segment collision with directional normal kick
  - Targets: horizontal bar collision; dropping target on hit
  - Rollovers: trigger zone without physical collision
- Speed capped to MAX_SPEED

```mermaid
flowchart TD
S(["physics_step(dt)"]) --> Integrate["Integrate gravity + move ball<br/>apply friction"]
Integrate --> Walls["Collide with walls/rails<br/>capsule vs segment"]
Walls --> Arch["Collide with arch<br/>circular constraint"]
Arch --> Flips["Collide with flippers<br/>moving segment"]
Flips --> Bumpers["Bumper hits<br/>push + kick"]
Bumpers --> Slings["Slingshot hits<br/>normal kick"]
Slings --> Targets["Drop targets<br/>score + bank check"]
Targets --> Roll["Rollover triggers<br/>skill shot / lanes"]
Roll --> Cap["Cap speed to MAX_SPEED"]
Cap --> Drain{"Drain or Plunger return?"}
Drain -- Drain --> BallDrained["ball_drained()"]
Drain -- Return --> Serve["Return to plunger zone"]
BallDrained --> E(["End step"])
Serve --> E
```

**Diagram sources**
- [pinball_game.cpp:696-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L696-L748)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)
- [pinball_game.cpp:1558-1583](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1558-L1583)
- [pinball_game.cpp:2005-2027](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2005-L2027)

**Section sources**
- [pinball_game.cpp:138-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L138-L193)
- [pinball_game.cpp:686-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L686-L748)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)

### Bumper Interactions
- Three bumpers arranged in triangle; on hit, ball is pushed away with fixed kick magnitude
- Flash effect briefly shown; score added; during Multiball, extra jackpot fraction scored
- Frenzy mode triples bumper score

**Section sources**
- [pinball_game.cpp:826-835](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L826-L835)
- [pinball_game.cpp:1730-1747](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1730-L1747)
- [pinball_game.cpp:774-778](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L774-L778)

### Scoring Targets and Banks
- Three drop targets; hitting one drops it visually and adds score
- When all three are down, bank completes: alternates between starting Frenzy and Multiball
- Lane rollovers under the arch provide small scores; lighting resets when all three turn off

**Section sources**
- [pinball_game.cpp:837-858](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L837-L858)
- [pinball_game.cpp:1765-1809](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1765-L1809)
- [pinball_game.cpp:802-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L802-L814)

### Table Layout and Ramp Configurations
- Fixed geometry constants define screen size, HUD height, field dimensions
- Arch defined as a perfect semi-circle constraint for smooth rolling
- Plunger lane boundaries and bottom floor ensure safe return to launch position
- Rails and guides drawn as polylines with tight bounding boxes to minimize redraw area

**Section sources**
- [pinball_game.cpp:85-136](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L85-L136)
- [pinball_game.cpp:322-343](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L322-L343)
- [pinball_game.cpp:935-953](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L935-L953)

### Multiball Sequences and Special Modes
- Multiball: spawns an additional ball from plunger lane, sets multiplier to 2, tracks active multiball state; ends when only one ball remains
- Frenzy: time-limited mode that triples bumper scores; triggered by completing target banks
- Skill Shot: after launch, a random rollover is highlighted; hitting it within time grants a large bonus

**Section sources**
- [pinball_game.cpp:194-198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L194-L198)
- [pinball_game.cpp:780-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L780-L800)
- [pinball_game.cpp:774-778](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L774-L778)
- [pinball_game.cpp:1518-1524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1518-L1524)
- [pinball_game.cpp:1795-1801](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1795-L1801)

### Scoring System: Combos, Jackpots, Progressive Multipliers
- Base scores for bumpers, slings, targets, lanes, skill shot, bank completion
- Global multiplier applies to all scoring; increased during Multiball
- Jackpot fraction scored during Multiball on bumper hits
- Bonus balls awarded at score thresholds
- Bank completions alternate between Frenzy and Multiball to ensure both rewards occur over a game

**Section sources**
- [pinball_game.cpp:199-209](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L199-L209)
- [pinball_game.cpp:761-772](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L761-L772)
- [pinball_game.cpp:1743-1746](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1743-L1746)
- [pinball_game.cpp:802-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L802-L814)

### Mode Transition Logic
- States: OFF, HUB, SCORES, SETTINGS, PLAYING, PAUSED, GAMEOVER
- Transitions driven by user actions and game events (drain, multiball end, bank complete)
- Pause toggles via HUD click; resume returns to PLAYING with same state

```mermaid
stateDiagram-v2
[*] --> OFF
OFF --> HUB : open()
HUB --> PLAYING : new_game()
HUB --> SCORES : go_scores()
HUB --> SETTINGS : go_settings()
HUB --> OFF : close()
PLAYING --> PAUSED : hud click
PAUSED --> PLAYING : resume
PLAYING --> GAMEOVER : all balls drained
GAMEOVER --> PLAYING : replay
GAMEOVER --> HUB : hub
PAUSED --> OFF : quit
PAUSED --> GAMEOVER : abandon
```

**Diagram sources**
- [pinball_game.cpp:362-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L362-L364)
- [pinball_game.cpp:1332-1487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1332-L1487)
- [pinball_game.cpp:2067-2121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2067-L2121)

**Section sources**
- [pinball_game.cpp:362-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L362-L364)
- [pinball_game.cpp:1332-1487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1332-L1487)
- [pinball_game.cpp:2067-2121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2067-L2121)

### Physics State Serialization and Persistence
- Save structure includes career totals, best single-ball score, tilt count, multiball count, top 10 scores, and settings (nudge sensitivity, sound flag, screen flip, invert nudge, IMU calibration)
- Magic number ensures compatibility; invalid or missing saves reset to defaults
- Persist functions write immediately at key moments (end of game, exit, settings change)

```mermaid
classDiagram
class PinballSave {
+uint32_t magic
+uint32_t games
+uint32_t total_score
+uint32_t best_ball
+uint32_t tilts
+uint32_t multiballs
+PinballScore top[10]
+uint8_t nudge_sens
+uint8_t sfx
+uint8_t flip_screen
+uint8_t invert_nudge
+int16_t cal_x
+int16_t cal_y
}
class PinballScore {
+uint32_t score
+uint16_t ball_reached
+uint8_t multiballs
+uint8_t tilted
}
PinballSave --> PinballScore : "top[]"
```

**Diagram sources**
- [pinball_game.h:53-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L53-L75)

**Section sources**
- [pinball_game.h:42-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L75)
- [pinball_game.cpp:476-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L476-L520)

### Mid-Game Saves and Recovery
- On pause or exit while playing, career stats are updated and saved before closing
- Resume from pause restores exact game state (no partial physics snapshot needed)
- If game is abandoned, current score is recorded in career totals and top scores list

**Section sources**
- [pinball_game.cpp:1447-1487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1447-L1487)
- [pinball_game.cpp:2177-2202](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2177-L2202)

### Error Handling Around Physics Calculations
- NaN guards on IMU inputs prevent corrupting nudge calculations
- Speed capping avoids runaway velocities
- One-way gate (plunger flap) prevents reverse entry into plunger lane
- Safe checks for active balls and states before mutations

**Section sources**
- [pinball_game.cpp:2127-2131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2131)
- [pinball_game.cpp:1811-1816](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1811-L1816)
- [pinball_game.cpp:1718-1723](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1718-L1723)

## Dependency Analysis
- UI layer depends on LVGL primitives created once; dynamic objects updated per frame
- Physics depends on constant geometry and collision helpers
- Scoring depends on mode flags and multiplier
- Persistence depends on ESPHome preferences with versioned magic
- Input depends on LVGL events and IMU callbacks

```mermaid
graph LR
IMU["IMU Callback"] --> Nudge["Nudge/Tilt Logic"]
Touch["Touch Events"] --> Inputs["Flipper/Plunger State"]
Inputs --> Physics["Physics Step"]
Geometry["Walls/Arch/Rails"] --> Physics
Physics --> Scoring["add_score/modes"]
Scoring --> HUD["HUD Sync"]
Physics --> Render["Render Actors/Effects"]
GameEnd["End/Exit"] --> Persist["persist_save()"]
```

**Diagram sources**
- [pinball_game.cpp:2127-2131](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2131)
- [pinball_game.cpp:2040-2074](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2040-L2074)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)
- [pinball_game.cpp:1913-1958](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1913-L1958)
- [pinball_game.cpp:476-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L476-L501)

**Section sources**
- [pinball_game.cpp:2040-2074](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2040-L2074)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)
- [pinball_game.cpp:1913-1958](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1913-L1958)
- [pinball_game.cpp:476-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L476-L501)

## Performance Considerations
- Static table geometry built once; only dynamic elements redrawn
- Polylines use tight bounding boxes to minimize invalidation
- Sub-stepping improves collision accuracy without excessive cost
- HUD text updates are cached to avoid redundant writes
- Timer period adapts between menu and gameplay to reduce CPU usage when idle

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Screen stays rotated after abnormal exit: ensure all exits call close() to restore landscape rotation
- Balls stuck in plunger lane: verify return-to-plunger thresholds and that auto-launch timer fires
- Nudge feels reversed: adjust invert_nudge setting; recalibrate flat orientation
- TILT too sensitive: lower nudge sensitivity; ensure proper flat calibration
- Scores not updating: confirm multiplier and mode flags are correctly applied; check HUD cache invalidation

**Section sources**
- [pinball_game.cpp:678-683](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L678-L683)
- [pinball_game.cpp:1992-2001](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1992-L2001)
- [pinball_game.cpp:1597-1645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1597-L1645)
- [pinball_game.cpp:1864-1900](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1864-L1900)

## Conclusion
The pinball implementation provides a robust, performant state machine with precise physics, clear scoring rules, and reliable persistence. The design separates static geometry from dynamic actors, uses conservative collision tolerances, and maintains responsive UI updates. Modes like Frenzy and Multiball create engaging progression, while careful error handling and persistence ensure stability across sessions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Physics State Snapshot
- Ball positions/velocities per active ball
- Flipper angles and press states
- Mode timers (Frenzy/Multiball/Skill Shot)
- Score counters and multiplier
- TILT state and decay timers
- Plunger charge and auto-launch timing

**Section sources**
- [pinball_game.cpp:376-414](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L376-L414)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)

### Example: Ball Collision Detection Flow
- Compute distance to segment/circle
- Apply penetration correction along normal
- Reflect velocity with restitution or apply kicks
- Trigger scoring and visual feedback

**Section sources**
- [pinball_game.cpp:696-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L696-L748)
- [pinball_game.cpp:1730-1809](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1730-L1809)

### Example: Mode Transition Sequence
- New game starts in PLAYING with serve_ball()
- Target bank completion alternates between Frenzy and Multiball
- Multiball ends when only one ball remains; multiplier resets
- Drain leads to next ball or game over

**Section sources**
- [pinball_game.cpp:1495-1556](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1495-L1556)
- [pinball_game.cpp:1558-1583](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1558-L1583)
- [pinball_game.cpp:802-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L802-L814)