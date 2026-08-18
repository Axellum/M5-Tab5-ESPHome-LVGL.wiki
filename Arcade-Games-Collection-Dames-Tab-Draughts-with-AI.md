# Dames Tab - Draughts with AI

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

## Introduction
Dames Tab is a polished, embedded draughts (checkers) game for the Tab5 device. It implements international 10x10 draughts by default and supports English 8x8 checkers as an alternative variant. The game features:
- Full rule set including forced captures, multi-jump sequences, king promotion, and flying kings (international variant).
- An embedded AI engine with four difficulty levels, iterative deepening, alpha-beta pruning, and quiescence search at expert level.
- A responsive LVGL-based UI with clear piece visualization, move highlighting, undo/hint controls, and persistent settings and statistics.
- Time-sliced AI execution to keep the UI smooth on constrained hardware.

## Project Structure
The implementation is split across a header defining shared structures and constants, a large C++ file implementing rules, UI, persistence, and orchestration, an AI module with search logic, and a minimal YAML page layout that reserves containers for runtime construction.

```mermaid
graph TB
subgraph "UI Layer"
YML["draughts_game.yaml<br/>Page containers"]
CPP_UI["draughts_game.cpp<br/>LVGL UI, input, menus"]
end
subgraph "Game Engine"
H["draughts_game.h<br/>Engine types, Pos, Move"]
CPP_RULES["draughts_game.cpp<br/>Rules, board state, moves"]
end
subgraph "AI"
AI_H["draughts_ai.h<br/>Level, State, API"]
AI_CPP["draughts_ai.cpp<br/>Search, evaluation, time-slicing"]
end
YML --> CPP_UI
CPP_UI --> H
CPP_UI --> AI_H
CPP_RULES --> H
CPP_UI --> CPP_RULES
AI_CPP --> H
AI_CPP --> AI_H
```

**Diagram sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:45-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L45-L449)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:13-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L13-L255)

**Section sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:45-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L45-L449)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:13-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L13-L255)

## Core Components
- Game Engine (rules and state):
  - Board representation using a fixed-size array with dynamic board size (8 or 10).
  - Piece encoding: man and king for both sides; helpers to determine side, type, and square color.
  - Move structure capturing from/to, capture list, path for multi-jumps, and promotion flag.
  - Move generation covering silent moves and mandatory captures per variant.
  - Terminal detection and draw-by-no-progress rule.
- AI Engine:
  - Four levels: Beginner (weighted random), Amateur/Solid/Expert (iterative deepening negamax with alpha-beta).
  - Expert uses quiescence search limited to captures to avoid horizon effects.
  - Time-sliced step function to stay within a tight budget per tick.
- UI and Interaction:
  - LVGL full-screen page with HUD, field, and overlay panel.
  - Preallocated widgets for squares, pieces, highlights, and rings.
  - Input handling via coordinate mapping to board cells; selection and legal move highlighting.
  - Undo and Hint buttons; IMU shake triggers hint when enabled.
  - Persistent settings and stats via NVS preferences.

**Section sources**
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:45-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L45-L449)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:13-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L13-L255)
- [draughts_game.cpp:451-1558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L451-L1558)

## Architecture Overview
The system separates concerns into three layers:
- UI layer builds and updates LVGL objects based on game state.
- Engine layer enforces rules, generates legal moves, applies moves, and evaluates terminal states.
- AI layer computes best moves using search algorithms and integrates with the UI through a non-blocking timer.

```mermaid
sequenceDiagram
participant User as "Player"
participant UI as "draughts_game.cpp"
participant Eng as "Engine (rules)"
participant AI as "Ai (search)"
User->>UI : Tap square
UI->>Eng : gen_moves(Pos)
UI->>UI : Highlight legal moves
User->>UI : Tap destination
UI->>Eng : apply_move(Pos, Move)
UI->>UI : Update board, history, HUD
UI->>UI : after_human_or_ai_move()
alt Human vs AI turn
UI->>AI : begin(Pos, Level)
loop Timer ticks
UI->>AI : step()
AI-->>UI : ready?
end
UI->>Eng : apply_move(Ai : : best())
UI->>UI : Update board, history, HUD
end
```

**Diagram sources**
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)
- [draughts_game.cpp:1083-1122](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1083-L1122)
- [draughts_game.cpp:1464-1503](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1464-L1503)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)

## Detailed Component Analysis

### Rules and Board State Management
- Board initialization sets up pieces according to variant:
  - International 10x10: more rows for black and white setup.
  - English 8x8: standard checkers setup.
