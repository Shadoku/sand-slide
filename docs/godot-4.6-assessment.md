# sand-slide: Godot 4.6 Compatibility & Noita-Style Viability Assessment

*Assessed at commit `060e7c0` ("Revert 'Updated to API 36'"), against Godot 4.6 / godot-cpp `master`.*

---

## 1. Summary

| Question | Verdict |
|---|---|
| Does the C++ GDExtension compile against the Godot 4.6 API? | **Yes** — clean compile, zero errors, no deprecated API use |
| Does the Godot project open and run under 4.6? | **Yes**, with a routine one-time migration (UID sidecars, resource re-serialization) |
| Is anything actually *broken* by 4.3 → 4.6? | **No breaking change found.** Two build-config chores and one deprecation warning |
| Is this a viable base for a Noita-style game? | **As a materials/rules library: yes, and it's a genuine asset. As an engine: no.** The simulation core, renderer, and everything physics/entity/worldgen would be new work |

The short version: **compatibility is a non-issue; architecture is the issue.** This is a well-built
screen-sized falling-sand *toy* with an unusually deep material ruleset (179 elements, ~12k lines of
C++). Noita's defining features — a streaming world larger than the screen, per-pixel rigid bodies,
multithreaded chunk updates, GPU rendering, entities — are not partially implemented here; they are
absent by design. What survives a rewrite is the element library, and that is the expensive part to
author.

---

## 2. What the repo is

```
extension/            186 files, ~12.1k lines C++   — the simulation, built as a GDExtension
  sand_simulation.{h,cpp}   586 lines               — grid, stepping, drawing, GDScript bindings
  elements/**/*.h           179 element classes     — one class per material, stateless
game/                  32 files,  ~1.5k lines GDScript — mobile-oriented UI, painting, save files
godot-cpp/            git submodule, pinned to branch `4.2` (not checked out in a fresh clone)
```

The C++/GDScript boundary is a single `RefCounted` class, `SandSimulation`, exposing 16 bound
methods. `main.gd` calls `sim.step(n)` every frame and `canvas.gd` calls `sim.get_color_image()` to
get a `PackedByteArray` it turns into an `Image` → `ImageTexture` each frame.

---

## 3. Godot 4.6 compatibility

### 3.1 GDExtension C++ — compiles clean

The extension's entire Godot API surface is five headers:

```
godot_cpp/classes/ref.hpp        godot_cpp/core/class_db.hpp    godot_cpp/classes/image.hpp
godot_cpp/core/defs.hpp          godot_cpp/godot.hpp            gdextension_interface.h
```

and the types used are `RefCounted`, `ClassDB`, `Dictionary`, `Array`, `PackedByteArray`,
`UtilityFunctions`. **None of these changed incompatibly in 4.4, 4.5, or 4.6.** The registration
code in `register_types.cpp` uses the current `GDExtensionBinding::InitObject` /
`register_initializer` pattern, which is unchanged since 4.1.

Verified by actually building it. godot-cpp `master` (commit `9c8aeff`) ships
`extension_api-4-6.json`; a full `scons` run against the 4.6 API produced a working shared library:

```
scons api_version=4.6 target=template_debug platform=linux arch=x86_64
...
Linking Static Library godot-cpp/bin/libgodot-cpp.linux.template_debug.x86_64.a ...
Linking Shared Library game/bin/fallingsand/libgdfallingsand.linux.template_debug.x86_64.so ...
scons: done building targets.                                        [exit 0, 2.7 MB .so]
```

No source changes were needed — the only thing standing between `git clone` and a 4.6 binary is the
submodule pin and the `api_version` flag (§3.2).

With `-Wall`: 24 warnings, all pre-existing style issues, none version-related — 22 ×
`-Wparentheses` (`&&` inside `||`, e.g. `sand_simulation.cpp:134`) and 2 unused variables
(`elements/space/plasma.h:16-17`).

