# Trivia Game State

<cite>
**Referenced Files in This Document**
- [trivia_game.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h)
- [trivia_game.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp)
- [trivia_questions.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h)
- [trivia_game.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml)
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
This document explains the trivia quiz game state schema, focusing on question set management, answer tracking, scoring logic, and difficulty progression. It details category organization with topic-based question pools, randomization algorithms, and the scoring system including point multipliers, streak bonuses, and penalty mechanisms. It also covers question bank management, difficulty adjustment, session persistence for long-term play tracking, and performance analytics.

## Project Structure
The trivia game is implemented as a self-contained LVGL page with minimal YAML scaffolding and rich C++ logic:
- UI containers are declared in a YAML file; all gameplay UI is built at runtime in C++.
- The core game engine defines board topology, state machine, rendering, input handling, and persistence.
- A large static question bank is organized by category and difficulty.

```mermaid
graph TB
YAML["UI Containers (YAML)"] --> TRIVIA_CPP["Trivia Engine (C++)"]
TRIVIA_CPP --> BOARD["Board Topology & Nodes"]
TRIVIA_CPP --> STATE["Game State Machine"]
TRIVIA_CPP --> QUESTIONS["Question Bank (by Category/Difficulty)"]
TRIVIA_CPP --> PERSIST["NVS Persistence"]
TRIVIA_CPP --> RENDER["LVGL Rendering & Timers"]
```

**Diagram sources**
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [trivia_game.cpp:155-174](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L155-L174)
- [trivia_game.cpp:220-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L220-L288)
- [trivia_questions.h:30-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L30-L38)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)
- [trivia_game.cpp:1866-1934](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1866-L1934)

**Section sources**
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [trivia_game.h:23-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L23-L79)
- [trivia_game.cpp:155-174](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L155-L174)
- [trivia_questions.h:30-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L30-L38)

## Core Components
- Board topology: 73 nodes forming a ring, spokes, and hub.
- Game state machine: menus, setup, rules, stats, settings, confirmation, play phases, category pick, question, reveal, pause, victory.
- Question bank: per-category arrays with difficulty tags and four choices.
- Persistence: NVS save/load structure includes settings, global stats, and current game state.
- Rendering: preallocated LVGL objects, caches to minimize redraws, adaptive tick rate.

Key data structures:
- TriviaStats: cumulative games played, correct/incorrect counts, per-category correct/incorrect, wedges won, best turns.
- TriviaTeamSave: team name, color index, wedge mask, position.
- TriviaSave: magic, stats, persistent settings, current game snapshot.
- Team: runtime team info (name, color, wedges, position).
- BoardCell: cell type and category.

**Section sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)
- [trivia_game.cpp:138-174](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L138-L174)
- [trivia_game.cpp:220-288](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L220-L288)
- [trivia_questions.h:30-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L30-L38)

