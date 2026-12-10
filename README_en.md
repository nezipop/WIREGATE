# WIREGATE

A wireframe 3D shooter for the Sharp **MZ-2000 / MZ-2200**.
Watch your ship from behind as you fly through the gates of a space base, a valley and a cave, shoot down turrets and enemies, and defeat three bosses. 15 stages in all.

![WIREGATE screens (left: title, right: in play)](WIREGATE_screen.png)

- Version: V1.1
- (C)WIREGATE 2026 NEZIPOP
- 日本語: [README.md](README.md)

## Files

| File | Contents |
|---|---|
| `WIREGATE.d88` | Disk image (boot from this disk) |
| `WIREGATE.mzt` | Tape image |
| `WIREGATE_README.txt` | How to play (plain-text version, in Japanese) |
| `WIREGATE_screen.png` | Screenshots |
| `README.md` | Description in Japanese |

## Requirements

- A real Sharp MZ-2000 / MZ-2200, or an emulator such as EmuZ-2200.
- Tested through to the final stage on EmuZ-2200 and on real hardware.

## Getting started

1. Insert `WIREGATE.d88` in the drive and boot.
   - `WIREGATE.mzt` is a tape image for booting from tape (see your emulator's or machine's manual for how to load it).
2. After the title music plays, press **SPACE** to start (SPACE also skips the music).

## Controls

| Key | Action |
|---|---|
| Cursor keys, or numeric keypad 8 / 2 / 4 / 6 | Move the ship up / down / left / right |
| SPACE | Fire (hold for auto-fire; up to 3 shots on screen) |
| P | Pause (press P again to resume) |
| Z | Sound off / on |
| Y / N | Answer `CONTINUE Y/N` after clearing all stages |

## Screen

- **Top line**: `SCORE` / `HI` high score / `SH` shield (■ = remaining) / `X` ships left
- **Bottom line**: `STAGE` / `REST` gates left / `SND` sound on or off
- The high score is lost when the power is turned off.

## How to play

- `REST` goes down each time you pass a gate; when it reaches 0 the stage is clear (on boss stages, defeat the boss).
- You have 5 shield units. Bullets, enemies and beams take 1 unit; icicles take 3. You are briefly invulnerable after a hit.
- When the shield reaches 0 you lose a ship and the shield is restored to 5. Lose 3 ships and the game is over.
- On clearing a stage you get 100 points for each shield unit left, and 2 shield units are restored.
- There are two kinds of enemy bullets:
  - **Normal bullets** flash before they are fired. You can shoot them down (50 points).
  - **Spinning squares** cannot be shot down and absorb your shots. Dodge them.

### Stages

| Stage | Place | What you meet |
|---|---|---|
| 1–6 | Space base | Turrets, flying enemies, vertical and horizontal beams |
| 7 | Base boss | Destroy the 4 sub-cores in the wall, then shoot the core in the middle |
| 8–10 | Valley | Wall turrets, swooping enemies, icicles rising from the floor |
| 11 | Valley boss | It can't be hit while it is up high. Shoot it when it comes down |
| 12–14 | Cave | Wall turrets, enemies coming from behind |
| 15 | Final boss | |

After clearing all stages you are asked `CONTINUE Y/N`. **Y** starts again from stage 1 keeping your score and ships; **N** returns to the title.

### Points

| Target | Points |
|---|---|
| Flying enemies | 200–300 |
| Turrets | 150 |
| Normal bullets | 50 |
| Base boss | Sub-core 300, core 5000 |
| Valley boss / final boss | 200 per hit, 5000 for the kill |

## Extras (practice)

| On the title screen | Starts at |
|---|---|
| Hold 1 and press SPACE | Stage 8 (valley) |
| Hold 2 and press SPACE | Stage 12 (cave) |

1 and 2 are the number keys on the main keyboard row.

## Credits

* Produced by NEZIPOP (2026)
* Planning, direction, design, testing and tuning: NEZIPOP
* Programming and music (including sound effects): Claude (Anthropic)
* The ship, enemy and boss models come from NEZIPOP's "XELA BLADE", and the 3-voice music player from NEZIPOP's "LIMIT OVER".
