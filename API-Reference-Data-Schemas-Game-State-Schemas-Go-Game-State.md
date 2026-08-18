# Go Game State

<cite>
**Referenced Files in This Document**
- [go_engine.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h)
- [go_engine.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp)
- [go_ai.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h)
- [go_ai.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp)
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [go_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp)
- [test_go_engine.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp)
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
This document explains the Go game state schema and implementation within the project, focusing on:
- Board configuration for 9×9, 13×13, and 19×19 grids
- Stone placement patterns and capture counting
- Territory scoring (Chinese area scoring with komi)
- AI opponent state including search depth, handicap handling, and ko rule enforcement
- Game session persistence with move history, pass counters, and resignation flags
- Examples of board state serialization, capture resolution logic, and territory calculation methods
- Rule validation, illegal move detection, and state rollback capabilities for undo functionality

## Project Structure
The Go subsystem is split into three layers:
- Engine layer: pure rules, board state, captures, ko, scoring, and utilities
- AI layer: time-sliced search, candidate generation, evaluation, and decision making
- UI/Persistence layer: LVGL rendering, NVS persistence, menus, move history, undo stack, and game flow control

```mermaid
graph TB
subgraph "UI & Persistence"
GG["go_game.cpp/.h"]
end
subgraph "AI"
GA["go_ai.cpp/.h"]
end
subgraph "Engine"
GE["go_engine.cpp/.h"]
end
GG --> GA
GG --> GE
GA --> GE
```

**Diagram sources**
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)
- [go_engine.cpp:14-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L14-L14)

**Section sources**
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)
- [go_engine.cpp:14-14](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L14-L14)

## Core Components
- Engine::Pos: core board state (grid size, side to move, passes, ko, move number, captured counts, board array)
- Engine::Score: Chinese area scoring result (stones, territory, dead stones, dame, final scores)
- Engine functions: liberties, legality, play, move generation, eye detection, marking chains, scoring, territory mapping, handicap placement
- Ai namespace: levels, time-sliced search, candidate generation, static evaluation, negamax with alpha-beta pruning, progress reporting
- Go game state: NVS save/load structure, move history buffer, undo stack, UI state machine, geometry, and rendering caches

**Section sources**
- [go_engine.h:37-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L37-L59)
- [go_engine.h:61-112](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L61-L112)
- [go_ai.h:20-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L20-L48)
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)

