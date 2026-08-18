# Voice Assistant Controls

<cite>
**Referenced Files in This Document**
- [voice_assistant.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md)
- [assistant_popup.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml)
- [tab5-hardware.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml)
- [tab5-scripts.yaml](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml)
- [tab5_custom.cpp](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp)
- [screens.md](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md)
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
This document explains the voice assistant control interface on the Tab5 device, focusing on:
- Wake word activation (OK Nabu), microphone mute toggle, and conversation mode controls
- Visual feedback system for recording, processing, and response states
- Integration with the Wyoming protocol for local STT/TTS processing
- Popup interface for conversation history and rich responses
- Configuration options for wake word sensitivity, audio routing, and conversation mode settings
- Modal overlay system used for voice interactions and its integration with the main dashboard layout

The Tab5 operates as a local voice satellite for Home Assistant, performing wake-word detection on-device and streaming audio only when needed. It provides real-time visual feedback through UI icons and a full-screen modal popup that displays recognized requests and rich responses.

## Project Structure
The voice assistant spans several layers:
- UI components define the modal popup, buttons, and status indicators
- Hardware configuration wires the microphone, media player, and voice assistant callbacks
- Scripts manage state transitions, popup lifecycle, and synchronization
- Custom C++ logic centralizes LVGL updates and text formatting for responses
- Documentation describes pipeline behavior and user-facing modes

```mermaid
graph TB
subgraph "UI Layer"
A["assistant_popup.yaml<br/>Modal popup, controls, status"]
end
subgraph "Logic Layer"
B["tab5-scripts.yaml<br/>Popup open/close, sync, interrupt"]
C["tab5_custom.cpp<br/>LVGL helpers, markdown formatting"]
end
subgraph "Hardware Layer"
D["tab5-hardware.yaml<br/>mic, speaker, voice_assistant callbacks"]
end
subgraph "Home Assistant"
E["Wyoming STT/TTS pipeline<br/>Conversation agent"]
end
A --> B
B --> C
B --> D
D --> E
E --> D
D --> A
```

**Diagram sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-scripts.yaml:902-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L959)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

**Section sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5-scripts.yaml:902-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L959)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

## Core Components
- OK Nabu wake word activation:
  - The device runs an on-device wake-word model continuously; when detected, it starts the voice assistant pipeline and streams audio to Home Assistant.
  - Wake word can be toggled via a UI button in the popup and reflected by a switch entity.
- Microphone mute toggle:
  - Mute/unmute is controlled from the popup’s left panel; it sets a global mute flag and adjusts media player volume accordingly.
- Conversation mode controls:
  - Two modes are available: Home Assistant mode and Discussion/LLM mode. They are selectable via buttons in the popup and persisted via a Home Assistant select entity.
- Visual feedback:
  - The microphone icon color changes based on pipeline state (listening, processing, speaking, error).
  - Status labels update with contextual messages (e.g., “Listening…”, “Analysis…”, “Response”).
- Popup interface:
  - Full-screen modal shows “Your request” (STT result) and “Response” (text or rich content including tables and images).
  - Action bar includes mic start/stop, stop pipeline, and close.

**Section sources**
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [assistant_popup.yaml:102-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L102-L229)
- [assistant_popup.yaml:231-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L231-L363)
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)
- [tab5-scripts.yaml:902-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L959)

## Architecture Overview
The voice assistant integrates on-device wake-word detection with Home Assistant’s Wyoming-based pipeline:
- Wake-word detection runs locally using microWakeWord; no audio leaves the device during idle listening.
- Upon wake-word detection, audio is streamed over Wi-Fi to Home Assistant for STT (Whisper/Wyoming), intent processing (conversation agent), and TTS (Piper or cloud/Wyoming).
- Responses are played back via the ES8388 DAC and displayed in the popup.

```mermaid
sequenceDiagram
participant User as "User"
participant Device as "Tab5 Device"
participant HW as "ESPHome Voice Assistant"
participant HA as "Home Assistant"
participant STT as "Wyoming STT"
participant Agent as "Conversation Agent"
participant TTS as "Wyoming TTS"
participant Speaker as "ES8388 DAC"
User->>Device : Say "Okay Nabu"
Device->>HW : Wake-word detected
HW->>HA : Start voice session (stream audio)
HA->>STT : Transcribe audio
STT-->>HA : Text transcript
HA->>Agent : Process intent
Agent-->>HA : Response text / action
HA->>TTS : Synthesize speech
TTS-->>HA : Audio stream
HA->>Speaker : Play TTS
HW-->>Device : Update UI state (colors/status)
```

**Diagram sources**
- [voice_assistant.md:7-19](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L7-L19)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)

## Detailed Component Analysis

### Wake Word Activation (OK Nabu)
- Behavior:
  - The device continuously listens for the wake phrase using microWakeWord. When detected, it triggers the voice assistant pipeline and begins streaming audio to Home Assistant.
  - Wake word can be disabled via a UI toggle; when off, the device acts as manual push-to-talk only.
