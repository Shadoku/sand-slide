# Engine Plan: Decoupling the World from the Window, and Generating Collision

*Planned against commit `060e7c0`, targeting Godot 4.6 / godot-cpp `master`.*

Two capabilities, in this order, because the second depends on the first:

1. **The world stops being the window.** A world of arbitrary configured size, with the viewport as a
   camera into it, instead of a grid resized to whatever the `Canvas` control happens to be.
2. **Static terrain grows colliders.** Incrementally rebaked, budgeted per frame, pushed straight to
   `PhysicsServer2D` — so that something other than sand can exist in the world.

---

## 1. Design decisions

These are the calls that shape everything below. Each one is a fork where the other branch is
defensible; the rationale matters more than the choice.

### D1 — A large *finite* world, not an infinite streaming one

The world becomes a configured size (say 2048×1024) that has nothing to do with the window. It does
**not** become unbounded.

This is the decision that makes the whole plan affordable, because 15 sites across the element
headers ask the simulation for its bounds and mean it:

```
elements/basic/explosion.h:20          row == sim->get_height() - 1 || col == sim->get_width() - 1 …
elements/chemical/nuclear_explosion.h  (same edge-dissipation idiom, ×4 explosion types)
elements/build/info_piston_down_charged.h:20,23,28   while (end_row < sim->get_height() …)
elements/space/worm_hole.h:20-21       teleport to a uniformly random cell in the world
elements/space/paradox.h:20-21         (same)
elements/space/spiral.h:21             double(row) / sim->get_height()  — pattern phase
elements/basic/tempest.h:19            if (row == sim->get_height() - 1)
```

plus the two shading paths in `sand_simulation.cpp:446,475` that read `row / double(height)`. With a
finite world every one of these keeps its current meaning for free. Under streaming, all 17 need a
new answer to "where is the bottom of the world," and some of them (uniform-random teleport) have no
good answer at all.

Streaming stays possible later — the chunk structures below are the groundwork for it — but it is a
separate project, and it is not what "decouple the world from the window" requires.

### D2 — Two chunk sizes, for two different jobs

| | size | count @2048×1024 | job |
|---|---|---|---|
| **sim chunk** | 16×16 (existing `chunks[]`) | 8192 | activity tracking, step skipping |
| **collision tile** | 64×64 (4×4 sim chunks) | 512 | one physics body each |

Simulation wants small chunks so sleeping is fine-grained. Collision wants large tiles so there are
few bodies and few rebakes. Forcing one size to serve both makes one of them bad.

### D3 — Rigidity is a new element property, derived by default

Collision needs to know which materials are *terrain*. The existing `get_state()` can't answer:
118 of the 179 elements return `0`, which lumps rock and wall together with sand and dust.

The distinction already exists in the codebase — it is just stranded in GDScript, in `painter.gd`'s
`is_powder` list of 30 IDs. Promote it to C++:

```cpp
// element.h
enum Form { FORM_STATIC, FORM_POWDER, FORM_LIQUID, FORM_GAS };

virtual int get_form() {          // note: NOT pure virtual
    switch (get_state()) {
        case 1:  return FORM_LIQUID;
        case 2:  return FORM_GAS;
        default: return FORM_STATIC;
    }
}
```

A non-pure virtual with a sensible default means **zero of the 179 element files must change** to
compile. Only the ~30 powders get a two-line override, and that list is transcribed from
`painter.gd`. Powders not colliding is also the right default: falling sand that invalidated
colliders would defeat the incremental baking in §4.

### D4 — Static colliders are a segment soup, not decomposed polygons

Terrain bodies are static, and a static body needs only edges — `ConcavePolygonShape2D` takes an
unordered `PackedVector2Array` of segment endpoint pairs. That means **no contour tracing and no
convex decomposition**, which is where a naive marching-squares pipeline spends all its time.

Convex decomposition becomes necessary only when pixel chunks break off and become *dynamic* bodies.
That's the next plan, not this one.

### D5 — Baking happens in C++ and talks to `PhysicsServer2D` directly

Verified present in the 4.6 GDExtension API: `PhysicsServer2D` is an exposed singleton with
`body_create`, `body_set_space`, `body_add_shape`, `body_clear_shapes`,
`concave_polygon_shape_create`, `shape_set_data`, and `free_rid`.

So the simulation owns the RIDs and updates them in place. GDScript hands over the space RID once at
startup and is never in the per-frame path. The alternative — returning polygons as Variants for
GDScript to turn into `CollisionPolygon2D` nodes — would marshal thousands of points across the
boundary every rebake and churn the scene tree.

### D6 — Rendering follows the camera, and stops reallocating

