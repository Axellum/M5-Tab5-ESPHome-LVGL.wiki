# Weather Services

<cite>
**Referenced Files in This Document**
- [tab5-api-logic.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
- [automations_examples.yaml.example](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example)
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
This document provides comprehensive API documentation for all weather-related ESPHome services exposed by the Tab5 device. It covers payload formats, validation rules, error handling patterns, and UI interactions for:
- Hourly forecast updates (15 time slots)
- Daily forecast updates (15-day forecast)
- Meteo-France weather alerts with vigilance levels
- UV index, frost probability, and snow probability updates
- Current weather conditions
- Real-time rain intensity visualization (9 time slots)

Each service is designed to be called from Home Assistant automations using push-only updates. The firmware parses payloads, validates them, and updates LVGL-based UI components accordingly.

## Project Structure
The weather services are defined in the ESPHome configuration file and implemented in C++ code. The architecture follows a clear separation between:
- Service definitions in YAML (API contract)
- Data parsing and processing in C++
- UI rendering through LVGL functions
- Home Assistant automation examples showing proper usage

```mermaid
graph TB
subgraph "Home Assistant"
HA_Automation["Automation Scripts"]
HA_Weather["Weather Entities"]
end
subgraph "ESPHome Device"
API_Services["ESPHome API Services"]
Parser["Data Parsers"]
UI_Renderer["LVGL UI Renderer"]
end
subgraph "UI Components"
Forecast_Daily["Daily Forecast Cards"]
Forecast_Hourly["Hourly Forecast Cards"]
Alerts_Banner["Alerts Banner"]
Rain_Visualizer["Rain Intensity Bars"]
end
HA_Automation --> API_Services
HA_Weather --> HA_Automation
API_Services --> Parser
Parser --> UI_Renderer
UI_Renderer --> Forecast_Daily
UI_Renderer --> Forecast_Hourly
UI_Renderer --> Alerts_Banner
UI_Renderer --> Rain_Visualizer
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5_custom.cpp:339-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L436)

**Section sources**
- [tab5-api-logic.yaml:1-10](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L1-L10)
- [automations_examples.yaml.example:1-23](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L1-L23)

## Core Components
The weather system consists of six main services that handle different aspects of weather data presentation:

### Service Architecture
Each service follows a consistent pattern:
1. **Input Validation**: Payload size and format checking
2. **Data Parsing**: String-based payload parsing with delimiter handling
3. **State Update**: Internal state management for weather data
4. **UI Refresh**: LVGL component updates with animations
5. **Error Handling**: Graceful degradation when data is invalid

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [tab5-api-logic.yaml:200-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L371)

## Architecture Overview
The weather services implement a push-based architecture where Home Assistant sends weather data to the ESPHome device, which then renders it on the display.

```mermaid
sequenceDiagram
participant HA as "Home Assistant"
participant ESP as "ESPHome Device"
participant Parser as "Data Parser"
participant UI as "LVGL UI"
HA->>ESP : tab5_maj_previsions_heures_bulk(payload)
ESP->>Parser : parse_and_update_heures_bulk()
Parser->>Parser : Validate payload length (< 2048 bytes)
Parser->>Parser : Parse semicolon-delimited records
Parser->>Parser : Parse pipe-delimited fields
Parser->>ESP : Update internal weather data arrays
ESP->>UI : refresh_hourly_forecast()
UI->>UI : Animate icon changes with roll effect
UI->>UI : Update temperature colors based on values
UI-->>HA : Display updated hourly forecast
```

**Diagram sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

## Detailed Component Analysis

### Hourly Forecast Service (tab5_maj_previsions_heures_bulk)
This service handles 15-hour forecast updates with detailed weather information for each time slot.

#### Payload Format
The service accepts a string payload containing 15 time slots, each with 5 pipe-delimited fields:
- Field 1: Time slot index (0-14)
- Field 2: Time label (e.g., "14:00")
- Field 3: Weather condition code
- Field 4: Temperature (float)
- Field 5: Precipitation amount (float)

Records are separated by semicolons.

#### Processing Logic
```mermaid
flowchart TD
Start([Service Entry]) --> CheckEmpty{"Payload Empty?"}
CheckEmpty --> |Yes| Return[Return Immediately]
CheckEmpty --> |No| CheckLength{"Length < 2048 bytes?"}
CheckLength --> |No| LogError["Log Error: Payload Too Long"]
CheckLength --> |Yes| ParseTokens["Parse Semicolon Tokens"]
ParseTokens --> ParseFields["Parse Pipe-Delimited Fields"]
ParseFields --> ValidateIndex{"Valid Index (0-14)?"}
ValidateIndex --> |No| NextToken["Next Token"]
ValidateIndex --> |Yes| UpdateData["Update Weather Data Array"]
UpdateData --> NextToken
NextToken --> MoreTokens{"More Tokens?"}
MoreTokens --> |Yes| ParseFields
MoreTokens --> |No| RefreshUI["Refresh Hourly Forecast UI"]
RefreshUI --> End([Service Complete])
```

**Diagram sources**
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)

#### UI Updates
The service triggers hourly forecast refresh with:
- Animated icon transitions with staggered roll effects
- Temperature-based color coding
- Precipitation amount display with appropriate styling
- Time range title updates for current page

**Section sources**
- [tab5-api-logic.yaml:41-54](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L54)
- [tab5_custom.cpp:339-382](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L339-L382)
- [tab5_custom.cpp:534-569](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L534-L569)

### Daily Forecast Service (tab5_maj_previsions_jours_bulk)
This service manages 15-day forecast data with comprehensive weather information.

#### Payload Format
Each day contains 9 pipe-delimited fields:
- Field 1: Day index (0-14)
- Field 2: Day name (e.g., "Mer 05")
- Field 3: Weather condition code
- Field 4: Minimum temperature (float)
- Field 5: Maximum temperature (float)
- Field 6: Rest day flag ("1" or "0")
- Field 7: Sunday flag ("1" or "0")
- Field 8: Past day flag ("1" or "0")
- Field 9: Opening hours (time range string)

#### Processing Logic
```mermaid
flowchart TD
Start([Service Entry]) --> ValidatePayload["Validate Payload Length"]
ValidatePayload --> ParseDays["Parse Day Records"]
ParseDays --> ExtractFields["Extract 9 Fields per Day"]
ExtractFields --> ValidateDayIndex{"Valid Day Index (0-14)?"}
ValidateDayIndex --> |No| SkipDay["Skip Invalid Day"]
ValidateDayIndex --> |Yes| UpdateDayData["Update Day Forecast Data"]
UpdateDayData --> UpdatePlanning["Update Planning Lines"]
UpdatePlanning --> TriggerAlarm["Invalidate Alarm Schedule"]
TriggerAlarm --> RefreshDailyUI["Refresh Daily Forecast UI"]
RefreshDailyUI --> End([Service Complete])
```

**Diagram sources**
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)

#### UI Features
- Color-coded day names (today, weekends, work days, past days)
- Temperature range display with gradient coloring
- Animated weather icons with wave effects
- Action buttons visibility control based on forecast page

**Section sources**
- [tab5-api-logic.yaml:55-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L55-L78)
- [tab5_custom.cpp:384-436](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L384-L436)
- [tab5_custom.cpp:454-532](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L454-L532)

### Meteo-France Alerts Service (tab5_maj_alerte_meteo_france)
This service processes weather alerts from Meteo-France with vigilance levels.

#### Payload Format
Pipe-delimited string with 11 fields:
- Field 1: Rain phrase text
- Field 2: Global vigilance level (Vert/Jaune/Orange/Rouge)
- Field 3: Wind vigilance level
- Field 4: Flood vigilance level
- Field 5: Storm vigilance level
- Field 6: Rain-flood vigilance level
- Field 7: Snow-ice vigilance level
- Field 8: Extreme cold vigilance level
- Field 9: Wave-submersion vigilance level
- Field 10: Heatwave vigilance level
- Field 11: Avalanche vigilance level

#### Alert Processing Logic
```mermaid
flowchart TD
Start([Service Entry]) --> CopyPayload["Copy Payload to Buffer"]
CopyPayload --> SplitFields["Split by Pipe Delimiter"]
SplitFields --> ExtractGlobal["Extract Global Vigilance Level"]
ExtractGlobal --> SetDateColor["Set Date Label Color Based on Level"]
SetDateColor --> ProcessAlerts["Process Individual Alert Levels"]
ProcessAlerts --> FilterActive["Filter Active Alerts (Non-Vert)"]
FilterActive --> LimitSlots["Limit to 4 Active Slots"]
LimitSlots --> UpdateIcons["Update Alert Icons with Colors"]
UpdateIcons --> HideRainDisplay["Hide Rain Display"]
HideRainDisplay --> SetAlertFlag["Set has_alerts Flag"]
SetAlertFlag --> End([Service Complete])
```

**Diagram sources**
- [tab5-api-logic.yaml:200-280](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L280)

#### Visual Indicators
- Color-coded date labels based on global vigilance level
- Up to 4 active alert slots with appropriate icons
- Dynamic color assignment (Yellow/Orange/Red) based on severity
- Automatic hiding of rain precipitation display during alerts

**Section sources**
- [tab5-api-logic.yaml:200-280](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L200-L280)

### Probability Updates Service (tab5_maj_probabilites)
This service handles UV index, frost probability, and snow probability updates.

#### Input Parameters
- `uv`: UV index value (integer)
- `gel`: Frost probability percentage (integer)
- `neige`: Snow probability percentage (integer)

#### Processing Logic
```mermaid
flowchart TD
Start([Service Entry]) --> ConvertValues["Convert String Values to Integers"]
ConvertValues --> UpdateSnowProb["Update Global Snow Probability"]
UpdateSnowProb --> CheckSnowLevel{"Snow Probability >= 5%?"}
CheckSnowLevel --> |Yes| ShowSnowIcon["Show Snow Icon with Warning Color"]
CheckSnowLevel --> |No| CheckHumidity["Check Current Humidity"]
CheckHumidity --> GetHumidityColor["Get Humidity-Based Color"]
GetHumidityColor --> ShowRainIcon["Show Rain Icon with Appropriate Color"]
ShowSnowIcon --> End([Service Complete])
ShowRainIcon --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:281-304](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L304)

