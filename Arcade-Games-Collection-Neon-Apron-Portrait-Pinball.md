# Neon Apron - Portrait Pinball

<cite>
**Referenced Files in This Document**
- [pinball_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp)
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
- [pinball_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml)
- [README.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md)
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
Neon Apron is a portrait-mode pinball game built for the Tab5 embedded platform. It reimagines classic pinball mechanics in a vertical playfield optimized for handheld orientation, using tilt-based controls and a plunger to launch the ball. The game features a neon visual theme, dynamic scoring modes (Frenzy, Multiball, Skill Shot), bumpers, drop targets, rollovers, slingshots, and flippers that respond to touch zones on screen. Physics runs at 50 Hz with sub-stepping to prevent tunneling, while rendering avoids expensive transforms by pre-building static geometry and animating only moving elements.

## Project Structure
The game is implemented as a self-contained module with three primary files:
- C++ implementation and header for logic, physics, UI construction, and input handling
- A minimal LVGL YAML page declaring four containers (root, field, HUD, panel) and a line probe to enable line drawing
- Documentation notes describing performance characteristics and constraints

```mermaid
graph TB
A["pinball_game.yaml<br/>LVGL page layout"] --> B["pinball_game.cpp<br/>Game logic, physics, rendering"]
B --> C["LVGL runtime<br/>Widgets, timers, events"]
B --> D["ESPHome preferences<br/>NVS persistence"]
B --> E["IMU input<br/>Tilt/nudge detection"]
```

**Diagram sources**
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)
- [pinball_game.cpp:2143-2175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2143-L2175)
- [pinball_game.cpp:480-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L480-L501)
- [pinball_game.cpp:2127-2139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2139)

**Section sources**
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)
- [pinball_game.h:77-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L77-L125)
- [pinball_game.cpp:2143-2202](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2143-L2202)

## Core Components
- Orientation management: The game switches LVGL to portrait mode when opened and restores landscape on close, ensuring the playfield fits vertically and touch coordinates remain correct.
- Playfield geometry: Static rails, arch, guides, and lanes are constructed once; only balls, flippers, flashes, and plunger rod animate each frame.
- Physics engine: Gravity pulls the ball downward; collisions use capsule-segment tests for rails/guides, circular constraint for the top arch, circle-circle for bumpers, segment tests for slingshots and targets, and rotating segments for flippers with angular velocity transfer.
- Scoring and modes: Bumpers, slingshots, targets, rollovers, and skill shots award points; Frenzy and Multiball multiply scores; bonus balls trigger at thresholds.
- Input: Touch zones control left/right flippers and plunger; IMU nudge imparts lateral impulses; tilt penalty disables flippers temporarily after repeated heavy nudges.
- Persistence: High scores, settings, and career stats are saved to NVS via ESPHome preferences.

**Section sources**
- [pinball_game.cpp:85-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L85-L215)
- [pinball_game.cpp:678-683](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L678-L683)
- [pinball_game.cpp:686-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L686-L748)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)
- [pinball_game.cpp:754-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L754-L814)
- [pinball_game.cpp:1589-1645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1589-L1645)
- [pinball_game.cpp:480-520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L480-L520)

## Architecture Overview
Neon Apron uses a state machine across hub, scores, settings, playing, paused, and game over screens. The main loop runs an LVGL timer that updates physics, handles inputs, renders animations, and syncs HUD text. UI is built once from LVGL containers declared in YAML; gameplay widgets are created programmatically.

```mermaid
stateDiagram-v2
[*] --> Hub
Hub --> Scores
Hub --> Settings
Hub --> Playing : "Play"
Playing --> Paused : "Tap HUD"
Paused --> Playing : "Resume"
Paused --> GameOver : "Abandon"
Playing --> GameOver : "All balls drained"
GameOver --> Hub : "Hub"
Scores --> Hub : "Back"
Settings --> Hub : "Back"
```

**Diagram sources**
- [pinball_game.cpp:362-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L362-L364)
- [pinball_game.cpp:1332-1487](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1332-L1487)
- [pinball_game.cpp:1974-2034](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1974-L2034)

## Detailed Component Analysis

### Portrait Layout and Screen Rotation
- The dashboard runs in landscape; the game rotates LVGL to portrait for gameplay and back on exit.
- Touch coordinates follow LVGL’s rotation automatically; no recalibration needed.
- All UI containers are sized for 720x1280 portrait; hidden during non-gameplay to avoid scroll miscalculations.