- Move generation prioritizes captures:
  - Mandatory capture enforcement differs by variant:
    - International: maximum capture length required.
    - English: any legal capture suffices.
- Multi-jump sequences are represented via a path array and captured squares list; captures are removed only after the entire sequence completes.
- King movement:
  - International: flying kings can move any distance along diagonals.
  - English: short-range king jumps (one square).
- Promotion occurs when a man reaches the opponent’s back rank at the end of a move or capture sequence.
- Draw rule: no progress (no captures or promotions) for a threshold number of plies results in a draw.

```mermaid
flowchart TD
Start(["Generate Moves"]) --> CheckCaps["Enumerate all captures"]
CheckCaps --> CapsFound{"Any captures?"}
CapsFound --> |Yes| EnforceMax{"Variant enforces max capture?"}
EnforceMax --> |Intl| FilterMax["Keep only longest capture sequences"]
EnforceMax --> |English| KeepAll["Keep all legal captures"]
FilterMax --> ReturnMoves["Return capture moves"]
KeepAll --> ReturnMoves
CapsFound --> |No| SilentMoves["Generate silent moves"]
SilentMoves --> Kings{"King moves?"}
Kings --> |Intl| FlyingKings["Flying king moves"]
Kings --> |English| ShortKings["Short king moves"]
FlyingKings --> ReturnMoves
ShortKings --> ReturnMoves
```

**Diagram sources**
- [draughts_game.cpp:314-367](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L367)
- [draughts_game.cpp:104-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L104-L143)
- [draughts_game.cpp:165-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L165-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)

**Section sources**
- [draughts_game.cpp:69-88](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L69-L88)
- [draughts_game.cpp:90-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L90-L143)
- [draughts_game.cpp:145-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L145-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)
- [draughts_game.cpp:314-367](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L367)
- [draughts_game.cpp:369-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L447)

### AI Engine: Strategic Evaluation and Adaptive Difficulty
- Levels:
  - Beginner: weighted random choice favoring captures and promotions.
  - Amateur/Solid/Expert: negamax with alpha-beta pruning and iterative deepening.
  - Expert adds quiescence search limited to captures to stabilize evaluations near tactical sequences.
- Node budget and depth targets scale with difficulty to balance strength and responsiveness.
- Evaluation combines material count, mobility, and pawn advancement to guide decisions.

```mermaid
classDiagram
class Ai {
+begin(root, level) void
+step() void
+state() State
+ready() bool
+best() Move
+abort() void
}
class Engine {
+gen_moves(Pos, Move*, int) int
+apply_move(Pos, Move) void
+eval_full(Pos) int
+is_terminal(Pos, int*) bool
}
Ai --> Engine : "uses"
```

**Diagram sources**
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)

**Section sources**
- [draughts_ai.cpp:47-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L47-L63)
- [draughts_ai.cpp:65-97](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L65-L97)
- [draughts_ai.cpp:99-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L99-L146)
- [draughts_ai.cpp:148-169](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L148-L169)
- [draughts_ai.cpp:171-246](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L171-L246)

### Interactive Gameplay Features and UI
- Layout and rendering:
  - Preallocated widgets for squares, pieces, highlights, and king rings.
  - Dynamic board sizing and centering based on screen dimensions.
- Input handling:
  - Coordinate mapping to board cells; selection and highlight of legal moves.
  - Support for multi-jump path selection via intermediate taps.
- Controls:
  - Undo reverts last move(s), including AI response in PvT mode.
  - Hint highlights a recommended move (captures preferred).
  - Side panel buttons for abandon, new game, and menu navigation.
- Persistence:
  - Settings and current position saved to NVS; resume supported.
  - Statistics tracked per variant and level for human vs AI matches.

```mermaid
sequenceDiagram
participant UI as "draughts_game.cpp"
participant Panel as "Side Panel"
participant Pref as "NVS Preferences"
UI->>Panel : Build buttons (Undo, Hint, Abandon, New, Menu)
Panel-->>UI : Click events
UI->>UI : do_undo() / do_hint() / go_setup() / go_hub()
UI->>Pref : persist_save() / persist_load()
UI->>UI : save_position() / load_position()
```

**Diagram sources**
- [draughts_game.cpp:1355-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1355-L1458)
- [draughts_game.cpp:1124-1168](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1124-L1168)
- [draughts_game.cpp:545-611](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L545-L611)

