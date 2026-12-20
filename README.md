# 🔥 AfterBurner

An After Burner–style arcade jet game with a synthwave aesthetic — shipped as **two standalone, zero-dependency HTML files**. Open one in a browser and fly.

| File | View |
|---|---|
| `afterburner.html` | **2D side-scroller** — classic horizontal arcade action |
| `afterburner3d.html` | **3D chase-cam** — pseudo-3D projection, fly over a neon grid |

No build step, no server, no assets. Each file is completely self-contained (canvas rendering + WebAudio synth SFX). Just download and open.

## 🎮 Controls

| Key | Action |
|---|---|
| **WASD / Arrows** | Fly |
| **SPACE** | Fire |
| **E** | Homing missile volley |
| **Q** | Barrel roll — dodge maneuver |
| **SHIFT** | Afterburner boost |
| **P** | Pause |
| **M** | Mute |
| **O** | Options |
| **ENTER** | Start / restart |

## ⚡ 5-Tier Power-Up System

Your jet charges power over time — and killing enemies drops glowing **P-cells** that charge it faster. Climb the tiers:

1. **SINGLE CANNON**
2. **TWIN CANNON**
3. **TRI-SPREAD**
4. **QUAD BARRAGE**
5. **OMEGA VULCAN**

Get hit and you lose hull; lose a ship and your power level drops. Survive, shred, and hold the top tier against the boss.

## ⚙️ Options & Difficulty

Press **O** in-game to open the options screen:

- **Invert Controls** — flip the up/down axis (great for stick pilots)
- **Difficulty** — EASY / NORMAL / HARD

| Difficulty | Enemy speed | Enemy fire rate | Enemy HP | Lives | Score multiplier | Spawn rate |
|---|---|---|---|---|---|---|
| **EASY** | ×0.72 | slower | ×0.7 | 5 | ×0.7 | more frequent |
| **NORMAL** | ×1 | normal | ×1 | 3 | ×1 | normal |
| **HARD** | ×1.28 | faster | ×1.35 | 2 | ×1.6 | sparser, tougher |

Options and your high score are saved in your browser (`localStorage`) — per game version.

## 🕹️ Running the game

Just open the file:

```text
afterburner.html    ← 2D side-scroller
afterburner3d.html  ← 3D chase-cam version
```

Or serve the folder and visit it:

```sh
python -m http.server
```

## 🛠️ Tech

- Vanilla HTML + Canvas 2D — no libraries
- Procedural synthwave visuals (gradient sky, scrolling grid, glow)
- Procedural audio via WebAudio oscillators — including a synthwave BGM step-sequencer (no sound files)
- ~800 lines per version, single file each

Have fun. Push your high score. 🚀