```mermaid
sequenceDiagram
participant App as "App"
participant Game as "Pinball : : open/close"
participant LVGL as "LVGL"
App->>Game : open(ui)
Game->>LVGL : set_rotation(portrait)
Game->>Game : build_ui()
Game-->>App : is_open()
App->>Game : close()
Game->>LVGL : set_rotation(landscape)
Game-->>App : navigation back
```

**Diagram sources**
- [pinball_game.cpp:678-683](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L678-L683)
- [pinball_game.cpp:2143-2175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2143-L2175)
- [pinball_game.cpp:2177-2202](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2177-L2202)
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)

**Section sources**
- [pinball_game.cpp:678-683](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L678-L683)
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)

### Flipper Mechanics and Controls
- Two flipper zones on the left and right sides of the field; holding triggers the corresponding flipper.
- Flippers rotate toward active/rest angles at a fixed speed; collision computes angular velocity and applies impulse plus punch when pressed.
- Tilt penalty temporarily disables flippers to prevent abuse.

```mermaid
flowchart TD
Start(["Tick"]) --> StepFlippers["step_flippers(dt)<br/>update target angle"]
StepFlippers --> CollideFlipper{"Ball near flipper?"}
CollideFlipper --> |Yes| ComputeOmega["Compute omega from angle change"]
ComputeOmega --> ApplyImpulse["Apply relative velocity + punch if pressed"]
CollideFlipper --> |No| Next["Next collision"]
ApplyImpulse --> Next
```

**Diagram sources**
- [pinball_game.cpp:1651-1699](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1651-L1699)

**Section sources**
- [pinball_game.cpp:113-133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L113-L133)
- [pinball_game.cpp:1651-1699](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1651-L1699)
- [pinball_game.cpp:2040-2065](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2040-L2065)

### Ball Physics and Collision Detection
- Gravity acts downward; friction reduces velocity per sub-step; maximum speed capped.
- Rails and guides: capsule-segment collision with restitution; one-way flap prevents reverse travel in plunger lane.
- Top arch: circular constraint keeps ball inside the upper curve efficiently.
- Bumpers: circle-circle pushback with strong kick and flash effect.
- Slingshots: segment collision with normal-directed kick and random jitter.
- Drop targets: segment collision flips target down; bank complete alternates between Frenzy and Multiball.
- Rollovers: trigger zones along the arch; skill shot lane yields bonus points.

```mermaid
flowchart TD
S(["physics_step(dt)"]) --> Integrate["Integrate gravity + velocity<br/>apply friction"]
Integrate --> Walls["Collide walls/guides<br/>capsule-segment"]
Walls --> Arch["Collide arch<br/>circular constraint"]
Arch --> Flippers["Collide flippers<br/>angular velocity"]
Flippers --> Bumpers["Collide bumpers<br/>circle-circle"]
Bumpers --> Slings["Collide slingshots<br/>segment + normal"]
Slings --> Targets["Collide targets<br/>flip down"]
Targets --> Rollovers["Check rollover triggers"]
Rollovers --> CapSpeed["Cap max speed"]
CapSpeed --> Drain{"Drained or launched?"}
Drain --> |Drained| End(["Ball lost"])
Drain --> |Launched| Next(["Plunger launch"])
```

**Diagram sources**
- [pinball_game.cpp:696-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L696-L748)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)
- [pinball_game.cpp:1546-1556](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1546-L1556)
- [pinball_game.cpp:1560-1583](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1560-L1583)

**Section sources**
- [pinball_game.cpp:146-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L146-L193)
- [pinball_game.cpp:696-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L696-L748)
- [pinball_game.cpp:1701-1818](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1701-L1818)

### Scoring Zones and Special Features
- Bumpers: high-score hits with flash and optional frenzy multiplier.
- Slingshots: quick kicks near flippers for rapid scoring opportunities.
- Targets: drop targets form a bank; completing all alternates rewards.
- Rollovers: three lanes along the arch; skill shot lane grants large bonus if hit within time window.
- Modes:
  - Frenzy: bumper score tripled for a limited duration.
  - Multiball: additional ball(s) launched; multiplier increases; jackpots on bumpers.
  - Skill Shot: targeted rollover yields big points.

