# Skybox

*By MiR (2008)*

The skyboxing system is very basic. It replaces the default blue sky in outdoor rooms with a cubemap skybox.

## Dimensions

The skybox is not a true cube but a flat box (400×400×200). To change the size, update these values in `skybox.h`:

```c
long SKYBOX_X=-200;
long SKYBOX_DX= 400;
long SKYBOX_Y=-200;
long SKYBOX_DY= 400;
long SKYBOX_Z=-100;
long SKYBOX_DZ= 200;
```

## Cubemap Textures

The six cubemap pictures must be imported into `datafile.sdf`. They are named by index: `SKYBOX11.PCX`, etc.

## Enabling the Skybox in a Room

The skybox activates on rooms with `MAP_ROOM_FLAG_OUTSIDE` set. Currently this flag is only set in `MAPGEN.SRF` for `TOWN000.SRF`. For future outdoor levels, set the Outside flag manually in the same way.

The system is expandable to support different skyboxes per room, but this is not currently implemented.

## Source Files

- `Skybox.c`
- `Skybox.h`
- `display.c` (modified)
- `soulfu.c` (modified)

The base skybox code is taken from the University of North Carolina at Chapel Hill — see the copyright notice in `skybox.h`.