## Architecture Overview
The trivia game uses an event-driven LVGL loop with a central timer that drives animations, timers, and state transitions. Input callbacks route user actions into state transitions. The question draw mechanism ensures no repeats until the bag is exhausted.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "LVGL Layer"
participant Tick as "tick() Timer"
participant State as "State Machine"
participant QBank as "Question Bank"
participant Persist as "NVS"
User->>UI : Tap Roll / IMU Shake
UI->>Tick : Event queued
Tick->>State : roll_dice()
State->>State : animate dice, compute reach
State->>State : PH_CHOOSE highlight reachable cells
User->>UI : Tap reachable cell
UI->>Tick : Cell selected
Tick->>State : start_move(dest), finish_move()
State->>QBank : prepare_question(cat or final)
State-->>UI : Show question card + timer
User->>UI : Choose answer or time out
UI->>Tick : answer(slot)
Tick->>State : update stats, decide wedge/final
State->>Persist : persist_save() on key milestones
State-->>UI : Reveal verdict, continue or next turn
```

**Diagram sources**
- [trivia_game.cpp:1160-1176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1160-L1176)
- [trivia_game.cpp:1178-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1178-L1257)
- [trivia_game.cpp:1077-1092](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1077-L1092)
- [trivia_game.cpp:1866-1934](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1866-L1934)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

## Detailed Component Analysis

### Board Topology and Movement
- The board has 42 ring nodes, 30 spoke nodes (6 categories × 5 steps), and 1 hub node.
- Neighbors are computed based on ring adjacency, spoke connections, and hub links.
- Reachability is computed via DFS without backtracking to exactly N steps from current position.
- Path reconstruction animates pawn movement along the chosen path.

```mermaid
flowchart TD
Start(["Roll Dice"]) --> ComputeReach["Compute reachable nodes (DFS, no backtrack)"]
ComputeReach --> Choices{"Number of reachable?"}
Choices --> |0| SkipTurn["Skip turn message, next team"]
Choices --> |1| AutoMove["Auto move to only destination"]
Choices --> |>1| Highlight["Highlight reachable cells"]
Highlight --> Select["User selects destination"]
Select --> Animate["Animate hop-by-hop movement"]
Animate --> Resolve["Resolve cell type"]
Resolve --> Hub{"Hub?"}
Hub --> |Yes| FinalCheck{"All wedges?"}
FinalCheck --> |Yes| FinalCatPick["Final category pick"]
FinalCheck --> |No| CatPick["Category pick"]
Resolve --> HQorCat{"HQ or Category?"}
HQorCat --> |HQ| PrepareHQ["Prepare HQ question"]
HQorCat --> |Cat| PrepareCat["Prepare category question"]
Resolve --> RollCase{"Roll case?"}
RollCase --> |Yes| ReRoll["Re-roll immediately"]
```

**Diagram sources**
- [trivia_game.cpp:176-192](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L176-L192)
- [trivia_game.cpp:1118-1148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1118-L1148)
- [trivia_game.cpp:1178-1198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1178-L1198)

**Section sources**
- [trivia_game.cpp:155-174](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L155-L174)
- [trivia_game.cpp:1118-1148](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1118-L1148)
- [trivia_game.cpp:1178-1198](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1178-L1198)

### Question Set Management and Randomization
- Questions are stored per category with difficulty tags (easy/medium/hard).
- Each category has a shuffled bag (Fisher-Yates) to avoid repetition within a game.
- Difficulty masking filters questions based on current difficulty setting.
- If no question matches the mask, fallback returns any available question.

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
+draw(mask) TriviaQuestion
}
TriviaQuestion <.. Bag : "referenced by"
```

**Diagram sources**
- [trivia_questions.h:30-38](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L30-L38)
- [trivia_game.cpp:1044-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1044-L1075)