**Section sources**
- [draughts_game.cpp:731-799](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L731-L799)
- [draughts_game.cpp:801-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L801-L874)
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)
- [draughts_game.cpp:1240-1349](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1240-L1349)
- [draughts_game.cpp:1355-1458](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1355-L1458)
- [draughts_game.cpp:545-611](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L545-L611)

### Capture Logic and Multi-Jump Sequences
- Captures are enumerated first; during a sequence, captured pieces remain on the board to block further movement but are marked to prevent re-capturing the same piece.
- After the final landing of a sequence, captured pieces are removed from the board.
- International variant allows long-range king captures; English variant restricts kings to single-step jumps.

```mermaid
flowchart TD
Enter(["Start Capture Search"]) --> DirLoop["For each diagonal direction"]
DirLoop --> FindEnemy{"Find enemy piece"}
FindEnemy --> |Not found| NextDir["Next direction"]
FindEnemy --> |Found| LandCheck["Check empty landing squares beyond"]
LandCheck --> AnyLand{"Any landing?"}
AnyLand --> |No| NextDir
AnyLand --> |Yes| RecordPath["Record landing and captured piece"]
RecordPath --> Recurse["Recurse from landing"]
Recurse --> Extended{"Extension found?"}
Extended --> |Yes| Continue["Continue search"]
Extended --> |No| EmitMove["Emit capture move"]
Continue --> DirLoop
EmitDirLoop --> End(["Done"])
```

**Diagram sources**
- [draughts_game.cpp:165-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L165-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)

**Section sources**
- [draughts_game.cpp:145-208](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L145-L208)
- [draughts_game.cpp:210-291](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L210-L291)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)

### King Promotion Mechanics
- Promotion occurs when a man reaches the opponent’s back rank at the end of a move or capture sequence.
- Promoted pieces become kings and gain movement capabilities per variant rules.

**Section sources**
- [draughts_game.cpp:90-143](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L90-L143)
- [draughts_game.cpp:369-385](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L369-L385)

### Forced Captures and Multi-Jump Enforcement
- If any capture exists, players must choose a capture; international variant enforces the longest capture sequence.
- Multi-jump paths are validated and highlighted; intermediate taps resolve ambiguous paths when possible.

**Section sources**
- [draughts_game.cpp:314-367](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L314-L367)
- [draughts_game.cpp:1174-1238](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1174-L1238)

## Dependency Analysis
The modules have clear separation:
- UI depends on Engine for move generation and application, and on AI for decision-making.
- AI depends on Engine for move generation, application, and evaluation.
- YAML defines minimal containers; all content is built at runtime in C++.

```mermaid
graph LR
YAML["draughts_game.yaml"] --> UI["draughts_game.cpp"]
UI --> ENGINE["draughts_game.h/.cpp"]
UI --> AI["draughts_ai.h/.cpp"]
AI --> ENGINE
```

**Diagram sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:45-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L45-L449)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:13-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L13-L255)

**Section sources**
- [draughts_game.yaml:14-62](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/draughts_game.yaml#L14-L62)
- [draughts_game.h:96-154](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L96-L154)
- [draughts_game.cpp:45-449](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L45-L449)
- [draughts_ai.h:14-43](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.h#L14-L43)
- [draughts_ai.cpp:13-255](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_ai.cpp#L13-L255)

## Performance Considerations
- Time-sliced AI: Each step consumes a bounded node budget to keep UI responsive.
- Efficient move generation: Arrays and inline helpers minimize allocations and overhead.
- Quiescence search at expert level limits tactical horizon issues without excessive cost.
- Preallocated LVGL widgets reduce runtime allocation during gameplay.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No legal moves:
  - Terminal condition detected; game ends with winner determined by remaining pieces or lack of moves.
- Stuck in thinking state:
  - Ensure timer callback invokes AI::step(); verify node budget and depth target appropriate for device performance.
- Incorrect variant behavior:
  - Confirm Pos.variant is set correctly; international vs English rules branch on this flag.
- Hint not showing:
  - Verify IMU hint option enabled and shake threshold met; ensure hint timeout clears highlights properly.

**Section sources**
- [draughts_game.cpp:437-447](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L437-L447)
- [draughts_game.cpp:1464-1503](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1464-L1503)
- [draughts_game.cpp:1509-1520](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.cpp#L1509-L1520)

## Conclusion
Dames Tab delivers a robust draughts experience with comprehensive rule support, a capable AI, and a polished UI tailored for embedded devices. The architecture cleanly separates rules, AI, and presentation, enabling maintainable enhancements and consistent gameplay across variants and difficulty levels.

[No sources needed since this section summarizes without analyzing specific files]