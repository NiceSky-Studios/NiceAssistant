# NiceAssistant

A lightweight, native macOS menu-bar voice assistant for hands-free control over **Roblox**, **Discord**, **Spotify**, **macOS System settings**, **Custom Macros**, **Calendar & Reminders**, and **Google**.

Built natively for macOS using Apple's on-device speech recognition—no Electron wrapper, no background server, and fast menu-bar access.

---

## Features

- **On-Device Speech Recognition & Wake Words:** Continuous low-latency listening with customizable global and per-service wake words (`jarvis`, etc.), contextual phrase biasing, and automatic sleep/wake recovery.
- **Smart Roblox Server Hopping:**
  - Auto-detects your active game (`placeId`) and current server (`gameInstanceId`) directly from local Roblox logs (`~/Library/Logs/Roblox/`).
  - Scans multiple pages (`nextPageCursor`, up to 600 servers) to match **balanced**, **full**, **near full**, **empty**, **near empty**, **low ping**, or **custom player counts** (`hop with 10 players`, `hop under 60 ping`).
  - Tracks recent server history so you can jump back (`hop back` / `previous server`) or copy the active `JobId` (`copy server id`).
  - Launches saved experiences, private server links/codes, and player deep links (`join user <id>` / `follow <player>`).
- **Discord Voice & Navigation Control:** Mute, deafen, hang up, toggle camera/screen share, jump to channels or DMs, start voice/video calls, and send messages hands-free.
- **Spotify & Media Control:** Play, pause, skip, adjust volume, toggle shuffle/repeat, save favorite tracks/playlists as voice shortcuts, and announce currently playing songs aloud.
- **macOS System, Window & Macro Automation:** Control volume, brightness, Dark Mode, Do Not Disturb, app launching/quitting, timers/alarms, notes/clipboard, Apple Calendar & Reminders, and multi-step click/keystroke macros.
- **Chained Voice Commands:** Combine up to 5 actions in a single utterance using `and`, `then`, or `and then` (for example: *"Jarvis hop full and mute discord"*).

---

## Requirements

- **macOS 12.0 (Monterey)** or later (Universal app for Apple Silicon & Intel Macs)

---

## Installation

1. Download **`NiceAssistant-v1.0.0.dmg`** from the [Releases](../../releases) page.
2. Open the `.dmg` and drag **NiceAssistant.app** into your **Applications** folder.
3. Launch **NiceAssistant** from **Applications** (if macOS warns that it is from an unidentified developer, right-click **NiceAssistant.app** → **Open**).

---

## First Launch & Permissions

Because NiceAssistant runs in the macOS menu bar and automates desktop apps, macOS will prompt for:

1. **Microphone** & **Speech Recognition** — required for voice command listening.
2. **Accessibility** — required for keyboard shortcuts, Discord controls, window management, and click/keystroke macros.
3. **Automation (Apple Events)** — required to control Spotify and open apps/links.
4. **Calendars & Reminders** *(optional)* — required only if using schedule or reminder voice commands.

Manage these anytime in **System Settings → Privacy & Security**.

---

## Quick Command Reference

| Service | Example Voice Commands |
| :--- | :--- |
| **Roblox** | `server hop` · `hop full` · `hop near full` · `hop empty` · `hop near empty` · `hop low ping` · `hop under 60 ping` · `hop with 10 players` · `hop back` · `copy server id` · `join user <id>` · `launch <game>` · `join private server <game>` |
| **Discord** | `open discord` · `mute discord` · `deafen discord` · `hang up` · `jump to <target> on discord` · `call <target> on discord` · `send on discord to <target> saying <msg>` |
| **Spotify** | `play` · `pause` · `next` · `previous` · `volume 40` · `louder` · `quieter` · `like this song` · `what's playing` · `save this as <name>` · `play <shortcut>` |
| **System** | `open <app>` · `quit <app>` · `dark mode on/off` · `do not disturb` · `system volume 50` · `mute mac` · `brightness up/down` · `lock mac` |
| **Macros & Productivity** | `run <macro>` · `set a timer for 10 minutes` · `remind me to <task>` · `what's on my calendar` · `google <query>` |
| **Chained & Assistant** | `hop full and mute discord` · `repeat last command` · `stop listening` · `open settings` |

---

## Configuration

Click the **NiceAssistant** icon in the macOS menu bar → **Settings…** (`⌘,`):

- **General:** Toggle listening, wake-word requirement, floating HUD overlay, spoken song readouts, silence pause delay, command cooldowns, and launch at login.
- **Wake Words:** Configure global wake words and per-service wake words.
- **Services:** Manage saved Roblox experiences/players and view recent server history, configure Discord targets, record custom macros, link Spotify, and customize system actions.
