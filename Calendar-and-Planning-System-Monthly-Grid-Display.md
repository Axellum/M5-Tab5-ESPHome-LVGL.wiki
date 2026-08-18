# Monthly Grid Display

<cite>
**Referenced Files in This Document**
- [calendar_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml)
- [cal_day_cell.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-styles.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml)
- [modal_scrim.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml)
- [0009-modal-shell-header.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md)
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
This document explains the monthly calendar grid display system used on the 1280×720 touch screen. It covers:
- The 7×6 grid layout with Monday-first week ordering
- Local date calculation using SNTP time synchronization
- The cal_render_month() function that computes month boundaries and day positioning without requiring Home Assistant connectivity
- Grid cell rendering logic, weekend highlighting, current-day indicators, and navigation controls (previous/next month buttons and Today button)
- Visual styling for work days, holidays, school vacations, appointments, and birthdays
- Performance optimizations including pre-fetching adjacent months and a stale-while-revalidate cache with a 10-minute TTL
- Modal popup architecture integration and responsive design considerations for the 1280×720 display

## Project Structure
The calendar UI is composed of:
- A modal popup defining the 7×6 grid, header navigation, and legend
- Reusable day-cell template instantiated 42 times
- C++ rendering logic that computes dates, highlights weekends/today/holidays, and applies semantic colors
- Scripts that drive navigation, rendering, caching, and background pre-fetching
- Shared modal chrome and scrim components for consistent popups

```mermaid
graph TB
A["calendar_popup.yaml"] --> B["cal_day_cell.yaml"]
A --> C["modal_scrim.yaml"]
A --> D["tab5-scripts.yaml"]
D --> E["tab5_custom.cpp<br/>cal_render_month()"]
E --> F["tab5_custom.h<br/>UIColor / CAL_BIT_*"]
F --> G["tab5-styles.yaml<br/>color tokens"]
```

**Diagram sources**
- [calendar_popup.yaml:23-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L155)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.h:445-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L463)
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)

**Section sources**
- [calendar_popup.yaml:23-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L155)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.h:445-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L463)
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)

## Core Components
- Calendar popup container: defines the modal card, title bar, navigation buttons, weekday headers, and the 7×6 grid of 42 cells.
- Day cell template: reusable cell with number label, optional work-hours subtitle, appointment/birthday dots, and tap handler to open day detail.
- Rendering engine: C++ functions compute local dates, apply semantic styles, and update LVGL widgets.
- Script layer: orchestrates opening/closing, navigation, rendering, caching, and background pre-fetching.
- Styling: shared color tokens and modal chrome ensure consistent look and feel across screens.

**Section sources**
- [calendar_popup.yaml:23-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L155)
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)