#### UI Integration
- Conditional icon display based on snow probability threshold
- Dynamic color assignment for rain prediction indicator
- Integration with humidity-based color schemes

**Section sources**
- [tab5-api-logic.yaml:281-304](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L281-L304)

### Current Weather Service (tab5_maj_meteo_actuelle)
This service updates current weather conditions including temperature, humidity, and weather condition codes.

#### Input Parameters
- `condition`: Weather condition code (string)
- `temperature`: Current temperature (string, converted to float)
- `humidite`: Current humidity percentage (string, converted to float)

#### Processing Flow
```mermaid
flowchart TD
Start([Service Entry]) --> CheckComponents["Check Required UI Components"]
CheckComponents --> UpdateHumidity["Update Global Humidity Value"]
UpdateHumidity --> CheckSnowCondition{"Snow Probability < 5%?"}
CheckSnowCondition --> |Yes| ApplyHumidityColor["Apply Humidity-Based Color"]
CheckSnowCondition --> |No| MaintainSnowDisplay["Maintain Snow Display"]
ApplyHumidityColor --> End([Service Complete])
MaintainSnowDisplay --> End
```

**Diagram sources**
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)

#### Visual Updates
- Humidity-based color application to rain prediction indicator
- Integration with snow probability logic
- Conditional color application based on weather context

