# Fil d'Or - Marble Roguelite

<cite>
**Referenced Files in This Document**
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [marble_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml)
- [tab5-imu.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
Fil d'Or is a tilt-controlled marble roguelite built for a 1280x720 full-screen LVGL surface on ESPHome. The player navigates a marble through six themed rooms using IMU tilt data from a BMI270 sensor. It features:
- Procedural room layouts with deterministic seeding per run
- A roguelite progression system (souls currency, level-ups, shop, equipment slots, and run-time boons)
- Robust physics with sub-stepped collision to prevent tunneling at high speeds
- Tilt control with deadzone, smoothing, clamping, and dash impulse
- Visual style using gradients and layered objects for depth without extra draw passes
- NVS persistence for meta-progression across sessions
- An experimental AI-generated prototype nature with careful hot-path constraints

## Project Structure
The game is implemented primarily in C++ with minimal YAML scaffolding:
- UI containers are declared in the LVGL component YAML; all gameplay visuals are created at runtime in C++
- IMU polling and callbacks feed tilt data into the game loop
- A custom color palette centralizes visual tokens used by the game

```mermaid
graph TB
A["LVGL Page<br/>marble_game.yaml"] --> B["Game UI & Game Loop<br/>marble_game.cpp"]
C["BMI270 IMU<br/>tab5-imu.yaml"] --> D["on_imu() callback"]
D --> B
E["Color Palette<br/>tab5_custom.h"] --> B
B --> F["NVS Persistence<br/>esphome::global_preferences"]
```

**Diagram sources**
- [marble_game.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L13-L75)
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)

**Section sources**
- [marble_game.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L13-L75)
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)

## Core Components
- Game state machine and screens: hub, settings, stats, shop, equip, reward selection, pause, game over, victory
- Room definitions and entity specs defining walls, hazards, pickups, portals, chests, runes
- Physics tick with sub-stepping, friction, speed limiting, bounce, and zone effects
- Tilt input pipeline: calibration offset, smoothing, deadzone, clamping, dash trigger
- Collision detection: circle vs rectangle resolution, safe pickup placement checks
- Progression systems: souls economy, stat upgrades, items/equipment, run-time boons
- Rendering: preallocated LVGL object pools, gradient-based shading, detail layers as children
- Persistence: save/load via esphome preferences with magic versioning

**Section sources**
- [marble_game.cpp:28-69](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L28-L69)
- [marble_game.cpp:90-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L90-L235)
- [marble_game.cpp:352-487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L352-L487)
- [marble_game.cpp:1717-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1717-L2141)
- [marble_game.cpp:2301-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2301-L2339)
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)

## Architecture Overview
The architecture separates concerns cleanly:
- YAML defines only four empty containers (root, HUD, field, panel). All visuals are constructed once and reused.
- The IMU driver publishes acceleration samples; the Z-axis callback batches axes and calls each game’s on_imu handler.
- The game loop runs at ~30 Hz via an LVGL timer, updating physics, entities, and rendering.
- Persistence uses NVS with a magic constant to detect schema changes and reset when needed.

```mermaid
sequenceDiagram
participant IMU as "BMI270 IMU"
participant ESP as "ESPHome Callback"
participant Game as "Marble : : on_imu()"
participant Tick as "tick_cb()"
participant LV as "LVGL Timer"
IMU-->>ESP : Acceleration x,y,z
ESP->>Game : on_imu(ax, ay, az)
Note over Game : Store raw samples, no heavy math
LV->>Tick : Call every ~33ms
Tick->>Tick : Apply calibration, smoothing, deadzone, clamp
Tick->>Tick : Integrate velocity, friction, zones, substeps
Tick->>Tick : Resolve collisions, update entities
Tick->>LV : Update LVGL positions/styles
```

**Diagram sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [marble_game.cpp:2301-2305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2301-L2305)
- [marble_game.cpp:1911-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1911-L2141)
- [marble_game.cpp:2338-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2338-L2339)

## Detailed Component Analysis

### Tilt Control and Gravity Simulation
- Calibration offsets are stored in NVS and subtracted from raw IMU values
- Smoothing reduces jitter; a radial deadzone prevents micro-movements
- Vector magnitude is clamped to avoid excessive acceleration
- Screen rotation maps physical axes to screen axes correctly
- Dash impulse triggers on sharp tilts with cooldown

