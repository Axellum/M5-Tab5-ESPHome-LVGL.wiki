# Game State Schemas

<cite>
**Referenced Files in This Document**
- [chess_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h)
- [chess_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp)
- [go_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h)
- [go_engine.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h)
- [marble_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h)
- [arkanoid_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h)
- [pinball_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h)
- [lode_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h)
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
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
This document describes the non-volatile storage (NVS) schemas used to persist game state across sessions for eight arcade games on the Tab5 platform. It covers:
- Chess: board position, move history, player ratings, and difficulty settings
- Go: board configuration, stone placement, capture counts, and AI opponent settings
- Marble: level data, score tracking, and power-up inventory
- Arkanoid: ball physics, paddle position, brick layout, and power-up status
- Pinball: flipper mechanics, ball trajectory, and scoring systems
- Lode Runner: level maps, player position, item collection, and enemy AI states
- Trivia: question sets, score tracking, and difficulty progression
- Draughts: board position, piece movement history, and AI opponent configuration

It also documents NVS storage optimization strategies, data migration procedures for schema updates, and corruption recovery mechanisms implemented across these games.

## Project Structure
Each game module exposes a header defining a trivially copyable save structure stored via ESPHome’s global preferences. The corresponding .cpp implements load/save helpers and guards against corrupted or outdated saves by validating a magic constant and resetting to defaults when necessary.

```mermaid
graph TB
subgraph "Chess"
C_H["chess_game.h"]
C_CPP["chess_game.cpp"]
end
subgraph "Go"
G_H["go_game.h"]
E_H["go_engine.h"]
end
subgraph "Marble"
M_H["marble_game.h"]
end
subgraph "Arkanoid"
A_H["arkanoid_game.h"]
end
subgraph "Pinball"
P_H["pinball_game.h"]
end
subgraph "Lode Runner"
L_H["lode_game.h"]
end
subgraph "Trivia"
T_H["trivia_game.h"]
end
C_H --> C_CPP
G_H --> E_H
```

**Diagram sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.h:28-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L68)
- [go_engine.h:37-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L37-L47)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [arkanoid_game.h:23-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L48)
- [pinball_game.h:42-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L75)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)
- [trivia_game.h:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L79)

**Section sources**
- [chess_game.h:25-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L25-L60)
- [go_game.h:28-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L68)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [arkanoid_game.h:23-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L48)
- [pinball_game.h:42-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L75)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)
- [trivia_game.h:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L79)

## Core Components
Across all games, the persistence layer follows a consistent pattern:
- A single struct per game holds settings, statistics, and current session state
- A magic number identifies the schema version; mismatch triggers reset to defaults
- A dedicated NVS key (pref key) isolates each game’s data
- Load validates magic and clamps values to safe ranges; Save writes and syncs

Key responsibilities:
- Settings: mode, difficulty, control scheme, UI options
- Statistics: wins/draws/losses, best scores, career totals
- Session state: board positions, clocks/timers, active flags, temporary buffers

**Section sources**
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.h:28-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L28-L68)
- [marble_game.h:21-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L21-L47)
- [arkanoid_game.h:23-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L23-L48)
- [pinball_game.h:42-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L42-L75)
- [lode_game.h:24-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L24-L63)
- [trivia_game.h:37-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L37-L79)

## Architecture Overview
The NVS persistence architecture is uniform:
- Each game defines a save struct with a magic field at the start
- On open(), the game loads its preference using a unique key
- If load fails or magic mismatches, defaults are initialized
- During gameplay, saves are written at key moments (close, menu transitions, end-of-game)
- Some games defer writes to reduce flash wear (e.g., Go uses a dirty flag and time window)

```mermaid
sequenceDiagram
participant App as "Game Module"
participant Pref as "ESPHome Preferences"
App->>Pref : make_preference<T>(key)
App->>Pref : load(&save)
alt valid magic
App->>App : clamp/validate fields
else invalid/missing
App->>App : initialize defaults
end
Note over App : Gameplay modifies in-memory state
App->>Pref : save(&save) + sync()
```