**Section sources**
- [tab5-api-logic.yaml:305-320](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L305-L320)

### Rain Intensity Service (tab5_maj_pluie_1h)
This service provides real-time rain intensity visualization with 9 time slots showing precipitation levels.

#### Input Parameters
- `index_5mn`: Time slot index (0-8) representing 5-minute intervals
- `intensite`: Rain intensity level (French strings)

#### Intensity Levels
- "Pluie faible": Light rain (~25% height)
- "Pluie modérée": Moderate rain (~50% height)  
- "Pluie forte": Heavy rain (~75% height)
- "Pluie très forte": Extreme rain (100% height)

#### Visualization Logic
```mermaid
flowchart TD
Start([Service Entry]) --> ValidateIndex["Validate Time Slot Index (0-8)"]
ValidateIndex --> MapIntensity["Map Intensity to Height and Color"]
MapIntensity --> FindTarget["Find Target UI Element"]
FindTarget --> UpdateBar["Update Bar Height and Background Color"]
UpdateBar --> CheckAllBars["Check All 9 Bars"]
CheckAllBars --> SetRainFlag["Set has_rain Flag Based on Activity"]
SetRainFlag --> End([Service Complete])
```

**Diagram sources**
- [tab5-api-logic.yaml:323-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L371)

#### UI Components
- 9 vertical bars representing 5-minute intervals
- Dynamic height adjustment based on rain intensity
- Color-coded background indicating severity levels
- Global rain activity detection across all time slots

