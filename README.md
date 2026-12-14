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

The floors follow the Backrooms community canon: numbered levels you reach by no-clipping. When a floor's tasks are done, a wall starts to glitch. Walk into it to no-clip to the next level. Now and then you no-clip somewhere nobody has written down.

| Floor | Level | Notes |
|---|---|---|
| 1 | Level 0, The Lobby | Open mono-yellow rooms, wet carpet, low drop ceilings and the buzz of the lights. Almost nothing lives here, except the Bacteria. Has the storage closet. |
| 2 | Level 1, Habitable Zone | Concrete warehouse halls, fog, puddles and supply crates. Hounds and Smilers. |
| 3 | Level 2, Pipe Dreams | Narrow, hot pipe tunnels lit only by your flashlight. Smilers wait in the dark. |
| 4 | Level 3, Electrical Station | Brick tunnels, humming machinery and sparks. The Light Eater moves when the lights fail. Has the elevator. |
| 5 | Level 4, Abandoned Office | Empty cubicles. Facelings stand around and leave you alone. A Hound does not. Has the elevator and the storage closet. |
| 6 | Level 5, Terror Hotel | Red carpet, sconces and room numbers that repeat. Some doors loop back on themselves. Has the elevator. |
| 7 | Level 6, Lights Out | Total darkness. Your flashlight is the only light, and Smilers love light. |
| 8 | Level 7, Thalassophobia | Dark water everywhere, and something in it. |
| 9 | Level 8, Cave System | Rock caves. Something crawls on the ceiling. Has the storage closet. |
| 10 | Level 9, The Suburbs | Your house, flipped, on an empty street. Pictures, lamps, streetlights and parked cars change when you look away. |
| 11 | Level 10, Field of Wheat | A wheat maze under a grey sky. |
| 12 | Level Fun =) | Balloons, confetti and Partygoers. Do not join the party. |
| 13 | Level 37, The Poolrooms | Warm water and soft light, and nothing hunting you. Has the elevator. |
| 14 | Level !, Run For Your Life | Red emergency lights. The exit is open from the start, and something is right behind you. |
| 15 | Level 37, the deep end | The Poolrooms again, and this time something is in the water. |
| Sometimes | Level ??? | An unlisted level: the Looping Classrooms, the Candle Works or the Painted Field. |

### Special rooms

- **The storage closet** is a small room from the outside and an endless stairwell on the inside. The landing signs count down. Find the storage key on the floor written on the closet door, then climb back up. The signs do not always match the number of flights you climbed.
- **The elevator** needs power from the fuse box, and its buttons do not match the floors. One goes down one floor, one goes down two, the lit one drops you back on the same floor with the hallways rearranged, one opens onto the stairwell, and the rest clunk loudly and draw the monster to you. A maintenance note on that floor tells you which button is real.

## Monsters

| Where | Entity | Behavior |
|---|---|---|
| Levels 1 and 4 | Hound | Chases anything that runs. Walk, and break its line of sight. |
| Levels 1, 2, 6 and 8 | Smilers | A grin in the dark. Shine your light on one or run near it and it charges. Turn your light off and back away. |
| Levels 0, 2 and ??? | The Bacteria | Rises from mold, stalks, stops to scan, then lunges. |
| Level 3 | The Light Eater | Frozen while the lights are on. Moves fast when they flicker out. |
| Level 4 | Facelings | Faceless people who stand around. Harmless. |
| Level 5 | The Concierge | Moves only when you are not looking at it. |
| Level 8 | The Crawler | Crawls on the ceiling and drops when it is close. Shining your light at it drives it back. |
| Level 9 | Skin-Stealer | Something wearing your face. It appears when you are ready to leave. |
| Most levels | Skin-Stealers among the wanderers | Some people in the dark are real and answer you. Others only repeat you, then lunge. |
| Level 10 | The Scarecrow | Slow, but skips ahead toward you once it has seen you. |
| Level Fun =) | Partygoers | Yellow, smiling and fast. They want you to party. |
| Level ! | It | Faster than you can walk. Do not stop. |
| Levels 7 and 15 | The Smiling Drowned | Wades through the water after you. |
| Level ??? | The Substitute, the Wick, the Painter | The classroom, candle and painted-field hunters. |

