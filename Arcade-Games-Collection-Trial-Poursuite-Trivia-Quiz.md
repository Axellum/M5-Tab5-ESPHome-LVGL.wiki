# Trial Poursuite - Trivia Quiz

<cite>
**Referenced Files in This Document**
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
- [trivia_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp)
- [trivia_questions.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h)
- [trivia_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml)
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
Trial Poursuite is a full-screen trivia quiz game inspired by classic board games, implemented as an LVGL-based console on the Tab5 device. It supports 1–6 teams, a faithful wheel-and-spokes board layout, category-based questions with difficulty levels, a timer, and persistent stats across sessions. The game runs entirely locally without Home Assistant dependencies during play, using NVS for persistence and LVGL for rendering.

Key highlights:
- Authentic board topology: outer ring of 42 cells, 6 spokes of 5 cells each, and a central hub cell (73 nodes total).
- Category system with 6 color-coded categories and wedge collection toward a final challenge at the center.
- Question database of 720+ French questions distributed across categories and difficulties.
- Timer options and shake-to-roll dice via IMU input.
- Persistent settings, team rosters, and live game state saved to NVS.

## Project Structure
The trivia game spans C++ logic, a question bank, and a minimal YAML page definition that only provides container slots. All gameplay UI is built dynamically in C++.

```mermaid
graph TB
A["tab5-scripts.yaml<br/>Launch script"] --> B["Trivia::open(ui)<br/>Builds UI once"]
B --> C["LVGL containers<br/>(root, hud, board, panel)"]
C --> D["Board graph<br/>42 ring + 6 spokes + hub"]
C --> E["Right panel<br/>dice, status, teams"]
C --> F["HUD<br/>turn, team, clock, menu"]
B --> G["Question bag<br/>per category"]
B --> H["NVS persistence<br/>settings/stats/game"]
B --> I["IMU input<br/>shake to roll"]
```

**Diagram sources**
- [trivia_game.h:111-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L124)
- [trivia_game.cpp:38-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L38-L61)
- [trivia_game.cpp:155-174](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L155-L174)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [tab5-scripts.yaml:111-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L111-L125)

**Section sources**
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)
- [trivia_game.h:1-149](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L1-L149)
- [trivia_game.cpp:1-120](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1-L120)
- [tab5-scripts.yaml:111-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L111-L125)

## Core Components
- Game state machine and phases: manages menus, setup, rules, stats, settings, confirmation, playing, category selection, question display, reveal, pause, and victory states; plus rolling, choosing, moving phases.
- Board model: defines cell types (category, HQ, roll, hub), builds the authentic wheel/spoke topology, computes neighbors and screen positions.
- Persistence layer: saves and loads settings, team roster, current game state, RNG seed, and global stats to NVS.
- UI construction: preallocates LVGL objects once and reuses them; uses caches to avoid redundant redraws.
- Question system: per-category bags shuffled via Fisher-Yates; draws without replacement until reshuffled.
- Timer and IMU integration: configurable timer and shake detection to trigger dice rolls.

**Section sources**
- [trivia_game.cpp:217-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L217-L288)
- [trivia_game.cpp:138-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L138-L215)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)
- [trivia_game.cpp:392-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L392-L490)
- [trivia_game.cpp:1041-1056](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1041-L1056)

## Architecture Overview
The game follows a clear separation between configuration (YAML), runtime UI (C++), data (question bank), and persistence (NVS). The launch script injects LVGL pointers into a UI struct and calls open(), which constructs the UI once and starts a tick loop.

```mermaid
sequenceDiagram
participant User as "User"
participant Script as "tab5-scripts.yaml"
participant Game as "Trivia : : open/close"
participant LVGL as "LVGL Containers"
participant Persist as "NVS"
participant QBank as "trivia_questions.h"
User->>Script : Launch trivia
Script->>Game : open(UI with root/hud/board/panel/fonts)
Game->>Persist : persist_load()
Game->>LVGL : build_board_ui()/build_panel_ui()/build_hud_ui()
Game->>QBank : init_bags() shuffle per category
loop tick()
Game->>Game : handle states/phases
Game->>LVGL : update UI (cached)
Game->>Persist : persist_save() periodically
end
User->>Game : close()
Game->>Persist : persist_save()
```

**Diagram sources**
- [tab5-scripts.yaml:111-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L111-L125)
- [trivia_game.h:126-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L126-L146)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)
- [trivia_game.cpp:607-785](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L607-L785)
- [trivia_game.cpp:1041-1056](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1041-L1056)

## Detailed Component Analysis