```mermaid
sequenceDiagram
participant Ball as "Ball"
participant Bumper as "Bumper"
participant Target as "Target Bank"
participant Roll as "Rollover Lane"
Ball->>Bumper : collide
Bumper-->>Ball : kick + flash
Bumper->>Bumper : add_score(frenzy? x3)
Ball->>Target : collide
Target-->>Target : flip down
Target->>Target : check bank complete
alt bank complete
Target->>Target : start_frenzy or start_multiball
end
Ball->>Roll : enter zone
Roll-->>Roll : mark off
alt skill lane within time
Roll->>Roll : add_score(SKILL)
else
Roll->>Roll : add_score(LANE)
end
```

**Diagram sources**
- [pinball_game.cpp:1730-1809](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1730-L1809)
- [pinball_game.cpp:774-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L774-L814)

**Section sources**
- [pinball_game.cpp:199-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L199-L208)
- [pinball_game.cpp:754-814](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L754-L814)
- [pinball_game.cpp:1730-1809](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1730-L1809)

### Tilt-Based Nudge and Tilt Penalty
- IMU readings are filtered through a high-pass to detect short shakes (nudge).
- Nudge imparts horizontal momentum to active balls; vertical component reduced for readability.
- Repeated nudges accumulate hits; exceeding threshold triggers TILT, disabling flippers briefly and marking the game.

```mermaid
flowchart TD
IMU["on_imu(ax, ay)"] --> Filter["High-pass filter<br/>compute jerk"]
Filter --> Threshold{"Magnitude > threshold?"}
Threshold --> |No| Wait["Wait next tick"]
Threshold --> |Yes| Apply["Apply vx/vy impulse to balls"]
Apply --> Count["Increment tilt_hits"]
Count --> Check{"hits >= TILT_HITS?"}
Check --> |Yes| Tilt["Set tilted, disable flippers"]
Check --> |No| Wait
```

**Diagram sources**
- [pinball_game.cpp:2127-2139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2139)
- [pinball_game.cpp:1597-1645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1597-L1645)

**Section sources**
- [pinball_game.cpp:186-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L186-L193)
- [pinball_game.cpp:1589-1645](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1589-L1645)
- [pinball_game.cpp:2127-2139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2139)

### Plunger and Launch Mechanics
- Hold bottom-center zone to charge; release to launch with power proportional to charge time.
- Auto-launch safety prevents stalls; returning ball rests in plunger lane until launched again.
- Visual spring compresses with charge; HUD shows power bar while charging.

```mermaid
sequenceDiagram
participant Player as "Player"
participant Zone as "Plunger Zone"
participant Game as "Game Loop"
Player->>Zone : Pressed
Zone->>Game : g_plunger_held = true
loop Charge
Game->>Game : g_plunger_charge += dt / PLUNGER_CHARGE_S
end
Player->>Zone : Released
Zone->>Game : launch_ball(power)
Game->>Game : set vy negative based on power
Game-->>Player : Ball launches
```

**Diagram sources**
- [pinball_game.cpp:1546-1556](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1546-L1556)
- [pinball_game.cpp:1987-2001](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1987-L2001)
- [pinball_game.cpp:2040-2065](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2040-L2065)

**Section sources**
- [pinball_game.cpp:171-184](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L171-L184)
- [pinball_game.cpp:1546-1556](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1546-L1556)
- [pinball_game.cpp:1987-2001](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1987-L2001)
- [pinball_game.cpp:2040-2065](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2040-L2065)

### Neon Visual Theme and Effects
- Colors defined via UIColor::PIN_* constants used throughout rendering for rails, felt, chrome, and accents.
- Dynamic effects include bumper flashes, sling flashes, rollover lighting, insert indicators (FRENZY/MULTI/SKILL), and toast banners for mode changes.
- No transform rotations are used; gradients and precise bounding boxes minimize redraw cost.