**Diagram sources**
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L200)

## Detailed Component Analysis

### Chess
Schema highlights:
- Magic and persistent stats: local ELO, completed games, longest sequence, total playtime
- Per-level win/draw/loss counters
- Settings: AI level, game mode (vs AI, hotseat, demo), human side, clock options, gesture hints, rule toggles, evaluation display, demo speed
- Resume state: validity flag, level/mode/human mirror, remaining clock times, ply count, FEN string

Board and history:
- Board position is stored as a FEN string within the save
- Move history is maintained in memory during play and not persisted per move; only resume snapshot is saved

AI and difficulty:
- AI level index and mode determine difficulty and behavior
- Demo speed controls pacing for AI vs AI

```mermaid
classDiagram
class ChessSave {
+uint32_t magic
+uint32_t elo
+uint32_t games
+uint32_t longest_plies
+uint32_t total_ms
+uint16_t wins[5]
+uint16_t losses[5]
+uint16_t draws[5]
+uint8_t level
+uint8_t mode
+uint8_t human_side
+uint8_t clock_opt
+uint8_t gestures
+uint8_t rule50
+uint8_t show_eval
+uint8_t demo_speed
+uint8_t resume_valid
+uint8_t r_level
+uint8_t r_mode
+uint8_t r_human
+uint32_t r_clock_w
+uint32_t r_clock_b
+uint16_t r_plies
+char r_fen[92]
}
```

**Diagram sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)

**Section sources**
- [chess_game.h:34-60](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.h#L34-L60)
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)

### Go
Schema highlights:
- Magic and settings: board size index, mode, human color, AI level, handicap stones, confirmation toggle, coordinate display, shake hint, last-move marker, territory preview
- Statistics: W/D/L per size/level, total games, cumulative time
- Resume state: presence flag, board size, side to move, passes, ko square, move number, captures, full board array

Engine integration:
- Board encoding and rules live in the engine; the save stores the minimal runtime state needed to resume

```mermaid
classDiagram
class GoSave {
+uint32_t magic
+uint8_t size_idx
+uint8_t mode
+uint8_t human_color
+uint8_t ai_level
+uint8_t handicap
+uint8_t opt_confirm
+uint8_t opt_coords
+uint8_t opt_shake
+uint8_t opt_lastmark
+uint8_t opt_terr
+uint16_t wins[3][4]
+uint16_t draws[3][4]
+uint16_t losses[3][4]
+uint32_t games
+uint32_t total_ms
+uint8_t has_game
+uint8_t n
+uint8_t side
+uint8_t passes
+int16_t ko
+uint8_t r_size
+uint8_t r_mode
+uint8_t r_human
+uint8_t r_level
+uint8_t r_handicap
+uint16_t move_no
+uint16_t cap_b
+uint16_t cap_w
+uint8_t board[MAX_SQ]
}
class Engine_Pos {
+uint8_t sq[MAX_SQ]
+uint8_t n
+uint8_t side
+uint8_t passes
+int16_t ko
+uint16_t move_no
+uint16_t captured_by_black
+uint16_t captured_by_white
}
GoSave --> Engine_Pos : "mirrors runtime state"
```

**Diagram sources**
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)
- [go_engine.h:37-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L37-L47)

