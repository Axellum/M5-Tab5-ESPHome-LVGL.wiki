# Chess Game State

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
This document describes the chess game state schema implemented in the project, focusing on:
- Board position representation using FEN notation
- Move history with algebraic notation (SAN)
- Player rating calculations (local Elo)
- AI difficulty settings and time-sliced search
- NVS storage format for persistent sessions (position, turn, clocks, settings)
- Move validation state, check/checkmate detection flags, castling rights preservation
- Examples of serialization, move history compression, and rating updates
- State corruption recovery, game reset procedures, and compatibility across AI levels

The implementation is split between a UI/state machine layer (chess_game.*) and a pure engine layer (chess_ai.*). The UI builds LVGL widgets from a minimal YAML skeleton and delegates all chess logic to the engine.

## Project Structure
- UI shell: declares four containers (root, HUD, board, panel) in YAML; C++ constructs the rest at runtime.
- Engine: defines Position, Move, Undo, generation/make/unmake, evaluation, search, FEN/SAN, perft.
- Persistence: a compact, trivially copyable struct saved via ESPHome preferences (NVS).

```mermaid
graph TB
YAML["UI Containers (YAML)"] --> UI["Chess UI + State Machine<br/>chess_game.cpp/.h"]
UI --> ENGINE["Chess Engine<br/>chess_ai.cpp/.h"]
UI --> NVS["NVS Preferences<br/>ESPPreferences"]
ENGINE --> FEN["FEN I/O"]
ENGINE --> SAN["SAN/UCI Notation"]
ENGINE --> SEARCH["Negamax Search + Quiescence"]
```

**Diagram sources**
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [chess_ai.h:101-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L101-L113)

**Section sources**
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [chess_ai.h:101-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L101-L113)

## Core Components
- Position: mailbox 0x88 board array, side to move, castling rights, en passant square, halfmove clock, fullmove number, king squares.
- Move: from/to squares, promotion type, flags (capture, en passant, castle, double push, promotion).
- Undo: captures, castling rights before move, ep before move, halfmove before move.
- Save state: magic, local Elo, stats, mode, level, human side, clocks, current FEN, plies played, settings.

Key responsibilities:
- chess_game.*: UI rendering, state machine, persistence, timers, user interaction, move application, end-game checks, hints, AI orchestration.
- chess_ai.*: rules, move generation, make/unmake, evaluation, search, FEN/SAN, perft.

**Section sources**
- [chess_ai.h:28-113](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L28-L113)
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)

