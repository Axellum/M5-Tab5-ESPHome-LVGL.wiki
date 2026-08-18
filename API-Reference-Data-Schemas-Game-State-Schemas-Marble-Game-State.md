# Marble Game State

<cite>
**Referenced Files in This Document**
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [marble_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp)
- [marble_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml)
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
This document describes the marble roguelite game state schema and systems implemented in the project. It covers level progression data, player character attributes, inventory management, power-up collections, procedural generation state (dungeon layouts, enemy placements, item distributions), save system with checkpoint mechanisms, score tracking, achievement progress, examples of serialization and state modifications, corruption handling, checkpoint recovery, and difficulty scaling algorithms.

## Project Structure
The marble game is implemented as a self-contained LVGL page with minimal YAML scaffolding and rich C++ logic:
- UI containers are declared in a YAML file; all gameplay content (HUD, menus, entities) is built at runtime in C++.
- The core game logic, state, persistence, physics, and rendering live in a single C++ module split across header and implementation files.

```mermaid
graph TB
YAML["UI Containers (YAML)"] --> OPEN["Marble::open()"]
OPEN --> BUILD_UI["Build UI once"]
OPEN --> PERSIST_LOAD["Load NVS save"]
OPEN --> HUB["Hub screen"]
HUB --> START_RUN["Start run"]
START_RUN --> LOAD_ROOM["Load room"]
LOAD_ROOM --> TICK["Game tick loop"]
TICK --> PHYSICS["Physics & collisions"]
TICK --> ENTITIES["Entity updates"]
TICK --> HUD["HUD update"]
PHYSICS --> DAMAGE["Damage & invulnerability"]
ENTITIES --> PICKUPS["Pickups & chests"]
PICKUPS --> INVENTORY["Inventory & items"]
INVENTORY --> SAVE["Persist save"]
```

**Diagram sources**
- [marble_game.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L13-L75)
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [marble_game.cpp:1626-1691](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1626-L1691)
- [marble_game.cpp:1911-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1911-L2141)

**Section sources**
- [marble_game.yaml:1-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L1-L75)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)

## Core Components
- Persistent meta-save structure for inter-session data (souls, runs, wins, best time, owned items, deepest room, stats, equipment, skin, difficulty, god mode, calibration).
- Runtime state for a run (room index, life, shield, gold, runes, timing flags, difficulty settings, boons, magnet radius, etc.).
- Entity pool for walls, traps, hazards, pickups, enemies, and exits.
- Room definitions for 6 levels with static specs and goals.
- Boons (run-time power-ups) and items (meta-progression collectibles/equipment).
- Difficulty scaling that affects hazards, speed, gold yield, and invulnerability duration.
- Save/load via NVS with magic versioning to handle schema changes.

Key state fields and their roles:
- Meta-save: souls currency, runs/wins/best time counters, bit-mask of owned items, deepest room reached, per-stat levels, equipped items slots, cosmetic skin, difficulty setting, god mode flag, IMU calibration offsets.
- Run-time: current room, life and max life, shield status, collected gold this run, rune count, timestamps for run start/enter, active difficulty constants, effective ball radius, soul multiplier, loot chance, boon list and effects, magnet radius, revive token, visual feedback timers.

**Section sources**
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)
- [marble_game.cpp:352-427](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L352-L427)
- [marble_game.cpp:241-332](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L241-L332)
- [marble_game.cpp:102-234](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L102-L234)

## Architecture Overview
The game uses a fixed full-screen LVGL page with three main layers:
- Field: play area where the marble moves and collides.
- HUD: compact top band showing room name, lives, gold, goal text, and time.
- Panel: overlay for menus (hub, shop, stats, reward selection, pause, end screens).

Control flow:
- open(): initializes UI once, loads NVS save, shows hub, starts a timer-driven tick loop.
- tick(): processes IMU input, dash, zones, integration with substeps, collision resolution, entity movement, pickup logic, damage, portal checks, HUD updates.
- close(): saves any partial run progress, stops timer, navigates back.

