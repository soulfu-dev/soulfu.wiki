# HiScore Format

*Notes by Aaron Bishop (Dunlar)*

`HiScore.DAT` contains 100 entries of 20 bytes each. It is also embedded in `config.dat` at bytes 384–2383 — see [[File Formats: config.dat]].

## Entry Layout (20 bytes)

| Byte(s) | Field |
|---------|-------|
| 0–15 | Character name (null-terminated string) |
| 16–17 | Score |
| 18 | Class |
| 19 | Badge flags (top bit used for top bit of EQCOL01 — Jive Elf) |
