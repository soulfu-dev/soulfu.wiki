# Map Format

*Notes by Aaron Bishop (Dunlar)*

A map is a collection of rooms (`map_room_data`). Each room entry is 40 bytes. A room can have a maximum of 5 doors. SRF files are limited to 64 objects per object group.

## Map Room Data (40 bytes per entry)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 bytes | Pointer to .SRF file |
| 4 | 2 bytes | X location |
| 6 | 2 bytes | Y location |
| 8 | 2 bytes | Rotation |
| 10 | 1 byte | Random seed |
| 11 | 1 byte | Texture & wall set |
| 12 | 1 byte | Level/depth (affects which rooms show on map) |
| 13 | 1 byte | Room flags (`FLAG_DUAL_LEVEL` for stairs) |
| 14 | 2 bytes | Door 0 destination room |
| 16 | 2 bytes | Door 1 destination room |
| 18 | 2 bytes | Door 2 destination room |
| 20 | 2 bytes | Door 3 destination room |
| 22 | 2 bytes | Door 4 destination room |
| 24 | 1 byte | Door 0 wall number |
| 25 | 1 byte | Door 1 wall number |
| 26 | 1 byte | Door 2 wall number |
| 27 | 1 byte | Door 3 wall number |
| 28 | 1 byte | Door 4 wall number |
| 29 | 1 byte | Door opened flags |
| 30 | 1 byte | Room difficulty (0 = top of monster table, 255 = bottom; also sets subtype for non-CRANDOM monsters with Captain etc.) |
| 31 | 1 byte | Room area type (determines monster types for CRANDOM; corresponds to Area Name in Monster Table) |
| 32 | 8 bytes | Defeated character flags (tracks defeated/opened objects; poof'd after spawning to keep random state consistent over network; opened chests disappear on re-entry; driven-out mounts also count as defeated) |
