# Roi Noir - FIDE Chess with Advanced AI

<cite>
**Referenced Files in This Document**
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [chess_ai.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h)
- [chess_ai.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp)
- [chess_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml)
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
Roi Noir is a complete, embedded FIDE chess game for the Tab5 device. It implements full chess rules (including castling, en passant, pawn promotion, and check/checkmate detection), provides a sophisticated AI engine with five difficulty levels, and offers a rich LVGL-based UI with move highlighting, captured pieces display, chess notation, clocks, statistics, and an Elo rating system. The implementation is fully local: no network or external dependencies, with settings and progress persisted to NVS.

## Project Structure
The project separates concerns into three primary layers:
- UI layer (LVGL): builds the board, HUD, panels, menus, and animations; handles user input and rendering.
- Game state layer: manages moves, history, clocks, modes, and end conditions.
- Engine layer (pure C++ model): represents positions, generates legal moves, evaluates positions, and searches using time-sliced negamax with alpha-beta pruning.

```mermaid
graph TB
UI["UI Layer<br/>chess_game.cpp"] --> Engine["Engine Model<br/>chess_ai.cpp"]
UI --> YAML["Page Layout<br/>chess_game.yaml"]
Engine --> Rules["Rules & Search<br/>gen_moves/make/unmake/eval/search"]
UI --> Persist["NVS Persistence<br/>ChessSave"]
```

**Diagram sources**
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [chess_ai.cpp:420-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L420-L543)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)

**Section sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [chess_ai.h:101-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L101-L113)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)

## Core Components
- Position representation and rules: mailbox 0x88 board encoding, move flags, make/unmake, legality filtering, FEN/SAN support.
- Move generation: pseudo-legal generator unified for all piece types, captures-only mode for quiescence, castling checks, en passant handling, promotion branching.
- Evaluation: material + piece-square tables + pawn structure bonuses + king safety + tempo.
- Search: iterative deepening with time slicing, MVV/LVA move ordering, killer heuristic, quiescence search, mate scoring, hard/soft deadlines.
- UI: preallocated LVGL objects, two-layer piece rendering (filled + outline), move dots, coordinates, animated moves, HUD with clocks and evaluation, side panel with move list and controls.
- Persistence: NVS save/load of settings, stats, and current game state (FEN + clocks).
- Modes and features: Player vs AI, hotseat (player vs player), demo (AI vs AI), optional Fischer increments, gesture hints, 50-move rule toggle, evaluation display.

**Section sources**
- [chess_ai.h:22-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L22-L113)
- [chess_ai.cpp:420-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L420-L543)
- [chess_ai.cpp:673-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L673-L764)
- [chess_ai.cpp:937-1013](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L937-L1013)
- [chess_game.cpp:643-760](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L643-L760)
- [chess_game.cpp:1107-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1107-L1185)
- [chess_game.cpp:1635-1705](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1635-L1705)

