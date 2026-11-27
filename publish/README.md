# Quick Control

A lightweight top-of-screen quick control notch for Windows 10/11.  
Made by Roy.

## Requirements (Other PCs)

- Windows 10 (19041+) or Windows 11 (x64)
- [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

If Windows asks to install `.NET Desktop Runtime` on launch on another PC, install the **Desktop Runtime** (not only the base runtime) and launch `QuickControl.exe` again.

## Quick Start

1. Run `QuickControl.exe` from the `publish` folder (or build from source with `dotnet publish -c Release -o publish`).
2. Hover or click the top pill to open all 7 cards:
   - **Home (Time & Date / Media)** — clock, focus timer (`5m–60m`), screen snip, album art & audio device switcher
   - **Jax AI** — companion chat powered by your choice of `agy` (Gemini/Antigravity), `claude`, or `codex` CLI + live usage meter
   - **Clipboard** — 4-slot live clipboard history (`Ctrl + Alt + 1–4`) with image preview
   - **Quick Tools** — mic mute toggle, screen snip (`Ctrl + Alt + S`), Ask Jax snip, color eyedropper, notes, Wi-Fi, Bluetooth, Night Light
   - **System** — CPU, GPU, RAM, disk, network speed, battery & temperatures
   - **Weather** — current conditions, hourly outlook & city selector (Open-Meteo)
   - **Calendar** — monthly calendar, Indian gazetted holidays & optional iCal feed sync

## Hotkeys

- `Ctrl + Alt + Space` — Toggle Jax AI panel
- `Ctrl + Alt + S` — Screen Snip to clipboard
- `Ctrl + Alt + D` — Toggle Do Not Disturb
- `Ctrl + Alt + 1–4` — Load Clipboard slot 1–4