- Interrupting replies:
  - While TTS is playing, tapping the mic icon interrupts the current session and immediately restarts listening, enabling barge-in behavior.
- Secondary wake word:
  - A second model (“Stop”) is conditionally armed during specific actions (e.g., roller shutter movement) to provide immediate local control without network latency.

```mermaid
flowchart TD
Start(["Wake-word listener"]) --> Detect{"Wake word detected?"}
Detect -- No --> Idle["Continue listening"]
Detect -- Yes --> StartVA["Start voice assistant"]
StartVA --> Stream["Stream audio to HA"]
Stream --> Reply{"TTS playing?"}
Reply -- Yes --> TapMic{"Tap mic?"}
TapMic -- Yes --> Interrupt["Interrupt session + restart listen"]
TapMic -- No --> Continue["Continue reply"]
Reply -- No --> End(["Idle"])
```

**Diagram sources**
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [tab5-hardware.yaml:320-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L320-L393)
- [tab5-scripts.yaml:205-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L239)

**Section sources**
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [tab5-hardware.yaml:320-393](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L320-L393)
- [tab5-scripts.yaml:205-239](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L205-L239)

### Microphone Mute Toggle
- Location: Left panel of the assistant popup.
- Functionality:
  - Toggling mute sets a global mute flag and adjusts the media player volume to zero or restores previous volume.
  - Sync script updates UI icons to reflect mute state.
- Volume control:
  - Slider adjusts volume and unmutes automatically when changed.

```mermaid
flowchart TD
MuteBtn["Mute Button"] --> Check{"Is muted?"}
Check -- Yes --> Unmute["Set muted=false<br/>Restore volume"]
Check -- No --> Mute["Set muted=true<br/>Volume=0"]
Unmute --> Sync["Sync settings UI"]
Mute --> Sync
Sync --> End(["Updated"])
```

**Diagram sources**
- [assistant_popup.yaml:180-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L180-L229)
- [tab5-scripts.yaml:945-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L945-L959)

**Section sources**
- [assistant_popup.yaml:180-229](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L180-L229)
- [tab5-scripts.yaml:945-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L945-L959)

### Conversation Mode Controls
- Modes:
  - Home Assistant mode: Uses standard conversation agent for device control and automation.
  - Discussion/LLM mode: Routes to a lightweight LLM path optimized for chat and multi-turn conversations.
- Selection:
  - Buttons in the popup switch modes and highlight the active one.
  - Mode is persisted via a Home Assistant select entity and synchronized across sessions.

```mermaid
classDiagram
class AssistantMode {
+bool conversation_mode
+select entity "m5stack_tab5_home_assistant_hmi_assistant"
+switch_to(mode) void
}
class UIButtons {
+btn_assist_pipe_domo
+btn_assist_pipe_discu
}
class Scripts {
+tab5_set_assist_mode(discussion)
+tab5_assist_sync_settings()
}
UIButtons --> Scripts : "on click"
Scripts --> AssistantMode : "update mode"
AssistantMode --> UIButtons : "highlight active"
```

**Diagram sources**
- [assistant_popup.yaml:55-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L55-L100)
- [tab5-scripts.yaml:945-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L945-L959)
- [screens.md:469-473](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L469-L473)

**Section sources**
- [assistant_popup.yaml:55-100](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L55-L100)
- [tab5-scripts.yaml:945-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L945-L959)
- [screens.md:469-473](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L469-L473)

### Visual Feedback System
- States and colors:
  - Listening (green): Mic icon indicates active capture.
  - Processing (orange): Pipeline analyzing command.
  - Speaking (blue): TTS playback in progress.
  - Error (red): No result returned.
  - Idle (grey): Background wake-word listening.
  - Wake word disabled (dim grey): Detection switched off.
- Status labels:
  - Update with contextual messages such as “Listening…”, “Analysis…”, “Response”, “Ready”.

```mermaid
stateDiagram-v2
[*] --> Idle : "Wake word listening"
Idle --> Listening : "Wake word detected"
Listening --> Processing : "STT end"
Processing --> Speaking : "TTS start"
Speaking --> Idle : "End"
Processing --> Error : "No result"
Error --> Idle : "After delay"
Idle --> Disabled : "Wake word off"
Disabled --> Idle : "Wake word on"
```

**Diagram sources**
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)

**Section sources**
- [voice_assistant.md:85-99](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L85-L99)
- [tab5-hardware.yaml:408-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L408-L484)

### Popup Interface for Conversation History
- Layout:
  - Left panel: Settings (mode selection, wake word toggle, text size, mute/volume).
  - Right panel: “Your request” (recognized STT text) and “Response” (text, tables, images).
  - Bottom action bar: Mic button to start/stop, Stop button to interrupt, Close button.
- Rich responses:
  - Supports Markdown-like tables rendered in monospace font and images fetched via HTTP.
  - Image display is optional and hidden until loaded successfully.

