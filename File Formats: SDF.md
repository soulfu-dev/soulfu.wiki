# SDF (SoulFu Data File) Format

*Notes by Aaron Bishop (Dunlar)*

`datafile.sdf` is the main game archive containing all game assets.

## Layout

```
"----------------"   (16 bytes)
"SOULFU DATA FILE"   (16 bytes)
"25 files        "   (16 bytes, number of files)
"----------------"   (16 bytes)
For each file entry (16 bytes):
  4 bytes   Position (pointer in memory / offset on disk)
  1 byte    Flags / file type
  3 bytes   File size
  8 bytes   Filename
"----------------"   (16 bytes)
For each file:
  <size> bytes of file data
```

## Notes

- DDD files are automatically converted to RDY format on load (`UpdateFiles()` or at startup) — see [[File Formats: DDD and RDY]].
- TILE-prefixed DDD files (e.g. `TILEGRS0.DDD`) become TIL files for layered tiled terrain.