## Mechanics

- **Scavenger hunts.** The items and places each floor asks for change every run.
- **Hiding.** Press `H` at a locker. If the monster saw you get in, it will come for you. Hold `Space` to hold your breath when it is close.
- **Footsteps and noise.** Every step makes a sound you can hear, and so can the monsters. Walking carries about 7 m, sprinting about 16 m. Hold `X` to sneak at half speed, which barely carries, or push the phone stick only a little. A thrown bottle (`B`) shatters where it lands and pulls the monster toward the sound.
- **Scanner** (`G`). Shows what you need, where the monster is and which figures are mimics, for a few seconds. Everything on the floor hears the ping.
- **Radio** (`V`). The static ticks faster near objectives and anomalies. The monster can hear it too.
- **Flashlight** (`L`). Uses battery and lets the monster see you from farther away.
- **Supplies.** Batteries, almond water (`Z` to drink) and bottles.
- **Hotbar and hands.** Eight slots along the bottom of the screen. Slot 1 is your bare hands: a jab, jab, hook combo that does real damage in both modes. Keep the rhythm and the third punch lands harder and knocks it back. In Survival, a hunter beaten to nothing collapses and drags itself to the far end of the floor, then comes back. The other slots hold weapons, flares, bottles and almond water. Pick a slot with `1` to `8`, the mouse wheel or a tap, then use it with `Space` or a click. New weapons and supplies fill empty slots by themselves. In Items, Equip puts a weapon in the selected slot. Right-click a slot to empty it. You can see your hands, sculpted down to jointed fingers, knuckles, nails and sleeve cuffs: the right holds whatever is selected, and the left always holds the flashlight. When you sprint, your arms pump in opposite rhythm, your head bobs harder and you lean into the run. Walking gives a gentler sway.
- **Chests.** Every level has loot chests, more in Classic. Press `H` at one and the camera leaves your hands for a short cinematic: the chest rattles, the lid creaks up, a beam of light rises, and weapon names spin above it before landing on your prize. The odds are Common 52%, Fine 30%, Rare 13%, Epic 4%, and the Analog Killer 1%, which gets a red-lightning reveal of its own. You can only own one Analog Killer. The weapon goes straight into your hotbar. In Survival, chest weapons stagger and wear out like crafted ones. `Space`, `Enter`, `H` or a click or tap skips ahead.
- **Crafting.** Every level has scrap metal, wire and duct tape lying around, and a crafting table. Press `H` at the table to build:

  | Item | Cost | What it does |
  |---|---|---|
  | Pipe Club | 3 scrap, 1 tape | Melee. In Survival: 6 uses, staggers for 2 s |
  | Rebar Spear | 4 scrap, 1 wire, 2 tape | Longer, stronger melee. In Survival: 8 uses, staggers for 2.6 s |
  | Nail Gun | 4 scrap, 2 wire | Ranged. In Survival: 10 shots, staggers for 1.6 s |
  | Pipe Shotgun | 6 scrap, 2 wire, 2 tape | Strongest. In Survival: 5 shots, staggers for 3.2 s, and the whole floor hears it |
  | Flare | 1 scrap, 1 wire | Throw with `T`. Blinds hunters near it and calms Smilers |
  | Battery Pack | 2 wire, 1 tape | +40% battery |

  The table also rebuilds the weapons from the original game, under **Original weapons**:

  | Item | Cost |
  |---|---|
  | Rusted, Wallpaper, Pipe, Mold, Carpet Slicer and Fluorescent Edge Katanas | 3 to 6 scrap, plus tape and sometimes wire |
  | Pistol, Revolver, MP5 SMG, Pump Shotgun, AK-47 and Sniper Rifle | 3 to 8 scrap, plus wire and tape |
  | Analog Killer | 12 scrap, 6 wire, 4 tape. You can only own one |

  Aim the Analog Killer at a monster and press `R`. In Classic it erases the monster. In Survival it throws the monster to the far end of the floor, stunned for 6 seconds. It recharges in 15 seconds.

  In Classic, crafted weapons are real weapons whose damage grows the deeper you are. In Survival they still cannot kill anything. A hit staggers the monster, every use makes noise, and they break after their last use.
