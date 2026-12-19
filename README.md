<div align="center">

# BOMBASTIC

![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20Libs-2EA44F?style=for-the-badge)
![Renderer](https://img.shields.io/badge/Renderer-60%20FPS%20Diff%20%2B%20TrueColor-00E5FF?style=for-the-badge)
![Physics](https://img.shields.io/badge/Physics-240Hz%20Spring--Damper-FF8E26?style=for-the-badge)
![Audio](https://img.shields.io/badge/Audio-44.1kHz%20Real--Time%20PCM%20Synth-FF40C4?style=for-the-badge)
![Binary Mode](https://img.shields.io/badge/Binary%20Mode-Live%200%2F1%20Switch-3EF880?style=for-the-badge)

**A 2D action-arcade terminal game built from scratch in pure C++17 with zero external libraries, zero graphics engines, and zero external audio assets — running smoothly at 60 FPS inside the command line.**

</div>

---

## Overview

**BOMBASTIC** fuses three classic arcade genres into one seamless, high-intensity gameplay loop rendered entirely in the terminal:

1. **All-Terrain Vehicle Physics:** Drive the armed off-road **Rover-01** across infinite procedural slopes featuring independent two-wheel spring-damper suspension, mid-air pitch balancing, static brake-hold, fuel management, and hull durability.
2. **Classic Platformer (On-Foot Mode):** Eject from or board your vehicle at any moment with `E`. Run and jump across suspended platforms and green pipes, smash `[?]` blocks from underneath, stomp ground enemies for bounce chains, unlock laser Firewall Gates, and repair/flip your Rover.
3. **360° Turret Combat:** Command a 360-degree independent weapon turret (mounted on the Rover's roof or carried on foot) with 5 distinct upgrade tiers, **real physics weapon recoil**, risk-and-reward combat mechanics, and giant mini-boss battles.

---

## Standout Features

* **8.5-Second Cinematic Intro Cutscene:** Before entering the menu, the pilot drives Rover-01 from the left edge to 75% across the binary highway, shudders in an energy surge of `0`s and `1`s, transforms into a **combat Hyper-Jet**, and blasts vertically into the sky.
* **Animated Main Menu (`ASCII ↔ 0/1` Morphing Logo):** Deep cyber-twilight gradient background with an animated perspective horizon grid, subtle peripheral binary streams, telemetry header (Top Score & SFX status), and a 9-letter `bombastic` logo whose sweeping light beam alternates the entire title between **ASCII art** and **pure `0`/`1` binary**.
* **Live Dual Render Mode (`B`):**
  * **Hybrid Mode (Default):** 24-bit TrueColor terminal graphics with a smooth twilight sky gradient, natural grass/soil terrain embedded with world-locked `0`/`1` strata, a gapless *Inverse-Mapped* Rover-01, and a 5-row detailed on-foot pilot character.
  * **Pure `0`/`1` Binary Mode:** Press `B` at any moment to dynamically transform the entire game world (vehicle, character, terrain, enemies, and projectiles) strictly into binary `0` and `1` characters while preserving full color shading.
* **Minimalist Live Radar (`[ RADAR ]`):** Clean top-right minimap displaying upcoming terrain contours, digital void pits (`v`), locked Firewall Gates (`|`), enemies (`!`), boss (`B`), critical pickups (`F` fuel / `+` weapon chip), Rover (`R`), and the on-foot pilot (`M`).
* **Instant Menu Access:** Clickable **`[Q: MENU]`** button in the top-right HUD bar (also bound to the `Q` key) to return directly to the main menu during gameplay.
* **Real-Time Software Audio Synthesizer (Zero External Assets):** A dedicated multithreaded `44.1kHz` PCM synthesizer generating 30+ soft, ear-friendly sound effects on the fly (engine hum, jet transformation & launch, 5 unique weapon sounds, plasma ricochets, coins, jumps, repairs, explosions, boss alarms, and UI tones). Toggleable via Menu, Pause screen, or `M`.
* **Persistent Top 10 Leaderboard:** Automatically tracks and saves high scores, max distance, highest combo, and max weapon level to `data/bombastic_scores.dat`.

---

## Gameplay Mechanics

### 1. Vehicle & On-Foot Synergy
Exiting the Rover is a core strategic necessity rather than a gimmick:
* **Aerial Platforms, Pipes & `[?]` Blocks:** High-value pickups — Fuel `[F]`, Weapon Upgrade Chips `[+W]`, Repair Wrenches `[W]`, Medkits `[+]`, and Coins `[$]` — are placed on suspended platforms and inside `[?]` blocks unreachable by vehicle.
* **Firewall Gates:** Red binary laser barriers completely block the Rover's path. Eject with `E`, climb the platforming staircase, and step on (or shoot) the `[SWITCH]` terminal to disable the gate and continue driving.
* **Flip & Repair System (`Hold R`):** If the Rover flips upside-down (engine cuts out after 2 seconds) or its hull reaches `0%`, the pilot automatically ejects. Stand near the Rover and hold `R` to right and repair it (`2.0s` for 50% hull, or `0.7s` using a Wrench `[W]` for **100% hull restoration**).

### 2. Five-Tier Upgradeable Arsenal & Physics Recoil

| Tier | Weapon Name | Firing Pattern & Special Effect | Physics Recoil Impact |
| :---: | :--- | :--- | :--- |
| **Lv.1** | `BIT-PULSE` | Fast, accurate single-shot pulse | Light |
| **Lv.2** | `TWIN-STREAM` | High-velocity dual parallel bolts | Low |
| **Lv.3** | `TRI-SPREAD` | 3-way fan spread (ideal against aerial drones & mobs) | Medium |
| **Lv.4** | `RICOCHET PLASMA` | Heavy plasma orb with **2 terrain bounces** + splash AoE damage | **High** (useful for mid-air thrust & pitch control) |
| **Lv.5** | `01-HYPER BEAM` | Continuous piercing `0`/`1` laser (ignores shields) with `HEAT` gauge | **Very High** (continuous impulse) |

### 3. Risk & Reward System
* **Overdrive Combo (`x1` – `x5`):** Consecutive enemy kills without taking damage ramp up your score multiplier up to `x5` and boost weapon fire rate.
* **Weapon Drop Penalty:** Taking direct damage reduces your HP and drops your weapon by 1 level, launching a glowing `[+W]` chip into the air. Brave the danger and grab it within **4 seconds** to immediately reclaim your weapon tier.
* **On-Foot Risk Bonus (`2x`):** Without the Rover's armor your HP is directly exposed, so collecting coins and stomping enemies on foot awards **double points**.

### 4. Enemies & Mini-Boss
* **Bit-Goomba:** Ground patrollers along the slopes; defeat by shooting, ramming at high speed in the Rover, or stomping from above while on foot for a bounce + `2x` score.
* **Glitch-Drone:** Airborne cyber drones weaving in sine-wave patterns while firing aimed bolts.
* **Bunker-Turret:** Fortified ground units equipped with a **frontal energy shield** that deflects direct Lv.1–Lv.3 fire; eliminate them from above on foot, via Lv.4 terrain ricochets, or with the Lv.5 Hyper Beam.
* **`CORE-BREAKER` Mini-Boss (Every 1000m):** Locks the arena and unleashes 3-way (and enraged 5-way below 50% HP) projectile spreads. Defeating it rewards **100% Fuel**, hull repair, a Weapon Chip, coins, and a massive score bonus.

### 5. Game Over Conditions & Scoring Formula
A run ends when any of the following occurs:
1. Player **HP** reaches `0`.
2. Falling into a **Digital Void Pit**.
3. Running completely **out of fuel** and coming to a stop (a **10-second rescue countdown** begins, giving you a last chance to eject and grab a nearby `[F]` fuel canister on foot).

$$\text{Total Score} = (\text{Max Distance} \times 10) + \sum(\text{Enemy Base} \times \text{Combo} \times \text{Stomp Bonus}) + \text{Items \& Gates Bonus}$$

---

## Controls

| Input | Rover Mode (`ROVER`) | Platformer Mode (`ON-FOOT`) | Menus & Global |
| :--- | :--- | :--- | :--- |
| **`D` / `A`** | Gas / Full Brake-Stop (Hold `A`: Reverse) & Air Pitch | Run Right / Left | — |
| **`Space` / `W`** | — | Jump (Coyote Time & variable height) | Confirm / Navigate Up |
| **`E`** | Exit Rover into On-Foot Mode | Board Rover (when nearby) | — |
| **`R` (Hold)** | — | Flip & Repair Rover (when nearby) | Instant Retry on Game Over |
| **Mouse / Arrow Keys** | 360° Free Turret Aim | 360° Free Weapon Aim | Menu Navigation |
| **Left-Click / `J` / `Shift`** | Fire Weapon (with Recoil) | Fire Weapon (with Recoil) | — |
| **`B`** | Toggle `HYBRID` / `PURE 0/1` Mode | Toggle `HYBRID` / `PURE 0/1` Mode | Toggle Render Mode |
| **`M`** | Mute / Unmute Soft SFX | Mute / Unmute Soft SFX | Mute / Unmute Soft SFX |
| **`P` / `Esc`** | Pause Menu | Pause Menu | Back / Exit |
| **`Q` or Click `[Q: MENU]`** | Return to Main Menu | Return to Main Menu | Skip Intro (`Space`/`Enter`) |

---

## Architecture & Project Structure

The codebase enforces strict separation between platform-independent game logic (`world/`, `entities/`, `game/`) and a minimal Hardware Abstraction Layer (`src/core/`):

```text
Bombastic/
├── CMakeLists.txt                # Cross-compiler CMake build configuration
├── README.md                     # Project documentation & build guide
├── data/
│   └── bombastic_scores.dat      # Auto-generated Top 10 leaderboard storage
└── src/
    ├── main.cpp                  # Entry point & clean console signal handler
    ├── core/                     # Core Engine & OS Abstraction Layer (HAL)
    │   ├── Types.hpp             # Vec2 math, RGB palettes, Camera & constants
    │   ├── Input.hpp / .cpp      # Low-latency simultaneous keyboard + mouse input
    │   ├── Renderer.hpp / .cpp   # 60 FPS Diff Double-Buffer & Pure 0/1 renderer
    │   ├── Audio.hpp / .cpp      # Multithreaded 44.1kHz real-time PCM synth
    │   └── SaveSystem.hpp / .cpp # Persistent Top 10 score manager
    ├── world/                    # Procedural World Generation
    │   ├── Terrain.hpp / .cpp    # Harmonic slopes, void pits & twilight sky
    │   └── WorldObjects.hpp/.cpp # Platforms, pipes, [?] blocks, gates & pickups
    ├── entities/                 # Simulation, Physics & Combat Entities
    │   ├── Vehicle.hpp / .cpp    # 240Hz spring-damper Rover & Inverse Mapping
    │   ├── Player.hpp / .cpp     # On-foot platformer physics & vehicle repair
    │   ├── Weapon.hpp / .cpp     # 5-tier weapons, ricochet, laser & recoil
    │   ├── Enemy.hpp / .cpp      # 3 enemy archetypes + CORE-BREAKER boss
    │   └── Particle.hpp / .cpp   # Binary explosion sparks & floating combat text
    └── game/                     # State Machine & User Interface
        ├── Intro.hpp / .cpp      # 8.5s Rover-to-Jet cinematic intro cutscene
        ├── HUD.hpp / .cpp        # Status bars, top-right Radar & [Q: MENU] button
        ├── Menu.hpp / .cpp       # Animated ASCII ↔ 0/1 main menu, guide & pause
        └── Game.hpp / .cpp       # 60Hz fixed-timestep game loop & coordinator
```

### Key Engineering Highlights
* **Zero-Flicker, Zero-Tearing Terminal Rendering:** Implements **Double-Buffering + Cell-Level Diff Rendering** flushed in a single `WriteFile` syscall per frame, wrapped in **Synchronized Output (`\x1b[?2026h` / `\x1b[?2026l`)** with 24-bit TrueColor ANSI escape sequences.
* **Gapless Rotated Vehicle Rendering:** Instead of forward-plotting discrete characters that break apart at steep slope angles, **Rover-01** is rasterized via **Inverse Coordinate Mapping**, guaranteeing a solid, detailed silhouette at every pitch angle from `0°` to `360°`.
* **240Hz Sub-Stepped Suspension Physics:** Runs 4 physics sub-steps per 60Hz logic tick with near-critically damped spring-damper wheels, slope gravity compensation on brake, and an automatic `Settled` sleep lock to guarantee zero idle jitter.

---

## Build & Run Instructions

### Recommended Terminal Setup (For Best Visual Quality)
* Launch inside **Windows Terminal** (default on Windows 11).
* Press **`F11`** (or `Alt + Enter`) for fullscreen mode.
* Press **`Ctrl` + `-`** twice to shrink the font slightly; this increases the terminal grid resolution, making the terrain, the Rover, the pilot, and the radar significantly sharper.

---

### 1. Windows 10 / 11 (Native — Recommended)

#### Option A: Direct Compilation with MinGW-w64 / MSYS2 (`g++`)
Open **PowerShell** inside the `Bombastic` root folder and run:

```powershell
Stop-Process -Name bombastic -Force -ErrorAction SilentlyContinue
g++ -std=c++17 -O2 -Wall -Wextra -Isrc src/main.cpp src/core/Input.cpp src/core/Renderer.cpp src/core/SaveSystem.cpp src/core/Audio.cpp src/world/Terrain.cpp src/world/WorldObjects.cpp src/entities/Particle.cpp src/entities/Vehicle.cpp src/entities/Player.cpp src/entities/Weapon.cpp src/entities/Enemy.cpp src/game/Intro.cpp src/game/HUD.cpp src/game/Menu.cpp src/game/Game.cpp -luser32 -lwinmm -o bombastic.exe
.\bombastic.exe
```

#### Option B: Build with CMake (MinGW / Visual Studio / Ninja)
```powershell
cmake -B build
cmake --build build --config Release
```
Run the generated executable:
* Visual Studio / MSVC: `.\build\Release\bombastic.exe`
* MinGW / Ninja: `.\build\bombastic.exe`

#### Option C: Direct Compilation with MSVC (`cl`)
From **x64 Native Tools Command Prompt for VS**:
```cmd
cl /std:c++17 /O2 /EHsc /utf-8 /Isrc src\main.cpp src\core\Input.cpp src\core\Renderer.cpp src\core\SaveSystem.cpp src\core\Audio.cpp src\world\Terrain.cpp src\world\WorldObjects.cpp src\entities\Particle.cpp src\entities\Vehicle.cpp src\entities\Player.cpp src\entities\Weapon.cpp src\entities\Enemy.cpp src\game\Intro.cpp src\game\HUD.cpp src\game\Menu.cpp src\game\Game.cpp user32.lib winmm.lib /Fe:bombastic.exe
bombastic.exe
```

---

### 2. Linux & macOS

All simulation, terrain, entity, and UI modules (`world/`, `entities/`, `game/`, `Types.hpp`, `SaveSystem.cpp`) are written in **100% standard, portable C++17**. To keep zero third-party dependencies on the primary Windows target, the thin HAL (`Input.cpp`, `Renderer.cpp`, `Audio.cpp`) uses native Win32 APIs (`user32`, `winmm`).

#### Running on Linux (MinGW Cross-Compile + Wine)
```bash
# Install MinGW-w64 and Wine (Debian/Ubuntu):
sudo apt update && sudo apt install -y mingw-w64 wine

# Cross-compile from the project root:
x86_64-w64-mingw32-g++ -std=c++17 -O2 -static -Isrc \
  src/main.cpp src/core/Input.cpp src/core/Renderer.cpp src/core/SaveSystem.cpp src/core/Audio.cpp \
  src/world/Terrain.cpp src/world/WorldObjects.cpp \
  src/entities/Particle.cpp src/entities/Vehicle.cpp src/entities/Player.cpp src/entities/Weapon.cpp src/entities/Enemy.cpp \
  src/game/Intro.cpp src/game/HUD.cpp src/game/Menu.cpp src/game/Game.cpp \
  -luser32 -lwinmm -o bombastic.exe

# Run inside Wine console:
wineconsole bombastic.exe
```

#### Running on macOS
Install the toolchain via Homebrew (`brew install mingw-w64` and `brew install --cask wine-stable`) and run the same cross-compile command above, or execute `bombastic.exe` via CrossOver, Parallels, or VMware Fusion.

> **Native POSIX Porting Note:** Thanks to the isolated HAL design, natively porting BOMBASTIC to Linux or macOS without Wine only requires providing POSIX implementations for 3 files: `Input.cpp` (`termios` + SGR mouse), `Renderer.cpp` (`ioctl` + `write`), and `Audio.cpp` (ALSA/PulseAudio or CoreAudio). Zero changes are required to gameplay, physics, or rendering logic.

---

## Troubleshooting

| Issue | Cause & Quick Fix |
| :--- | :--- |
| **`ld.exe: cannot open output file bombastic.exe: Permission denied`** | A previous instance of `bombastic.exe` is still running in another window. Run `Stop-Process -Name bombastic -Force -ErrorAction SilentlyContinue` before recompiling. |
| **Colors or frame pacing look off in legacy `cmd.exe`** | Always run inside **Windows Terminal**, which natively supports 24-bit TrueColor, mouse reporting, and Synchronized Output. |
| **VS Code IntelliSense squiggles on `#include "core/..."`** | Add `"${workspaceFolder}/src"` to `includePath` in `.vscode/c_cpp_properties.json`. This only affects editor linting and does not impact compilation with `-Isrc`. |
| **Radar is hidden or layout looks cramped** | Recommended minimum terminal size is `100×30` cells. Maximize/fullscreen the terminal (`F11`) or zoom out with `Ctrl + -`. |

---

<div align="center">

**Crafted in pure C++17 — Built to run everywhere a terminal shines.**

</div>