```mermaid
classDiagram
class Bumper {
+float cx
+float cy
+float r
+uint32_t color
+uint32_t flash_until
+lv_obj_t* flash
}
class Target {
+float cx
+float cy
+float half
+bool down
+lv_obj_t* obj
+lv_obj_t* lamp
}
class Sling {
+float x1
+float y1
+float x2
+float y2
+float nx
+float ny
+uint32_t flash_until
+lv_obj_t* flash
}
class Rollover {
+float cx
+float cy
+float r
+bool lit
+lv_obj_t* obj
}
class Flipper {
+float px
+float py
+float angle
+float target
+float rest
+float active
+bool pressed
+float draw_angle
}
class Ball {
+float x
+float y
+float vx
+float vy
+bool active
+bool in_plunger
+int dx
+int dy
+lv_obj_t* shadow
+lv_obj_t* body
+lv_obj_t* gloss
}
```

**Diagram sources**
- [pinball_game.cpp:258-307](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L258-L307)

**Section sources**
- [pinball_game.cpp:874-1133](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L874-L1133)
- [pinball_game.cpp:1864-1900](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1864-L1900)
- [pinball_game.cpp:1913-1958](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1913-L1958)

## Dependency Analysis
- LVGL integration: The game constructs widgets directly in C++, relying on LVGL primitives (arcs, lines, rectangles, labels). The YAML declares only containers and a line probe to enable line drawing.
- ESPHome preferences: Persistent data stored in NVS using a custom structure with magic validation.
- IMU input: Raw acceleration values feed into nudge detection; calibration offsets ensure accurate tilt response.
- Timer-driven loop: LVGL timer drives physics and rendering; period adapts between menu and gameplay states.

```mermaid
graph LR
LVGL["LVGL Widgets/Timers"] --> Game["pinball_game.cpp"]
Pref["ESPHome Preferences"] --> Game
IMU["BMI270 IMU"] --> Game
Game --> LVGL
Game --> Pref
Game --> IMU
```

**Diagram sources**
- [pinball_game.cpp:2143-2175](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2143-L2175)
- [pinball_game.cpp:480-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L480-L501)
- [pinball_game.cpp:2127-2139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2127-L2139)
- [pinball_game.cpp:1964-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1964-L1972)

**Section sources**
- [pinball_game.yaml:22-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/pinball_game.yaml#L22-L99)
- [pinball_game.cpp:480-501](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L480-L501)
- [pinball_game.cpp:1964-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1964-L1972)

## Performance Considerations
- Fixed 50 Hz physics with 4 sub-steps to prevent tunneling; menu states run at slower intervals to save CPU.
- Rendering avoids transform rotations; static geometry built once; only dynamic elements updated per frame.
- Efficient collision math: circular constraint for arch, capsule-segment for rails, circle-circle for bumpers.
- Minimal allocations and string operations in hot paths; cached label updates reduce invalidations.
- Line drawing enabled via a hidden line widget in YAML to satisfy LVGL compile-time requirements.

**Section sources**
- [pinball_game.cpp:146-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L146-L150)
- [pinball_game.cpp:696-748](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L696-L748)
- [pinball_game.cpp:1864-1900](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1864-L1900)
- [pinball_game.cpp:1964-1972](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1964-L1972)
- [README.md:395-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L395-L419)

## Troubleshooting Guide
- Screen remains rotated after closing: Ensure all exit paths call close() to restore landscape rotation.
- Compilation error lv_line_create not declared: Keep the hidden line widget in YAML; it enables LV_USE_LINE.
- Balls stuck in plunger lane: Verify drain thresholds and auto-launch timing; ensure return-to-lane logic resets position and visibility.
- Tilt too sensitive or inverted: Adjust nudge sensitivity and invert_nudge setting; recalibrate flat before playing.
- Poor performance: Confirm no transform rotations are used; verify only necessary objects are invalidated each frame.

**Section sources**
- [pinball_game.cpp:32-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L32-L40)
- [pinball_game.cpp:68-76](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L68-L76)
- [pinball_game.cpp:2005-2027](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L2005-L2027)
- [pinball_game.cpp:1401-1424](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.cpp#L1401-L1424)
- [README.md:395-419](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/README.md#L395-L419)

## Conclusion
Neon Apron delivers a compact, responsive pinball experience tailored for portrait orientation on embedded hardware. Its design balances authentic gameplay mechanics—gravity-driven ball motion, realistic flipper interactions, and engaging scoring modes—with efficient rendering and robust collision detection. The tilt-based controls and plunger mechanic provide intuitive interaction, while persistent settings and scores enhance long-term engagement. By avoiding expensive transforms and optimizing hot paths, the game maintains smooth performance even on constrained devices.