- **Mimics.** Some figures in the dark are survivors who answer when you call out and give you supplies. Others only repeat what you say. Some phone calls come from callers whose names are slightly wrong, and they will send you toward the monster.

## Dying

When a monster kills you and Gore is on, you see it happen. Its face, then a massacre from the floor as claws come down from every side, then a view from above as it pulls your organs out one at a time, each one named: stomach, intestines, liver, kidneys, lungs and heart, the last one still beating. Then the floor, and what spreads across it. Press `Space`, `Enter` or `Esc` to skip. With Gore off in Settings you get a short version without any of it.

## Jumpscares

Random jumpscares build up before they hit. The sound drains to almost nothing, the lights die and your flashlight sputters for one to two seconds, and you never know how long. A quarter of the time nothing comes, and the real one arrives a few seconds later, once you have relaxed.

- **The hit:** a rising rush of noise, then a face that fills the screen in a fraction of a second. Its jaw stretches open, red and cyan ghosts split off it, the tape tears into sliding strips and frames stutter. A deep impact sits under the scream. Sometimes a single frame of text flashes first.
- **Behind you:** you are spun around to face it.
- **In the hallway:** a pale face hangs in the dark ahead for a moment, then is gone.
- **Afterwards:** about three seconds of ringing ears, a pounding heartbeat, a red pulse at the edges of the screen and a shaking picture.

### Legends

Some scares are folk legends, each with its own rule for surviving. The Surveyor tells you the lore the first time each one finds you.

| Legend | Origin | What happens | How to survive |
|---|---|---|---|
| El Silbón | Venezuela and Colombia | A whistle climbs do, re, mi, fa, sol, la, si. A loud whistle means he is far away. A faint one means he is right beside you, and then you hear him counting bones. | Hide in a locker before the counting ends. Otherwise he appears: impossibly tall, a hat, a sack of bones, and his face fills the screen. |
| La Llorona | Mexico | A woman weeping for her children, most often near water. Faint crying means she is close. | Do not turn around while you hear her. Keep walking and she fades. Turn, and she is there. |
| Kuchisake-onna | Japan | A woman in a surgical mask asks, "Am I pretty?" | Yes and No both end badly. Tell her she is average and she will not know what to do. |
| La Lechuza | Mexico and Texas | A witch who becomes an owl as big as a man, with a woman's face. You hear a baby crying somewhere in the dark. | Do not go toward the crying. Walk toward it and she swoops down on you. Keep your distance and she screeches over you and passes. |
| El Cucuy | Spain and Latin America | Sometimes, when you hide in a locker, something is already in there with you, breathing. | Get out within a couple of seconds. |
| The Banshee | Ireland | A long keening wail that means someone is about to die. | Drink almond water (`Z`) before the wailing ends. If you have none, a can turns up nearby. |
| The Kappa | Japan | In the Poolrooms, a water creature with a dish of water on its head rises from the floor and stares at you. | Bow deeply. It must bow back, the water spills from its head, and it loses its strength. Running or staring back ends badly. |

A legend's attack takes a quarter of your health. You can trigger each one from the owner panel's World tab.

Jumpscares can be turned off in Settings. "Reduce flashing and shaking" removes the strobing, tearing, colour split, stutter and shake but keeps the build-up and the sound.

## The chase and the atmosphere

**The exit chase.** When the way out opens, by finishing a floor's tasks, powering the elevator or killing the monster in Classic, everything on the floor comes for you. Three to six creatures crawl out of the dark behind you over a few seconds, depending on difficulty. The lights die one by one behind them. They jerk and shudder instead of walking, a little slower than your walk and a lot slower than your sprint, and each hit tears into you. Lockers will not save you, because there is no time to hide. When you reach the glitch in the wall, you stumble, sink into the floor, cut to black while the footsteps ring on, and drop into the next level from above.