### Board Topology and Movement
- Nodes: 0–41 on the outer ring, 42–71 on spokes, 72 as the hub.
- Cell types: ordinary category cells, HQ category cells (grant wedges), “roll again” cells, and the hub (final challenge or category choice when missing wedges).
- Neighbors computed per node type to allow movement along ring edges and spokes without backtracking during a turn.
- Screen coordinates calculated from angles and radii for accurate placement.

```mermaid
flowchart TD
Start(["Roll Dice"]) --> ComputeReach["Compute reachable nodes within N steps<br/>without reversing direction"]
ComputeReach --> Highlight["Highlight valid destinations"]
Highlight --> Choose{"Player taps destination?"}
Choose --> |Yes| Move["Animate pawn hop-by-hop"]
Choose --> |No| Wait["Wait for input"]
Move --> Land["Land on cell"]
Land --> Type{"Cell type?"}
Type --> |HQ| AwardWedge["Award wedge if not owned"]
Type --> |Roll| ReRoll["Immediate re-roll"]
Type --> |Hub| HubChoice{"Has all wedges?"}
HubChoice --> |Yes| Final["Final challenge"]
HubChoice --> |No| CatPick["Choose category"]
Type --> |Category| Ask["Ask question"]
AwardWedge --> NextTurn["Next turn or replay"]
ReRoll --> Start
Final --> End(["Victory?"])
CatPick --> Ask
Ask --> Result{"Correct?"}
Result --> |Yes| Replay["Replay turn"]
Result --> |No| NextTurn
```

**Diagram sources**
- [trivia_game.cpp:155-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L155-L192)
- [trivia_game.cpp:194-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L194-L215)
- [trivia_game.cpp:217-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L217-L288)

**Section sources**
- [trivia_game.cpp:138-215](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L138-L215)

### Question Database and Random Selection
- Data structure: compact fixed-size records with category, difficulty, question text, correct answer, and three distractors.
- Distribution: ~120 questions per category, balanced across easy, medium, and hard difficulties.
- Randomization: per-category bags are shuffled once per game using Fisher-Yates; questions drawn without replacement until exhausted.
- Difficulty filtering: masks select subsets based on configured difficulty level.

```mermaid
classDiagram
class TriviaQuestion {
+uint8_t category
+uint8_t difficulty
+const char* q
+const char* a
+const char* w1
+const char* w2
+const char* w3
}
class Bag {
+uint8_t[] indices
+uint8_t pos
+shuffle()
+next()
}
TriviaQuestion <.. Bag : "drawn from"
```

**Diagram sources**
- [trivia_questions.h:29-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L29-L38)
- [trivia_questions.h:817-825](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L817-L825)
- [trivia_game.cpp:1041-1056](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1041-L1056)

**Section sources**
- [trivia_questions.h:1-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L1-L27)
- [trivia_questions.h:40-167](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L40-L167)
- [trivia_questions.h:817-825](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L817-L825)
- [trivia_game.cpp:1041-1056](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1041-L1056)

### Answer Interface and Timer Mechanics
- Answer interface: four large buttons displayed over a semi-transparent overlay; correct answer highlighted after selection; feedback duration varies for correct vs incorrect answers.
- Timer: selectable durations (e.g., 15s, 30s, 60s, unlimited); countdown shown in HUD; visual warning near expiry.
- Input: touch to select answers; optional shake-to-roll dice via IMU callback with debounce.

```mermaid
sequenceDiagram
participant Player as "Player"
participant UI as "Answer Overlay"
participant Game as "Trivia State"
participant Timer as "Timer"
Player->>UI : Tap answer
UI->>Game : Submit answer
alt Correct
Game->>Timer : Short reveal duration
Game-->>UI : Show correct highlight
Game->>Game : Replay turn
else Incorrect
Game->>Timer : Longer reveal duration
Game-->>UI : Show solution
Game->>Game : Next team turn
end
```

**Diagram sources**
- [trivia_game.cpp:52-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L52-L61)
- [trivia_game.cpp:423-441](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L423-L441)
- [trivia_game.cpp:265-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L265-L288)

**Section sources**
- [trivia_game.cpp:52-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L52-L61)
- [trivia_game.cpp:423-441](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L423-L441)
- [trivia_game.cpp:265-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L265-L288)

### Scoring and Progress Tracking
- Global stats: number of games played, correct/incorrect answers overall, per-category correctness, wedges won, best win in turns.
- Per-team progress: wedge mask (bitfield), position on board, name and color.
- Live game counters: correct/incorrect answers tracked during the current session.
- Persistence: entire save struct written to NVS with magic validation and bounds checks to prevent corruption.