### 3.2 Build-system chores (the only real work)

1. **The `godot-cpp` submodule is pinned to branch `4.2`** (`.gitmodules`) while
   `fallingsand.gdextension` declares `compatibility_minimum = "4.3"`. Repoint it to `master`
   (upstream has branches through `4.5`; there is no `4.6` branch yet — `master` carries both
   `extension_api-4-6.json` and `extension_api-4-7.json`).
2. **godot-cpp `master` now requires an explicit `api_version`.** `tools/godotcpp.py` lists
   `["4.3", "4.4", "4.5", "4.6", "4.7"]` and errors out if it is unset, so the documented
   `cd sand-slide && scons` in the README no longer works as-is. Either pass `api_version=4.6` on
   the command line or pin it in `SConstruct`:

   ```python
   env = SConscript("godot-cpp/SConstruct", {"api_version": "4.6"})
   ```

3. **`fallingsand.gdextension` is missing desktop targets.** It lists only
   `windows.x86_64`, `linux.arm64`, `android.arm64`, `web` — there is **no `linux.x86_64` and no
   `macos` entry**, so the extension will not load on ordinary desktop Linux or on macOS. It also
   points every platform at `template_debug` binaries. For a desktop-first project (which a
   Noita-style game is) this list needs filling out.

### 3.3 Godot project side

- Scenes/resources are `format=3` with `uid://` — loads in 4.6 unchanged.
- `config/features=PackedStringArray("4.3")` triggers the standard one-time upgrade on first open:
  4.4 adds `.uid` sidecars for every script and re-serializes `.tres` files. **This migration has
  already been done once in this repo's history** — commit `674627c` ("New UI progress, 4.4
  update") added `game/main/*.gd.uid`, `fallingsand.gdextension.uid`, and re-serialized ~180
  `.tres` element materials. It was reverted (`101ffeb`) along with the in-progress UI rework it
  was bundled with, not because of a compatibility failure. The diff is a good preview: purely
  additive, no code changes.
- **One deprecation:** `canvas.gd:8` uses `Image.create(...)`, deprecated in favour of
  `Image.create_empty(...)`. Still functional in 4.6; emits a warning.
- No other deprecated or removed APIs in the GDScript. `DisplayServer.virtual_keyboard_hide()`,
  `Image.create_from_data`, `ResourceLoader`/`ResourceSaver`, `DirAccess`, `Time`, `await` — all
  current.
- `renderer/rendering_method="gl_compatibility"` + `viewport/hdr_2d=true` remain valid in 4.6.

### 3.4 Adjacent, non-4.6 issues worth knowing

- `export_presets.cfg` has `gradle_build/target_sdk=""`. Commit `b12e002` set it to `36` and was
  reverted; Google Play's target-API deadline will require it again independently of the engine
  version.
- Web export declares a GDExtension `.wasm`; GDExtension-on-web remains the most fragile target and
  should be re-validated after any engine bump.
- No CI, no tests, no build matrix. Binaries are `.gitignore`d, so a fresh clone cannot run the game
  without a local build of both godot-cpp and the extension.

### 3.5 Migration checklist

