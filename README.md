# MIZUNO // MK3 — Pop-Surrealist Web MIDI Sequence Launcher & Controller

> **Pastel-goth candy-horror meets tactile grid sequencing.** A zero-dependency, single-file Web MIDI sequence launcher and step editor engineered specifically for the **Novation Launchpad Mini MK3**, styled after the psychedelic pop-surrealism of ** Mizuno**.

---
##Demo

https://youtu.be/jKZNBY3Yhlw

——-

## ✨ Features

- ** Mizuno-Inspired Visual Interface**
  - High-contrast **ink outlines (`#19091C`)**, candy-pastel gradients, halftone dot textures, dripping gloss header accents, and bespoke SVG pop-surrealist mascot art.
  - Responsive 8×8 tactile pad matrix that mirrors your hardware controller in real time.

- **🎛️ Full Bi-Directional Novation Launchpad Mini MK3 Integration**
  - Automatically detects and connects to `LPMiniMK3 MIDI` / `LPMiniMK3 DAW` ports via the **Web MIDI API**.
  - Sends the official MK3 **Programmer Mode SysEx handshake** (`F0 00 20 29 02 0D 0E 01 F7`) on connection.
  - **Full Hardware RGB LED Feedback** via SysEx (`F0 00 20 29 02 0D 03 ... F7`), including:
    - Dimmed palette colors for armed/idle clips
    - Bright saturated colors for playing sequences
    - Native hardware flashing (`type 0x01`) for bar-quantized queued clips
    - Real-time white note-hit flashes synced to active sequence steps
    - BPM-synced pulsing **Novation Logo LED** (`CC 99`)

- **🎹 Per-Row Independent MIDI Routing & Channels**
  - Each of the **8 track rows** (`01. Acid Drool` through `08. Sugar Choir`) features its own:
    - **MIDI Output Target** selector (route individual rows to different hardware synths, USB-MIDI interfaces, IAC/virtual buses, or the built-in synth)
    - **MIDI Channel (`CH 1–16`)** selector
    - **Routing Mode**: `EXT MIDI`, `INTERNAL` (Web Audio), or `DUAL` (layered hardware + internal synth)
    - Dedicated **Mute (`M`)** and **Stop (`■`)** controls

- **🔄 Dual Grid Modes (Clip Matrix ↔ 16-Step Sequencer)**
  - **Clip Matrix Mode (`8×8`)**: Launch up to 8 pattern variations per synth track with bar-quantized switching (`1 Bar` or `Immediate`).
  - **16-Step Editor Mode**: Edit any selected track's 16-step pattern directly on the top two rows (`1–8` and `9–16`) of the Launchpad or web grid while watching the live playhead sweep across the pads.

- **🔊 Built-in Multi-Timbral "Sugar-Synth" Engine**
  - Zero-setup Web Audio API synthesizer with 8 distinct voice presets (`Acid Saw`, `Bubble Bass`, `Candy Bell`, `Velvet Pad`, `Sugar Kick`, `Glitch Snare`, `Kawaii Hat`, `Choir Vox`) so you can jam immediately without external gear.

---

## 🛠️ Hardware Mapping (Launchpad Mini MK3)

| Control | MIDI Message | Function |
| :--- | :--- | :--- |
| **8×8 Main Pads** | `Note 11–88` | Launch clips (Matrix Mode) or toggle steps `1–16` (Step Edit Mode) |
| **Up / Down** | `CC 91` / `CC 92` | Select active track row (`01–08`) |
| **Left / Right** | `CC 93` / `CC 94` | Select active clip slot (`1–8`) |
| **Session** | `CC 95` | Toggle **Clip Matrix Mode** vs. **16-Step Editor Mode** |
| **Drums** | `CC 96` | Toggle **Bar Quantize (`1 BAR`)** vs. **Immediate (`IMM`)** launch |
| **Keys** | `CC 97` | **Play / Stop** global transport |
| **User** | `CC 98` | **MIDI Panic** (All Notes Off across all ports & channels) |
| **Right Scene Buttons** | `CC 89, 79 ... 19` | Stop active clip on the corresponding row (`01–08`) |
| **Novation Logo** | `CC 99` | Quarter-note beat pulse indicator |

---

## 🚀 Getting Started

### Prerequisites
- A Chromium-based browser with **Web MIDI API** support (**Google Chrome**, **Microsoft Edge**, **Brave**, or **Opera**). *(Note: Safari and Firefox require extensions or flags for Web MIDI).*
- *(Optional)* A **Novation Launchpad Mini MK3** connected via USB, plus any external hardware or virtual MIDI synthesizers.

### Quick Start
1. **Clone or download** the repository:
   ```bash
   git clone [https://github.com/your-username/mizuno-mk3-sequencer.git](https://github.com/your-username/mizuno-mk3-sequencer.git)
   cd mizuno-mk3-sequencer