```mermaid
classDiagram
class TriviaStats {
+uint32_t games_played
+uint32_t q_ok
+uint32_t q_ko
+uint32_t cat_ok[6]
+uint32_t cat_ko[6]
+uint32_t wedges_won
+uint32_t best_turns
}
class TriviaTeamSave {
+char name[12]
+uint8_t color_idx
+uint8_t wedges
+uint8_t pos
}
class TriviaSave {
+uint32_t magic
+TriviaStats stats
+uint8_t cfg_difficulty
+uint8_t cfg_timer
+uint8_t cfg_shake
+uint8_t cfg_nteams
+TriviaTeamSave roster[6]
+uint8_t n_teams
+uint8_t current_team
+uint8_t turn_num
+uint32_t rng_seed
+TriviaTeamSave teams[6]
+uint32_t game_ok
+uint32_t game_ko
}
TriviaSave --> TriviaStats
TriviaSave --> TriviaTeamSave : "roster & teams"
```

**Diagram sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

**Section sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

### Localization Support
- Text strings for categories, difficulty names, timer labels, rules, and preset team names are defined as static arrays in C++.
- The question bank is in French; category names and short labels are localized for UI legibility.
- Fonts are injected via LVGL fonts provided by the host UI; no font embedding required.

**Section sources**
- [trivia_game.cpp:70-121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L70-L121)
- [trivia_game.h:111-124](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L124)

### Engaging Presentation and UI Design
- Retro palette: deep purples, gold accents, and high-contrast text optimized for readability on a 1280x720 display.
- Wheel and spokes rendered with decorative rings and halo backgrounds to ground the board visually.
- Right panel shows dice, status messages, team rows with wedge indicators, and category legend.
- HUD displays turn number, active team, and timer with warning colors.
- Overlays for questions and menus use consistent styling and spacing for comfortable reading and interaction.

**Section sources**
- [trivia_game.cpp:607-785](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L607-L785)
- [trivia_game.cpp:787-800](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L787-L800)
- [trivia_game.h:83-109](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L83-L109)

### Game Modes and Flow
- Setup mode: configure number of teams, names, and colors; load presets.
- Rules mode: explains core mechanics including HQ cells, roll-again cells, and final challenge.
- Stats mode: view cumulative performance and best wins.
- Settings mode: adjust difficulty, timer, and shake-to-roll behavior.
- Play mode: roll dice, choose destination, answer questions, collect wedges, and attempt the final challenge at the hub.

**Section sources**
- [trivia_game.cpp:217-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L217-L288)
- [trivia_game.cpp:106-121](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L106-L121)

## Dependency Analysis
- YAML provides only empty containers; all dynamic content is created in C++.
- The launch script wires LVGL pointers and fonts into the game’s UI struct before opening it.
- The question bank is included directly; no runtime loading or network dependency.
- Persistence uses ESPHome preferences; safe guards validate indices and lengths on load.

```mermaid
graph LR
Y["trivia_game.yaml<br/>containers"] --> C["trivia_game.cpp<br/>build UI"]
S["tab5-scripts.yaml<br/>launch"] --> C
C --> Q["trivia_questions.h<br/>question bank"]
C --> P["NVS<br/>persist_save/load"]
C --> I["IMU<br/>shake callback"]
```

**Diagram sources**
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [tab5-scripts.yaml:111-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L111-L125)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)
- [trivia_questions.h:817-825](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L817-L825)

**Section sources**
- [trivia_game.yaml:1-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L1-L73)
- [tab5-scripts.yaml:111-125](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L111-L125)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

## Performance Considerations
- Preallocated LVGL object pool avoids allocations during gameplay; reuse via show/hide and style updates.
- Render caches prevent redundant redraws by tracking signatures of pawns, rows, dice, and question state.
- Tick rates tuned for animations versus idle phases to balance responsiveness and CPU usage.
- No dynamic memory operations in hot paths; string formatting minimized and reused buffers used.

**Section sources**
- [trivia_game.cpp:392-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L392-L490)
- [trivia_game.cpp:52-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L52-L61)

## Troubleshooting Guide
- NVS corruption: load routine validates magic and clamps out-of-range values; defaults restored if invalid.
- Team names: null-terminated copies ensure safe storage; buffer sizes enforced.
- RNG seed: persisted to resume random sequence across sessions; reset to default if needed.
- IMU shake: debounced to prevent accidental triggers; can be disabled in settings.

**Section sources**
- [trivia_game.cpp:329-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L329-L389)
- [trivia_game.cpp:289-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L289-L291)

## Conclusion
Trial Poursuite delivers a polished, educational trivia experience with a faithful board design, robust question management, and thoughtful UI optimizations. Its modular architecture separates concerns cleanly, enabling maintainability and extensibility while running efficiently on embedded hardware. Players benefit from diverse topics, adjustable difficulty, and engaging presentation that encourages learning through play.