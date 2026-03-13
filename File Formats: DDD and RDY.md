# DDD and RDY Format

*Notes by Aaron Bishop (Dunlar)*

DDD is the source model format edited by the Modeler tool. RDY is the optimized runtime format generated from DDD on `UpdateFiles()` or at startup. Coordinates stored as shorts in DDD become floats in RDY.

- Use **base models** when the actual shape of an object changes.
- Use **bone animation** when the object is bending.
- Segmented models must use the bone structure of the base model (e.g. fingers in hands are controlled by the main model, not the hand model).

---

## DDD Format

### Header
| Field | Type |
|-------|------|
| Scaling | unsigned short |
| Flags (Silhouette, External bone frames, Attachments ×14) | unsigned short |
| Padding zero | unsigned char |
| Number of Base Models | unsigned char |
| Number of Bone Frames | unsigned short |
| Shadow texture index ×4 | unsigned char each |
| Name of bone frame file (only if External bone frames flag set) | 8 chars |

### Base Models
| Field | Type |
|-------|------|
| Number of vertices | unsigned short |
| Number of texture vertices | unsigned short |
| Number of Joints | unsigned short |
| Number of Bones | unsigned short |
| **For each vertex:** | |
| Vertex Coordinates | 3 × signed short |
| Vertex Bone Bindings | 2 × unsigned char |
| Vertex Bone Weighting (topmost bit = anchor flag) | unsigned char |
| **For each texture vertex:** | |
| Texture Vertex Coordinates | 2 × signed short |
| **For each texture (4 total):** | |
| Rendering mode (Off=0x00) | unsigned char |
| *(if not off)* Flags | unsigned char |
| *(if not off)* Alpha | unsigned char |
| *(if not off)* Number of triangles | unsigned short |
| *(per triangle, per vertex ×3)* Vertex + Texture vertex | unsigned short each |
| **For each joint:** | |
| Size for collisions | unsigned char |
| **For each bone:** | |
| Bone ID | unsigned char |
| Bone Joints | 2 × unsigned short |

#### Texture Flags
| Value | Meaning |
|-------|---------|
| 0 / 1 | Solid / Light |
| 0 / 2 | Color / White |
| 0 / 4 | Cull / Draw Backfaces |
| 0 / 8 | Simple / Enviro |
| 0 / 16 | None / Positional |
| 0 / 32 | Normal / Forced Lines |

### Bone Frames
| Field | Type |
|-------|------|
| Action Name | unsigned char |
| Action modifier flags (footsound, get, drop, defend) | unsigned char |
| Base Model | unsigned char |
| XY movement offset | 2 × signed short |
| Bone forward normal (per bone) | 3 × signed short |
| Joint coordinates (per joint) | 3 × signed short |
| **Per shadow texture (4 total):** | |
| Alpha | unsigned char |
| Vertex coordinates ×4 | 2 × unsigned short each |

---

## RDY Format

RDY uses floats instead of shorts and adds triangle strips/fans and cartoon lines.

### Header
| Field | Type |
|-------|------|
| Flags | unsigned short |
| Number of Detail Levels | unsigned char |
| Number of Base Models | unsigned char |
| Number of Bone Frames | unsigned short |
| Action Index | 64 × unsigned short |
| Shadow texture index ×4 | unsigned char each |
| Pointers per detail level × base model (Base Model, Tex Verts, Triangles, Joints, Bones) | unsigned int each |
| Offset to bone frames (per bone frame) | unsigned int |

### Base Models
| Field | Type |
|-------|------|
| Number of vertices | unsigned short |
| Number of texture vertices | unsigned short |
| Number of Joints | unsigned short |
| Number of Bones | unsigned short |
| **For each vertex (64 bytes total):** | |
| Vertex Coordinates | 3 × float |
| Vertex Bone Bindings | 2 × unsigned char |
| Vertex Bone Weighting | unsigned char |
| Vertex Normal Info | 3 × float |
| Vertex Bone height percent | 2 × float |
| Vertex Bone forward offset | 2 × float |
| Vertex Bone side offset | 2 × float |
| Vertex Normal height/front/side scalars | 3 × float |
| Padding | 1 byte |
| **For each texture vertex:** | |
| Texture Vertex Coordinates | 2 × float |
| **For each texture (4 total):** | |
| Rendering mode | unsigned char |
| *(if not off)* Flags | unsigned char |
| *(if not off)* Alpha | unsigned char |
| *(if not off)* Triangle strips + fans | see below |
| **For each joint:** | |
| Size for collisions | float |
| **For each bone:** | |
| Bone ID | unsigned char |
| Bone Joints | 2 × unsigned short |
| Bone Length | float |
| Number of cartoon lines | unsigned short |
| Per cartoon line: vertices to draw + side-check vertices | 2+2 × unsigned short |

#### Texture Flags (RDY)
| Value | Meaning |
|-------|---------|
| 0 / 1 | Solid / Light |
| 0 / 2 | Color / White |
| 0 / 4 | Cull / Draw Backfaces |
| 0 / 8 | Simple / Enviro |
| 0 / 16 | None / Positional |
| 0 / 32 | Don't Zoom / Zoom enviromap |
| 0 / 64 | Silhouette / No Silhouette |

### Bone Frames
| Field | Type |
|-------|------|
| Action Name | unsigned char |
| Frame Event flags (1/2/4/8 = frame events, 16=Left, 32=Right, 64=Block, 128=Combat) | unsigned char |
| Base Model | unsigned char |
| XY movement offset | 2 × float |
| Bone forward + side normal (per bone) | 3+3 × float |
| Joint coordinates (per joint) | 3 × float |
| **Per shadow texture (4 total):** | |
| Alpha | unsigned char |
| *(if alpha > 0)* Vertex coordinates ×4 | 2 × float each |

---

## Notes

- `SDF_FILE_IS_RDY`: DDD files are converted to RDY on `UpdateFiles()` or at startup. Uses native byte order for shorts/ints.
- `SDF_FILE_IS_TILE`: TILE-prefixed DDD files (e.g. `TILEGRS0.DDD`) become TIL files for layered tiled terrain without seams. Generated after RDY.
- To edit an RDY in the Modeler, export it as DDD (highest detail level), edit, then reimport.
