# Voice Assistant Overlay

<cite>
**Referenced Files in This Document**
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5-globals.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [tab5_custom.h](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h)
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
This document explains the voice assistant overlay popup on the Tab5 device, covering wake-word detection visualization, real-time pipeline status display, and markdown response rendering. It also documents discussion mode with LLM integration, audio capture visualization, conversation history management, Wyoming protocol integration for STT/TTS, local processing capabilities, configuration options, and troubleshooting guidance for audio pipeline issues.

## Project Structure
The voice assistant overlay is implemented as a full-screen modal UI component that integrates with ESPHome’s voice assistant pipeline and Home Assistant services. The key pieces are:
- UI layout and controls: assistant_popup.yaml
- Pipeline callbacks and hardware integration: tab5-hardware.yaml
- Scripts controlling popup lifecycle, settings sync, and voice actions: tab5-scripts.yaml
- Persistent globals (popup open state, text size): tab5-globals.yaml
- Markdown formatting and LVGL helpers: tab5_custom.cpp/.h
- Architecture and behavior overview: docs/voice_assistant.md

```mermaid
graph TB
subgraph "UI"
AP["assistant_popup.yaml"]
end
subgraph "ESPHome"
HW["tab5-hardware.yaml"]
SCR["tab5-scripts.yaml"]
G["tab5-globals.yaml"]
CPP["tab5_custom.cpp/.h"]
end
subgraph "Home Assistant"
HA["Voice Pipeline<br/>Wyoming STT/TTS"]
end
AP --> SCR
AP --> HW
SCR --> HW
SCR --> HA
HW --> HA
HW --> CPP
G --> SCR
G --> AP
```

**Diagram sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-scripts.yaml:902-919](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L919)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)

**Section sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [voice_assistant.md:7-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L20)

## Core Components
- Wake-word detection visualization: microphone icon color changes reflect pipeline states; status label updates per stage.
- Real-time pipeline status: status label transitions through listening, analyzing, responding, ready, error.
- Markdown response rendering: lightweight markdown formatting for tables and lists, monospace font, image support via online_image.
- Discussion mode with LLM: selectable mode toggles between standard HA agent and a “Discussion” path to an LLM engine.
- Audio capture visualization: I2S mic capture parameters and gain staging documented; UI reflects capture phases.
- Conversation history management: request text displayed in the popup; responses rendered with optional images; persistent text size preference.
- Wyoming protocol integration: ESPHome voice_assistant component streams audio to HA’s Voice pipeline (STT/TTS), returns audio to media_player.
- Local processing: microWakeWord runs on-device; rich responses can be pushed from HA but TTS playback is local.

**Section sources**
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [assistant_popup.yaml:231-304](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L304)
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [voice_assistant.md:43-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L82)

## Architecture Overview
The overlay coordinates user interactions and displays feedback while the ESPHome voice_assistant component manages the audio pipeline to/from Home Assistant.

```mermaid
sequenceDiagram
participant User as "User"
participant UI as "assistant_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HW as "tab5-hardware.yaml"
participant HA as "Home Assistant Voice Pipeline"
participant TTS as "Media Player"
User->>UI : Tap Mic / Wake Word
UI->>Scripts : tab5_assist_toggle / open/close
Scripts->>HW : start/stop voice_assistant
HW->>HA : Stream audio (Wyoming STT)
HA-->>HW : STT text + intent
HW->>UI : Update status & request text
HA-->>HW : TTS audio stream
HW->>TTS : Play TTS
TTS-->>HW : Announcing state
HW->>UI : Update status to Responding/Ready/Error
```

**Diagram sources**
- [assistant_popup.yaml:316-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L316-L363)
- [tab5-scripts.yaml:902-919](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L919)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)

## Detailed Component Analysis

### Wake-Word Detection Visualization
- Microphone icon color encodes current pipeline state: idle/listening, wake detected, processing, speaking, error/disabled.
- Status label mirrors these states with short messages (“Listening…”, “Analyzing…”, “Response”, “Ready”, “Error”).
- Wake word can be toggled via a switch; when disabled, the device acts as push-to-talk only.

```mermaid
stateDiagram-v2
[*] --> Idle : "Wake word listening"
Idle --> Listening : "Wake word detected"
Listening --> Processing : "STT end"
Processing --> Speaking : "TTS start"
Speaking --> Ready : "TTS end"
Processing --> Error : "Pipeline error"
Error --> Idle : "Reset"
Ready --> Idle : "Re-arm wake word"
```

**Diagram sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)

**Section sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)

### Real-Time Pipeline Status Display
- On_listening: set icon green, status “Listening…”, arm stop script.
- On_stt_end: set icon orange, status “Analyzing…”, populate request text, open popup if needed.
- On_tts_start: set icon blue, status “Response”, render default text response using selected font size.
- On_end: set icon grey, status “Ready”, wait until media stops, re-arm wake word if enabled.
- On_error: set icon red, status “Error”, delay then reset.

**Section sources**
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)

### Markdown Response Rendering
- Lightweight markdown formatter strips inline markers, converts headings and bullets, aligns table columns in monospace for readability.
- Response text is normalized to UTF-8, formatted, and applied to the response label with the chosen font size.
- Optional image support via online_image; download success hides hint and shows image; errors show a hint message.