**Section sources**
- [go_game.h:34-68](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.h#L34-L68)
- [go_engine.h:37-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_engine.h#L37-L47)
- [go_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L200)

### Marble
Schema highlights:
- Magic and meta-progression: souls currency, run count, wins, best time, deepest room reached
- Inventory and upgrades: bitmask of owned items, per-stat levels, two equipment slots, skin selection
- Difficulty and calibration: difficulty setting, god mode flag, IMU calibration offsets

Progression:
- Level data is defined in code; the save tracks progress through rooms and collected items rather than storing full level layouts

```mermaid
classDiagram
class MarbleSave {
+uint32_t magic
+uint32_t souls
+uint32_t runs
+uint32_t wins
+uint32_t best_ms
+uint32_t items
+uint8_t deepest
+uint8_t st[6]
+uint8_t equip[2]
+uint8_t skin
+uint8_t difficulty
+uint8_t god
+int16_t cal_x
+int16_t cal_y
}
```

**Diagram sources**
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)

**Section sources**
- [marble_game.h:32-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/marble_game.h#L32-L47)

### Arkanoid
Schema highlights:
- Magic and top scores: fixed-size leaderboard with score, level reached, control mode, timestamp
- Settings: control mode, IMU sensitivity, mute flag, IMU calibration offsets

Runtime state:
- Ball physics, paddle position, brick layout, and power-ups are transient and not persisted; only high scores and settings survive reboots

```mermaid
classDiagram
class ArkScoreEntry {
+uint32_t score
+uint8_t level
+uint8_t ctrl_mode
+uint16_t pad
+uint32_t timestamp
}
class ArkanoidSave {
+uint32_t magic
+ArkScoreEntry scores[10]
+uint8_t score_count
+uint8_t ctrl_mode
+uint8_t sensitivity
+uint8_t muted
+int16_t cal_x
+int16_t cal_y
}
ArkanoidSave --> ArkScoreEntry : "contains"
```

**Diagram sources**
- [arkanoid_game.h:31-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L31-L48)

**Section sources**
- [arkanoid_game.h:31-48](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/arkanoid_game.h#L31-L48)

### Pinball
Schema highlights:
- Magic and career stats: games played, total score, best single-ball score, tilt count, multiballs triggered
- Leaderboard: compact entries with score, balls reached, multiballs triggered, tilt flag
- Settings: nudge sensitivity, sound toggle, screen flip, nudge inversion, IMU calibration

Runtime state:
- Flipper mechanics, ball trajectory, and table state are transient; only scores and settings persist

```mermaid
classDiagram
class PinballScore {
+uint32_t score
+uint16_t ball_reached
+uint8_t multiballs
+uint8_t tilted
}
class PinballSave {
+uint32_t magic
+uint32_t games
+uint32_t total_score
+uint32_t best_ball
+uint32_t tilts
+uint32_t multiballs
+PinballScore top[10]
+uint8_t nudge_sens
+uint8_t sfx
+uint8_t flip_screen
+uint8_t invert_nudge
+int16_t cal_x
+int16_t cal_y
}
PinballSave --> PinballScore : "contains"
```

**Diagram sources**
- [pinball_game.h:54-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L54-L75)

**Section sources**
- [pinball_game.h:54-75](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/pinball_game.h#L54-L75)

### Lode Runner
Schema highlights:
- Magic and leaderboard: top scores with level reached, control mode, flags (non-competitive), speed tier, and optional timestamp
- Progression: best score, play count, highest unlocked level
- Settings: control mode, IMU sensitivity, assist mode, speed tier, IMU calibration

Runtime state:
- Level maps, player position, item collection, and enemy AI states are transient; only scores and progression persist

```mermaid
classDiagram
class LodeScoreEntry {
+uint32_t score
+uint32_t stamp
+uint8_t level
+uint8_t ctrl_mode
+uint8_t flags
+uint8_t speed
}
class LodeSave {
+uint32_t magic
+LodeScoreEntry scores[10]
+uint32_t best
+uint32_t plays
+uint8_t score_count
+uint8_t unlocked
+uint8_t ctrl_mode
+uint8_t sensitivity
+uint8_t assist
+uint8_t speed
+int16_t cal_x
+int16_t cal_y
}
LodeSave --> LodeScoreEntry : "contains"
```

**Diagram sources**
- [lode_game.h:36-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L36-L63)

**Section sources**
- [lode_game.h:36-63](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/lode_game.h#L36-L63)

### Trivia
Schema highlights:
- Global stats: games played, correct/incorrect answers overall and per category, wedges won, fastest victory
- Team roster: names, colors, wedges, positions on the wheel
- Current game: team count, current turn, RNG seed, per-team state, in-game answer counters
- Settings: difficulty, timer selection, shake-to-roll option, last team count

Question sets:
- Questions are embedded in code; the save does not store question text but tracks outcomes and progression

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
TriviaSave --> TriviaStats : "contains"
TriviaSave --> TriviaTeamSave : "roster & teams"
```

**Diagram sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)

**Section sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)

### Draughts
Schema highlights:
- Settings: variant (international 10x10 or English 8x8), mode, human color, AI level, hint toggle
- Statistics: W/D/L per variant and level
- Resume state: presence flag, side to move, forced capture source, board size, no-progress counter, variant/mode/human/level mirrors, full board array

Movement history:
- History is maintained in memory during play; only the board snapshot is persisted for resuming

```mermaid
classDiagram
class DraughtsSave {
+uint32_t magic
+uint8_t variant
+uint8_t mode
+uint8_t human_color
+uint8_t ai_level
+uint8_t imu_hint
+uint16_t wins[2][4]
+uint16_t draws[2][4]
+uint16_t losses[2][4]
+uint8_t has_game
+uint8_t side
+uint8_t must_from
+uint8_t board_n
+uint8_t no_progress
+uint8_t setup_variant
+uint8_t setup_mode
+uint8_t setup_human
+uint8_t setup_level
+uint8_t board[100]
}
```

**Diagram sources**
- [draughts_game.h:30-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L30-L57)

**Section sources**
- [draughts_game.h:30-57](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/draughts_game.h#L30-L57)

## Dependency Analysis
- Each game depends on ESPHome’s global preferences for NVS access
- Games that include an engine (Go, Chess, Draughts) separate rules/AI from UI and persistence
- UI frameworks (LVGL) are decoupled from persistence logic; saves contain minimal runtime snapshots where applicable

```mermaid
graph LR
subgraph "Persistence Layer"
P["ESPHome Preferences"]
end
subgraph "Games"
CH["Chess"]
GO["Go"]
MA["Marble"]
AR["Arkanoid"]
PI["Pinball"]
LO["Lode Runner"]
TR["Trivia"]
DR["Draughts"]
end
CH --> P
GO --> P
MA --> P
AR --> P
PI --> P
LO --> P
TR --> P
DR --> P
```

**Diagram sources**
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L200)

**Section sources**
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L200)

## Performance Considerations
- Use trivially copyable structs to avoid serialization overhead
- Validate and clamp loaded values to prevent out-of-bounds access
- Defer NVS writes where possible (e.g., Go uses a dirty flag and time window) to reduce flash wear
- Persist only essential session snapshots (FEN for chess, board arrays for Go and draughts) to minimize write size
- Keep settings and statistics separate from volatile runtime state to reduce frequency of writes

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Corrupted or outdated NVS:
  - Symptom: game resets to defaults on boot
  - Cause: magic mismatch or failed load
  - Resolution: ensure magic constants match current schema; if needed, clear NVS or allow default initialization
- Out-of-range values after partial writes:
  - Symptom: unexpected modes or indices
  - Resolution: validation/clamping on load prevents invalid states
- Excessive NVS writes:
  - Symptom: reduced flash lifespan
  - Resolution: batch or throttle writes (see Go’s deferred strategy)

**Section sources**
- [chess_game.cpp:230-267](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/chess_game.cpp#L230-L267)
- [go_game.cpp:1-200](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/go_game.cpp#L1-L200)

## Conclusion
All eight games implement a consistent, robust NVS persistence model:
- Compact, trivially copyable save structures with explicit magic numbers
- Clear separation between persistent settings/statistics and transient runtime state
- Defensive loading with defaults and clamping to handle corruption and schema evolution
- Optimized write patterns to preserve flash endurance while ensuring data durability

This approach ensures reliable cross-session continuity for each game while maintaining performance and safety on embedded hardware.

[No sources needed since this section summarizes without analyzing specific files]