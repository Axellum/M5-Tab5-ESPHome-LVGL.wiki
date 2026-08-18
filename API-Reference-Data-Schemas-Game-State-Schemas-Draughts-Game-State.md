# Draughts Game State

<cite>
**Referenced Files in This Document**
- [draughts_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h)
- [draughts_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp)
- [draughts_ai.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h)
- [draughts_ai.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp)
- [draughts_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml)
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
This document explains the draughts (checkers) game implementation with a focus on:
- Game state schema: board representation, move encoding, king promotion tracking, and capture sequences
- AI opponent state: search algorithms, evaluation functions, and difficulty scaling
- Rule enforcement: forced captures, multi-jump sequences, endgame detection, and draw rules
- Examples of serialization, move validation logic, and AI decision trees
- Persistence, draw detection, and tournament mode support

The implementation supports two variants:
- International 10×10 with flying kings and mandatory maximum capture
- English 8×8 with short-range kings and mandatory capture (any legal capture suffices)

## Project Structure
The draughts module is composed of:
- Engine and UI orchestration in draughts_game.{h,cpp}
- AI search and evaluation in draughts_ai.{h,cpp}
- LVGL page shell in ui_components/draughts_game.yaml

```mermaid
graph TB
YAML["UI Shell<br/>draughts_game.yaml"] --> GAME_CPP["Game Engine & UI<br/>draughts_game.cpp"]
GAME_H["Engine API & Types<br/>draughts_game.h"] --> GAME_CPP
AI_H["AI API<br/>draughts_ai.h"] --> AI_CPP["AI Search & Eval<br/>draughts_ai.cpp"]
GAME_CPP --> AI_CPP
```

**Diagram sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:11-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L11-L18)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:9-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L9-L11)

**Section sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:11-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L11-L18)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:9-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L9-L11)

## Core Components
- Board and position state:
  - Fixed-size square array for up to 10×10; current size n stored in Pos
  - Side to move, variant, must_from for multi-jump continuation, no_progress counter for draws
- Move structure:
  - Encodes from/to, capture list, landing path, and promotion flag
- Engine helpers:
  - Move generation, application, material/full evaluation, terminal detection

Key types and constants are defined in the engine namespace and used by both UI and AI.

**Section sources**
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:47-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L47-L449)