**Section sources**
- [tab5-api-logic.yaml:323-371](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L323-L371)

## Dependency Analysis
The weather services have well-defined dependencies and relationships:

```mermaid
graph LR
subgraph "Services"
Hourly["Hourly Forecast"]
Daily["Daily Forecast"]
Alerts["Meteo-France Alerts"]
Probabilities["Probability Updates"]
Current["Current Weather"]
Rain["Rain Intensity"]
end
subgraph "Shared Components"
UI_Update["UI Update Functions"]
Color_Scheme["Color Scheme System"]
Animation_System["Animation System"]
end
subgraph "External Dependencies"
HA_Automation["Home Assistant Automation"]
Weather_API["Weather Data Sources"]
Calendar_API["Calendar Integration"]
end
Hourly --> UI_Update
Daily --> UI_Update
Alerts --> UI_Update
Probabilities --> UI_Update
Current --> UI_Update
Rain --> UI_Update
UI_Update --> Color_Scheme
UI_Update --> Animation_System
HA_Automation --> Hourly
HA_Automation --> Daily
HA_Automation --> Alerts
HA_Automation --> Probabilities
HA_Automation --> Current
HA_Automation --> Rain
Weather_API --> HA_Automation
Calendar_API --> Daily
```

**Diagram sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [automations_examples.yaml.example:47-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L47-L295)

**Section sources**
- [tab5-api-logic.yaml:41-78](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L41-L78)
- [automations_examples.yaml.example:47-295](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/HomeAssistant_Config/automations_examples.yaml.example#L47-L295)

## Performance Considerations
The weather services are optimized for efficient operation on embedded hardware:

### Memory Management
- Stack-based buffer allocation for payload processing (avoiding heap fragmentation)
- Maximum payload size limits (2048 bytes) to prevent memory overflow
- Efficient string parsing without temporary object creation

### UI Optimization
- Conditional animation triggering only when content actually changes
- Staggered animations to reduce rendering load
- Reuse of existing UI components rather than recreation

### Network Efficiency
- Bulk data transmission reducing network overhead
- Push-only architecture minimizing polling
- Delay mechanisms to prevent TCP socket saturation

## Troubleshooting Guide

### Common Issues and Solutions

#### Payload Too Long Errors
**Symptom**: Logs show "Payload trop long" errors
**Cause**: Exceeding 2048-byte limit for bulk forecast data
**Solution**: Reduce payload size by limiting data fields or splitting into smaller chunks

#### Missing UI Components
**Symptom**: Services execute but no visual changes occur
**Cause**: UI components not yet initialized or null pointers
**Solution**: Ensure proper initialization sequence and check component availability

#### Incorrect Data Display
**Symptom**: Weather data shows incorrectly formatted or missing information
**Cause**: Malformed payload structure or incorrect field mapping
**Solution**: Verify payload format matches expected structure exactly

#### Animation Issues
**Symptom**: Weather icons not animating properly
**Cause**: Animation suppression flags or timing conflicts
**Solution**: Check animation state and ensure proper sequencing

### Debugging Techniques
- Enable detailed logging in ESPHome configuration
- Monitor payload sizes and parsing results
- Use Home Assistant developer tools to test service calls
- Check LVGL component initialization status

**Section sources**
- [tab5_custom.cpp:341-344](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L341-L344)
- [tab5_api_logic.yaml:46-47](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-api-logic.yaml#L46-L47)

## Conclusion
The weather services provide a comprehensive solution for displaying weather information on the Tab5 device. The architecture ensures reliable data processing, efficient resource usage, and responsive user interface updates. By following the documented payload formats and integration patterns, developers can create robust weather monitoring solutions that leverage the full capabilities of the ESPHome ecosystem.

The system's design emphasizes reliability through input validation, graceful error handling, and performance optimization suitable for embedded environments. The modular approach allows for easy extension and maintenance while maintaining compatibility with existing Home Assistant integrations.