`get_color_image()` currently colours the entire grid every frame, and `canvas.gd:19` allocates a
fresh `Image` and calls `texture.set_image()` on it. Both stop being viable the moment the world is
bigger than the screen — and neither is actually needed. Colour only the visible rect, and use
`ImageTexture.update()` (confirmed exposed) against a texture allocated once.

### D7 — Activity tracking is part of this work, not a follow-up

`chunks[]` counts *occupancy*: `set_cell` increments when a cell becomes non-empty, and `step()`
skips a chunk only at exactly zero. A settled pile re-runs `process()` forever. Today, at ~31k
cells, that is invisible. At 2.1M cells it is a 60× regression delivered on day one.

Making the world bigger *requires* fixing this. It is listed as its own phase so the cost is
visible, but it is not optional and it is not scope creep.

---

## 2. Non-goals

Stated so they don't creep in:

- **Chunk streaming to disk.** See D1.
- **Dynamic pixel bodies** — terrain that breaks off and falls as a rigid body. Needs D4's other
  branch and a fracture pass.
- **Multithreading the step.** The RNG (`g_seed`, mutated per call) and unguarded cross-cell writes
  in `move_and_swap` make this a redesign. The chunk structures here are its prerequisite; the work
  itself is separate.
- **Lighting, entities, worldgen.**
- **Changing element behaviour.** Every one of the 179 elements should behave identically before and
  after, at the same world size. This is the primary regression test.

---

## 3. Phase 0 — Foundations (~1 day)

Small, independently useful, and each one is a hard blocker for a 2M-cell world. Do these first;
they're all mechanical.

**Per-byte `PackedByteArray::set` → `ptrw()`.** `get_color_image()` does three bounds-checked
`draw_data.set()` calls per pixel and `get_data()` does four. At 2.1M cells that is 6–8M checked
calls per invocation. Take the pointer once:

```cpp
uint8_t *w = draw_data.ptrw();
// … w[idx] = r; w[idx+1] = g; w[idx+2] = b;
```

**Kill the GDScript per-cell loops.** Two of them iterate the whole grid one call at a time, and both
become unusable at scale:

- `painter.gd:clear()` — nested loop calling `sim.draw_cell(i, j, 0)` per cell. Replace with a bound
  `SandSimulation::clear()` (or `clear_rect`) that memsets `cells`, `visited`, and `chunks`.
- `save_file_manager.gd:load_image()` — nested loop calling `img.get_pixel()` per cell. Replace with
  a bound `load_from_data(PackedByteArray, int w, int h)`.

**Narrow the cell type.** `cells` is `std::vector<int>`. The maximum stored value is a tap at
`4096 + 4097 = 8193`, comfortably inside `uint16_t`. Switching halves the grid to 4.2 MB at
2048×1024 and roughly doubles the cache lines' worth of useful cells — which matters more than the
memory, since `step()` is entirely memory-bound. Change the vector, `get_cell`/`set_cell`, and
`get_data()`'s packing; the element code is untouched because it deals in `int` at the interface.

**Acceptance:** identical visual output and identical FPS at the current 256×256 size; `clear()` and
load are O(1) GDScript calls.

---

## 4. Phase 1 — World/window decoupling (~2–3 days)

### 4.1 The split

Today `main.gd:_on_window_resized()` does the only sizing:

```gdscript
sim.resize(int(CommonReference.canvas.size.x / Settings.px_scale),
           int(CommonReference.canvas.size.y / Settings.px_scale))
```

That single line is the coupling. It becomes two independent concepts:

- **World size** — `sim.set_world_size(w, h)`, called once from a project setting or save file.
  Never from a resize signal.
- **View rect** — `view_x, view_y, view_w, view_h` in world cells, derived from the canvas size,
  `px_scale` (zoom), and a camera position. Recomputed on resize, zoom, and pan.

`resize()` keeps its current bottom-left-anchored copy semantics but is demoted to an explicit
world-resize operation, no longer a window callback.

### 4.2 New / changed bound API

```cpp
void set_world_size(int w, int h);              // replaces resize() as the public entry point
void set_view(int x, int y, int w, int h);      // camera rect, in world cells
PackedByteArray get_color_image_rect();         // colours only the view rect
Vector2i get_view_origin();
void clear();                                   // Phase 0
void load_from_data(PackedByteArray data, int w, int h);   // Phase 0
```

`get_color_image()` stays, unchanged, so save thumbnails keep working.

### 4.3 GDScript changes

- **`canvas.gd`** — allocate `ImageTexture` once at view-rect size; per frame call
  `texture.update(image)` with the image wrapping the view-rect bytes. Reallocate only when the view
  rect's *dimensions* change, not when it pans.
- **`painter.gd`** — every coordinate becomes world-space. `get_viewport().get_mouse_position() /
  Settings.px_scale` gains `+ sim.get_view_origin()`. This affects `_process`, `_on_mouse_pressed`,
  `draw_circle`, and `draw_pixel`.