## Architecture Overview
The system follows a layered architecture:
- UI/Persistence orchestrates user input, menu flows, and NVS persistence; it delegates rules to the engine and decisions to the AI
- The AI generates candidates and uses time-sliced search to pick moves while respecting budgets and deadlines
- The engine provides deterministic, non-reentrant operations over a shared scratch space to avoid stack overflow

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Go Game (UI)"
participant AI as "Go AI"
participant Eng as "Go Engine"
User->>UI : Tap intersection or Pass
UI->>Eng : is_legal(Pos, sq)
alt Legal
UI->>Eng : play(Pos, sq)
Eng-->>UI : success/failure
UI->>AI : begin(root, level, seed, komi)
loop Time-sliced steps
UI->>AI : step(slice_ms)
AI-->>UI : best_sq() or PASS/RESIGN
end
UI->>Eng : play(Pos, best_sq)
UI->>UI : update history, undo stack, NVS deferred
else Illegal
UI->>User : show message
end
```

**Diagram sources**
- [go_game.cpp:447-458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L447-L458)
- [go_ai.cpp:440-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L440-L506)
- [go_engine.cpp:156-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L156-L212)

## Detailed Component Analysis

### Board Configuration and Grid Sizes
- Supported grid sizes: 9×9, 13×13, 19×19
- Pos.n stores current grid size; constants define MAX_N=19 and MAX_SQ=361
- Geometry recalculates gap, stone radius, plate position based on screen constraints

Key behaviors:
- pos_init enforces valid n and resets state
- Layout functions compute positions for grid lines, star points, coordinates, and stones

**Section sources**
- [go_engine.h:26-28](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L26-L28)
- [go_engine.cpp:54-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L54-L60)
- [go_game.cpp:466-549](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L466-L549)

### Stone Placement Patterns and Handicap
- place_handicap places standard handicap stones at star points for h∈[2..9]
- For handicap games, White starts first and ko/reset are initialized
- Effective komi is reduced to 0.5 when playing against Tab with handicap ≥2

**Section sources**
- [go_engine.cpp:367-395](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L367-L395)
- [go_game.cpp:268-272](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L268-L272)

### Capture Counting Mechanisms
- chain_liberties computes liberties using module-level stacks and generation stamps to avoid memset overhead
- play applies captures by checking adjacent enemy groups; removes captured stones and updates counters
- Ko rule: if exactly one stone is captured and the placed stone has only one liberty and forms a single-stone group, ko is set to the captured square

Capture flow:
```mermaid
flowchart TD
Start(["play(sq)"]) --> CheckPass{"sq == PASS?"}
CheckPass --> |Yes| IncPasses["passes++, side flip, ko reset, move_no++"] --> End
CheckPass --> |No| Legal{"is_legal(sq)?"}
Legal --> |No| Fail["return false"] --> End
Legal --> |Yes| PlaceStone["place stone"]
PlaceStone --> Adjacent["for each neighbor"]
Adjacent --> Enemy{"enemy group?"}
Enemy --> |Yes| Libs{"libs == 0?"}
Libs --> |Yes| Remove["remove group, count captured"]
Libs --> |No| NextAdj["next neighbor"]
Enemy --> |No| NextAdj
Remove --> KoCheck{"captured==1 and libs==1 and group_size==1?"}
KoCheck --> |Yes| SetKo["ko = last_cap"]
KoCheck --> |No| ResetKo["ko = PASS"]
SetKo --> UpdateCounts["update captured_by_*"]
ResetKo --> UpdateCounts
UpdateCounts --> FlipSide["side flip, passes=0, move_no++"] --> End
```

**Diagram sources**
- [go_engine.cpp:156-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L156-L212)

**Section sources**
- [go_engine.cpp:66-101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L66-L101)
- [go_engine.cpp:156-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L156-L212)

### Territory Scoring Algorithms (Chinese Area)
- score_chinese builds a live board excluding marked dead stones, counts living stones per color, walks empty regions to assign territory or dame, then adds komi to White
- territory_map fills an output map with T_BLACK/T_WHITE/T_DAME for empty intersections based on region ownership

Scoring flow:
```mermaid
flowchart TD
S(["score_chinese(komi, dead)"]) --> BuildBoard["build_live_board(dead)"]
BuildBoard --> CountStones["count black/white stones"]
CountStones --> WalkRegions["walk_empty_regions()"]
WalkRegions --> AssignTerr["assign T_BLACK / T_WHITE / DAME"]
AssignTerr --> Totals["compute black_terr, white_terr, dame"]
Totals --> Final["black = stones + terr<br/>white = stones + terr + komi"]
```

**Diagram sources**
- [go_engine.cpp:317-340](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L317-L340)
- [go_engine.cpp:342-357](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L342-L357)

**Section sources**
- [go_engine.cpp:267-340](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L267-L340)
- [go_engine.cpp:342-357](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L342-L357)

### AI Opponent State
- Levels: Beginner (weighted random), Amateur (1-ply), Solid (2-ply alpha-beta), Expert (iterative deepening up to 3 plies depending on board size)
- Search is time-bounded via step(slice_ms) with deadlines and total budget per level
- Candidate generation filters tactical moves (captures, saves, atari, extensions) and avoids self-eye suicide unless capturing
- Static evaluation considers material, safety (liberties), and influence diffusion
- Resignation threshold and forced pass heuristics prevent endless games

```mermaid
classDiagram
class LevelCfg {
+string name
+uint8_t depth[3]
+uint8_t root_cands
+uint8_t node_cands
+uint16_t budget_ms
+uint8_t noise
}
class AiState {
+State state
+Level level
+Pos root
+int best
+int depth_target
+uint32_t budget_ms
+uint32_t deadline
+uint32_t nodes
+bool abort_slice
}
LevelCfg <.. AiState : "configures search"
```

**Diagram sources**
- [go_ai.cpp:46-61](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L46-L61)
- [go_ai.cpp:92-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L92-L104)

**Section sources**
- [go_ai.h:20-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.h#L20-L48)
- [go_ai.cpp:440-506](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L440-L506)
- [go_ai.cpp:508-571](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L508-L571)

### Game Session Persistence
- GoSave struct persists settings, statistics, and in-game state across reboots
- Deferred NVS writes reduce flash wear; flush occurs on menu transitions, game end, and close
- Position restoration validates saved fields and reconstructs Pos and configuration

Persistence flow:
```mermaid
sequenceDiagram
participant UI as "Go Game"
participant NVS as "ESPPreferences"
UI->>UI : stash_settings()/stash_position()
UI->>NVS : persist_save() (deferred)
Note over UI,NVS : g_dirty flag + time window
UI->>NVS : sync() on critical moments
UI->>NVS : persist_load() on startup
NVS-->>UI : GoSave (validated)
UI->>UI : restore_position() if has_game
```

**Diagram sources**
- [go_game.cpp:325-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L325-L396)
- [go_game.cpp:398-416](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L398-L416)

**Section sources**
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)
- [go_game.cpp:310-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L310-L396)
- [go_game.cpp:398-434](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L398-L434)

### Move History and Undo Stack
- Move history buffer stores up to MV_MAX moves for display
- Undo stack supports up to UNDO_MAX undos, storing previous position snapshots and metadata
- After_move triggers history append and undo push; do_undo restores prior state

Undo capability:
```mermaid
flowchart TD
Mv["apply_move(sq)"] --> Hist["append to g_mv[]"]
Hist --> UndoPush["push snapshot to g_undo[]"]
UndoPush --> Render["render HUD/movelist"]
UndoReq["do_undo()"] --> Restore["restore from g_undo[n-1]"]
Restore --> Pop["g_undo_n--"]
Pop --> Render
```

**Diagram sources**
- [go_game.cpp:108-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L108-L116)

**Section sources**
- [go_game.cpp:108-116](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L108-L116)

### Rule Validation and Illegal Move Detection
- is_legal checks:
  - Square is empty
  - Not ko forbidden
  - Has direct liberty OR extends friendly group with other liberty OR captures adjacent enemy group in atari
- fast_legal in AI leverages precomputed chain tables for speed

Validation flow:
```mermaid
flowchart TD
VStart["is_legal(sq)"] --> Empty{"sq empty?"}
Empty --> |No| Illegal["return false"]
Empty --> |Yes| Ko{"sq == ko?"}
Ko --> |Yes| Illegal
Ko --> |No| NeighborLoop["check 4 neighbors"]
NeighborLoop --> DirectLib{"direct liberty?"}
DirectLib --> |Yes| Legal["return true"]
DirectLib --> |No| Friendly{"friendly with libs>=2?"}
Friendly --> |Yes| Legal
Friendly --> |No| Atari{"enemy libs==1?"}
Atari --> |Yes| Legal
Atari --> |No| Suicide["return false"]
```

**Diagram sources**
- [go_engine.cpp:115-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L150)

**Section sources**
- [go_engine.cpp:115-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L150)
- [go_ai.cpp:137-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L137-L155)

### Examples and References
- Board state serialization: see GoSave layout and stash_position/restore_position usage
- Capture resolution logic: see play function and tests demonstrating single and group captures
- Territory calculation methods: see score_chinese and territory_map implementations
- Rule validation examples: see test cases for suicide, ko, and pass semantics

**Section sources**
- [go_game.cpp:370-416](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L370-L416)
- [go_engine.cpp:156-212](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L156-L212)
- [go_engine.cpp:317-357](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L317-L357)
- [test_go_engine.cpp:35-189](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp#L35-L189)

## Dependency Analysis
- go_game depends on go_engine for rules and go_ai for decisions
- go_ai depends on go_engine for legality, play, scoring, and utility functions
- Tests depend on go_engine only, validating rules without UI/AI

```mermaid
graph LR
Test["test_go_engine.cpp"] --> Engine["go_engine.cpp/.h"]
Game["go_game.cpp/.h"] --> Engine
Game --> AI["go_ai.cpp/.h"]
AI --> Engine
```

**Diagram sources**
- [test_go_engine.cpp:12-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp#L12-L15)
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)

**Section sources**
- [test_go_engine.cpp:12-15](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/tools/test_go_engine.cpp#L12-L15)
- [go_game.cpp:17-24](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L17-L24)
- [go_ai.cpp:16-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L16-L18)

## Performance Considerations
- Engine uses module-level scratch buffers and generation stamps to avoid repeated allocations and memset calls
- AI uses O(N) chain building per position and bounded candidate lists to keep per-node cost low
- Time-sliced search ensures UI responsiveness; budgets and deadlines prevent indefinite computation
- Deferred NVS writes minimize flash wear during long games

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Illegal move errors: verify square is empty, not ko, and satisfies liberty/capture conditions
- Infinite thinking: ensure AI step slice_ms > 0 and budget_ms configured; check deadlines and abort flags
- NVS corruption: magic mismatch triggers defaults; ensure consistent GoSave layout and bump magic on changes
- Undo failures: confirm undo stack capacity and that snapshots are pushed before applying moves

**Section sources**
- [go_engine.cpp:115-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.cpp#L115-L150)
- [go_ai.cpp:508-571](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_ai.cpp#L508-L571)
- [go_game.cpp:325-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L325-L396)

## Conclusion
The Go subsystem implements a robust, efficient, and user-friendly game experience:
- Clear separation between rules, AI, and UI/persistence
- Deterministic engine with optimized memory usage
- Responsive AI with time-bounded search and sensible heuristics
- Robust persistence with safe recovery and deferred writes
- Comprehensive rule validation and undo support for reliable gameplay

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Models
```mermaid
erDiagram
POS {
uint8_t sq[MAX_SQ]
uint8_t n
uint8_t side
uint8_t passes
int16_t ko
uint16_t move_no
uint16_t captured_by_black
uint16_t captured_by_white
}
SCORE {
float black
float white
int black_stones
int white_stones
int black_terr
int white_terr
int black_dead
int white_dead
int dame
}
GO_SAVE {
uint32_t magic
uint8_t size_idx
uint8_t mode
uint8_t human_color
uint8_t ai_level
uint8_t handicap
uint8_t opt_confirm
uint8_t opt_coords
uint8_t opt_shake
uint8_t opt_lastmark
uint8_t opt_terr
uint16_t wins[3][4]
uint16_t draws[3][4]
uint16_t losses[3][4]
uint32_t games
uint32_t total_ms
uint8_t has_game
uint8_t n
uint8_t side
uint8_t passes
int16_t ko
uint8_t r_size
uint8_t r_mode
uint8_t r_human
uint8_t r_level
uint8_t r_handicap
uint16_t move_no
uint16_t cap_b
uint16_t cap_w
uint8_t board[MAX_SQ]
}
```

**Diagram sources**
- [go_engine.h:37-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L37-L59)
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)