## Architecture Overview
The system uses a clean separation between UI and engine. The UI constructs LVGL widgets once and reuses them, while the engine operates on integer-only structures without LVGL dependencies. Time-sliced search ensures responsiveness by yielding to LVGL every ~18 ms.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "chess_game.cpp"
participant Engine as "chess_ai.cpp"
participant LVGL as "LVGL Timer"
User->>UI : Tap square
UI->>UI : select_square() / try_move()
UI->>Engine : make()/unmake(), gen_legal()
UI->>UI : play_move() -> animate
alt AI turn
UI->>LVGL : ai_step() per tick
LVGL->>Engine : search_step()
Engine-->>UI : best move when done
UI->>UI : play_move(best)
end
```

**Diagram sources**
- [chess_game.cpp:1458-1502](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1458-L1502)
- [chess_game.cpp:1187-1244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1187-L1244)
- [chess_game.cpp:1404-1435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1404-L1435)
- [chess_ai.cpp:1059-1192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L1059-L1192)

## Detailed Component Analysis

### FIDE Rules Implementation
- Castling: generated only when rights exist, squares empty, and king does not pass through or land on attacked squares.
- En passant: generated when opponent double-pushes and adjacent enemy pawns can capture; handled in make/unmake with special victim square.
- Pawn promotion: four distinct moves generated upon reaching the last rank; UI prompts selection.
- Check/checkmate/stalemate: legality filter rejects moves leaving own king in check; end-game detection counts legal moves and checks for insufficient material, 50-move rule, triple repetition.

```mermaid
flowchart TD
Start(["Move Attempt"]) --> Gen["Generate Pseudo-Legal Moves"]
Gen --> Filter{"Legal?"}
Filter --> |No| Reject["Reject Move"]
Filter --> |Yes| Apply["Apply Move (make)"]
Apply --> Check{"King in Check?"}
Check --> |Yes| Unmake["Unmake and Reject"]
Check --> |No| EndCheck["Check Game End Conditions"]
EndCheck --> Result{"Game Over?"}
Result --> |Yes| End(["End Game"])
Result --> |No| Next(["Next Turn"])
```

**Diagram sources**
- [chess_ai.cpp:420-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L420-L543)
- [chess_ai.cpp:549-642](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L549-L642)
- [chess_game.cpp:1173-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1173-L1185)

**Section sources**
- [chess_ai.cpp:500-528](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L500-L528)
- [chess_ai.cpp:559-604](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L559-L604)
- [chess_ai.cpp:648-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L648-L764)
- [chess_game.cpp:1173-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1173-L1185)

### AI Engine: Evaluation and Search
- Evaluation combines material values, piece-square tables, pawn structure (doubled, isolated, passed), rook open/semi-open columns, bishop pair bonus, king safety shield, and tempo.
- Search uses iterative deepening with time slicing, MVV/LVA move ordering, killer heuristics, and quiescence search to avoid horizon effects. Hard/soft deadlines ensure responsiveness.
- Difficulty levels control max depth, quiescence depth, budget, randomization window, and approximate Elo.

```mermaid
classDiagram
class Position {
+uint8_t board[128]
+uint8_t side
+uint8_t castling
+uint8_t ep
+uint8_t halfmove
+uint16_t fullmove
+uint8_t king_sq[2]
}
class Move {
+uint8_t from
+uint8_t to
+uint8_t promo
+uint8_t flags
}
class AiLevel {
+string name
+string desc
+uint8_t max_depth
+uint8_t qdepth
+uint16_t budget_ms
+uint16_t window
+uint16_t elo
}
Position --> Move : "generated/applied"
AiLevel --> Position : "search parameters"
```

**Diagram sources**
- [chess_ai.h:101-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L101-L135)
- [chess_ai.h:77-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L77-L82)

**Section sources**
- [chess_ai.cpp:673-764](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L673-L764)
- [chess_ai.cpp:901-1013](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L901-L1013)
- [chess_ai.cpp:1059-1192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L1059-L1192)
- [chess_ai.cpp:156-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L156-L163)

### UI Features and Interaction
- Board rendering: two-layer Unicode chess pieces (filled body + outline for white pieces) for crisp visuals; coordinate labels; move dots for legal destinations; highlight last move, selected piece, check, hint.
- HUD: turn indicator, level, clocks (with Fischer increment support), evaluation, status messages.
- Side panel: move list in standard algebraic notation, buttons for undo, hint, pause/menu.
- Menus: hub, setup (mode, color, level, clock), settings (gestures, 50-move rule, eval display, demo speed), stats, confirmation dialogs.
- Animations: smooth piece movement with lerp and smoothstep.

```mermaid
sequenceDiagram
participant UI as "chess_game.cpp"
participant LVGL as "LVGL"
participant Engine as "chess_ai.cpp"
UI->>LVGL : build_ui() (once)
loop Tick
LVGL->>UI : tick_cb()
UI->>UI : update_clocks()
UI->>UI : draw_all() if needed
alt AI thinking
UI->>Engine : search_step()
Engine-->>UI : progress/status
end
UI->>UI : update_hud()
end
```

**Diagram sources**
- [chess_game.cpp:375-558](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L375-L558)
- [chess_game.cpp:779-837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L779-L837)
- [chess_game.cpp:1650-1705](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1650-L1705)

**Section sources**
- [chess_game.cpp:643-760](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L643-L760)
- [chess_game.cpp:779-837](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L779-L837)
- [chess_game.cpp:876-1101](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L876-L1101)
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)

### Tournament Features: Clocks, Statistics, Elo
- Clock modes: unlimited, blitz 5 min, rapid 10 min, 15+10 with Fischer increment.
- Statistics: wins/draws/losses per level, longest game, total play time, local Elo tracking.
- Elo updates after games against AI using expected score formula.

**Section sources**
- [chess_game.cpp:77-86](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L77-L86)
- [chess_game.cpp:974-1013](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L974-L1013)
- [chess_game.cpp:1130-1171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1130-L1171)

## Dependency Analysis
- UI depends on engine APIs for move generation, legality, evaluation, and search.
- Engine is independent of LVGL and Home Assistant, operating purely on integers and arrays.
- Persistence bridges UI state and engine position via FEN serialization.

```mermaid
graph LR
UI["chess_game.cpp"] --> |calls| Engine["chess_ai.cpp"]
UI --> |reads/writes| Persist["NVS ChessSave"]
Engine --> |uses| Tables["PST/MVV/Zobrist"]
```

**Diagram sources**
- [chess_game.cpp:1404-1435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1404-L1435)
- [chess_ai.cpp:186-220](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L186-L220)
- [chess_game.cpp:235-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L235-L267)

**Section sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [chess_ai.h:101-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L101-L113)
- [chess_game.cpp:235-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L235-L267)

## Performance Considerations
- Preallocated LVGL objects minimize allocations during gameplay.
- Time-sliced search yields every ~18 ms to keep UI responsive.
- MVV/LVA ordering and killer heuristics improve pruning efficiency.
- Quiescence search reduces horizon effects in tactical positions.
- Hard/soft deadlines prevent runaway computation; retries allow completing expensive root moves.
- Efficient move generation avoids bitboards on 32-bit ESP32-P4, favoring mailbox checks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Perft self-test validates move generator correctness against known node counts.
- If search appears stuck, verify time slicing and deadlines; check that search_step is called each tick.
- For incorrect end conditions, ensure legality filtering and end-game checks are invoked after each move.
- Use hints sparingly; cooldown prevents spam. Gesture hints require IMU enabled.

**Section sources**
- [chess_ai.cpp:786-807](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L786-L807)
- [chess_game.cpp:1437-1452](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1437-L1452)
- [chess_game.cpp:1173-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1173-L1185)

## Conclusion
Roi Noir delivers a robust, embedded FIDE chess experience with comprehensive rules, a tunable AI engine, and a polished UI optimized for the Tab5 platform. Its modular design separates rendering from logic, enabling maintainability and performance. The inclusion of clocks, statistics, and Elo tracking supports both casual play and tournament-style sessions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Surface Highlights
- Open/close lifecycle: initialize UI, start timer, persist state.
- AI stepping: non-blocking search progression integrated into LVGL timer.
- IMU integration: lightweight shake detection triggers hints.

**Section sources**
- [chess_game.h:122-150](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L122-L150)
- [chess_game.cpp:1711-1775](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1711-L1775)