- **`main.gd`** — the resize handler sets the *view*, not the world.
- **`save_file_manager.gd`** — a save is now the whole world, not a screenshot of the visible grid.
  The PNG-of-cell-IDs format still works (2048×1024 is a perfectly ordinary PNG); the loader moves to
  `load_from_data`. Old saves are smaller than the new world — the existing bounds-checked copy loop
  already handles that, so they load into the corner. Worth keeping: `SaveFile.version` already
  exists and already gates a legacy branch.

### 4.4 Camera

Not in the simulation. A plain `Node2D`-driven view rect in GDScript, clamped to world bounds, is
enough for now — the simulation only ever receives an already-clamped integer rect. Whatever drives
it later (player follow, drag-to-pan) is a UI concern.

**Acceptance:** a 2048×1024 world renders correctly through a 400×700 window; painting lands under
the cursor at every zoom and pan position; all 179 elements behave as before; resizing the window
changes what you see, not what exists.

---

## 5. Phase 2 — Activity tracking (~2 days)

The `chunks[]` occupancy counter stays (it is still the right "is this chunk empty" test). Alongside
it:

```cpp
std::vector<uint8_t> active;       // this frame's work list, per sim chunk
std::vector<uint8_t> active_next;  // written during the step, swapped at the end
```

- `set_cell` marks the touched cell's chunk *and* any chunk within one cell of it in `active_next`.
  The one-cell apron is what stops a settling pile from freezing at a chunk seam: a grain that lands
  on the last row must be able to wake the chunk below.
- `step()` iterates chunks where `active[c] && chunks[c] > 0`.
- Swap `active`/`active_next` at the end of each iteration.

Because `set_cell` is the single write path for every element, no element code changes.

There is one behavioural subtlety to preserve deliberately: some elements act without writing —
`fire.h` polls its neighbours, `thermostat.h` reads `my_sim`. A chunk containing only such elements
would sleep. Mitigation: elements whose `process()` is stateful-by-observation stay awake by having
their chunk re-marked on placement and on any neighbour write, which the apron already covers. Flag
this explicitly during testing with a scene of long-lived fire.

**Acceptance:** a world with a settled pile costs approximately nothing per frame; a stress scene of
a full-world sand dump matches pre-change behaviour frame for frame.

---

## 6. Phase 3 — Rigidity classification (~half a day)

Implement D3's `get_form()`. Then, at construction, flatten it into a lookup table so the hot path
never makes a virtual call:

```cpp
std::vector<uint8_t> rigid_by_id;   // 4097 entries, built once in the constructor
```

Watch the constructor bug while you're in there: `SandSimulation::SandSimulation()` skips
`i > 167 && i < 2048` when wiring `my_sim`, but `fill_elements()` populates through 177. Elements
168–177 are currently missed. Build `rigid_by_id` from a loop that covers everything actually
populated, and fix the `my_sim` loop to match.

Add the ~30 `get_form()` overrides, transcribed from `painter.gd`'s `is_powder` list. Then delete
that list from GDScript and expose `sim.get_form(id)` instead, so the classification has exactly one
home.

**Acceptance:** `rigid_by_id` agrees with `painter.gd`'s old lists for every ID; painting behaviour
is unchanged.

---

## 7. Phase 4 — Collision baking (~3–4 days)

### 7.1 Invalidation is exact and costs two lookups

In `set_cell`, right where the chunk counter is already maintained:

```cpp
if (rigid_by_id[old_id] != rigid_by_id[new_id])
    tile_dirty[tile_of(row, col)] = 1;
```

No hashing, no comparison of masks: rigidity is the only thing a collider depends on, so a change in
rigidity is the exact invalidation condition. Falling sand, flowing water, and fire never dirty a
tile. In practice terrain changes only when something is dug, exploded, or built — which is
precisely the intended rebake rate.

### 7.2 Baking one tile

For a 64×64 tile, the collider is the boundary between rigid and non-rigid cells. Every such
boundary is an axis-aligned unit segment, so:

1. Build the 64×64 rigid mask, reading a **one-cell apron from the neighbouring tiles**. Without the
   apron, two adjacent tiles each emit an edge along their shared border and the terrain grows an
   internal wall; with it, a cell whose neighbour across the border is rigid emits nothing.
2. Emit boundary edges, merging collinear runs greedily — scan each lattice row for horizontal edges
   and merge consecutive ones into a single segment, then each lattice column for vertical edges.
   For blocky terrain this collapses hundreds of unit edges into a handful of long ones.
3. Push to the physics server:

```cpp
PhysicsServer2D *ps = PhysicsServer2D::get_singleton();
ps->shape_set_data(tile_shape[t], segments);     // PackedVector2Array, endpoint pairs
```