**Section sources**
- [trivia_questions.h:19-27](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L19-L27)
- [trivia_questions.h:817-825](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_questions.h#L817-L825)
- [trivia_game.cpp:1044-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1044-L1075)

### Answer Validation Logic
- Correct slot is randomly assigned among four options using shuffle.
- On answer selection, correctness is compared against the stored correct slot.
- Time-out is handled by passing a sentinel slot value.
- Verdict display highlights correct and picked answers, shows feedback text.

```mermaid
sequenceDiagram
participant UI as "Answer Buttons"
participant Tick as "tick()"
participant State as "answer(slot)"
UI->>Tick : Clicked slot
Tick->>State : answer(slot)
State->>State : s_correct = (slot == s_correct_slot)
State->>State : Update stats (q_ok/q_ko, cat_ok/cat_ko, game_ok/game_ko)
State->>State : If HQ and not already owned -> award wedge
State-->>UI : Show reveal overlay with colors and feedback
```

**Diagram sources**
- [trivia_game.cpp:1077-1092](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1077-L1092)
- [trivia_game.cpp:1219-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1219-L1257)
- [trivia_game.cpp:1778-1846](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1778-L1846)

**Section sources**
- [trivia_game.cpp:1077-1092](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1077-L1092)
- [trivia_game.cpp:1219-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1219-L1257)
- [trivia_game.cpp:1778-1846](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1778-L1846)

### Scoring System, Multipliers, Streaks, Penalties
- Correct answers increment global and per-category counters; incorrect answers increment corresponding negative counters.
- Winning a wedge occurs only on HQ cells when the category wedge is not yet owned.
- Correct answers grant replay opportunity; incorrect answers pass turn to next team.
- Final question: correct answer wins the game immediately; incorrect answer ends the attempt and passes turn.
- There are no explicit point multipliers or streak bonuses in the code; scoring is binary per question with wedge ownership gating rewards.

```mermaid
flowchart TD
Ans["Answer Selected"] --> Check{"Correct?"}
Check --> |Yes| IncOk["Increment q_ok, cat_ok[c], game_ok"]
IncOk --> HQ{"HQ cell and wedge missing?"}
HQ --> |Yes| AwardWedge["Award wedge, increment wedges_won"]
HQ --> |No| Replay["Replay allowed"]
Check --> |No| IncKo["Increment q_ko, cat_ko[c], game_ko"]
IncKo --> NextTeam["Next team"]
AwardWedge --> Replay
Replay --> Continue["Continue same team"]
NextTeam --> Continue
```

**Diagram sources**
- [trivia_game.cpp:1219-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1219-L1257)

**Section sources**
- [trivia_game.cpp:1219-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1219-L1257)

### Difficulty Progression and Adjustment
- Difficulty is a setting with three levels: easy, normal, expert.
- Difficulty masks select subsets of questions by difficulty tag.
- During setup and settings screens, players can change difficulty; it affects subsequent question draws.
- No dynamic difficulty adjustment algorithm is implemented beyond the static mask.

```mermaid
flowchart TD
Diff["Difficulty Setting"] --> Mask["Difficulty Mask"]
Mask --> Filter["Filter questions by difficulty"]
Filter --> Draw["Draw next question from bag"]
```

**Diagram sources**
- [trivia_game.cpp:98-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L98-L104)
- [trivia_game.cpp:1057-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1057-L1075)

**Section sources**
- [trivia_game.cpp:98-104](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L98-L104)
- [trivia_game.cpp:1057-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1057-L1075)

### Session Persistence and Long-Term Tracking
- NVS stores magic, stats, settings, and current game snapshot.
- On open, if a saved game exists, it resumes; otherwise, hub screen is shown.
- Persistent fields include team names/colors, positions, wedge masks, RNG seed, and counters.
- Stats include games played, total correct/incorrect, per-category correct/incorrect, wedges won, and best turns.

```mermaid
classDiagram
class TriviaStats {
+games_played
+q_ok
+q_ko
+cat_ok[6]
+cat_ko[6]
+wedges_won
+best_turns
}
class TriviaTeamSave {
+name[12]
+color_idx
+wedges
+pos
}
class TriviaSave {
+magic
+stats
+cfg_difficulty
+cfg_timer
+cfg_shake
+cfg_nteams
+roster[6]
+n_teams
+current_team
+turn_num
+rng_seed
+teams[6]
+game_ok
+game_ko
}
TriviaSave --> TriviaStats : "contains"
TriviaSave --> TriviaTeamSave : "roster & teams"
```

**Diagram sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

**Section sources**
- [trivia_game.h:43-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L79)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

### Performance Analytics and Rendering Optimizations
- Adaptive tick rate: faster during animations, slower during static phases.
- Render caches prevent redundant LVGL style updates each frame.
- Minimal allocations in hot paths; labels updated only when values change.
- Message bar provides transient status updates.

```mermaid
flowchart TD
Frame["tick()"] --> DetectAnim{"Animation active?"}
DetectAnim --> |Yes| FastTick["Set fast period (~33ms)"]
DetectAnim --> |No| SlowTick["Set slow period (~100ms)"]
FastTick --> Render["Render layers, HUD, dice, panel, board, question"]
SlowTick --> Render
Render --> Cache["Use signature caches to skip redraws"]
```

**Diagram sources**
- [trivia_game.cpp:1866-1934](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1866-L1934)
- [trivia_game.cpp:457-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L457-L490)

**Section sources**
- [trivia_game.cpp:457-490](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L457-L490)
- [trivia_game.cpp:1866-1934](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1866-L1934)

## Dependency Analysis
- trivia_game.cpp depends on trivia_questions.h for the question bank and trivia_game.h for types and API.
- UI containers are defined in trivia_game.yaml but constructed at runtime in C++.
- Persistence relies on ESPHome preferences; no Home Assistant dependencies in gameplay.

```mermaid
graph LR
Y["trivia_game.yaml"] --> Cpp["trivia_game.cpp"]
H["trivia_game.h"] --> Cpp
Q["trivia_questions.h"] --> Cpp
Cpp --> Pref["ESPHome Preferences (NVS)"]
Cpp --> LVGL["LVGL Rendering"]
```

**Diagram sources**
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [trivia_game.h:111-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L146)
- [trivia_game.cpp:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L23-L31)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

**Section sources**
- [trivia_game.yaml:13-73](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/trivia_game.yaml#L13-L73)
- [trivia_game.h:111-146](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L111-L146)
- [trivia_game.cpp:23-31](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L23-L31)
- [trivia_game.cpp:296-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L296-L389)

## Performance Considerations
- Avoid dynamic memory allocation in hot paths; reuse preallocated LVGL objects.
- Use signature-based caching to minimize style changes per frame.
- Adaptive timer reduces CPU usage during idle phases.
- Keep string operations minimal; use snprintf buffers and conditional label updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If no moves are possible after rolling, the game will skip to the next team automatically.
- If the question bag runs out under strict difficulty filtering, the system falls back to any question in the category.
- NVS corruption is guarded by magic checks; defaults are restored if invalid.
- IMU shake triggers are debounced to prevent accidental re-rolls.

**Section sources**
- [trivia_game.cpp:1896-1902](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1896-L1902)
- [trivia_game.cpp:1071-1075](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1071-L1075)
- [trivia_game.cpp:329-349](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L329-L349)
- [trivia_game.cpp:2123-2132](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L2123-L2132)

## Conclusion
The trivia game implements a robust state schema with clear separation between UI, game logic, and persistence. It supports multiple teams, category-based question pools, randomized draws without repetition, and a straightforward scoring model centered on wedge acquisition and final victory. While there are no explicit point multipliers or streak bonuses, replay opportunities act as immediate reinforcement for correct answers. The system is optimized for embedded constraints with careful rendering and minimal allocations, and it persists both settings and ongoing sessions for long-term play tracking.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Question State Serialization
- The TriviaSave structure serializes settings, stats, and current game state to NVS.
- Fields include team rosters, positions, wedge masks, RNG seed, and counters.
- On resume, bags are reshuffled; fine-grained phase state is not persisted intentionally.

**Section sources**
- [trivia_game.h:61-79](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L61-L79)
- [trivia_game.cpp:363-389](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L363-L389)
- [trivia_game.cpp:1281-1304](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1281-L1304)

### Example: Answer Validation Flow
- Correct slot is determined by shuffling slots before displaying answers.
- Selection updates correctness flags and triggers reveal overlay with visual feedback.
- Time-outs are treated as incorrect answers.

**Section sources**
- [trivia_game.cpp:1077-1092](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1077-L1092)
- [trivia_game.cpp:1219-1257](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1219-L1257)
- [trivia_game.cpp:1778-1846](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1778-L1846)

### Example: Performance Analytics
- Global and per-category statistics are maintained in TriviaStats.
- Best turns track fastest victory length.
- Success rates are computed from total correct vs total attempts.

**Section sources**
- [trivia_game.h:43-51](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.h#L43-L51)
- [trivia_game.cpp:1168-1176](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1168-L1176)
- [trivia_game.cpp:1409-1451](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/trivia_game.cpp#L1409-L1451)