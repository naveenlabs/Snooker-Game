<div align="center">

<img src="Assets/banner.png" alt="Snooker Game: CM2030 Graphics Programming midterm" width="100%"/>

<br/>

[![Status: Complete](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Module](https://img.shields.io/badge/CM2030-Graphics%20Programming-1f6f43?style=for-the-badge)]()
[![Assessment](https://img.shields.io/badge/Assessment-Midterm-b9822a?style=for-the-badge)]()

[![p5.js](https://img.shields.io/badge/p5.js-1.4.1-ED225D?style=flat-square&logo=p5dotjs&logoColor=white)]()
[![Matter.js](https://img.shields.io/badge/Matter.js-0.18.0-4b5562?style=flat-square)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)]()
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=flat-square&logo=html5&logoColor=white)]()

**A full-size snooker table that runs in the browser.**<br/>
p5.js draws the table and Matter.js runs the physics. There are three practice layouts, plus my own extension: a timed, three-ball precision challenge.

[**🎬 Gameplay reel (55 s, 60 fps)**](Assets/gameplay-reel.mp4) •
[**📼 Full demonstration (5 min)**](Documentation/GP-Demonstration.mp4) •
[**▶ Play it**](#-run-it)

</div>

<br/>

## 🎱 The break

<div align="center">
<img src="Assets/hero-break.webp" alt="Placing the cue ball in the D, aiming, charging to full power and breaking the rack" width="94%"/>
<br/>
<sub>Mode 1: place the cue ball in the D, swing the cue around, charge the power to 0.90, then break. This is real gameplay, recorded frame by frame from the unmodified game.</sub>
</div>

## 🕹️ Four ways to play

| | |
|:---:|:---:|
| <img src="Assets/mode2.webp" alt="Mode 2: potting a red into the middle pocket" width="100%"/> | <img src="Assets/mode3.webp" alt="Mode 3: potting the pink, which re-spots" width="100%"/> |
| **Mode 2: Random reds.** All 15 reds are scattered and the colours stay on their spots. Here a red goes into the middle pocket. | **Mode 3: Random reds and colours.** Every ball is scattered. A potted colour goes back to its own spot, like the pink here. |

| Key | Mode | Layout |
|:---:|------|--------|
| <kbd>1</kbd> | **Standard rack** | 15 reds in a triangle, colours on their usual spots |
| <kbd>2</kbd> | **Random reds** | Reds placed randomly with no overlaps, colours on their spots |
| <kbd>3</kbd> | **Random reds & colours** | Every object ball placed randomly, with no overlaps |
| <kbd>4</kbd> | **Precision Snooker** ⭐ | My extension: a timed, three-ball challenge (below) |

## ⏱️ Mode 4: Precision Snooker

<div align="center">
<img src="Assets/mode4.webp" alt="Mode 4: potting yellow and then green into the designated pocket, with a power-up on the table" width="94%"/>
<br/>
<sub>The yellow goes into the glowing pocket. The designated pocket then moves on, and the green follows it. A <b>CUE</b> power-up spins on the table. The wait is sped up 10×.</sub>
</div>

<br/>

You have **180 seconds** to pot **yellow → green → brown**, and each one must go into the **designated pocket**, which is ringed in gold.

- 🎯 **The target moves.** The designated pocket moves to the next one every **30 seconds**, and the ball you need next has a pulsing ring around it.
- 🟥 **Three reds are hazards.** Touching or potting a red, potting out of order, or using the wrong pocket ends the game straight away.
- ⭐ **Power-ups** have a 1% chance per frame to spawn, last 10 seconds, and are collected by hitting them with the cue ball:

  | Power-up | Effect |
  |:---:|---|
  | **TIME** | Adds 15 seconds to the clock |
  | **MOVE** | Moves every red to a new random spot |
  | **CUE** | Pick the cue ball up and place it anywhere on the table, not just in the D |

The whole mode lives in its own file, [`mode4.js`](Project/mode4.js) (742 lines), with its own timer, HUD, power-up spawner and win/lose screens. None of the Mode 1–3 code had to change to add it.

## 🎯 Anatomy of a shot

<img src="Assets/shot-anatomy.png" alt="Five steps of a shot: place, aim, power, strike, physics" width="100%"/>

The strike is animated, not instant. Strength sets the length of the animation (10–30 frames). The first **67%** pulls the cue back up to **100 px**, and the last **33%** drives it through the ball. Only on the final frame does Matter.js receive the impulse: `force = strength × 0.012`, along the cue's angle.

## 🎮 Controls

| Action | Mouse | Keyboard |
|---|---|---|
| Place the cue ball | Move inside the D, then **click** | |
| Aim | Move the mouse | <kbd>←</kbd> <kbd>→</kbd> |
| Strength (0.1–0.9) | Scroll wheel | <kbd>↑</kbd> <kbd>↓</kbd> |
| Strike | **Click** | <kbd>Space</kbd> |
| Change mode | | <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd> |
| How-to-play overlay | | <kbd>I</kbd> |

<img src="Assets/instructions.png" alt="In-game instruction overlays for Modes 1–3 and Mode 4" width="100%"/>

## 🧪 Under the hood

| | |
|---|---|
| **Table** | 1220 × 610 px playing surface (2:1) in a 40 px wooden rim. Ball diameter = table height ÷ 36, pocket radius = 1.5 × ball radius |
| **Balls** | Matter.js circles: restitution `0.9`, friction `0.005`, air friction `0.01` |
| **Cushions** | Six static polygon bodies angled into the pocket mouths: restitution `0.9`, friction `0` |
| **Pockets** | A ball counts as potted once its centre is inside the pocket radius. Reds are removed, colours re-spot, and the cue ball goes back to the D |
| **Fouls** | Pot two colours with one shot and both re-spot, with an on-screen warning |
| **Collision log** | Every cue-ball contact is logged as `Cue-Red`, `Cue-Colour: <BALL>` or `Cue-Cushion` |
| **Rendering** | Gradient wooden rim, layered cushion shadows, glowing pockets and D, bevelled rail markers, balls that rotate with the physics body |

```mermaid
flowchart LR
    M["main.js<br/>constants · table geometry · colours"] --> S
    S["setupAndHelpers.js<br/>engine · cushions · pockets · ball layouts"] --> D
    D["drawAndRendering.js<br/>draw loop · pocketing · power bar · overlay"]
    I["inputAndCollisions.js<br/>mouse/keys · strike animation · collision log"] --> D
    D -->|gameState 4| M4["mode4.js<br/>timer · designated pocket · power-ups · win/lose"]
    S -.-> MJ[(Matter.js engine)]
    I -.->|applyForce| MJ
```

<details>
<summary><b>📁 Project structure</b></summary>

```
Snooker-Game/
├── Project/                     ← the game
│   ├── index.html
│   ├── main.js                  205 lines · constants and globals
│   ├── setupAndHelpers.js       254 lines · physics world and layouts
│   ├── drawAndRendering.js      546 lines · rendering and pocketing
│   ├── inputAndCollisions.js    384 lines · controls and cue strike
│   ├── mode4.js                 742 lines · Precision Snooker
│   └── libraries/               p5.js 1.4.1, Matter.js 0.18.0
├── Documentation/
│   └── GP-Demonstration.mp4     5-minute walkthrough
└── Assets/                      README visuals and the gameplay reel
```

</details>

## ▶ Run it

```bash
git clone https://github.com/naveenlabs/Snooker-Game.git
cd Snooker-Game/Project
python3 -m http.server 8000      # then open http://localhost:8000
```

Or just open `Project/index.html` in a browser. The libraries are bundled in `Project/libraries/`, so nothing needs installing and it works offline.

## 🎬 Video

- **[Gameplay reel](Assets/gameplay-reel.mp4)**: 55 seconds at 1080p and 60 fps, covering all four modes. It was rendered frame by frame from the game itself, so no frames are dropped.
- **[Full demonstration](Documentation/GP-Demonstration.mp4)**: the 5-minute coursework walkthrough of every mode, the physics, the collision logging and the Mode 4 extension ([also on Google Drive](https://drive.google.com/file/d/128rnCET-iymx92cSFB3T5KOheVKeMNB8/view?usp=sharing)).

## 👤 Author

**Dhanarasu Naveen** · BSc Computer Science (AI & Machine Learning), University of London (via SIM Singapore)

## 📝 License

Released under the [MIT License](LICENSE).

<div align="center">
<br/>
<sub>Built for <b>CM2030 Graphics Programming</b> (midterm) · BSc Computer Science, University of London</sub>
</div>