```mermaid
sequenceDiagram
participant UI as "LVGL Page"
participant Game as "Marble : : open/close/tick"
participant Save as "NVS Persist"
participant Physics as "Physics & Collisions"
participant Entities as "Entities & Pickups"
participant HUD as "HUD Update"
UI->>Game : open(ui)
Game->>Save : persist_load()
Game->>UI : build_ui()
Game-->>UI : go_hub()
UI->>Game : start_run()
Game->>Game : load_room(0)
loop 30 Hz
Game->>Physics : integrate + resolve walls
Game->>Entities : move hazards/pickups
Game->>Game : check pickups/damage/exit
Game->>HUD : update labels if changed
end
UI->>Game : close()
Game->>Save : persist_save()
```

**Diagram sources**
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [marble_game.cpp:1626-1691](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1626-L1691)
- [marble_game.cpp:1911-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1911-L2141)

## Detailed Component Analysis

### Level Progression Data
- Six rooms define a linear progression from “Seuil” to “Trone”. Each room has a name, entry line, goal text, spawn position, static specs array, number of elements, required runes (for final room), and star difficulty rating.
- Room transitions occur when the exit is reachable (runes collected in final room) or after boss rooms grant rewards. After specific rooms, players choose a boon.

Examples:
- Room 6 requires collecting runes before the central portal opens.
- Boss rooms drop guaranteed items or souls if collection is complete.

**Section sources**
- [marble_game.cpp:102-234](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L102-L234)
- [marble_game.cpp:1856-1865](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1856-L1865)

### Player Character Attributes
- Stats are persistent and upgradeable via the “Campfire” menu using souls. Costs scale with total level to encourage specialization.
- Stats affect:
  - Vitality: increases max life.
  - Resistance: extends invulnerability duration and grants a starting shield at level 3+.
  - Finesse: reduces effective ball radius (down to a minimum).
  - Agility: improves tilt response.
  - Momentum: increases maximum speed.
  - Discovery: boosts soul gain and chest loot chance.

Stat modification example:
- Buying a stat point decrements souls by the computed cost, increments the chosen stat, and persists immediately.

**Section sources**
- [marble_game.cpp:286-306](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L286-L306)
- [marble_game.cpp:977-1009](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L977-L1009)
- [marble_game.cpp:2147-2157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2147-L2157)

### Inventory Management
- Items are discovered through chests or boss rewards and stored as a bit mask in the meta-save.
- Two equipment slots allow equipping items simultaneously, cycling through owned items per slot.
- Shop allows buying items (if affordable) or selling owned items at half price; selling removes the item from equipment if equipped.

Examples:
- Opening a chest grants either an undiscovered item or extra souls based on discovery stat and loot chance.
- Equipping an item applies its effect at run start (e.g., extra life, speed boost, control improvement, shield each room, magnet, brake, revive, greed).

**Section sources**
- [marble_game.cpp:1828-1854](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1828-L1854)
- [marble_game.cpp:2159-2197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2159-L2197)
- [marble_game.cpp:1658-1675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1658-L1675)

### Power-Up Collections (Boons)
- Boons are selected after certain rooms and apply for the duration of the run. They modify control, health, soul gain, magnet range, braking, speed, provide a shield per room, highlight the portal, grant a one-time revive, or provide temporary invulnerability per room.
- Unique boons cannot be duplicated within a run.

Application example:
- Selecting a boon adds it to the active list and modifies relevant runtime variables (e.g., increasing max life, extending magnet radius, reducing friction).

**Section sources**
- [marble_game.cpp:241-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L241-L258)
- [marble_game.cpp:1118-1139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1118-L1139)
- [marble_game.cpp:1141-1169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1141-L1169)

### Procedural Generation State
- Dungeon layouts are defined statically per room using Spec arrays describing walls, traps, hazards, pickups, and exits.
- Enemy placement includes saws (oscillating bars), orbs (orbiting hazards), and hunters (chasing enemies). Their motion parameters (amplitude, period/speed) are seeded per run and adjusted by difficulty.
- Item distribution includes gold, shields, magnets, brakes, dashes, runes, and chests. Some pickups jitter slightly between runs while remaining reachable and not overlapping obstacles.

