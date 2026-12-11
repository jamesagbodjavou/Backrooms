<h1 align="center">The Backrooms</h1>

<p align="center">A first-person horror game that runs in the browser.</p>

<p align="center">
  <img alt="Version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-e6d97a?style=flat-square">
  <img alt="Runs in the browser" src="https://img.shields.io/badge/platform-browser-3a3418?style=flat-square">
  <img alt="three.js r128" src="https://img.shields.io/badge/three.js-r128-000000?style=flat-square&logo=threedotjs">
  <img alt="Works offline" src="https://img.shields.io/badge/offline-ready-6fbf9a?style=flat-square">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/jamesagbodjavou/Backrooms/main?style=flat-square">
</p>

<p align="center">
  <img src="docs/screenshots/lobby.jpg" alt="The Bacteria standing at the end of a yellow Lobby corridor" width="100%">
</p>

You fall through the floor of your house and land in the Backrooms. There are fifteen floors, each with its own layout, sound and monster. In Survival mode you cannot fight back. Find what the floor asks for, stay out of sight and reach the exit.

> **Content warning:** sudden loud screams, flashing images and optional gore. Jumpscares, lethal jumpscares, gore and flashing can each be turned off in Settings.

## Contents

- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Modes](#modes)
- [Floors](#floors)
- [Monsters](#monsters)
- [Mechanics](#mechanics)
- [Sound and music](#sound-and-music)
- [Controls](#controls)
- [Development](#development)
- [Patch notes](#patch-notes)
- [Credits](#credits)

## Quick start

Everything the game needs is in this repository, including three.js and the music. There is no build step.

```bash
git clone https://github.com/jamesagbodjavou/Backrooms.git
```

```bash
cd Backrooms
```

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You can also open `index.html` directly from disk.

The game needs WebGL and Web Audio, which every current version of Chrome, Edge, Firefox and Safari supports. Phones and tablets get an on-screen stick and buttons.

## Screenshots

| | |
|:---:|:---:|
| <img src="docs/screenshots/classrooms.jpg" alt="The Looping Classrooms"> | <img src="docs/screenshots/candles.jpg" alt="The Candle Works"> |
| The Looping Classrooms | The Candle Works |
| <img src="docs/screenshots/field.jpg" alt="The Painted Field"> | <img src="docs/screenshots/mirror.jpg" alt="The Mirror House"> |
| The Painted Field | The Mirror House |
| <img src="docs/screenshots/pool.jpg" alt="The Pool Rooms"> | <img src="docs/screenshots/title.jpg" alt="Title screen"> |
| The Pool Rooms | Title screen |

## Modes

| Mode | Description |
|---|---|
| **Survival** (default) | No combat. Each floor gives you a random scavenger hunt, and finishing it opens the exit. Hide, listen, and manage your battery and supplies. |
| **Classic** | The original combat game, with weapons, chests, bosses, the Analog Killer and the playable Entity. |

## Floors

| Floor | Area | Notes |
|---|---|---|
| 1, 2, 4, 10 | The Lobby | Yellow wallpaper. Floors 2 and 10 have the storage closet. Floors 4 and 10 have the elevator. |
| 3, 7 | The Looping Classrooms | Every door says 104, and some corridors loop back on themselves. Floor 7 has the elevator. |
| 5, 9 | The Candle Works | A dark factory full of candles. Your light helps you see and helps it find you. |
| 6 | The Painted Field | Sky and grass painted on the walls. Some doors are painted on. One is real. |
| 8 | The Mirror House | Your house, flipped, on an empty street. Pictures, lamps, streetlights and parked cars change when you look away. |
| 11 to 15 | The Pool Rooms | Tile and water. If you fall in, you drown. |

### Special rooms

- **The storage closet** is a small room from the outside and an endless stairwell on the inside. The landing signs count down. Find the storage key on the floor written on the closet door, then climb back up. The signs do not always match the number of flights you climbed.
- **The elevator** needs power from the fuse box, and its buttons do not match the floors. One goes down one floor, one goes down two, the lit one drops you back on the same floor with the hallways rearranged, one opens onto the stairwell, and the rest clunk loudly and draw the monster to you. A maintenance note on that floor tells you which button is real.

## Monsters

| Floors | Monster | Behavior |
|---|---|---|
| Lobby | The Bacteria | Rises from mold, stalks, stops to scan, then lunges. |
| Lobby, floor 10 | The Light Eater | Frozen while the lights are on. Moves fast when they flicker out. |
| Classrooms | The Substitute | Moves only when you are not looking at it. |
| Candle Works | The Wick | Crawls on the ceiling and drops when it is close. Shining your light at it drives it back. |
| Painted Field | The Painter | Slow, but skips ahead toward you once it has seen you. |
| Mirror House | You | Something wearing your face. It appears when you are ready to leave. |
| Pool Rooms | The Smiling Drowned | Wades through the water after you. |

## Mechanics

- **Scavenger hunts.** The items and places each floor asks for change every run.
- **Hiding.** Press `H` at a locker. If the monster saw you get in, it will come for you. Hold `Space` to hold your breath when it is close.
- **Noise.** Walking is quiet and sprinting is not. A thrown bottle (`B`) shatters where it lands and pulls the monster toward the sound.
- **Scanner** (`G`). Shows what you need, where the monster is and which figures are mimics, for a few seconds. Everything on the floor hears the ping.
- **Radio** (`V`). The static ticks faster near objectives and anomalies. The monster can hear it too.
- **Flashlight** (`L`). Uses battery and lets the monster see you from farther away.
- **Supplies.** Batteries, almond water (`Z` to drink) and bottles.
- **Mimics.** Some figures in the dark are survivors who answer when you call out and give you supplies. Others only repeat what you say. Some phone calls come from callers whose names are slightly wrong, and they will send you toward the monster.

## Sound and music

All sound effects and each floor's ambience (hum, chalk, crackling wax, wind, a ticking clock, dripping water) are synthesized with the Web Audio API.

The music is mixed live from two recorded tracks:

- **The score** loops quietly under each floor, muffled as if through the walls. As the monster gets closer it gets louder and clearer.
- **Chase drums** start when the monster sees you, when the exit opens and when you are hunted as the monster. They speed up slightly as it closes in and fade out a few seconds after you lose it.
- **Stingers** play when the monster first spots you and when the exit opens.
- **Hiding** muffles everything. If the monster is right outside the locker, the music drops out and you only hear your heartbeat.

Music volume has its own slider in Settings, separate from the main volume.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| `Shift` | Sprint (loud) |
| `Ctrl` | Jump |
| Mouse, or `Q` and `E` | Look |
| `H` | Use, hide or leave |
| `Space` | Hold your breath. Attack in Classic mode. |
| `G` | Scanner |
| `V` | Radio |
| `L` | Flashlight |
| `B` | Throw a bottle |
| `Z` | Drink almond water |
| `F` | Class special |
| `C` | Answer the phone |
| `1` to `3` | Switch character |
| `I` | Items |
| `Esc` | Menu |

## Development

```
index.html          The whole game: markup, styles and script
lib/three.min.js    three.js r128, bundled for offline play
audio/music.js      The score and chase drums, as base64 MP3
docs/screenshots/   Images used in this README
```

Open the game with `?debug` in the URL to get `window.__br(code)`, which evaluates code inside the game's scope:

```js
__br("startLevel(8)")
```

The music is stored as base64 so it loads when `index.html` is opened from disk, where browsers block `fetch`. It starts loading when you start a run, so the title screen is not delayed. To replace a track, see the comment at the top of `audio/music.js`.

## Patch notes

### 0.0.1 (2026-12-11)

First numbered version. Everything already in the game (Survival and Classic modes, fifteen floors, per-floor monsters and ambience, phone layout) is the baseline.

**Music**

- Added a horror score that plays under every floor and reacts to how close the monster is.
- Added chase drums for when the monster sees you, when the exit opens and when you are the monster.
- Added two stingers: one when the monster spots you, and one when the exit opens.
- Hiding in a locker muffles the music. If the monster is right outside, the music cuts out.
- Music ducks during phone calls, jumpscares and the pause menu, and stops on death.
- Added a Music volume slider to Settings.
- Compressed the two source tracks from 4.9 MB to 1.4 MB of MP3 (1.9 MB once base64-encoded in `audio/music.js`).

**Other**

- The title screen shows the version number.
- Rewrote this README and added screenshots and patch notes.

## Credits

- [three.js](https://threejs.org/) r128, MIT License. See `lib/three.LICENSE`.
- Score: "Horror Music" by kiravale, via Pixabay.
- Chase drums: "Football Soccer Game Music" by BombinSound, via Pixabay.