## Architecture Overview
High-level flow:
- UI builds LVGL layout from YAML and C++
- Game loop runs a timer that drives AI steps and UI updates
- Engine enforces rules and generates moves
- AI uses iterative deepening negamax with alpha-beta pruning and optional quiescence search

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL Field"
participant Game as "draughts_game.cpp"
participant Eng as "Engine"
participant AI as "draughts_ai.cpp"
User->>UI : Tap square
UI->>Game : field_event_cb(r,c)
Game->>Eng : gen_moves(Pos)
Game->>Game : validate selection / highlights
alt Human move selected
Game->>Game : apply_player_move(Move)
Game->>Eng : apply_move(Pos, Move)
Game->>Game : refresh_legal(), sync_pieces()
Game->>Game : after_human_or_ai_move()
else AI turn
Game->>AI : begin(Pos, Level)
loop Timer tick
Game->>AI : step()
alt AI ready
Game->>Game : apply AI move
Game->>Game : after_human_or_ai_move()
end
end
end
```

**Diagram sources**
- [draughts_game.cpp:1174-1255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1255)
- [draughts_game.cpp:1464-1503](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1464-L1503)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)

## Detailed Component Analysis

### Game State Schema
- Board representation:
  - Flat array sq[100] with index r*n + c; current board size n (8 or 10)
  - Piece values encode color and type: man vs king for white/black
  - Helpers identify side, king/man status, dark squares
- Position state:
  - side: whose turn it is
  - must_from: 255 means free choice; otherwise a specific square to continue a capture sequence
  - variant: international 10×10 or english 8×8
  - no_progress: increments on non-capturing/non-promoting moves; triggers draw at threshold
- Move structure:
  - Captures stored as indices of captured pieces; applied at end of move
  - Path stores intermediate landings for guided multi-jumps
  - Promotion flag set when reaching promotion rank

```mermaid
classDiagram
class Pos {
+uint8_t sq[MAX_SQ]
+uint8_t n
+uint8_t side
+uint8_t must_from
+uint8_t variant
+uint8_t no_progress
}
class Move {
+uint8_t from
+uint8_t to
+uint8_t n_caps
+uint8_t caps[MAX_CAPS]
+uint8_t n_path
+uint8_t path[MAX_PATH]
+uint8_t promote
}
class Engine {
+gen_moves(Pos, Move*, int) int
+apply_move(Pos&, const Move&)
+eval_material(Pos) int
+eval_full(Pos) int
+is_terminal(Pos, int*) bool
}
Engine --> Pos : "reads/writes"
Engine --> Move : "generates/applies"
```

**Diagram sources**
- [draughts_game.h:123-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L123-L154)
- [draughts_game.cpp:314-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L385)

**Section sources**
- [draughts_game.h:108-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L108-L154)
- [draughts_game.cpp:69-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L69-L88)
- [draughts_game.cpp:314-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L385)

### Rule Enforcement
- Forced captures:
  - All captures are enumerated first; if any exist, only captures are allowed
  - International variant filters to maximum capture length; English variant accepts any legal capture
- Multi-jump sequences:
  - During recursion, captured pieces remain on board to block but are tracked in a capture list
  - After the full sequence, captured pieces are removed in apply_move
  - must_from constrains subsequent moves to the originating piece during a chain
- King movement:
  - International: flying kings can move any distance along diagonals
  - English: kings move one square diagonally
- Promotion:
  - Man promoted to king upon reaching the last rank; promotion flag recorded in Move
- Draw detection:
  - no_progress increments on non-capturing, non-promoting moves
  - Terminal condition triggers draw when no_progress reaches threshold

```mermaid
flowchart TD
Start(["Generate Moves"]) --> Caps["Enumerate all captures"]
Caps --> AnyCaps{"Any captures?"}
AnyCaps --> |Yes| IntlCheck{"Variant == International?"}
IntlCheck --> |Yes| MaxCap["Filter to max capture count"]
IntlCheck --> |No| KeepAll["Keep all legal captures"]
AnyCaps --> |No| Silents["Generate silent moves"]
MaxCap --> Return["Return moves"]
KeepAll --> Return
Silents --> Return
```

**Diagram sources**
- [draughts_game.cpp:314-367](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L367)
- [draughts_game.cpp:165-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L165-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)
- [draughts_game.cpp:437-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L437-L447)

**Section sources**
- [draughts_game.cpp:314-367](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L367)
- [draughts_game.cpp:165-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L165-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)
- [draughts_game.cpp:437-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L437-L447)

### AI Opponent State and Search
- Difficulty levels:
  - Beginner: weighted random selection favoring captures and promotions
  - Amateur/Solid/Expert: iterative deepening negamax with alpha-beta pruning
  - Expert adds quiescence search limited to captures
- Node budget per step:
  - Scales with level to keep each step under ~25 ms
- Evaluation:
  - Material scoring with piece values
  - Mobility bonus proportional to number of legal moves
  - Pawn advancement bias toward promotion
- Decision tree:
  - Root moves scored via negamax; best move updated iteratively across depths

```mermaid
sequenceDiagram
participant Game as "Game Loop"
participant AI as "Ai : : begin/step"
participant Negamax as "negamax()"
participant Eval as "eval_full/quiescence"
Game->>AI : begin(Pos, Level)
loop Timer ticks
Game->>AI : step()
AI->>Negamax : evaluate root moves with depth limit
Negamax->>Eval : eval_full(p) or quiescence(p)
Eval-->>Negamax : score
Negamax-->>AI : best score per move
alt Depth target reached
AI-->>Game : ready() = true, best()
else Continue deeper
AI-->>Game : thinking...
end
end
```

**Diagram sources**
- [draughts_ai.cpp:47-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L47-L68)
- [draughts_ai.cpp:70-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L70-L97)
- [draughts_ai.cpp:99-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L99-L146)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)

**Section sources**
- [draughts_ai.h:17-29](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L17-L29)
- [draughts_ai.cpp:47-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L47-L68)
- [draughts_ai.cpp:70-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L70-L97)
- [draughts_ai.cpp:99-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L99-L146)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)

### Move Validation Logic
- Selection:
  - Only own pieces that have legal moves may be selected
  - Highlights show valid destinations including intermediate path squares for multi-jumps
- Destination:
  - Direct destination match or ambiguous intermediate landing resolved by unique final destination
- Legal move filtering:
  - If captures exist, only those are allowed; international variant enforces maximum capture length

```mermaid
flowchart TD
Sel["Select piece"] --> CheckLegal{"Has legal moves?"}
CheckLegal --> |No| Deselect["Deselect"]
CheckLegal --> |Yes| Highlight["Highlight destinations/path"]
Highlight --> TapDest{"Tap destination?"}
TapDest --> |Direct| Apply["Apply move"]
TapDest --> |Intermediate| Resolve{"Unique final dest?"}
Resolve --> |Yes| Apply
Resolve --> |No| Ambig["Ambiguous; reselect"]
Apply --> Refresh["Refresh legal moves"]
```

**Diagram sources**
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)
- [draughts_game.cpp:845-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L845-L874)

**Section sources**
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)
- [draughts_game.cpp:845-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L845-L874)

### Board State Serialization and Persistence
- NVS save/load:
  - Magic value ensures compatibility
  - Persists options, stats, and current game state (variant, mode, human color, level, board snapshot)
- Resume:
  - Loads saved position if present; restores configuration context
- Result recording:
  - Tracks wins/draws/losses against AI by variant and level

```mermaid
sequenceDiagram
participant UI as "Menu"
participant Save as "persist_save/load"
participant Game as "Game State"
UI->>Save : persist_save()
Save->>Game : copy options/stats/board
Note over Save,Game : NVS write
UI->>Save : persist_load()
Save->>Game : restore options/stats
Note over Save,Game : NVS read
UI->>Game : resume_game()
Game->>Save : load_position()
Save-->>Game : has_game, board, config
```

**Diagram sources**
- [draughts_game.cpp:545-611](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L545-L611)
- [draughts_game.cpp:576-594](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L576-L594)
- [draughts_game.cpp:1038-1062](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1038-L1062)

**Section sources**
- [draughts_game.cpp:545-611](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L545-L611)
- [draughts_game.cpp:576-594](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L576-L594)
- [draughts_game.cpp:1038-1062](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1038-L1062)

### Endgame Scenarios and Draw Detection
- Win conditions:
  - One side has zero pieces
  - No legal moves available for the side to move
- Draw condition:
  - no_progress reaches threshold without captures or promotions
- Game over handling:
  - Records result, shows game over menu, persists state

**Section sources**
- [draughts_game.cpp:437-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L437-L447)
- [draughts_game.cpp:1075-1081](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1075-L1081)

### Tournament Mode Support
- Modes:
  - Player vs AI, Player vs Player, AI vs AI
- Behavior:
  - In PvP, human input always accepted
  - In TvT, AI plays both sides automatically via timer-driven steps
- Statistics:
  - Stats are tracked only in Player vs AI mode

**Section sources**
- [draughts_game.cpp:944-949](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L944-L949)
- [draughts_game.cpp:1083-1092](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1083-L1092)
- [draughts_game.cpp:613-629](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L613-L629)

## Dependency Analysis
- Engine depends on:
  - Board indexing helpers, piece/side predicates
  - Move generation routines for men, kings (international/English), and captures
- AI depends on:
  - Engine move generation and application
  - Evaluation functions for material and mobility
- UI depends on:
  - Engine for move legality and state queries
  - AI for time-sliced search and best move retrieval

```mermaid
graph LR
Engine["Engine (draughts_game.cpp)"] --> AI["AI (draughts_ai.cpp)"]
UI["UI (draughts_game.cpp)"] --> Engine
UI --> AI
```

**Diagram sources**
- [draughts_game.cpp:11-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L11-L18)
- [draughts_ai.cpp:9-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L9-L11)

**Section sources**
- [draughts_game.cpp:11-18](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L11-L18)
- [draughts_ai.cpp:9-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L9-L11)

## Performance Considerations
- Time-sliced AI:
  - Each step consumes a bounded node budget to stay within UI responsiveness constraints
  - Iterative deepening improves move quality over time
- Move ordering:
  - Captures prioritized to improve alpha-beta pruning efficiency
- Quiescence search:
  - Limited to captures at expert level to avoid horizon effects
- UI optimization:
  - Preallocated widgets and minimal allocations in hot paths
  - Fade animations decoupled from core logic

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No legal moves:
  - Indicates loss for side to move; check terminal detection and piece counts
- Stuck in multi-jump:
  - Ensure must_from is correctly reset after applying move
- Draw not triggering:
  - Verify no_progress increments only on non-capturing/non-promoting moves and threshold is reached
- AI not selecting moves:
  - Confirm AI state is THINKING and step budget allows completion; check truncation flag

**Section sources**
- [draughts_game.cpp:432-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L432-L447)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)
- [draughts_ai.cpp:204-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L204-L246)

## Conclusion
The draughts implementation provides a robust engine supporting two rule sets, enforced mandatory captures, multi-jump sequences, and clear endgame/draw conditions. The AI offers scalable difficulty through iterative deepening negamax with alpha-beta pruning and optional quiescence search. Persistence enables resuming games and tracking statistics, while modes support player versus AI, player versus player, and AI versus AI scenarios.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Board State Serialization
- Save includes magic, variant, mode, human color, AI level, stats, and current board snapshot
- Load restores configuration and board if a valid saved game exists

**Section sources**
- [draughts_game.cpp:545-611](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L545-L611)

### Example: Move Validation Logic
- Selection restricted to pieces with legal moves
- Highlights display valid destinations and intermediate path squares
- Ambiguity resolution ensures unique final destination for multi-jump selections

**Section sources**
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)
- [draughts_game.cpp:845-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L845-L874)

### Example: AI Decision Trees
- Root moves evaluated via negamax with depth limits
- Best move updated iteratively; expert level uses quiescence search for tactical stability

**Section sources**
- [draughts_ai.cpp:99-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L99-L146)
- [draughts_ai.cpp:70-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L70-L97)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)