## Architecture Overview
The system separates concerns cleanly:
- UI/state machine handles events, menus, HUD, board drawing, and orchestrates AI steps via a timer.
- Engine exposes a pure API for moves, legality, evaluation, and search without UI dependencies.
- Persistence uses a compact struct that fits NVS constraints and supports resume after reboot.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "Chess UI (chess_game.cpp)"
participant Engine as "Engine (chess_ai.cpp)"
participant NVS as "NVS"
User->>UI : Tap piece / destination
UI->>Engine : gen_legal() / in_check()
UI->>UI : play_move() -> make(), update history
UI->>UI : check_game_end()
alt AI turn
UI->>Engine : search_start()
loop lv_timer
UI->>Engine : search_step()
Engine-->>UI : best move when done
end
UI->>Engine : search_best()
UI->>Engine : make()
end
UI->>NVS : persist_save() on close/end
```

**Diagram sources**
- [chess_game.cpp:1187-1244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1187-L1244)
- [chess_game.cpp:1404-1435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1404-L1435)
- [chess_ai.h:141-197](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L141-L197)

## Detailed Component Analysis

### Board Representation and FEN
- Board uses a 128-entry mailbox layout where valid squares are a1..h8 mapped into indices with out-of-board checks via bitwise mask.
- FEN parsing sets board, side, castling rights, en passant, halfmove/fullmove counters.
- FEN serialization writes ranks from 8 to 1, compresses empty runs, and appends side, castling, en passant, halfmove, fullmove.

```mermaid
flowchart TD
Start(["set_fen(fen)"]) --> ParseBoard["Parse rank by rank<br/>place pieces, track kings"]
ParseBoard --> Side["Parse side to move"]
Side --> Castle["Parse castling rights"]
Castle --> EP["Parse en passant square"]
EP --> Clocks["Parse halfmove & fullmove"]
Clocks --> End(["Position ready"])
```

**Diagram sources**
- [chess_ai.cpp:248-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L248-L303)
- [chess_ai.cpp:306-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L306-L336)

**Section sources**
- [chess_ai.cpp:248-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L248-L336)

### Move History and Algebraic Notation (SAN)
- Each applied move records:
  - SAN string (French-style: R/T/F/C letters, disambiguation, x, =Q/R/B/N, +/#, O-O/O-O-O)
  - Move number and side to move at the ply
  - Zobrist hash of the resulting position for repetition detection
- Move list display groups white/black pairs and scrolls to keep recent moves visible.

```mermaid
flowchart TD
Apply["play_move(m)"] --> SAN["move_to_san(before, m, out)"]
SAN --> Record["Record num, side, hash"]
Record --> Make["make(p, m, u)"]
Make --> Update["Update last-from/to, clear selection"]
Update --> Draw["draw_all(), refresh_movelist(), update_hud()"]
Draw --> CheckEnd["check_game_end()"]
```

**Diagram sources**
- [chess_game.cpp:1187-1244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1187-L1244)
- [chess_ai.h:203-209](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L203-L209)

**Section sources**
- [chess_game.cpp:839-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L839-L874)
- [chess_game.cpp:1187-1244](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1187-L1244)
- [chess_ai.h:203-209](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L203-L209)

### Player Rating Calculations (Local Elo)
- After each game vs Tab, Elo is updated using expected score based on difference between player’s Elo and opponent’s level Elo.
- Bounds clamp Elo to a safe range; draws yield 0.5, wins 1.0, losses 0.0.

```mermaid
flowchart TD
EndGame["end_game(res, reason)"] --> Stats{"Mode vs Tab?"}
Stats --> |Yes| Update["update_elo(score)"]
Stats --> |No| Skip["Skip Elo update"]
Update --> Persist["persist_save()"]
```

**Diagram sources**
- [chess_game.cpp:1130-1137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1130-L1137)
- [chess_game.cpp:1139-1171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1139-L1171)

**Section sources**
- [chess_game.cpp:1130-1137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1130-L1137)
- [chess_game.cpp:1139-1171](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1139-L1171)

### AI Difficulty Settings
- Five levels define max depth, quiescence depth, target CPU budget, random move window, and reference Elo.
- Search is time-sliced: search_start initializes parameters; search_step advances one slice (~18 ms) until complete or deadline reached.
- Best move is available once depth 1 completes; progress UI shows depth, nodes, and CPU usage.

```mermaid
classDiagram
class AiLevel {
+string name
+string desc
+uint8_t max_depth
+uint8_t qdepth
+uint16_t budget_ms
+uint16_t window
+uint16_t elo
}
class Engine {
+search_start(p, level, seed)
+search_step() bool
+search_active() bool
+search_best() Move
+search_depth_done() int
+search_score() int
+search_nodes() uint32_t
+search_cpu_ms() uint32_t
+search_budget_ms() uint16_t
+search_quick(p, depth, max_ms, score_out) Move
}
Engine --> AiLevel : "uses"
```

**Diagram sources**
- [chess_ai.h:119-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L119-L135)
- [chess_ai.h:221-252](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L221-L252)
- [chess_ai.cpp:156-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L156-L163)

**Section sources**
- [chess_ai.h:119-135](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L119-L135)
- [chess_ai.h:221-252](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.h#L221-L252)
- [chess_ai.cpp:156-163](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L156-L163)
- [chess_game.cpp:1404-1435](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1404-L1435)

### NVS Storage Format and Persistent Sessions
- ChessSave is trivially copyable and includes:
  - Magic number for versioning
  - Local Elo and statistics (games, longest plies, total time, wins/losses/draws per level)
  - Settings: level, mode, human side, clock option, gestures, rule50, show_eval, demo speed
  - Resume fields: validity flag, level/mode/human, remaining clocks, plies played, current FEN
- On load, defaults are restored if magic mismatch or invalid values; on close/end, current FEN and clocks are persisted.

```mermaid
flowchart TD
Load["persist_load()"] --> Valid{"Magic OK?"}
Valid --> |No| Defaults["save_defaults()"]
Valid --> |Yes| Use["Use loaded save"]
Use --> Clamp["Clamp enums/ranges"]
Close["close()/end_game()"] --> Store["store_running_game()"]
Store --> Save["persist_save()"]
```

**Diagram sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)
- [chess_game.cpp:235-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L235-L267)
- [chess_game.cpp:1364-1378](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1364-L1378)

**Section sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)
- [chess_game.cpp:235-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L235-L267)
- [chess_game.cpp:1364-1378](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1364-L1378)

### Move Validation, Check/Checkmate Detection, Castling Rights
- Legal move generation filters pseudo-legal moves by ensuring the moving side’s king is not left in check.
- Check detection uses attacked() on the king’s square.
- Castling rights are preserved/updated via masks on move/unmove; en passant is set only when capturable.
- End conditions include checkmate, stalemate, insufficient material, 50-move rule (configurable), and triple repetition via Zobrist hashes.

```mermaid
flowchart TD
Gen["gen_impl()"] --> Pseudo["Generate pseudo-legal moves"]
Pseudo --> Legal["gen_legal(): filter by make()+unmake()"]
Legal --> Check["in_check() via attacked()"]
Check --> End["check_game_end(): mate/stalemate/insufficient/50-rule/repetition"]
```

**Diagram sources**
- [chess_ai.cpp:422-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L422-L543)
- [chess_ai.cpp:342-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L342-L396)
- [chess_game.cpp:1113-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1113-L1185)

**Section sources**
- [chess_ai.cpp:422-543](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L422-L543)
- [chess_ai.cpp:342-396](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L342-L396)
- [chess_game.cpp:1113-1185](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1113-L1185)

### Examples

#### Complete Game State Serialization
- At close or end, the current position is serialized to FEN and stored alongside clocks and settings for resume.
- Example flow: store running game → get FEN → persist.

**Section sources**
- [chess_game.cpp:1364-1378](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1364-L1378)
- [chess_ai.cpp:306-336](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L306-L336)

#### Move History Compression
- The UI displays up to a fixed number of rows, keeping the most recent moves and grouping them by move numbers.
- Internally, history arrays store SAN strings, move numbers, sides, and hashes per ply.

**Section sources**
- [chess_game.cpp:839-874](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L839-L874)
- [chess_game.cpp:108-115](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L108-L115)

#### Rating Calculation Algorithm
- Expected score computed from Elo difference; K-factor applied to adjust Elo after each result.
- Clamped to min/max bounds.

**Section sources**
- [chess_game.cpp:1130-1137](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1130-L1137)

## Dependency Analysis
- UI depends on engine APIs for legality, evaluation, search, and notation.
- Engine has no UI dependencies; it operates on integers and buffers.
- Persistence bridges UI state and engine state via FEN and settings.

```mermaid
graph LR
UI["chess_game.cpp/.h"] --> ENG["chess_ai.cpp/.h"]
UI --> NVS["ESPPreferences"]
ENG --> FEN["FEN I/O"]
ENG --> SAN["SAN/UCI"]
ENG --> PERFT["perft/perft_selftest"]
```

**Diagram sources**
- [chess_game.cpp:28-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L28-L34)
- [chess_ai.cpp:14-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L14-L17)

**Section sources**
- [chess_game.cpp:28-34](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L28-L34)
- [chess_ai.cpp:14-17](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_ai.cpp#L14-L17)

## Performance Considerations
- Hot paths avoid allocations and heavy operations; LVGL objects are preallocated and reused.
- Search is time-sliced to keep UI responsive; budgets vary by difficulty level.
- Zobrist hashing for repetition is computed fully but used sparingly (not in hot search path).
- Evaluation uses piece-square tables and lightweight heuristics.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- State corruption recovery: If NVS magic does not match, defaults are restored and game resets to initial state.
- Resume failures: If FEN cannot be parsed, resume flag is cleared and game starts fresh.
- Game reset procedures: New game initializes start position, clears history, resets clocks and UI caches.
- Compatibility with AI levels: Level clamping ensures valid index; search parameters adapt accordingly.

**Section sources**
- [chess_game.cpp:249-260](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L249-L260)
- [chess_game.cpp:1318-1362](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1318-L1362)
- [chess_game.cpp:1278-1316](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L1278-L1316)

## Conclusion
The chess implementation cleanly separates UI and engine logic while providing robust persistence and AI capabilities. FEN-based serialization enables reliable resume, move history is efficiently displayed, and Elo tracking offers long-term engagement. Time-sliced search ensures responsiveness across difficulty levels, and comprehensive end-game detection adheres to FIDE rules.

## Appendices

### NVS Schema Summary
- Fields include magic, Elo, stats, settings, and resume data (FEN, clocks, plies).
- Layout must remain trivially copyable; any change requires magic bump to invalidate old saves.

**Section sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)

### UI Shell
- YAML declares only root, HUD, board, and panel containers; all gameplay elements are created in C++.

**Section sources**
- [chess_game.yaml:19-74](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/chess_game.yaml#L19-L74)