Reusing one shape RID per tile and only calling `shape_set_data` avoids `body_clear_shapes` /
`body_add_shape` churn. Bodies are created once, `body_set_mode(BODY_MODE_STATIC)`, positioned at
the tile origin so segment coordinates stay tile-local and small.

`O(tile²)` with no tracing, no sorting, no recursion. At 4096 cells per tile this is on the order of
10 µs.

### 7.3 Budget and locality

Two limits, both necessary:

- **Rebake budget** — at most N dirty tiles per frame (start at 8; ~80 µs), processed from a queue.
  A world-wide explosion dirties hundreds of tiles at once and must not stall the frame; colliders
  catching up over a few frames is imperceptible.
- **Bake radius** — only tiles within a radius of the camera (later: of any physics body) hold live
  colliders. A 512-tile world does not need 512 bodies. Tiles leaving the radius get
  `body_set_space(body, RID())` and are re-baked on re-entry; their dirty flag persists while
  unloaded.

### 7.4 The staircase problem, and when to care

Axis-aligned segments describe the pixel grid exactly, which is correct but produces staircases on
slopes. Godot's `CharacterBody2D` catches on staircases — a player walking up a sand dune will stub
against every step.

This does not matter until there *is* a player, so it is deliberately out of scope here. When it
arrives, the upgrade is local to §7.2 step 2: switch edge emission to marching squares with the
diagonal cases, then simplify the resulting chains (collinear merge, then Ramer–Douglas–Peucker at
ε ≈ 1 cell). Same invalidation, same budget, same RIDs — only the segment generator changes. Design
step 2 as a swappable function so this stays a one-file change.

### 7.5 Threading, later

Baking reads `cells` and writes only tile-local buffers, so it parallelises cleanly with
`WorkerThreadPool::add_group_task` (confirmed exposed) once the budget is the bottleneck. Only the
`shape_set_data` calls must return to the main thread. Keep the bake function free of simulation
state so this stays available.

**Acceptance:** a `RigidBody2D` dropped into the world rests on rock and falls through sand; digging
a tunnel updates the collider within a frame or two; a full-world explosion doesn't drop a frame;
colliders are seamless across tile borders (test explicitly — a body must not catch on a tile seam).

---

## 8. Phase 5 — Validation (~1 day)

Worth building once, because every phase above needs it:

- **A determinism harness.** Fixed seed, scripted painting, N steps, then hash `cells`. Phases 0–3
  must not change the hash at a fixed world size. This is the single most valuable test here — it
  catches accidental element behaviour changes, which are otherwise invisible until someone notices
  that fire stopped spreading.
- **A perf scene** reporting step time, bake time, dirty-tile count, and awake-chunk count, at
  256×256 / 1024×512 / 2048×1024.
- **A seam scene** — terrain crossing tile borders at every angle, with a body dropped on it.

---

## 9. Order, dependencies, and cost

```
Phase 0  Foundations          ~1 day     ── blocks everything
Phase 1  World/window split   ~2–3 days  ── needs 0
Phase 2  Activity tracking    ~2 days    ── needs 1 (and makes 1 usable)
Phase 3  Rigidity             ~0.5 day   ── independent; do it any time before 4
Phase 4  Collision baking     ~3–4 days  ── needs 2 and 3
Phase 5  Validation           ~1 day     ── build the harness during 0, use throughout
                              ─────────
                              ~10 days
```

Phases 0–2 are shippable on their own: a bigger world at the current frame rate, with no collision,
is already a meaningfully different engine. Phase 3 is a half-day that can be slotted in anywhere.
Phase 4 is where the engine stops being a toy.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Element behaviour silently changes | The determinism harness (§8), built first, run at every phase boundary |
| Chunks sleep when they shouldn't (fire, thermostats) | The one-cell apron in §5; an explicit long-lived-fire test scene |
| Tile seams catch physics bodies | The apron in §7.2 step 1; the seam scene in §8 |
| Step time at 2M cells | Phase 2 is the answer; if it isn't enough, the tile structures make threading the next lever |
| Save compatibility | `SaveFile.version` already gates a legacy path; new worlds are larger, and the existing bounds-checked load already tolerates that |
| Scope drift into streaming | D1 and §2 are the line; the chunk work here is streaming's prerequisite either way |

## 11. Two things to fix while passing through

Neither is required, both are cheap and in the blast radius:

- **The 101 hardcoded element IDs** across the element headers. Phase 3 already introduces the first
  generated element metadata table; extending it to a generated `enum class Material` and matching
  GDScript constants removes the "order must match main.gd" hazard that `all_elements.h` warns about.
- **The `my_sim` initialisation gap** for elements 168–177, described in §6.