- [ ] `git submodule set-branch --branch master godot-cpp && git submodule update --remote`
- [ ] Pin `api_version` in `SConstruct` (or document the flag) and update the README build steps
- [ ] Add `linux.x86_64` and `macos` entries to `fallingsand.gdextension`; split debug/release
- [ ] Open the project in 4.6, let it write `.uid` files and re-serialize resources, commit that as
      its own isolated commit (learn from `674627c` — don't bundle it with feature work)
- [ ] `Image.create` → `Image.create_empty` in `canvas.gd`
- [ ] Set `gradle_build/target_sdk`; re-test the Android and web exports

Estimated effort: **half a day**, most of it re-validating exports.

---

## 4. Viability as the basis for a Noita-style game

### 4.1 What genuinely carries over

**The element library is the asset.** 179 materials with hand-tuned interaction rules — combustion,
acid dissolution, phase changes, electrical propagation (`info_cable`/`info_amplifier`/`info_piston`
form a small logic-circuit system), plant growth, creature-like elements (dragon, medusa, turtle,
fish), fireworks, meteors. This is years of design iteration and is exactly the content that is
tedious to author from scratch.

**The element interface is a clean abstraction boundary.** Every element implements:

```cpp
void process(SandSimulation *sim, int row, int col);
double get_density(); double get_explode_resistance(); double get_acid_resistance();
int get_temperature(); int get_toxicity(); int get_state();
```

and reaches the world only through `sim->get_cell / set_cell / move_and_swap / is_swappable /
touch_count / in_bounds / randf`. **If you re-implement `SandSimulation` behind that same interface
with a chunked, streaming, multithreaded world, most element code compiles and runs unchanged.**
That is the single most important architectural fact in this repo, and it is what makes salvage
plausible.

**The custom-element system** (`CustomElementParticle`, IDs 2048–4096, driven by a property vector
sent over from GDScript) is a working precedent for data-driven materials — Noita's XML material
definitions solve the same problem.

### 4.2 What is missing, and why it's structural

**No world beyond the screen.** `cells` is one flat `std::vector<int>` sized exactly to the visible
canvas (`sim.resize(canvas.size / px_scale)` in `main.gd`), default 256×256, ~133×233 on a phone.
There is no camera, no chunk loading/unloading, no disk streaming, no coordinate system independent
of the viewport. `resize()` copies cell-by-cell anchored to the bottom-left and drops anything that
falls outside. Worse, some logic is *semantically* tied to screen height — fluid and metal shading
use `row / double(height)` (`sand_simulation.cpp:446,475`), which is meaningless in an unbounded
world. Noita's world is the game; here the world is a canvas.

**No rigid-body or collision integration whatsoever.** No marching-squares collider generation, no
Box2D/Godot physics bridge, no pixel-bodies that fracture, no character controller that collides
with terrain. In Noita this coupling *is* the engine. Here the grid is the entire simulation and
nothing else exists in it — the player, if you added one, would have nothing to stand on.

**Single-threaded, and not thread-safe by construction.** No `std::thread`, no `WorkerThreadPool`,
no OpenMP anywhere in `extension/`. `randf()` mutates a shared `g_seed` member on every call, and
`move_and_swap` reads and writes arbitrary neighbouring cells with no ownership or double-buffering
discipline. Noita updates chunks across threads in a checkerboard pass; retrofitting that here means
redesigning the RNG, the visit-marking scheme, and every cross-chunk write.

**Chunk tracking counts occupancy, not activity.** `chunks[]` is incremented when a cell goes
non-empty and decremented when it empties (`set_cell`), and `step()` skips a chunk only when the
count is exactly `0`. A settled, motionless pile of sand therefore re-runs `process()` on every cell
every frame forever. There is no dirty-rectangle or sleeping-chunk mechanism — the standard
optimisation that makes large falling-sand worlds affordable.

**Rendering is CPU-side and rebuilt every frame.** `get_color_image()` walks the whole grid, and per
pixel calls `get_color()`, which for gradient/fluid materials calls `touch_count()` — nine grid
lookups *per pixel, per frame*. The result is copied into a `PackedByteArray`, then GDScript
allocates a fresh `Image` and calls `texture.set_image()` — a full CPU→GPU upload every frame
(`canvas.gd:19`). At ~31k cells this is fine. At a Noita-ish 1920×1080 = 2M cells it is roughly
20M neighbour lookups plus an 6 MB upload per frame, single-threaded. This needs to become a
material-ID texture coloured in a shader, uploaded per dirty chunk.

**No per-cell state.** A cell is one `int`: its material ID. No lifetime, no temperature, no
velocity, no per-particle colour seed. The codebase works around this by spending *ID space* on
state — `firework_a` … `firework_f`, `meteor_a` … `meteor_f`, `draco_meteor_a/b/c`,
`icework_a/b/c` are lifetime stages encoded as distinct materials. That is a clever hack at 179
elements and a dead end at Noita's fidelity (fluids with velocity/pressure, heat diffusion, gas
dynamics, per-pixel damage).

