Tags: **[baseline]** from the original design; **[proposed]** not yet approved; **[open]** unresolved decision.

## 1. Grid model

**[baseline]** The deployment board is a rectangular array of square cells.

```text
Cell            (x, z) integer grid coordinates, origin at a fixed corner
CellSize        edge length in meters
```

**[open]** `CellSize` is undefined; no value is authored anywhere. Every length conversion below therefore has a free parameter (decision [D-17](Implementation%E2%80%90Decisions#d-17-placement-cell-size-open--implementation-blocker)). A conformant implementation MUST take `CellSize` as an explicit input; it MUST NOT hardcode a value.

```text
cell(x, z).world_position = ((x + 0.5) * CellSize, 0, (z + 0.5) * CellSize)
distance_from_range(d)    = d / CellSize     # range in meters -> range in cells
```

After combat begins, movement is continuous in world space and the grid is no longer involved (decision [D-18](Implementation%E2%80%90Decisions#d-18-grid-release-timing-proposed)).

## 2. Footprint representation

```text
Footprint { w: int, d: int }        # width x depth in cells; from footprint_w, footprint_d
Rect { origin: (x, z), w: int, d: int }   # origin cell corner + extents
rect.origin: (x, z)                 # minimum cell; placement returns this corner
rect.w = w                          # extent in +x
rect.d = d                          # extent in +z
```

Footprints per unit are fixed by the CSV (`footprint_w x footprint_d`) and are not gameplay-variant.

| Unit | w × d |
|---|---|
| U01 | 5 × 2 |
| U02 | 4 × 2 |
| U03 | 4 × 2 |
| U04 | 3 × 3 |
| U05 | 3 × 2 |
| U06 | 4 × 2 |
| U07 | 3 × 2 |
| U08 | 2 × 2 |
| U09 | 4 × 3 |
| U10 | 3 × 3 |

(Read from the CSV at runtime; do not re-hardcode this table.)

## 3. Rotation

**[baseline]** Footprints MAY be rotated in 90-degree steps during placement.

```text
rotate(f, k):                       # k in {0, 1, 2, 3}, quarter turns clockwise
    if k mod 2 == 1: return Footprint(w = f.d, d = f.w)   # swap w and d
    else:            return f                              # 0 or 180 degrees
```

Note: quarter-turn rotation is a dimension swap for rectangles; a rotated footprint occupies the same cell count. **[baseline]** "Wide" orientation places more models per column and fewer per row than "deep" orientation. For the deployment AI the distinction is metadata only; it does not affect occupancy.

## 4. Occupancy check

Placement footprints MUST NOT overlap. Two footprints overlap if their cell sets intersect:

```text
rect_to_cells(rect): return { (x,z) for x in [rect.origin.x .. rect.origin.x + rect.w - 1]
                               for z in [rect.origin.z .. rect.origin.z + rect.d - 1] }

overlaps(rectA, rectB): return cells(rectA) ∩ cells(rectB) != {}
```

Placement must also stay within the board rectangle; out-of-bounds placement is rejected identically.

```text
can_place(board, footprint, origin, k):
    r = rotate(footprint, k)                 # Footprint{w,d}
    candidate = Rect(origin, r.w, r.d)
    if not in_bounds(board, candidate): return false
    return not any(overlaps(candidate, occ) for occ in board.occupied_rects)
```

`Rect` carries an explicit `origin`; `Footprint` is only the dimension pair. Rotation changes dimensions only — the caller supplies or preserves the origin cell.

Equivalent O(1) interval test (avoid materializing cell sets):

```text
overlaps(rectA, rectB) =
    rectA.origin.x < rectB.origin.x + rectB.w AND rectA.origin.x + rectA.w > rectB.origin.x AND
    rectA.origin.z < rectB.origin.z + rectB.d AND rectA.origin.z + rectA.d > rectB.origin.z
```

**[proposed]** Rejection is reported to the placement UI with reason `OVERLAP` or `OUT_OF_BOUNDS`; no silent adjustment or relocation.

## 5. Spawn assignment

**[baseline]** One purchase reserves one footprint; squad models spawn within that area. **[proposed]** The footprint stays **reserved until combat begins** (the deployment phase ends); releasing it immediately after spawn could let another purchase overlap the same cells before deployment is finalized. Once combat begins, the grid is no longer involved and footprints are released.

**[open]** Exact spawn positions and minimum spacing between models are not defined (decision [D-07](Implementation%E2%80%90Decisions#d-07-squad-spawn-spacing-open--implementation-blocker)). A conformant implementation takes spawn placement as a parameterized function:

```text
spawn_points(rect, squad_size, spacing_spec) -> [Vector3]
    # spacing_spec:
    #   layout: e.g. "row_major" | "packed" | user-defined
    #   spacing: minimum distance between models (undefined)
    # MUST return exactly squad_size points inside rect, deterministic in its arguments
    # MUST return 1 point if squad_size == 1 (center)
```

Requirements an implementation MUST satisfy once `spacing_spec` is decided:

- Deterministic given `(rect, squad_size, spacing_spec)`.
- All points strictly inside the footprint's cell set.
- Count is exactly `squad_size`.

**Models per footprint is not bounded by the cell count.** The roster intentionally places multiple models per cell: Scout Swarm spawns 24 models in a 5 × 2 (10-cell) footprint and Rifle Squad 12 models in a 4 × 2 (8-cell) footprint. Physical capacity depends on the unresolved spacing and model dimensions (decisions [D-06](Implementation%E2%80%90Decisions#d-06-collision-geometry-and-hitboxes-open--implementation-blocker), [D-07](Implementation%E2%80%90Decisions#d-07-squad-spawn-spacing-open--implementation-blocker)); no count-vs-cell-count check is performed.

**[open]** For Air units, spawn altitude is undefined (decision [D-08](Implementation%E2%80%90Decisions#d-08-air-altitude-open--implementation-blocker)).