```mermaid
graph TB
P["Popup Container"] --> L["Left Panel<br/>Settings"]
P --> R["Right Panel<br/>Request + Response"]
P --> A["Action Bar<br/>Mic / Stop / Close"]
R --> T["Text Label<br/>lbl_assist_response"]
R --> I["Image Widget<br/>assist_response_image"]
L --> W["Wake Toggle<br/>btn_assist_wake"]
L --> M["Mute/Vol<br/>btn_assist_mute + slider"]
L --> S["Mode Select<br/>btn_assist_pipe_*"]
```

**Diagram sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

**Section sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

### Modal Overlay System and Dashboard Integration
- Modal behavior:
  - Full-screen overlay with a scrim that closes the popup on tap.
  - Header includes title, icon, and close button.
  - Popup is animated open/close and brought to foreground.
- Integration:
  - Automatically opens in Discussion mode or when already open; otherwise, short commands do not obscure the dashboard.
  - Long-press on the mic area opens the popup manually regardless of mode.

```mermaid
sequenceDiagram
participant UI as "Dashboard UI"
participant Popup as "Assistant Popup"
participant Scripts as "Scripts"
UI->>Scripts : Open popup (long press or auto)
Scripts->>Popup : animate_popup_open()
Popup->>Popup : Show scrim, header, panels
UI->>Popup : Tap scrim or Close
Popup->>Scripts : Close popup
Scripts->>Popup : animate_popup_close()
```

**Diagram sources**
- [assistant_popup.yaml:1-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L37)
- [tab5-scripts.yaml:902-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L943)
- [screens.md:469-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L469-L478)

**Section sources**
- [assistant_popup.yaml:1-37](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L37)
- [tab5-scripts.yaml:902-943](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L943)
- [screens.md:469-478](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/screens.md#L469-L478)

## Dependency Analysis
- UI depends on scripts for state synchronization and popup lifecycle.
- Scripts depend on hardware callbacks to update UI and manage voice sessions.
- Hardware configuration wires microphone, media player, and voice assistant events to LVGL updates.
- Custom C++ provides centralized LVGL manipulation and text formatting.

```mermaid
graph LR
UI["assistant_popup.yaml"] --> Scripts["tab5-scripts.yaml"]
Scripts --> HW["tab5-hardware.yaml"]
Scripts --> Custom["tab5_custom.cpp"]
HW --> HA["Home Assistant (Wyoming)"]
HA --> HW
```

**Diagram sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-scripts.yaml:902-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L959)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

**Section sources**
- [assistant_popup.yaml:1-363](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L1-L363)
- [tab5-scripts.yaml:902-959](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-scripts.yaml#L902-L959)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [tab5_custom.cpp:401-423](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5_custom.cpp#L401-L423)

## Performance Considerations
- Wake-word CPU usage:
  - microWakeWord consumes approximately 5–8% CPU on ESP32-P4 at 400 MHz; remaining resources cover LVGL rendering, I2S handling, and Wi-Fi.
- Audio gain staging:
  - Prefer analog gain adjustments (ES7210 preamp) over digital gain to avoid noise amplification and clipping.
- Playback buffer:
  - Speaker buffer duration should remain at default to prevent audible gaps due to network hiccups during TTS streaming.
- Traffic pacing:
  - LVGL traffic pacing delays prevent large payload pushes from colliding with active audio streams.

[No sources needed since this section provides general guidance derived from referenced documentation]

## Troubleshooting Guide
- No wake-word detection:
  - Ensure wake word is enabled via the UI toggle and that the device is connected to Home Assistant.
- Poor transcription quality:
  - Adjust analog gain on the microphone preamp; avoid excessive digital gain.
  - Consider increasing noise suppression level if recognition degrades in noisy environments.
- Interruption issues:
  - Use the mic tap to interrupt TTS; verify that the interrupt script is executed and that the voice assistant stops correctly.
- Popup not opening:
  - In Home Assistant mode, short commands may not open the popup automatically; long-press the mic area to open manually.
- Image not displaying:
  - Check HTTP request timeout and image URL validity; errors will show a fallback hint.

**Section sources**
- [voice_assistant.md:23-40](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L23-L40)
- [voice_assistant.md:43-82](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/docs/voice_assistant.md#L43-L82)
- [tab5-hardware.yaml:395-484](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/tab5-hardware.yaml#L395-L484)
- [assistant_popup.yaml:288-303](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/blob/main/Tab5/ui_components/assistant_popup.yaml#L288-L303)

## Conclusion
The Tab5 voice assistant provides a robust, locally-driven interaction model with clear visual feedback and flexible configuration. Wake-word detection runs on-device, while STT/TTS leverage Home Assistant’s Wyoming pipeline for high-quality processing. The modal popup offers comprehensive controls and rich response visualization, integrating seamlessly with the dashboard layout. Proper audio gain staging and buffer management ensure reliable performance, while intuitive controls enable users to manage wake word, mute, and conversation modes effectively.