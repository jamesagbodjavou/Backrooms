# The Backrooms

A first-person liminal horror game that runs in the browser. You fall through the floor of your own house and land in the Backrooms: fifteen floors of yellow offices, looping classrooms, a candle factory, a painted field, a mirrored copy of your home and flooded pool halls. Something hunts you on every floor.

## Play

Open `index.html` in a modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. three.js is bundled in `lib/`, so the game works offline. It falls back to a CDN if that file is missing.

## Modes

- **Survival** (default): no fighting. Each floor gives you a randomized scavenger hunt. Complete it and the exit opens. Hide, listen, manage your battery and supplies, and solve each floor's puzzles.
- **Classic**: the original combat game, with weapons, chests, bosses, the Analog Killer and the playable Entity.

## Floors

| Floor | Place | Special |
|---|---|---|
| 1, 2, 4, 10 | The Lobby | Yellow wallpaper. Floor 2 and 10 have the storage closet, and 4 and 10 have the elevator |
| 3, 7 | The Looping Classrooms | Every door says 104, and some loop back on themselves. Floor 7 has the elevator |
| 5, 9 | The Candle Works | A dark factory full of candles. Your light matters here, and it gives you away |
| 6 | The Painted Field | Sky and grass painted on the walls. Some doors are painted on. One is not |
| 8 | The Mirror House | Your house, flipped, on an empty street. Pictures, lamps, streetlights and parked cars change when you look away |
| 11–15 | The Pool Rooms | Tile and water. Fall in and you drown |

### Impossible places

- **The storage closet** looks like a small yellow-wallpaper box from outside. Inside, it is an endless stairwell. The landing signs count down. Find the storage key on the floor written on the closet door, then climb back up. The signs do not always agree with the number of flights you climbed.
- **The elevator** needs power from the fuse box. Its buttons do not match the floors. One goes down, one goes down two, the lit one drops you back on this floor with the hallways moved, one opens onto the stairwell, and the rest clunk loudly and draw it to you. A maintenance note on that floor tells you which button is real.

## What hunts you

| Floors | Creature | How it hunts |
|---|---|---|
| Lobby | The Bacteria | Rises from mold, stalks, scans and then lunges. Floor 10 has the Light Eater instead |
| Lobby, floor 10 | The Light Eater | Frozen while the lights are on. It moves fast whenever they flicker out |
| Classrooms | The Substitute | Moves only when you are not looking at it |
| Candle Works | The Wick | Crawls on the ceiling and drops when it is close. Shine your light at it and it backs off |
| Painted Field | The Painter | Slow, but once it sees you it skips ahead toward you |
| Mirror House | You | Something wearing your face. It appears when you are ready to leave |
| Pool Rooms | The Smiling Drowned | Wades through the water after you |

Every floor also has its own background sound. You will hear hum, chalk, crackling wax, wind and birds that sound wrong, a ticking clock, or dripping water.

## Mechanics

- **Scavenger hunts**: the items and places each floor asks for change every run, so no route can be memorized.
- **Hiding**: press `H` at a locker. If it saw you get in, it will come for you. Hold `Space` to hold your breath when it is close.
- **Noise**: walking is quiet and sprinting is not. Bottles (`B`) shatter where they land and pull it away from you.
- **Scanner** (`G`): shows what you need, the stalker and which figures are mimics, for a few seconds. Everything on the floor hears the ping.
- **Radio** (`V`): the static ticks faster near objectives and anomalies. It also makes a sound the stalker can hear.
- **Light** (`L`): your flashlight uses battery, and it lets the stalker see you from farther away.
- **Supplies**: batteries, almond water (`Z` to drink), bottles.
- **Mimics**: some figures in the dark are survivors who answer when you call out and give you supplies. Others only repeat you. Some phone calls come from callers whose names are not quite right. They will send you toward the thing that is hunting you.

## Controls

| Key | Action |
|---|---|
| `WASD` | Move |
| `Shift` | Sprint (loud) |
| `Ctrl` | Jump |
| Mouse, or `Q` and `E` | Look |
| `H` | Use, hide or leave |
| `Space` | Hold your breath. In Classic mode it attacks |
| `G` / `V` / `L` | Scanner, radio and flashlight |
| `B` / `Z` | Throw a bottle or drink almond water |
| `F` | Class special |
| `C` | Answer the phone |
| `1`–`3` | Switch character |
| `I` | Items |
| `Esc` | Menu |

Touch devices get an on-screen stick and buttons.

## Development

All of the game is in `index.html`. Open it with `?debug` to get `window.__br(code)`, which evaluates code inside the game's scope. For example, `__br("startLevel(8)")`.