```mermaid
flowchart TD
Start(["IMU Sample"]) --> Calib["Apply Calibration Offset"]
Calib --> Smooth["Smooth X/Y"]
Smooth --> Deadzone{"Within Deadzone?"}
Deadzone -- Yes --> Zero["Zero Input"]
Deadzone -- No --> Normalize["Normalize and Scale"]
Normalize --> Clamp["Clamp Magnitude"]
Clamp --> DashCheck{"Sharp Tilt?"}
DashCheck -- Yes --> DashImpulse["Add Dash Impulse"]
DashCheck -- No --> Accel["Compute Acceleration"]
Zero --> Accel
Accel --> Next(["Physics Integration"])
```

**Diagram sources**
- [marble_game.cpp:1916-1947](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1916-L1947)
- [marble_game.cpp:2307-2312](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2307-L2312)

**Section sources**
- [marble_game.cpp:1916-1947](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1916-L1947)
- [marble_game.cpp:2307-2312](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2307-L2312)

### Physics and Collision Detection
- Sub-stepping (3 steps per frame) prevents tunneling at high speeds
- Circle-vs-rectangle collision resolves overlap and reflects velocity with bounce factor
- Friction applied per sub-step; speed capped per frame
- Zones (glue, boost, wind) modify acceleration or damping while inside
- Safe pickup placement ensures connectivity to original position

```mermaid
flowchart TD
Enter(["Frame Start"]) --> Zones["Read Zone Effects"]
Zones --> SubstepLoop{"For Each Substep"}
SubstepLoop --> Integrate["Integrate Velocity + Acceleration"]
Integrate --> Limit["Cap Speed"]
Limit --> Move["Move Ball"]
Move --> Walls["Resolve Wall Collisions"]
Walls --> Entities["Update Moving Entities"]
Entities --> Pickups["Check Pickup/Trap/Exit"]
Pickups --> Render["Render Ball + Effects"]
Render --> Exit(["End Frame"])
```

**Diagram sources**
- [marble_game.cpp:1969-1994](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1969-L1994)
- [marble_game.cpp:1720-1757](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1720-L1757)
- [marble_game.cpp:1996-2050](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1996-L2050)
- [marble_game.cpp:2052-2120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2052-L2120)

**Section sources**
- [marble_game.cpp:1720-1757](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1720-L1757)
- [marble_game.cpp:1969-1994](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1969-L1994)
- [marble_game.cpp:1996-2050](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1996-L2050)
- [marble_game.cpp:2052-2120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2052-L2120)

### Level Generation and Rooms
- Six handcrafted rooms define layout, hazards, pickups, and objectives
- Each room has a name, goal text, start position, specs array, rune requirement, and difficulty stars
- Mobile entities (saws, orbs, hunter) use amplitude/period or speed parameters
- Decorative lighting and arcs enhance readability without affecting physics

```mermaid
classDiagram
class Room {
+string name
+string line
+string goal
+int sx
+int sy
+Spec[] specs
+int n
+int runes
+int stars
}
class Spec {
+uint8_t k
+int16_t x
+int16_t y
+int16_t w
+int16_t h
+int16_t a
+int16_t b
}
Room --> Spec : "contains"
```

**Diagram sources**
- [marble_game.cpp:96-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L96-L111)
- [marble_game.cpp:114-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L114-L235)

**Section sources**
- [marble_game.cpp:96-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L96-L111)
- [marble_game.cpp:114-235](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L114-L235)

### Roguelite Progression System
- Souls are earned per run based on gold collected and multipliers (difficulty, discovery, purse boon)
- Stat upgrades cost increasing amounts based on total level; six stats affect health, invulnerability, size, control, speed, and loot
- Items can be bought/sold in shop and equipped in two slots with persistent effects
- Run-time boons provide temporary buffs like magnet, brake, speed, revive, velvet (invulnerability), eye (visible portal), bronze shield, heart, control, purse

```mermaid
flowchart TD
RunStart(["Start Run"]) --> Collect["Collect Gold/Runes/Chests"]
Collect --> BossReward{"Boss Defeated?"}
BossReward -- Yes --> ItemGrant["Grant Random Item or Souls"]
BossReward -- No --> Continue["Continue to Next Room"]
ItemGrant --> Continue
Continue --> EndRun{"Victory or Death?"}
EndRun -- Victory --> SaveBest["Update Best Time/Wins"]
EndRun -- Death --> SaveSouls["Bank Souls with Multipliers"]
SaveBest --> Hub["Return to Hub"]
SaveSouls --> Hub
```

**Diagram sources**
- [marble_game.cpp:1626-1691](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1626-L1691)
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:1830-1865](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1830-L1865)
- [marble_game.cpp:1118-1169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1118-L1169)