**Camera and body**
- A camcorder's drift, even when you stand still.
- Hold `Tab` (or the BACK button) to look behind you. The edges of the picture blur while you do.
- Run out of stamina and you double over, staring at the carpet and breathing hard, while something might be coming.
- The closer it gets, the harder you breathe. At high panic your flashlight slips and flickers.
- VHS tracking bars and colour bleed roll across the picture when a creature comes into view, sees you or charges.
- Your own shadow trails a little behind you on the walls in dark levels, and now and then it is not standing the way you are.

**The building**
- Overhead lights die one by one down the hall toward you.
- A ceiling tile rattles, lifts and sags, as if something crawls above it.
- A doorway that was not there before appears behind you.
- A swivel chair spins and a wet floor sign tips over a second or two after you walk past.
- Wallpaper slowly bulges out and back like breathing. Sometimes the carpet ripples like water under your feet.
- Unplugged CRT TVs loop static, an eye, a hallway and a message. The first time you notice one, the camera holds on it a little too long, and it turns to face you.
- Some dead ends hold a room turned on its side, with carpet on the wall, lights on another wall and a door opening out of the floor.
- Hotel and office corridors have rows of doors. Most open onto a blank wall. One opens onto nothing, and if you step in, you fall to another part of the floor.

**Things that are not quite people**
- A dark figure far down a hallway glides toward you, shaking side to side, then is gone.
- Mannequins only move when you are not looking, in stiff, jerky steps.
- Stare at a Smiler too long and the picture starts to bend. It also starts to get interested.
- Hunters can melt into a dark puddle on the floor. The puddle only slides toward you while you are not looking at it, then rises out of the floor and attacks. Watch the floor.

## Owner panel

Press `` ` `` (or the Owner button) during a run. The first time, you set an owner code for this device. After that the code unlocks the panel. The code is stored as a hash in this browser and only keeps the panel from being opened by accident. It is not real security.

This is a single-player game with no server, so there are no other players to moderate. Everything in the panel acts on this game on this device:

| Tab | What it does |
|---|---|
| Creatures | Every monster and person in the level: go to, bring, spectate, take control (WASD moves it, Space bites), freeze, sit, jump, trip, make giant or tiny, kick, ban. Banned kinds stop spawning until unbanned. |
| You | God mode, flight (Space up, X down), noclip, invisible to monsters, infinite stamina, freeze, sit, jump, trip, size, speed, and teleport to the exit, the start or coordinates. |
| World | Gravity, environmental damage, freeze all monsters, let weapons kill in Survival, jump to any level or unlisted level, restart, next level, open the exit, start or end the chase, and trigger events (blackout, ceiling tile, new doorway, far figure, carpet ripple, fake phone call, jumpscare, puddle). |
| Effects | Rainbow trail, sparkles, a fire aura that staggers anything close, a meteor shower, and explosions where you look or on every monster. |
| Items | Give any weapon (including Owner's Wrath at 1,000,000 damage and the Analog Killer), give supplies, remove items. |
| Stats | Change level and XP, heal, set health, fill stamina, revive all characters, damage multiplier. |
| Spawn | Any monster, person, prop or pickup, where you look or at coordinates. |
| Server | Your rank (Player, VIP, Moderator, Admin, Owner), shown on your HUD, and on-screen announcements. |
| Logs | Every command, with time, rank, target and the reason you typed. |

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
| `X` | Sneak (hold) |
| `Z` | Drink almond water |
| `T` | Throw a flare |
| `Tab` | Look behind you (hold) |
| `` ` `` | Owner panel |
| `Backspace` | Stop spectating or controlling a creature |
| `F` | Class special |
| `C` | Answer the phone |
| `1` to `8`, mouse wheel | Pick a hotbar slot |
| `Shift` + `1` to `3` | Switch character |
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