## Architecture Overview
The calendar uses a hybrid approach:
- Local computation: cal_render_month() calculates month boundaries, first column offset (Monday-first), and today/past/weekend status purely from local SNTP time. No Home Assistant connection is required to draw a usable grid.
- Enrichment via Home Assistant: when available, HA provides per-day codes and work hours; these are stored in a small in-memory cache and applied during rendering.
- Stale-while-revalidate: if cached data is older than 10 minutes, the UI still shows immediately while a silent refresh is triggered in the background.
- Pre-fetching: adjacent months M−1 and M+1 are fetched in the background to make navigation instant.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "calendar_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant Render as "tab5_custom.cpp"
participant Cache as "In-memory cache"
participant HA as "Home Assistant"
User->>UI : Open calendar
UI->>Scripts : Execute tab5_calendar_open
Scripts->>Render : cal_render_month(view_year, view_month, today...)
Render->>Cache : Read CalMonthData (codes/heures/details)
alt Cache missing or stale (>10 min)
Scripts->>HA : script.tab5_calendrier_mois (current month)
HA-->>Scripts : payload
Scripts->>Cache : Store month data + timestamp
end
Scripts->>Scripts : If M-1 missing -> fetch in background
Scripts->>Scripts : If M+1 missing -> fetch in background
Render-->>UI : Update 42 cells (numbers, colors, dots)
```

**Diagram sources**
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.cpp:2639-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2677)

## Detailed Component Analysis

### 7×6 Grid Layout and Monday-First Ordering
- The popup declares 42 day cells arranged in 6 rows and 7 columns. Each cell is positioned at fixed x/y coordinates to form a responsive grid within the modal card.
- Weekday headers are labeled Monday through Sunday, establishing a Monday-first week order.
- The first column offset is computed locally by a weekday algorithm returning 0=Monday…6=Sunday, ensuring correct alignment regardless of locale or timezone.

```mermaid
flowchart TD
Start(["Start render"]) --> FirstCol["Compute first_col = weekday(1st of month)<br/>0=Mon ... 6=Sun"]
FirstCol --> DaysInMonth["ndays = days_in_month(year, month)"]
DaysInMonth --> LoopCells{"For i in 0..41"}
LoopCells --> |Yes| DayCalc["day = i - first_col + 1"]
DayCalc --> InMonth{"1 <= day <= ndays?"}
InMonth --> |No| ClearCell["Clear number/sub/dots,<br/>transparent bg/border"]
InMonth --> |Yes| ApplyStyles["Apply number color,<br/>work hours, dots, bg/border"]
ClearCell --> Next["Next cell"]
ApplyStyles --> Next
Next --> |Loop| LoopCells
LoopCells --> |No| End(["End render"])
```

**Diagram sources**
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)
- [tab5_custom.cpp:2710-2725](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2725)

**Section sources**
- [calendar_popup.yaml:104-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L104-L155)
- [tab5_custom.cpp:2710-2725](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2710-L2725)
- [tab5_custom.cpp:2753-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2839)

### Local Date Calculation Using SNTP Time
- The system reads the current date/time from an SNTP source. If valid, it derives today’s year/month/day and passes them into the renderer.
- The weekday algorithm is implemented locally (no external dependencies), making the calendar fully functional even when Home Assistant is offline.

```mermaid
sequenceDiagram
participant Scripts as "tab5-scripts.yaml"
participant SNTP as "SNTP time"
participant Render as "tab5_custom.cpp"
Scripts->>SNTP : now()
alt time valid
SNTP-->>Scripts : {year, month, day_of_month}
Scripts->>Render : cal_render_month(..., today_year, today_month, today_day)
else time invalid
SNTP-->>Scripts : invalid
Scripts->>Render : cal_render_month(..., 0, 0, 0) // no today highlight
end
```

**Diagram sources**
- [tab5-scripts.yaml:732-735](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L732-L735)
- [tab5_custom.cpp:2753-2763](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2763)

**Section sources**
- [tab5-scripts.yaml:732-735](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L732-L735)
- [tab5_custom.cpp:2753-2763](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2753-L2763)

### Grid Cell Rendering Logic
Each cell receives:
- Day number
- Optional work hours string
- Appointment dot (gold) and birthday dot (pink)
- Background tint for school vacations
- Border highlight for today
- Color-coded number based on priority: today > past > holiday > weekend > normal

Weekend highlighting:
- Columns 5 and 6 (Saturday/Sunday) use a dimmed text color for the day number.

Current day indicator:
- The cell border becomes fully opaque with the accent color when the cell corresponds to today.

Holiday and vacation styling:
- Holidays set the day number to an error color.
- School vacations apply a translucent violet background to the cell.

Work hours:
- If present, displayed below the day number. Early shifts (start before 9:00) are highlighted in orange. Past days are faded.

Appointment and birthday dots:
- Gold dot appears when there is an appointment.
- Pink dot appears for birthdays.

**Section sources**
- [cal_day_cell.yaml:11-45](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/cal_day_cell.yaml#L11-L45)
- [tab5_custom.cpp:2786-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2786-L2839)
- [tab5_custom.h:445-463](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L445-L463)
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)

### Navigation Controls
- Previous month button: decrements month, wraps to December of previous year, closes any open day detail, then re-renders.
- Next month button: increments month, wraps to January of next year, closes day detail, then re-renders.
- Today button: navigates to the current month using SNTP time, closes day detail, then re-renders.

All navigation triggers the same render pipeline, which also performs eviction and background pre-fetching.

**Section sources**
- [calendar_popup.yaml:48-102](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L48-L102)
- [tab5-scripts.yaml:788-820](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L788-L820)

### Visual Styling System
Semantic colors are centralized and reused across the UI:
- Accent colors for today and interactive elements
- Error color for holidays
- Past color for previous days
- Early shift orange for early work hours
- Gold for appointments
- Warm pink for birthdays
- Violet accent for school vacation backgrounds

These tokens are defined in the styles configuration and mirrored in code constants to keep YAML and C++ in sync.

**Section sources**
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)
- [tab5_custom.h:498-614](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L498-L614)
- [tab5_custom.cpp:2806-2839](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2806-L2839)

### Modal Popup Architecture Integration
- The calendar uses a shared modal header and scrim for consistent chrome across all popups.
- The main calendar popup has a dark scrim overlay; the nested day-detail sub-popup stacks its own lighter scrim over the calendar’s scrim.
- The modal shell ensures consistent sizing, close behavior, and title bar placement.

Responsive considerations:
- The popup card is sized to fit within the 1280×720 display with margins, and the grid positions are hard-coded relative to the card to maintain alignment.
- The 7×6 grid fills the available space with fixed row heights and column widths, optimized for this resolution.

**Section sources**
- [calendar_popup.yaml:23-44](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L44)
- [modal_scrim.yaml:1-16](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/modal_scrim.yaml#L1-L16)
- [0009-modal-shell-header.md:1-11](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/decisions/0009-modal-shell-header.md#L1-L11)

## Dependency Analysis
- UI layer depends on LVGL objects created by YAML includes.
- Rendering depends on SNTP time and optionally on Home Assistant payloads.
- Caching layer stores month data keyed by year/month with timestamps for TTL checks.
- Scripts coordinate user actions, rendering, and background tasks.

```mermaid
graph LR
UI["calendar_popup.yaml"] --> Scripts["tab5-scripts.yaml"]
Scripts --> Render["tab5_custom.cpp"]
Render --> Cache["In-memory cache"]
Render --> Styles["tab5-styles.yaml"]
Scripts --> HA["Home Assistant scripts"]
HA --> Cache
```

**Diagram sources**
- [calendar_popup.yaml:23-155](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/calendar_popup.yaml#L23-L155)
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5_custom.cpp:2639-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2677)
- [tab5-styles.yaml:23-89](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-styles.yaml#L23-L89)

**Section sources**
- [tab5-scripts.yaml:660-850](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L660-L850)
- [tab5_custom.cpp:2639-2677](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2639-L2677)

## Performance Considerations
- Local rendering: cal_render_month() computes everything needed to draw the grid without network calls, ensuring immediate responsiveness even offline.
- Stale-while-revalidate cache:
  - Stores month payloads with a timestamp.
  - If data is older than 10 minutes, the UI still displays immediately while a silent refresh is triggered in the background.
  - Evicts entries outside the current view window (M−1, M, M+1) to limit memory usage.
- Pre-fetching:
  - On render, if M−1 or M+1 are missing from cache, they are fetched silently to make navigation instant.
  - At boot or Home Assistant reconnect, the current month and adjacent months are pre-fetched in the background.

```mermaid
flowchart TD
Open(["Open calendar"]) --> RenderNow["Render grid from cache/local"]
RenderNow --> CheckStale{"Is cache stale (>10 min)?"}
CheckStale --> |Yes| RefreshNow["Background refresh current month"]
CheckStale --> |No| SkipRefresh["Skip refresh"]
RenderNow --> PrefetchPrev{"M-1 missing?"}
PrefetchPrev --> |Yes| FetchPrev["Fetch M-1 in background"]
PrefetchPrev --> |No| SkipPrev["Skip"]
RenderNow --> PrefetchNext{"M+1 missing?"}
PrefetchNext --> |Yes| FetchNext["Fetch M+1 in background"]
PrefetchNext --> |No| SkipNext["Skip"]
RefreshNow --> Evict["Evict distant months"]
FetchPrev --> Evict
FetchNext --> Evict
Evict --> Done(["Ready"])
```

**Diagram sources**
- [tab5-scripts.yaml:738-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L738-L786)
- [tab5_custom.cpp:2649-2662](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2649-L2662)

**Section sources**
- [tab5-scripts.yaml:738-786](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L738-L786)
- [tab5_custom.cpp:2649-2662](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2649-L2662)

## Troubleshooting Guide
- Calendar not showing today highlight:
  - Ensure SNTP time is valid; otherwise, today cannot be determined and highlights are disabled.
- Missing events or colors:
  - Verify Home Assistant connectivity; payloads are only applied when available.
  - Check if cache is stale; a background refresh will occur automatically after 10 minutes.
- Navigation feels slow:
  - Confirm pre-fetching is enabled; M−1 and M+1 should be fetched in the background during render.
- Day detail not loading:
  - If Home Assistant is offline, the detail popup shows an offline message; otherwise, it loads details from the month payload or falls back to day-specific queries.

**Section sources**
- [tab5-scripts.yaml:732-735](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L732-L735)
- [tab5_custom.cpp:2861-2882](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L2861-L2882)

## Conclusion
The monthly calendar grid delivers a fast, resilient, and visually rich experience by combining local date calculations with optional Home Assistant enrichment. Its design prioritizes immediate usability, smooth navigation through pre-fetching, and consistent visual semantics. The modular architecture—separating UI, rendering, scripting, and styling—makes it straightforward to extend or adapt while maintaining performance and clarity on the 1280×720 display.