```mermaid
flowchart TD
Start(["Receive response text"]) --> Normalize["Normalize UTF-8"]
Normalize --> Format["Format markdown:<br/>strip inline,<br/>align tables,<br/>convert bullets"]
Format --> ApplyFont["Apply selected font size"]
ApplyFont --> Render["Set label text"]
Render --> ImageCheck{"Image URL provided?"}
ImageCheck --> |Yes| Download["Download PNG via HTTP"]
ImageCheck --> |No| End(["Done"])
Download --> ShowImg{"Download success?"}
ShowImg --> |Yes| Show["Show image widget"]
ShowImg --> |No| Hint["Show 'Image unavailable' hint"]
Show --> End
Hint --> End
```

**Diagram sources**
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)
- [tab5-hardware.yaml:486-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L486-L513)

**Section sources**
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)
- [tab5_custom.h:507-530](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.h#L507-L530)
- [tab5-hardware.yaml:486-513](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L486-L513)

### Discussion Mode with LLM Integration
- Two modes: Home Assistant agent and Discussion/LLM mode.
- Mode selection stored in a global boolean; UI buttons highlight active mode.
- When Discussion mode is active or popup is open, incoming requests automatically open the overlay to show conversation context.

```mermaid
sequenceDiagram
participant UI as "assistant_popup.yaml"
participant Scripts as "tab5-scripts.yaml"
participant HW as "tab5-hardware.yaml"
participant HA as "Home Assistant"
UI->>Scripts : Set discussion mode
Scripts->>Scripts : Update conversation_mode global
Scripts->>UI : Sync settings (highlight active mode)
Note over Scripts,UI : Popup auto-open on request when discussion mode or popup open
```

**Diagram sources**
- [tab5-scripts.yaml:769-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L769-L803)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)

**Section sources**
- [tab5-scripts.yaml:769-803](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L769-L803)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)
- [voice_assistant.md:102-111](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L102-L111)

### Audio Capture Visualization and Configuration
- Capture format: 16 kHz, 16-bit mono via I2S.
- Gain staging emphasizes analog gain (ES7210 preamp) rather than digital amplification; noise suppression level tuned for Whisper compatibility.
- Auto gain configured at the pipeline level.

**Section sources**
- [voice_assistant.md:43-59](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L59)
- [tab5-hardware.yaml:395-407](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L407)

### Conversation History Management
- Request text (STT output) is displayed in the “Your request” area.
- Response text is shown in the “Response” area with optional image.
- Text size preference persists across sessions; UI buttons update font without losing content.

**Section sources**
- [assistant_popup.yaml:231-304](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L304)
- [tab5_custom.cpp:1561-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1561-L1593)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)

### Wyoming Protocol Integration and Local Processing
- ESPHome voice_assistant component streams audio to Home Assistant’s Voice pipeline (Wyoming STT/TTS).
- TTS audio is streamed back and played via the device’s media player.
- Wake-word detection runs locally on-device; rich responses can be pushed from HA but playback remains local.

**Section sources**
- [voice_assistant.md:7-20](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L20)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)

## Dependency Analysis
- UI depends on scripts to open/close popup and sync settings.
- Scripts depend on globals for state and on hardware callbacks for voice events.
- Hardware callbacks update UI directly and manage pipeline lifecycle.
- Markdown rendering depends on custom C++ utilities.

```mermaid
graph LR
UI["assistant_popup.yaml"] --> SCR["tab5-scripts.yaml"]
SCR --> G["tab5-globals.yaml"]
SCR --> HW["tab5-hardware.yaml"]
HW --> UI
HW --> CPP["tab5_custom.cpp/.h"]
```

**Diagram sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-scripts.yaml:902-919](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L919)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)

**Section sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-scripts.yaml:902-919](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L919)
- [tab5-globals.yaml:149-159](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-globals.yaml#L149-L159)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5_custom.cpp:1492-1593](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L1492-L1593)

## Performance Considerations
- Wake-word model consumes modest CPU; ensure headroom for LVGL, I2S, and Wi-Fi.
- Playback buffer duration should remain at defaults to avoid gaps during streaming.
- Traffic pacing prevents large UI pushes from colliding with active audio DMA.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No audio or pop on boot: verify amplifier enable sequence after backlight and media volume are set.
- Poor recognition quality: adjust analog gain on ES7210; keep digital gain_factor low; tune noise suppression cautiously.
- TTS gaps or stutter: ensure buffer_duration is not lowered; check Wi-Fi stability and network latency.
- Wake word not triggering: confirm wake word switch is ON; verify API connection before starting voice_assistant; check that wake word is armed after pipeline ends.
- Error state stuck: review on_error handler; ensure it resets icon and status after delay and re-arms wake word if enabled.

**Section sources**
- [voice_assistant.md:63-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L63-L82)
- [tab5-hardware.yaml:467-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L467-L484)

## Conclusion
The voice assistant overlay provides a clear, real-time interface for wake-word detection, pipeline status, and rich markdown responses. It integrates tightly with Home Assistant’s Voice pipeline via Wyoming protocols, supports both standard and discussion modes, and offers robust local processing with careful attention to audio quality and performance. Proper configuration and troubleshooting steps ensure reliable operation across varying environments.