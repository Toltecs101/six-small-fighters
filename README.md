# Six Small Fighters

Free pixel-art characters for side-view games. Six fighters, 26 looping animations, 315 frames.

![The six fighters side by side](cast-lineup.png)

**To download everything:** press the green **Code** button, then **Download ZIP**.

## The fighters

### Longyoke

A foundry hauler with burning hair and two pots of molten metal on a yoke.

<table>
<tr><td align="center"><img src="sprites/longyoke/longyoke-idle-preview.gif" width="150" alt="Longyoke, idle"><br>Idle</td><td align="center"><img src="sprites/longyoke/longyoke-walk-preview.gif" width="150" alt="Longyoke, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/longyoke/longyoke-run-preview.gif" width="150" alt="Longyoke, run"><br>Run</td><td align="center"><img src="sprites/longyoke/longyoke-pinwheel-preview.gif" width="150" alt="Longyoke, pinwheel"><br>Pinwheel</td></tr>
</table>

### Tallbow

A hare archer in a green hood.

<table>
<tr><td align="center"><img src="sprites/tallbow/tallbow-idle-preview.gif" width="150" alt="Tallbow, idle"><br>Idle</td><td align="center"><img src="sprites/tallbow/tallbow-walk-preview.gif" width="150" alt="Tallbow, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/tallbow/tallbow-run-preview.gif" width="150" alt="Tallbow, run"><br>Run</td><td align="center"><img src="sprites/tallbow/tallbow-lance-shot-preview.gif" width="150" alt="Tallbow, lance shot"><br>Lance shot</td></tr>
</table>

### Slabcrest

A plumed knight behind a shield the size of a door.

<table>
<tr><td align="center"><img src="sprites/slabcrest/slabcrest-idle-preview.gif" width="150" alt="Slabcrest, idle"><br>Idle</td><td align="center"><img src="sprites/slabcrest/slabcrest-walk-preview.gif" width="150" alt="Slabcrest, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/slabcrest/slabcrest-run-preview.gif" width="150" alt="Slabcrest, run"><br>Run</td><td align="center"><img src="sprites/slabcrest/slabcrest-wall-ram-preview.gif" width="150" alt="Slabcrest, wall ram"><br>Wall ram</td></tr>
</table>

### Broadclaw

A crab with one great claw that snaps like thunder.

<table>
<tr><td align="center"><img src="sprites/broadclaw/broadclaw-idle-preview.gif" width="150" alt="Broadclaw, idle"><br>Idle</td><td align="center"><img src="sprites/broadclaw/broadclaw-walk-preview.gif" width="150" alt="Broadclaw, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/broadclaw/broadclaw-run-preview.gif" width="150" alt="Broadclaw, run"><br>Run</td><td align="center"><img src="sprites/broadclaw/broadclaw-thunder-snap-preview.gif" width="150" alt="Broadclaw, thunder snap"><br>Thunder snap</td></tr>
</table>

### Reedshank

A heron duellist in a plum tailcoat who fights with a parasol.

<table>
<tr><td align="center"><img src="sprites/reedshank/reedshank-idle-preview.gif" width="150" alt="Reedshank, idle"><br>Idle</td><td align="center"><img src="sprites/reedshank/reedshank-walk-preview.gif" width="150" alt="Reedshank, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/reedshank/reedshank-run-preview.gif" width="150" alt="Reedshank, run"><br>Run</td><td align="center"><img src="sprites/reedshank/reedshank-needle-lunge-preview.gif" width="150" alt="Reedshank, needle lunge"><br>Needle lunge</td></tr>
<tr><td align="center"><img src="sprites/reedshank/reedshank-canopy-gale-preview.gif" width="150" alt="Reedshank, canopy gale"><br>Canopy gale</td></tr>
</table>

### Lowbell

A dormouse monk who lives inside a temple bell.

<table>
<tr><td align="center"><img src="sprites/lowbell/lowbell-idle-preview.gif" width="150" alt="Lowbell, idle"><br>Idle</td><td align="center"><img src="sprites/lowbell/lowbell-walk-preview.gif" width="150" alt="Lowbell, walk"><br>Walk</td></tr>
<tr><td align="center"><img src="sprites/lowbell/lowbell-run-preview.gif" width="150" alt="Lowbell, run"><br>Run</td><td align="center"><img src="sprites/lowbell/lowbell-toll-preview.gif" width="150" alt="Lowbell, toll"><br>Toll</td></tr>
<tr><td align="center"><img src="sprites/lowbell/lowbell-ground-toll-preview.gif" width="150" alt="Lowbell, ground toll"><br>Ground toll</td></tr>
</table>

## What's in the folders

Each animation has four files in `sprites/<character>/`:

| File | What it is |
| --- | --- |
| `-sheet-96x64.png` | Transparent sprite sheet in 96 × 64 cells, read left to right, then down |
| `-timing.json` | Frame names, times, pivot, key frames and palette |
| `-transparent.gif` | The loop at 8× with no background |
| `-preview.gif` | The loop at 8× on a plain background |

## Using them in a game

- Import the sheets with nearest-neighbour filtering and no compression, so the pixels stay sharp.
- Everyone faces right. Flip the sprite to face left.
- The pivot is the ground point under the character, and it is the same in all of that character's sheets.
- Walks and runs are drawn on the spot. Move the character this many pixels each frame and planted feet won't slide:

| Character | Pivot (x, y) | Walk | Run |
| --- | --- | --- | --- |
| Longyoke | 46, 54 | 2 px | 4 px |
| Tallbow | 46, 54 | 2 px | 5 px |
| Slabcrest | 46, 54 | 2 px | 5 px |
| Broadclaw | 46, 54 | 2 px | 4 px |
| Reedshank | 38, 54 | 3 px | 6 px |
| Lowbell | 35, 54 | 2 px | 4 px |

Footsteps, hits and other key frames are listed under `events` in most of the timing files.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use, change and share these in anything, including paid games. Just give credit, for example:

> Six Small Fighters by Toltecs101, CC BY 4.0

## How these were made

Generative AI was used. An AI model wrote the code that draws every sprite and animation here.
