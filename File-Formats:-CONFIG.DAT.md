# CONFIG.DAT Format

*Notes by Aaron Bishop (Dunlar)*

| Byte(s) | Value |
|---------|-------|
| 000–009 | Random values |
| 010–014 | Password chunk 1 |
| 015 | Random values |
| 016–025 | Random values |
| 026–030 | Password chunk 2 |
| 031 | Random values |
| 032–041 | Random values |
| 042–046 | Password chunk 3 |
| 047 | Random values |
| 048–057 | Random values |
| 058–062 | Password chunk 4 |
| 063 | Random values |
| 064 | Scaling |
| 065 | Sound volume |
| 066 | Music volume |
| 067 | Language |
| 068 | Screen size |
| 069 | RGB bits |
| 070 | Z buffer bits |
| 071 | Stencil Buffer'd Shadows |
| 072 | Window/Fullscreen |
| 073 | Pop up the test timer if TRUE |
| 074–097 | Unused |
| 098 | Mip Map Active (0 is default) |
| 099 | Water Layers Active (1 is default) |
| 100 | Cartoon Line mode (3 is default) |
| 101 | Fast and Ugly mode (0 is default) |
| 102 | Flip speaker pan (0 is default) |

## Player Slots

Each player occupies a fixed block. Layout is identical for all four players:

| Byte(s) | Player 1 | Player 2 | Player 3 | Player 4 |
|---------|----------|----------|----------|----------|
| Name (16 bytes, locked if non-null) | 112–127 | 144–159 | 176–191 | 208–223 |
| EQCOL01 | 128 | 160 | 192 | 224 |
| EQCOL23 | 129 | 161 | 193 | 225 |
| Monster Mode | 130 | 162 | 194 | 226 |
| UNUSED ×3 | 131–133 | 163–165 | 195–197 | 227–229 |
| Random seed | 134 | 166 | 198 | 230 |
| Voice pitch | 135 | 167 | 199 | 231 |
| Class (0 = random) | 136 | 168 | 200 | 232 |

233–255: Unused

## Controls

Each player has a keyboard + joystick control block (32 bytes):

| Offset | Value |
|--------|-------|
| +0–+1 | Keyboard Attack Left |
| +2–+3 | Keyboard Attack Right |
| +4–+5 | Keyboard Action Left |
| +6–+7 | Keyboard Action Right |
| +8–+9 | Keyboard Items |
| +10–+11 | Keyboard Move Up |
| +12–+13 | Keyboard Move Down |
| +14–+15 | Keyboard Move Left |
| +16–+17 | Keyboard Move Right |
| +18 | Joystick Attack Left |
| +19 | Joystick Attack Right |
| +20 | Joystick Action Left |
| +21 | Joystick Action Right |
| +22 | Joystick Items |
| +23 | Device |
| +24–+27 | Joystick Camera Controls |
| +28 | Mouse-Shop |
| +29–+31 | Unused |

Player 1 block starts at byte 256, Player 2 at 288, Player 3 at 320, Player 4 at 352.

## HiScore Data

Bytes 384–2383: 100 entries × 20 bytes each. See [[File Formats: HiScore]].
