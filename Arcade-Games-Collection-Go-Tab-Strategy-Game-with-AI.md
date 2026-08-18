# Go Tab - Strategy Game with AI

<cite>
**Referenced Files in This Document**
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [go_engine.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h)
- [go_ai.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h)
- [go_engine.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp)
- [go_ai.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
- [go_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml)
- [test_go_engine.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp)
- [test_go_engine.py](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.py)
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
Go Tab is a complete implementation of the strategy game Go embedded on an ESPHome-based device with LVGL UI and a built-in AI opponent. It supports 9×9, 13×13, and 19×19 boards, multiple difficulty levels, handicap stones, territory preview, move history, pause/resume, and persistent settings via NVS. The engine enforces Go rules (liberties, captures, suicide prohibition, simple ko), scoring uses Chinese area scoring with komi, and the AI provides time-sliced search to keep the UI responsive.

## Project Structure
The Go module is split into three layers:
- Engine layer: pure C++ rules, state, and scoring without UI dependencies.
- AI layer: candidate generation, static evaluation, alpha-beta search, and time-bounded planning.
- UI/Game layer: LVGL rendering, input handling, menus, persistence, and game flow.

```mermaid
graph TB
subgraph "UI Layer"
GO_UI["go_game.*"]
YAML["go_game.yaml"]
end
subgraph "AI Layer"
AI["go_ai.*"]
end
subgraph "Engine Layer"
ENG["go_engine.*"]
end
YAML --> GO_UI
GO_UI --> AI
GO_UI --> ENG
AI --> ENG
```

**Diagram sources**
- [go_game.h:106-129](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L106-L129)
- [go_engine.h:19-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L19-L116)
- [go_ai.h:14-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L14-L52)
- [go_game.yaml:1-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L1-L71)

**Section sources**
- [go_game.h:1-140](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L1-L140)
- [go_engine.h:1-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L1-L116)
- [go_ai.h:1-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L1-L52)
- [go_game.yaml:1-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L1-L71)

## Core Components
- Engine: board representation, liberties calculation, legality checks, capture application, ko rule, eye detection, territory mapping, Chinese scoring, and handicap placement.
- AI: four difficulty levels, candidate move generation, influence-based evaluation, alpha-beta search with time slicing, and resign sentinel for large score gaps.
- UI/Game: full-screen LVGL page, preallocated widgets, stone placement, capture feedback, territory preview, move list, pause menu, stats, NVS persistence, IMU hint trigger, and game state machine.

Key responsibilities:
- Engine ensures correctness and performance by using module-level scratch buffers and avoiding deep recursion or large stack allocations.
- AI balances strength and responsiveness by bounding search by time and limiting candidates per node.
- UI integrates inputs, renders efficiently with minimal LVGL invalidations, and persists progress/settings safely.

**Section sources**
- [go_engine.h:23-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L23-L116)
- [go_engine.cpp:19-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L19-L212)
- [go_ai.h:17-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L17-L52)
- [go_ai.cpp:34-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L34-L104)
- [go_game.h:70-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L70-L139)
- [go_game.cpp:41-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L41-L135)

## Architecture Overview
The system runs as a single-threaded LVGL loop. A periodic timer advances AI thinking in small slices so the UI remains fluid. The UI constructs LVGL objects once and reuses them across games. NVS writes are deferred to avoid flash wear.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "go_game.*"
participant AI as "go_ai.*"
participant Eng as "go_engine.*"
User->>UI : Tap intersection
UI->>Eng : is_legal(pos, sq)
alt Legal
UI->>Eng : play(pos, sq)
Eng-->>UI : success/failure
UI->>UI : update board, captures, ko, passes
UI->>AI : begin(root, level, seed, komi)
loop Timer tick
UI->>AI : step(slice_ms)
AI-->>UI : best_sq() or PASS
UI->>UI : render move/hint/progress
end
else Illegal
UI-->>User : show invalid
end
```

**Diagram sources**
- [go_game.cpp:53-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L53-L60)
- [go_engine.cpp:115-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L212)
- [go_ai.cpp:369-400](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L369-L400)

## Detailed Component Analysis

### Engine: Rules, State, Scoring
- Board state: grid array, board size, side to move, ko square, consecutive passes, move counter, captured counts.
- Liberties: efficient chain traversal with generation stamps to avoid memset overhead; returns group info optionally.
- Legality: fast path checks direct liberty, friendly extension with another liberty, or capturing adjacent enemy atari; no full simulation.
- Play: applies move, removes captured groups, updates counters, sets ko if applicable, resets passes, switches side.
- Moves generation: enumerates legal placements (excluding pass).
- Eyes: detects simple eyes to prevent self-destructive moves in AI.
- Territory map and scoring: builds live board excluding marked dead stones, floods empty regions to assign territory, computes Chinese area scores with komi.
- Handicap: places standard star-point stones and sets White to start.

```mermaid
flowchart TD
Start(["play(sq)"]) --> CheckPass{"sq == PASS?"}
CheckPass --> |Yes| IncPass["passes++, side=opp, ko=PASS, move_no++"] --> End(["true"])
CheckPass --> |No| Legal{"is_legal(sq)?"}
Legal --> |No| Fail(["false"])
Legal --> |Yes| Place["place stone, check neighbors"]
Place --> CaptureLoop["for each neighbor:<br/>if enemy and libs==0 remove group"]
CaptureLoop --> KoCheck{"captured==1 and new group libs==1?"}
KoCheck --> |Yes| SetKo["ko = last_cap"]
KoCheck --> |No| ClearKo["ko = PASS"]
SetKo --> Update["update counters, passes=0, side=opp, move_no++"]
ClearKo --> Update
Update --> End
```

**Diagram sources**
- [go_engine.cpp:156-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L156-L212)
- [go_engine.cpp:115-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L150)

**Section sources**
- [go_engine.h:23-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L23-L116)
- [go_engine.cpp:54-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L54-L101)
- [go_engine.cpp:115-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L212)
- [go_engine.cpp:228-257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L228-L257)
- [go_engine.cpp:317-395](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L317-L395)

### AI: Difficulty Levels, Evaluation, Search
- Levels: Beginner (weighted random), Amateur (1-ply), Solid (2-ply alpha-beta), Expert (deeper search with iterative refinement).
- Candidate generation: focuses on contacts, captures, saves, atari, extensions; avoids filling own eyes; includes positional bias (opening lines, edge penalties).
- Static evaluation: material (living stones), safety (liberty scarcity), influence (distance-weighted control of empty points).
- Search: negamax/alpha-beta with time gating every 32 nodes; depth targets vary by board size; fallback to legal moves if candidates filtered too aggressively.
- Resign sentinel: indicates AI concedes when score gap exceeds threshold.

```mermaid
classDiagram
class Ai {
+begin(root, level, seed, komi)
+step(slice_ms)
+state()
+ready() bool
+best_sq() int
+progress_pct() int
+abort()
+level_name(level) const char*
}
class Engine {
+Pos
+Color
+is_legal(Pos, int) bool
+play(Pos&, int) bool
+gen_moves(Pos, int*, int) int
+score_chinese(Pos, float, uint8_t*, Score&)
+territory_map(Pos, uint8_t*, uint8_t*)
}
Ai --> Engine : "uses"
```

**Diagram sources**
- [go_ai.h:17-52](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L17-L52)
- [go_engine.h:23-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L23-L116)

**Section sources**
- [go_ai.cpp:34-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L34-L104)
- [go_ai.cpp:117-194](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L117-L194)
- [go_ai.cpp:208-244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L208-L244)
- [go_ai.cpp:256-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L256-L363)
- [go_ai.cpp:369-400](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L369-L400)

### UI/Game: Rendering, Interaction, Persistence
- LVGL page: root container with HUD, field (goban + panel), and overlay panel for menus.
- Preallocated widgets: grid lines, hoshi points, coordinates, stones, markers, buttons, labels.
- Input handling: tap-to-place, confirm mode, undo stack, move history list, pause/resume.
- Rendering optimizations: cache visibility per intersection, redraw only changed elements, gradients for stones/board.
- Persistence: NVS save/load with magic/versioning, deferred writes to reduce flash usage, resume after reboot.
- IMU hints: shake triggers suggestion display.
- Game states: menu, setup, stats, options, confirmation, pause, playing, thinking, marking dead stones, scoring.

```mermaid
stateDiagram-v2
[*] --> Menu
Menu --> Setup
Setup --> Playing
Playing --> Thinking
Thinking --> Playing
Playing --> Pause
Pause --> Playing
Playing --> Marking
Marking --> Playing
Playing --> Score
Score --> Menu
```

**Diagram sources**
- [go_game.cpp:70-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L70-L73)
- [go_game.yaml:18-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L18-L71)

**Section sources**
- [go_game.h:70-139](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L70-L139)
- [go_game.cpp:41-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L41-L135)
- [go_game.cpp:206-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L206-L272)
- [go_game.cpp:310-399](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L310-L399)
- [go_game.yaml:1-71](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/go_game.yaml#L1-L71)

## Dependency Analysis
- go_game.* depends on go_engine.* for rules and go_ai.* for AI decisions.
- go_ai.* depends on go_engine.* for state transitions and evaluations.
- go_engine.* is independent of UI frameworks, enabling host tests and reuse.

```mermaid
graph LR
UI["go_game.*"] --> ENG["go_engine.*"]
UI --> AI["go_ai.*"]
AI --> ENG
```

**Diagram sources**
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)
- [go_engine.cpp:14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L14)

**Section sources**
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)
- [go_engine.cpp:14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L14)

## Performance Considerations
- Engine avoids large stack arrays by using module-level scratch buffers; this prevents stack overflow during deep AI searches.
- Liberty computation uses generation stamps to avoid repeated memset operations, keeping O(N) behavior critical for AI efficiency.
- AI bounds search by time rather than node count to guarantee responsiveness; it also limits candidates per node to reduce branching factor.
- UI minimizes LVGL invalidations by caching visibility and updating only changed intersections; gradients provide visual depth without extra widgets.
- NVS writes are deferred and batched to reduce flash wear and maintain smooth gameplay.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Illegal moves: ensure the move is not on an occupied intersection, respects ko, and is not suicide; use is_legal before play.
- Captures not applied: verify that adjacent enemy chains have zero liberties after placement; check capture loops and removed tracking.
- Ko issues: confirm ko square is set correctly when exactly one stone is captured and the placed stone has one liberty; ko clears after any other move or pass.
- Scoring discrepancies: mark dead stones before scoring; territory map should reflect removed dead stones and neutral dame areas.
- UI freezes: ensure AI step is called within the timer slice; do not block the main loop with long computations.

**Section sources**
- [go_engine.cpp:115-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L212)
- [go_engine.cpp:317-395](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L317-L395)
- [go_game.cpp:53-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L53-L60)

## Conclusion
Go Tab delivers a robust, performant Go experience with accurate rules enforcement, sophisticated AI, and an elegant LVGL interface. The separation of concerns between engine, AI, and UI enables maintainability and testing, while performance optimizations ensure smooth gameplay even on constrained hardware.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Rules Summary
- Liberties and captures: groups are removed when they have no liberties; captures take precedence over suicide prevention.
- Suicide rule: placing a stone that would result in zero liberties is illegal unless it captures first.
- Ko rule: immediate recapture of a single-stone capture is forbidden until the opponent plays elsewhere.
- Scoring: Chinese area scoring with komi; dead stones can be marked and removed prior to counting.

**Section sources**
- [go_engine.cpp:115-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L212)
- [go_engine.cpp:317-395](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L317-L395)

### AI Difficulty Levels
- Beginner: weighted random selection among tactical candidates.
- Amateur: shallow search (1 ply).
- Solid: deeper search (2 plies) with alpha-beta pruning.
- Expert: increased depth and iterative refinement, tuned per board size.

**Section sources**
- [go_ai.cpp:46-65](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L46-L65)

### Testing Coverage
- Host tests validate engine rules across sizes, captures, suicide, ko, eyes, scoring, and handicap placement.
- Python mirror ensures parity with C++ engine behavior and covers edge cases like high-index ko positions.

**Section sources**
- [test_go_engine.cpp:24-193](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp#L24-L193)
- [test_go_engine.py:291-553](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.py#L291-L553)