**Section sources**
- [marble_game.cpp:1626-1691](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1626-L1691)
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:1830-1865](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1830-L1865)
- [marble_game.cpp:1118-1169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1118-L1169)

### Visual Style and Particle Effects
- Gradient-based shading creates volume without extra objects
- Detail layers (children) add highlights, rims, and reflections efficiently
- Damage vignette uses four thin bands for minimal repaint area
- Toast banners announce discoveries and rewards briefly
- Portal pulses and arena orbits provide spatial cues

```mermaid
graph LR
A["Ball Body"] --> B["Shadow Layer"]
A --> C["Gloss Layer"]
D["Walls"] --> E["Edge Highlight"]
F["Hazards"] --> G["Danger Gradient"]
H["Pickups"] --> I["Rim + Reflection"]
J["Portal"] --> K["Arcs + Glow"]
```

**Diagram sources**
- [marble_game.cpp:645-694](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L645-L694)
- [marble_game.cpp:1252-1408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1252-L1408)
- [marble_game.cpp:1476-1539](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1476-L1539)
- [marble_game.cpp:1763-1767](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1763-L1767)

**Section sources**
- [marble_game.cpp:645-694](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L645-L694)
- [marble_game.cpp:1252-1408](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1252-L1408)
- [marble_game.cpp:1476-1539](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1476-L1539)
- [marble_game.cpp:1763-1767](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1763-L1767)

### Save System and Persistence
- NVS storage uses a magic constant to validate schema compatibility
- On load, invalid or missing saves reset to defaults with updated magic
- Runs, wins, best time, deepest room, souls, items, stats, equipment, skin, difficulty, god mode, and calibration offsets persist
- Saves occur at key moments: run end, menu actions, and close

**Section sources**
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)
- [marble_game.cpp:1685-1687](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1685-L1687)
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:2341-2359](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2341-L2359)

## Dependency Analysis
- IMU driver feeds acceleration data into the game via a centralized callback
- LVGL timer drives the game loop; UI objects are preallocated and reused
- Color constants are centralized to ensure consistent theming
- Preferences API handles NVS persistence without Home Assistant dependencies

```mermaid
graph TB
IMU["BMI270 IMU"] --> CB["ESPHome Callback"]
CB --> MARBLE["Marble::on_imu()"]
TIMER["LVGL Timer"] --> TICK["tick_cb()"]
TICK --> RENDER["LVGL Updates"]
SAVE["NVS Preferences"] --> LOAD["persist_load()"]
SAVE --> PERSIST["persist_save()"]
COLORS["UIColor Constants"] --> RENDER
```

**Diagram sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [marble_game.cpp:2301-2305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2301-L2305)
- [marble_game.cpp:2338-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2338-L2339)
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)

**Section sources**
- [tab5-imu.yaml:52-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-imu.yaml#L52-L74)
- [marble_game.cpp:2301-2305](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2301-L2305)
- [marble_game.cpp:2338-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2338-L2339)
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [tab5_custom.h:594-742](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L594-L742)

## Performance Considerations
- Hot path avoids dynamic allocations, string conversions, and heavy operations
- LVGL objects are preallocated once and recycled between rooms
- HUD labels are only rewritten when values change to minimize invalidations
- Sub-stepping improves collision robustness without excessive overhead
- Gradient shading provides visual depth with single draw passes
- IMU polling rate adapts dynamically: fast when games are open, slow otherwise

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If the marble drifts unexpectedly, recalibrate tilt with the tablet flat
- If pickups appear unreachable, verify room specs and segment_clear logic during placement
- If performance drops, check for unintended LVGL invalidations or excessive label updates
- If progress doesn’t persist, confirm NVS write success and magic validation
- If tilt feels unresponsive, adjust deadzone and smoothing in configuration

**Section sources**
- [marble_game.cpp:2307-2312](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2307-L2312)
- [marble_game.cpp:1217-1250](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1217-L1250)
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)

## Conclusion
Fil d’Or delivers a polished tilt-controlled marble roguelite with careful attention to performance, visual clarity, and progressive challenge. Its architecture cleanly separates input, physics, rendering, and persistence, enabling smooth gameplay on embedded hardware. The roguelite systems offer meaningful choices and replayability, while the codebase maintains strict hot-path constraints for reliable real-time operation. As an experimental AI-generated prototype, it demonstrates how structured design and disciplined implementation can produce engaging interactive experiences within constrained environments.

[No sources needed since this section summarizes without analyzing specific files]