**Hardcoded integer IDs, everywhere.** ~101 numeric comparisons like `sim->get_cell(y,x) == 3`
across the element headers, plus IDs duplicated in `painter.gd`'s `is_fluid`/`is_powder` lists and
in every `.tres` material. `all_elements.h` warns "the order in the vector must match the list order
in main.gd." Reordering or inserting an element is a cross-language, cross-file hazard. Any serious
extension of this codebase should start with `enum class Material : int` and generated GDScript
constants.

**Also absent:** lighting, particle/entity system, worldgen, audio-reactive systems, scripting/modding
surface, save format beyond a PNG screenshot of cell IDs, and determinism (the global LCG advances
in scan order, so nothing is reproducible once threading is introduced).

**One latent fragility:** `SandSimulation::SandSimulation()` initialises `elements[i]->my_sim` while
skipping `i > 167 && i < 2048`, but `fill_elements()` populates indices up to 177. Elements 168–177
(mushrooms, bedrock, missile, glaggler) therefore never receive `my_sim`. Harmless today because
none of them dereference it — but it's a live landmine for anyone adding elements past 167.

### 4.3 Scale reality check

| | sand-slide today | Noita-class target |
|---|---|---|
| Simulated cells | ~31k (phone) – 65k (256²) | 1–4M in the loaded region |
| Threads | 1 | 4–8, chunked |
| Rendering | CPU per-pixel, full re-upload/frame | GPU shader, dirty-chunk upload |
| Per-cell data | 4 bytes (ID only) | material + lifetime + temp + velocity |
| World | = viewport | streaming, disk-backed |
| Physics | none | pixel↔rigid-body coupling |

Roughly two orders of magnitude in simulated volume, against an architecture with no headroom in any
of the four dimensions that matter.

### 4.4 Recommendation

**Don't build the game on this repo. Build it on this repo's element library.**

A realistic path:

1. **Extract and de-magic the ruleset first.** Replace the 101 hardcoded IDs with a generated enum,
   emit the GDScript-side ID constants from the same source. This is mechanical, testable, and
   valuable regardless of what happens next.
2. **Rewrite `SandSimulation` behind the existing `Element` interface** — chunked world (e.g. 64×64
   or 128×128 cells), world coordinates, dirty/sleeping chunk tracking, per-thread RNG, per-cell
   struct instead of a bare `int`. Keep `get_cell/set_cell/move_and_swap/touch_count/randf` as the
   element-facing API so the 12k lines of material rules port with mostly-mechanical edits (the
   exceptions are the `row / height` shading and anything assuming a world edge).
3. **Move rendering to the GPU**: upload a material-ID texture per dirty chunk, colour in a fragment
   shader. This also kills the per-frame `Image` allocation on the GDScript side.
4. **Then** start the actual Noita work — collider generation, rigid bodies, entities, worldgen,
   lighting. None of it exists here, and it is the majority of the project.

Steps 1–3 are a substantial rewrite of the 586-line core plus a sweep over the element headers, but
they preserve the part that took the longest to make. Step 4 is a new game either way.

**If the goal is to ship a Noita-like**, treat sand-slide as a reference implementation and a
materials cookbook, not a foundation. **If the goal is to keep evolving sand-slide as a sandbox toy**
— larger worlds, desktop release, more elements — then the 4.6 upgrade is cheap and the existing
architecture will hold for a while yet, provided the chunk-activity and CPU-rendering issues are
fixed before the world grows much past the current size.