Generation details:
- Mobile entities use phase offsets derived from a per-run RNG seed.
- Difficulty scales hazard periods (faster oscillation/orbit) and hunter speeds.
- Pickup jitter ensures variety while preserving connectivity to original positions.

**Section sources**
- [marble_game.cpp:113-234](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L113-L234)
- [marble_game.cpp:1541-1594](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1541-L1594)
- [marble_game.cpp:1996-2032](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1996-L2032)

### Save System and Checkpoint Mechanisms
- Meta-save is persisted to NVS with a magic version field. On load, if the magic does not match the expected version, the save is reset to defaults.
- Checkpoints:
  - Hub and menus do not alter run progress except settings and cosmetics.
  - During a run, abandoning or closing preserves earned souls and deepest room reached (except in god mode).
  - End-of-run outcomes credit souls, update deepest room, increment wins, and record best victory time.

Checkpoint recovery:
- If the device restarts or the game closes mid-run, reopening restores the hub with updated meta-progress; no mid-run state is preserved beyond souls and deepest room.

**Section sources**
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:2341-2360](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2341-L2360)

### Score Tracking and Achievement Progress
- Runs launched and victories are tracked in meta-save. Best victory time is recorded in milliseconds.
- Deepest room reached indicates progression through the dungeon.
- God mode runs are excluded from statistics and rankings.

**Section sources**
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:1171-1198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1171-L1198)

### Examples

#### Level State Serialization
- Saving occurs at key moments: opening/closing the game, purchasing upgrades, buying/selling items, granting items from chests, and ending runs.
- The save struct contains all persistent fields; loading validates the magic and resets on mismatch.

Reference paths:
- Save struct definition and fields.
- Load/save functions with magic validation.

**Section sources**
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [marble_game.cpp:2147-2197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2147-L2197)

#### Character Stat Modifications
- Upgrading a stat costs souls based on total level; the cost function increases with cumulative stat points.
- Effects are applied immediately to the meta-save and reflected in subsequent runs.

Reference paths:
- Stat definitions and cost function.
- Buy stat handler.

**Section sources**
- [marble_game.cpp:286-306](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L286-L306)
- [marble_game.cpp:2147-2157](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2147-L2157)

#### Power-Up Effect Applications
- Boons modify runtime variables such as control multiplier, max life, soul multiplier, magnet radius, friction, speed cap, shield availability, portal visibility, revive token, and temporary invulnerability.
- Equipment items apply similar effects at run start, stacking with base stats and difficulty modifiers.

Reference paths:
- Boon application switch.
- Equipment effect application at run start.

**Section sources**
- [marble_game.cpp:1118-1139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1118-L1139)
- [marble_game.cpp:1658-1675](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1658-L1675)

### Game State Corruption Handling
- Magic version mismatch triggers a full reset to default values, ensuring compatibility with newer schemas.
- Calibration offsets and other fields are safely initialized on reset.

**Section sources**
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)

### Checkpoint Recovery
- Abandoning a run credits souls and updates deepest room (excluding god mode).
- Closing the game performs the same partial credit and then navigates back to the previous page.

**Section sources**
- [marble_game.cpp:2341-2360](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2341-L2360)

### Difficulty Scaling Algorithms
- Three difficulties adjust:
  - Starting life delta.
  - Hazard multiplier (affects saw/orb periods and hunter speed).
  - Speed multiplier (maximum marble speed).
  - Gold multiplier (souls earned at end of run).
  - Invulnerability duration after damage.
- These multipliers are applied during run initialization and influence entity behavior and rewards.

**Section sources**
- [marble_game.cpp:260-284](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L260-L284)
- [marble_game.cpp:1626-1691](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1626-L1691)
- [marble_game.cpp:1541-1594](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1541-L1594)

## Dependency Analysis
- UI layer depends on LVGL objects created once and reused; no allocations during gameplay loops.
- Game logic depends on NVS preferences for persistence and LVGL timer for frame pacing.
- Room definitions depend on static Spec arrays; entity rendering depends on style helpers and detail children.
- Physics depends on constants for gravity-to-acceleration conversion, friction, bounce, and substep integration.

```mermaid
graph LR
A["marble_game.yaml"] --> B["marble_game.cpp"]
B --> C["LVGL Timer & Objects"]
B --> D["NVS Preferences"]
B --> E["Room Specs & Entities"]
B --> F["Physics Constants"]
```

**Diagram sources**
- [marble_game.yaml:13-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/marble_game.yaml#L13-L75)
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [marble_game.cpp:1911-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1911-L2141)

**Section sources**
- [marble_game.cpp:2316-2339](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2316-L2339)
- [marble_game.cpp:1911-2141](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1911-L2141)

## Performance Considerations
- Hot path avoids dynamic memory allocation and string conversions; labels are only rewritten when values change.
- Substep integration prevents tunneling at high speeds.
- Preallocated pools for entities and decorations minimize runtime overhead.
- HUD caching reduces unnecessary LVGL invalidations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Save corruption: If the magic value mismatches, the game resets to defaults; ensure schema version bump when modifying save layout.
- Mid-run loss: Closing or abandoning preserves souls and deepest room; verify end_run and close handlers credit progress appropriately.
- Portal not opening: Ensure runes are collected and exit style updates reflect open state; check gate cache to avoid constant re-styling.
- Damage looping: Verify invulnerability timers and shield consumption; confirm pit falls reset position and velocity.

**Section sources**
- [marble_game.cpp:508-524](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L508-L524)
- [marble_game.cpp:1693-1714](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1693-L1714)
- [marble_game.cpp:2095-2116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L2095-L2116)
- [marble_game.cpp:1769-1816](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L1769-L1816)

## Conclusion
The marble roguelite implements a robust state schema combining persistent meta-progression with dynamic run-time state. Level progression is structured around six carefully designed rooms with deterministic layouts and controlled randomness. Player attributes, inventory, and power-ups interact through clear scaling rules and difficulty modifiers. The save system ensures resilience against corruption and supports partial checkpoint recovery. Performance is optimized for embedded constraints with preallocated resources and efficient rendering updates.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Models Diagram
```mermaid
erDiagram
MARBLE_SAVE {
uint32_t magic
uint32_t souls
uint32_t runs
uint32_t wins
uint32_t best_ms
uint32_t items
uint8_t deepest
uint8_t st[6]
uint8_t equip[2]
uint8_t skin
uint8_t difficulty
uint8_t god
int16_t cal_x
int16_t cal_y
}
ROOM {
string name
string line
string goal
int16_t sx
int16_t sy
spec[] specs
uint8_t n
uint8_t runes
uint8_t stars
}
SPEC {
uint8_t k
int16_t x
int16_t y
int16_t w
int16_t h
int16_t a
int16_t b
}
ENTITY {
uint8_t k
bool alive
int16_t x
int16_t y
int16_t w
int16_t h
int16_t ox
int16_t oy
int16_t a
int16_t b
uint16_t phase
}
BOON {
uint8_t id
string name
string desc
uint32_t color
bool unique
}
ITEM {
uint8_t effect
string name
string desc
uint16_t price
uint32_t color
}
MARBLE_SAVE ||--o{ BOON : "applied during run"
MARBLE_SAVE ||--o{ ITEM : "owned bitmask"
ROOM ||--o{ SPEC : "defines layout"
ROOM ||--o{ ENTITY : "instantiated per run"
```

**Diagram sources**
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)
- [marble_game.cpp:102-234](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L102-L234)
- [marble_game.cpp:355-364](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L355-L364)
- [marble_game.cpp:241-258](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L241-L258)
- [marble_game.cpp:308-332](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.cpp#L308-L332)