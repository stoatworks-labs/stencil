# AGENTS.md — Stencil

Onboarding for whoever (or whatever) picks this up next. `CLAUDE.md` is the short
command reference; this is the *why*. Read "What is actually verified" before you
tell anybody this works.

---

## What the plugin is

Spray paint through a cut stencil, as an FFGL 2.1 effect (`SN01`, shown as `SW Stencil`)
for Resolume Arena and Avenue. C++17 + GLSL 4.10, CMake, universal macOS `.bundle` and a
Windows `.dll`. MIT, at `github.com/stoatworks-labs/stencil`. **Released at v0.1.0 on
2026-09-25**; registered on the site, with a user guide, a browser demo and a video.
**v0.1.1** adds six Arena-native presets (below) and the fixes under "Resolume's habits,
found for v0.1.1" in the traps. On macOS Resolume has only driven it through its REST API
(Arena 7.29: the presets listed, recalled and drawn as stills); on Windows v0.1.0 passes
the fleet's Arena gate (below), and v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

Built 2026-09-25 in one session (tranche five; Allan picked the idea) from
`specs/SPEC-stencil.md` with `BRIEF.md` and `BRIEF-ADDENDUM.md`: toolpath for the jump
flood, its schedule and the integer-format `PassBuffer`; tinsel, gate and toolpath for the
harness, `--pipe`, verify, the sweep and the negative controls; repousse for the software
renderer switch; graticule for the integer parameter and the provisional About headers.

---

## The one idea

**A stencil cannot hold a floating piece.** Cut an O out of a sheet and its middle falls
out. So a cutter leaves bridges — thin strips of sheet tying every island to the rest —
and then the paint is sprayed through the holes from a nozzle at a distance, and creeps
under the edges.

| the mechanism | what falls out |
| --- | --- |
| each layer's sheet labelled into pieces; a piece is held when it reaches the margin | **islands** — the counters of letters, light inside shadow |
| every island tied by the shortest strip from it to any other piece | **the gap in the O**, where its ring is thinnest; split letters |
| an island tied to another island still floats, so again | **islands inside islands** all end up hung off the frame |
| one threshold per layer, sprayed lightest first | **n + 1 tones**, dark over light, each layer with its own bridges |
| the hole convolved with the nozzle's disc of footprint | **the halo**, its width in proportion to Distance |
| paint under a lifted sheet, a bridge lifting most | **ghostly bridges** when Lift is up |
| paint over saturation runs down | **drips** from lower edges |

### The pipeline

1. **Detect** (GPU, lattice): each texel the mean of its k × k block of input pixels;
   the tone is the clip's luma laid over white paper, `a·luma + (1 − a)` (Invert flips
   the luma, not the paper), so a transparent pixel is bare wall. Optional Gaussian
   (`Smooth`). The tone is read back.
2. **Cut** (CPU, `Bridge.cpp`), per layer: threshold at `Threshold × (n − k + 1) / n`;
   the grid is the lattice with a one-cell margin of sheet all round; drop floating pieces
   smaller than `Min Island`; then passes of: label the sheet (runs + union-find),
   **flood** (GPU) for every cell's nearest sheet cell of another piece, choose each
   floating piece's bridge, cut the bands. Until nothing floats.
3. **Spray** (GPU, lattice): the holes (a layer a channel of an RGBA8 cut: 0 sheet,
   0.5 bridge, 1 hole) gathered through the footprint's taps, exact disc-in-square areas.
4. **Creep** (GPU, lattice): a Gaussian of the holes, when Lift is up.
5. **Settle** (GPU, lattice): Pressure × (spray + Lift × lifted × creep), lifted 1 on a
   bridge and 0.35 on the rest of the sheet; drips down hashed columns from where that is
   over 0.9.
6. **Composite** (GPU, output raster): the wall, then each layer's ink over it, lightest
   first, bilinear from the lattice; Mix.

### Why the shortest bridge to ANY piece, and what that does to "passes = depth"

The spec says bridge each island "to the border-connected sheet with the shortest
bridge… Repeat until no island floats. The number of passes needed is the depth of island
nesting." Those two sentences disagree. The shortest strip from an island often goes to
another island — two counters of a B side by side, a ring's inner island — and then the
pair still floats. Bridging only to held sheet would make one pass enough, but the
bridges long (the inner island of a target would cross every ring). So each island takes
the shortest bridge to any other piece, as the spec's `--shortest` asks, and the passes
are bounded differently: every floating piece either commits a bridge to another piece
or has been joined by one this pass, so no floating piece survives a pass alone and their
number at least halves — **at most ⌊log₂ F⌋ + 1 passes** for F islands. `--islands`
reports the nesting depth (the harness computes it) beside the passes: rings nested four
deep took 3 passes, squares in squares three deep took 1, 22 random blobs 1 deep took 1.

---

## The shape of the code

| File | What it is |
| --- | --- |
| `source/Controls.{h,cpp}` | What a 0..1 slider means, with inverses. Lengths in frame heights. |
| `source/Bridge.{h,cpp}` | The cutter, no GL: run labelling, the drop, the passes, choosing (shortest, kept, tie-break), the band. `Perturb` hooks. The flood is a callback. |
| `source/Spray.{h,cpp}` | The footprint's taps: exact areas of a disc inside each texel square, in closed form. |
| `source/Palette.{h,cpp}` | Five palettes of four cans, the plain wall. Data. |
| `source/Shaders.{h,cpp}` | The nine shaders: vertex, detect, blur, seed, flood, second, spray, settle, composite. |
| `source/PassBuffer.*` | toolpath's: any format including RGBA32UI and R32UI, no depth, `Upload()`. |
| `source/Stencil.{h,cpp}` | The plugin: parameters, the lattice, the GPU flood the cutter calls, the kept bridges, the passes, the test hooks. From v0.1.1 the repeat guard (`SetTime`, `kRepeatSeconds`, `kMaxRepeats`), the kept cut (`CutKey`, `cutSettled`), `cutLayers()` and `composite()`. |
| `source/GLState.h` | `HostGLState`: the host's GL state saved on entry to InitGL, ProcessOpenGL and DeInitGL and put back on every return; blend, depth, scissor and cull off, no pixel buffer bound and row lengths 0 for the passes meanwhile. |
| `source/ArenaPresets.{h,cpp}` | The fleet kit's installer, vendored: Resolume's preset folder, once per process, only inside Arena or Avenue. |
| `presets/arena.json` | The six Arena presets, written by hand (there is no Preset control to generate them from). |
| `presets/arena/` | The preset XML, built by the kit from `arena.json`, committed, compiled in by `cmake/ArenaPresets.cmake` (`arena_presets_embed(stencil_core … SN01)`). |
| `source/Diag.{h,cpp}` | A log file, for the shader that will not compile. Opened by InitGL (or the preset installer's logger), never by the constructor; the folder made with mkdir(2). |
| `tools/sntest/Harness.h` | PNG, CGL (with `SNTEST_RENDERER=software`), parameters by name, the Session. From v0.1.1 `Session::renderAt` (SetTime first, if the plugin takes time, then the draw `repeat` times; seconds from 0 or ms from 88,113.55 s), `beforeProcess`/`afterProcess` hooks, `g_softwareRenderer` and `pictureTolerance()`. |
| `tools/sntest/Reference.h` | The harness's own geometry: flood-fill labelling, nesting depth, Felzenszwalb–Huttenlocher EDT, brute-force closest pairs. |
| `tools/sntest/Fixtures.h` | Letters, nested rings, squares in squares, blobs, rings, diamond, edge, ramp; on the lattice or antialiased; `PanCache`. |
| `tools/sntest/main.cpp` | The checks, `--bench`, `--pipe`, `--dump-shaders`. |
| `tools/sweep.py` | No control is silently dead. |
| `tools/verify.sh` | All of it, at two rasters and on the software renderer, plus the bundle. |

---

## Traps

Roughly in the order they will bite.

### ☠️ A half float is not rounded to nearest, and the first tolerance assumed it was

`--overspray` read the paint to within 4.88e-4 of the chord fraction against an allowance
of 2.46e-4 built on half an ulp of [0.5, 1) (2⁻¹²). The worst error was 4.88e-4, a hair
under a whole ulp (2⁻¹¹ = 4.883e-4) — what a truncating conversion into RGBA16F gives and
round to nearest cannot — and GL does not promise round to nearest for it. The tolerance is now one whole ulp, and says why; it was not widened to
the number printed. The same fact bit `--layers`, below.

### ☠️ A texel's neighbour is in the picture too

`--layers` judged a pixel "decidable" when its texel's tone was 2⁻¹⁰ clear of every cut.
One pixel at 720p, 3 layers, came out between two inks: its own texel was clear, but the
NEIGHBOUR the composite's bilinear filter reaches was 2.6e-4 from a cut, and the half
float put it on the other side. A pixel is decidable now only when its texel and both
neighbours are clear of every cut and in the same band.

### ☠️ Kept bridges slid, and then the other side got in first

The first slow-pan churn: 33% of bridges changed frame to frame on the letters with last
frame's bridges kept, 74% on the nested rings. Two causes. A kept bridge re-snapped to
the *shortest* cell within two texels of where it was, and on a curve every frame's
resampling moves that among near-ties; it now snaps to the cell *nearest where it was*
among those within the slack. And on the nested rings the kept bridge belonged to one
piece while the piece at its other end, choosing first because its own bridge sorted
shorter, bridged elsewhere and joined them — so the kept one was skipped as "already
joined". Both ends of an old bridge are searched now, and kept bridges are cut first.
6.8% and 5.1% after.

### ☠️ Keeping a bridge is not a translation

A kept bridge stays where it was **in the frame** while it is within the slack. So on a
picture panned by whole texels it lags and then steps, and the check that bridges
translate exactly with the picture failed 15 frames of 16 with keeping on. That check is
about the tie-break, so it runs with keeping off (`kPerturbNoHistory`); the lag is what
`--churn` measures. Tracking the content would need motion estimation; that is an open
question, not a fix.

### ☠️ A scissor on Apple's software renderer left rings floating for 32 passes

The later passes flood only a box round the floating pieces. Confined by `glScissor`, the
accelerated renderer was right and the software renderer produced nothing usable: the
nested rings kept two islands through all 32 passes. Confined by the viewport instead
(`gl_FragCoord` stays in the framebuffer's pixels either way) both are right. The cause
under the scissor was not found. Only the software-renderer pass in verify.sh saw it.

### ☠️ The first cutter took 33 ms a frame at 1080p

Measured with `sample` and the bench's stage times: the flood fetched a label for every
candidate (27 fetches a texel, 4.5 ms a flood), and a cell-by-cell union-find labelled
960 × 540 in 1.6 ms, several times a frame. Seeds are now RGBA32UI (position, piece) —
labels travel with them — and only the second's position is read back; the sheet is
labelled by runs (0.27 ms); later passes flood only a box (a quarter of the grid on the
bench scene). The flood's box is sound: the last flood already offers each floating piece
a bridge of some length L to a piece it is not part of, so its shortest is within L, and
a jump flood's relays between a cell and its seed lie inside the box the two span.

### ☠️ The spec's "passes = nesting depth" is false for shortest bridges

See "The one idea". Recorded as a bound instead, and reported.

### ☠️ Resolume's demo clips carry alpha, and dark-is-paint painted nothing

Four of the six clips looked at are mostly transparent. With the tone as luma over white,
a bright subject on transparency — the fire of Ethnik2, the rings of Trinity — painted
nothing at all. `Invert` (paint the light) was added, which the spec's control list does
not have; a transparent pixel is bare wall either way round. See the decisions.

### ☠️ At a small footprint the halo's width is not 0.808 R

The chord fraction's 25–75% width is 0.80794 R, but the picture holds the profile at
texel centres and a crossing read between them bends: at R = 1.8 texels it reads
0.8495 R. The width check compares against the chord fraction sampled the same way; that
the samples ARE the chord fraction is the pointwise check.

### ☠️ The worktree guard judges by the session's directory

This session started in `~/Projects/infrastructure/stoatworks-backend`, a shared checkout,
so the guard blocked `git add` in `~/dev/stencil` by a bare `cd`. `git -C
/Users/allansargeant/dev/stencil` is what the rules ask for anyway, and passes.

### ☠️ A negative control can loop to the pass cap

Without its 4-connectivity floor (`kPerturbThinBand`) a thin diagonal band joins only at
corners, so the island never connects and the cutter bridges it again every pass, 32
times. The cap (`maxPasses`) is what stops it; the check fails as it should.

### ☠️ The first mutation proved too little

Changing the flood's `l != firstLabel` to `==` failed 20 of 26 checks — everything, since
nothing got bridged, which shows the harness runs the flood but not much else. The
mutation recorded below is subtler and was caught only by the checks that read the
painted output.

### Resolume's habits, found for v0.1.1

Each was a real defect, and each has a check that fails on v0.1.0's code: `--redraw` 7 of
10 at both rasters, `--still` 6 of 12, `--glstate` 16 of 26 at both rasters, `--construct`
2 of 3, and verify's `repeat` step 9 of 30 frames. With the software renderer's 2⁻²⁰
tolerance forced on the GPU the old code still fails 7/10, 6/12 and 16/26, so the
tolerance hides nothing.

**☠️ The cutter is not idempotent, and Resolume draws every instant more than once.**
Resolume draws an instant for its preview, its output and its thumbnails, with SetTime
repeating the same time. v0.1.0 took no time (`SetTimeSupported( false )`), so it could not
tell: every draw read the tone back, cut every layer, and handed its bridges on as "last
frame's" to the next draw. Cut again against the bridges the last cut made, the same tone
does not give the same bridges on the nested rings at the defaults: `--redraw` found 37 of
40 frames of a slow pan differing from the same pan drawn once (35 of 40 at 720p), and 120
cuts for 40 instants. The letters on one layer happened to come out the same, so one
fixture alone would not have shown it. **A repeat must only composite**: a draw within
`kRepeatSeconds` (0.0005, in the host's raw units: a repeat moves by exactly 0 in either
unit, a new frame by 16.7 or 0.0167) of the last counted draw's time, at the same size, is
`composite()` and nothing else, and `lastDrawTime` stays put. Past `kMaxRepeats` (8) in a
row it is a stopped clock, and every draw counts again. A draw at another size is a frame
of its own.

**☠️ A kept cut needs the last cut to have handed back the bridges it was handed.** v0.1.0
cut a still on every frame, and a clip under paint controls too (`--still`: 10 cuts in 10
frames, 10 more as the paint controls moved). Keying the cut on the tone (bit for bit) and
the cut's controls is not enough: the first cut of a still is handed no bridges, the second
is handed the first's and may choose differently (above). So `cutSettled` is set only when
a cut's bridges equal exactly the ones it was handed (`Kept::operator==` on the 0..1
doubles), when the same tone and key would make the same cut again; only then is the cut
kept. A still settles in 2 cuts on the bench scene and on the letters, and every picture and
every bridge equals cutting afresh (`SetReuseForTest( false )`, the old way).

**☠️ `render()` never calls SetTime.** Every check before v0.1.1 draws through
`Session::render()`, which does not, so the repeat guard (`hostTimeSeen`) never engages
there and those checks still cut every draw. `renderAt()` calls SetTime first, and only if
`IsTimeSupported()`, as a host asks for FF_CAP_SET_TIME, then draws `repeat` times.
Anything about repeats or the host's clock goes through `renderAt()`: `--redraw`,
`--still`, `--glstate`, the bench's "2 draws" and "still", `--out` and `--pipe`.

**☠️ Two runs' pictures differ at the last bit on Apple's software renderer.** It rewrites a
shader once it is warm, so two runs of the same frames, the first in a process, differed by
2⁻²⁴ in a few values of their first frames. `--redraw`, `--still` and `--glstate` compare
two runs, so they compare to `pictureTolerance()`: 0 on a GPU, 2⁻²⁰ on the software
renderer (sixteen times what was seen, and a hundred thousand times under a moved bridge).
Any new check that compares two runs' pictures must use it.

**☠️ The plugin left the host's GL state changed, and the host's reached the passes.**
v0.1.0 left units 0–2 bound to nothing, unit 0 active, no program, no vertex array (every
`quad.Draw()` goes through ffglex's `ScopedVAOBinding`, which **resets to 0 rather than
restoring what was bound**), after InitGL no array buffer either, the pack and unpack
alignments at 4, the clear colour at the last allocation's clear, and the host's read
framebuffer replaced by its draw one (`glBindFramebuffer( GL_FRAMEBUFFER )` sets both). The
other way, a host's blending, depth test, scissor or culling changed every value of the
picture, and pixel-pack and -unpack buffers with row lengths made every frame fail (the
readbacks and uploads become offsets into the host's buffers). **`HostGLState`
(`GLState.h`) wraps InitGL, ProcessOpenGL and DeInitGL**: it saves all of that, sets what
the passes assume, and puts the host's back on every return. `--glstate` dirties every item
first and compares the state and the picture.

**☠️ The constructor forked a shell.** `diag::init()` ran from the constructor and made the
log folder with `std::system( "mkdir -p '<folder>'" )`: 3.2–5.1 ms at the first
construction, and a quote anywhere in the path ended the shell's quoting, so no folder and
nothing ever logged. Arena constructs every plugin at its startup scan, and builds one
instance while it tears another down on another thread. **Never call `diag::init` from the
constructor**: InitGL does, and the folder is made by mkdir(2). `--construct` times the
process's FIRST construction, so it must run alone (main refuses otherwise): 10–22 µs now,
against a 1 ms bound. Inside Arena or Avenue the constructor does touch the disk, once:
`installBundled` writes the presets, and its logger (`presetLog`) calls `diag::init` itself
so its line is not lost.

### Inherited from the fleet, and all still true here

`ScopedFBOBinding` does not restore the viewport (`HostGLState` captures the host's first,
and it is put back before the composite); every `ffglex::Scoped*` clears to 0 on exit, so
every allocation happens before this frame binds anything (the taps and every lattice and
grid buffer are `Ensure`d at the top of `ProcessOpenGL`; nothing here uses a Scoped binding
directly, but `quad.Draw()` does, inside ffglex: see `HostGLState` above);
`FFGLFBO` cannot hold an integer texture, so `PassBuffer` is toolpath's; `SetParamInfo`
clamps a STANDARD default into 0..1 (Layers is an integer, which is exempt); the core is
an **OBJECT** library; `SetTextParameter` must return `FF_SUCCESS` for the About block;
`nm | grep -q` fails under pipefail when grep succeeds (verify.sh captures and matches);
an option's range reads back 0..1; `packed`, `far` and `near` are checked for, and there
is no `M_PI` (verify.sh greps for all four); randomness is integer hashing (PCG in the
shaders, splitmix in the harness); SIGPIPE is ignored in `--pipe`. **Resolume's clock
overflows a float** applies from v0.1.1: the plugin takes the host's time
(`SetTimeSupported( true )`), keeps it as the double `hostTime` it arrives in, and only
compares it with the last counted draw's; it never reaches a shader. **A resize must not
clear the state across frames**: the state is last frame's bridges, kept in 0..1 of the
lattice, and `--resize` checks it (the kept cut is dropped on a resize, and the repeat
guard treats another size as a new frame).

---

## Would this hold on another rasteriser, at another raster?

One line per check. Every check ran at 320×180 (lattice 180 rows, k = 1) and 1280×720
(360 rows, k = 2) in `verify.sh`, and at 320×180 on Apple's software renderer, except
`--redraw` and `--still`, which verify.sh leaves out there: they check the plugin's own
bookkeeping (the host's time, the cut's key), which no rasteriser changes, and take about
10 and 5–13 minutes on it (the nested rings at the defaults are 1.5 s a frame). They pass
there by hand, 10/10 and 12/12, to 2⁻²⁰; run them after touching the shaders. The geometry
checks also ran at 1920×1080 (540 rows, k = 2) and 333×187 (odd, the last texel
overhanging) by hand (v0.1.0). None was fitted to a number this Mac printed.

| check | what it measures | tolerance and where it comes from | raster dependence |
| --- | --- | --- | --- |
| `--islands` | pieces of sheet cut off from the frame's edge, by the harness's own flood fill of the OUTPUT thresholded half way between wall and ink | **exactly 0**; and the plugin's island count equals the harness's count of the input lattice, exactly; passes ≤ ⌊log₂ F⌋ + 1 (derived above) | the output is the lattice bilinearly sampled; thresholded at 0.5 it is the lattice itself at k = 1 and 2 (a texel's own weight at every pixel is ≥ 0.5625), and at larger k a 4-connected chain of sheet texels stays 4-connected and a corner-only contact stays corner-only (worked at k = 4: 0.47 and 0.53 either side). Fixtures are drawn on the lattice so the cut is exactly the harness's |
| `--shortest` | each bridge's length against the brute-force shortest gap from its island to any other sheet of the grid at the start of its pass (boundary cells against boundary cells; Felzenszwalb–Huttenlocher's exact EDT when that is over 6·10⁷ pairs; neither was needed) | **≥ 0 exactly** (a bridge is a real pair of cells) and **≤ 1 texel**, the spec's allowance. Not derived: a jump flood has no proven error bound (toolpath's trap). Measured 0.000 on every bridge at every raster | none: lengths are between cell centres of the lattice |
| `--width` square | cells of sheet across a vertical bridge, in the OUTPUT, on the lattice's own square ring | **exactly k·(2⌊W/2⌋ + 1)** pixels: the band's line runs through cell centres, so the cells within W/2 of it are 2⌊W/2⌋ + 1 | along a straight row through a band's interior a pixel's own texel always weighs over half, at any k |
| `--width` diagonal | cells of bridge across a row through the middle of a 45° bridge, on the cut grid, and 4-connectivity of the result | **exactly 2⌊W_eff/√2⌋ + 1**, W_eff = max(W, √2): `|j − Δx| ≤ W_eff/√2` along a row; 0 floating pieces | on the grid; 1e-9 inside every ⌊⌋ for float |
| `--overspray` | the paint across a straight edge, out of the output's red channel inverted through the wall and ink, against the chord fraction at texel centres bilinear to each pixel | **2⁻¹¹ + taps·2⁻²⁴ + 2⁻²⁰**: one conversion into RGBA16F, which GL lets truncate (a whole ulp of [0.5, 1)); a float sum of ≤ 425 weights under 1; the composite and its inversion. The width against the sampled chord's ± 2·tol/f′ at the quartile | the composite's bilinear weights are multiples of 1/8 at k = 1, 2, 4, exact in 8-bit sub-texel weights; at k = 3 (1081–1620 rows) they are thirds, which that argument does not cover — not run there |
| `--layers` | the colour of every decidable pixel on a ramp, the number and order of plateaus | **1e-6** on the colour (an ink over coverage 1 is written exactly); a pixel is judged only when its texel and both neighbours are > 2⁻¹⁰ from every cut (under an ulp of the tone's half float either way) and in one band; plateaus exactly n + 1, darkest first | the ramp is drawn per pixel; the tone is the block mean, computed by the harness the same way |
| `--stability` | every frame's bridges against the first frame's translated, a whole texel a frame | **exactly equal** | a total order on cells breaks every tie, and the flood's is a total order too; the fixture stays clear of the frame's edge, where a jump flood's clipping is not translation-equivariant |
| `--churn` | bridges from one frame to the next that are not the same bridge moved (midpoints and lengths within 1.5 texels once the pan is taken out) | kept < not kept, and not kept > 0 (the fixture has near-ties); every tenth frame each bridge ≤ the brute-force shortest + 1 texel fresh, + 2 kept (the keep slack is 1). 1.5 texels: a kept bridge re-snaps each end by at most a cell, plus 0.2 px of pan | measured, not asserted, on the churn itself |
| `--resize` | which side a tie is broken to: fresh, kept, and kept across a resize to a raster whose lattice is 1× or 2× the first | **exact** sides | the fixture is in base cells of 1/180 of the lattice's height, so the tie is exact on both lattices |
| `--redraw` (v0.1.1, 10) | 40 frames of a 0.2 px/frame pan, each drawn three times at its host time (seconds from 0, and ms from 88,113.55 s as Arena 7.29 sends), against the same pan drawn once; counted draws and cuts; twelve draws an instant (a stopped clock); a draw at another size at the same time. The letters on one layer and the nested rings at the defaults | pictures **exactly equal** on a GPU, to `pictureTolerance()` (2⁻²⁰) on the software renderer; 40 counted draws and 40 cuts for 120 draws; 1 + 3 counted draws for twelve; the other size a frame of its own. And the bridges must move during the pan (they did on 39 frames), or the comparison proves nothing | none: the guard is on host time and the frame's size, not pixels |
| `--still` (v0.1.1, 12) | a still bench scene (defaults) and letters (one layer), 30 frames, against every frame cut afresh (`SetReuseForTest( false )`); cuts in the first 10 frames; cuts while Pressure, Lift, Drips, Distance, Palette, Wall and Mix move one a frame; Threshold and Bridge Width moved; a clip moving a pixel every fifth frame | pictures and bridges **exactly equal** (2⁻²⁰ on the software renderer); 1–3 cuts in 10 frames (measured 2); 0 cuts for the paint controls; ≥ 1 for each cut control; a cut on every frame that moved, none missed | none: the key is the tone bit for bit and the controls |
| `--glstate` (v0.1.1, 26) | every item the passes touch set to none of its defaults before each ProcessOpenGL (what a host keeps bound; what would change a pass; pixel buffers and row lengths; all at once), on the defaults panned, From Clip over the clip at Mix 0.5, and the defaults drawn twice an instant, four frames each; then InitGL and DeInitGL with all of it at once | every item **exactly** as it was set, after every call; the picture **exactly** a clean context's (2⁻²⁰ on the software renderer); no frame fails | state restoration is API, not raster; the picture is compared at the raster given |
| `--construct` (v0.1.1, 3, no GL) | 50 constructions, the process's first timed; the log folder after them; the log after InitGL, in a folder with a quote in its name unless `STENCIL_LOG_DIR` is set | first under 1 ms (a shell's fork and exec is milliseconds, the parameter table microseconds); no folder made by a constructor; the log there after InitGL, saying the plugin loaded | none; must be the first `Stencil` in its process, so it runs alone |
| verify.sh `repeat` (v0.1.1) | 160×90 rings nested three deep, panned 0.37 px a frame, 30 frames through `--pipe` at `--repeat 1`, `--repeat 3` and `--repeat 3 --millis` | **the same bytes**; and the last two frames must differ | the fleet's frame contract, at one small raster |
| `--exact` (no GL) | the reference EDT against brute force on 40 random masks | **exact** | none |
| `--cutter` (no GL) | `Bridge.cpp` with a brute-force flood on 30 random grids (noise, rings in rings) | **exact**: 0 floating, every bridge the shortest to 1e-9, passes within the bound, union-find the same partition as flood fill | none |
| `--band` (no GL) | 2000 random bands: 4-connected, both ends, vertical cross-sections | **exact** | none |
| `--footprint` (no GL) | taps inside a half-plane against the chord fraction (the harness's own formula), and the taps' sum | **625·2⁻²⁴** (float weights, at most 625 taps) | none |

Deliberately NOT relied on: exact cancellation; the order a driver visits fragments (the
flood's ties are a total order); a scissor (see the traps); round-to-nearest into a half
float.

What might still differ on another rasteriser: bilinear sub-texel weights coarser than
1/8 would move `--overspray` at k = 2 and 4 and the output's thresholded topology at odd
k; a jump flood's results if a driver did integer arithmetic differently (it may not);
the Gaussian taps of Smooth and Lift, which no check is tight on.

---

## Negative controls and the mutation

`sntest --negative` runs nine, and `--perturb BITS` runs any check verbosely against one.
Each perturbs the *plugin* — a `Perturb` bit the shipped plugin carries at zero — never
the harness's expectation. At 320×180:

| perturbation | bits | what fails |
| --- | --- | --- |
| no bridges | 1 | `--islands`: 6 floating on the letters, 4, 6, 22, and 62 in the three layers |
| bridge straight up from the island's top | 2 | `--shortest`: the offset ring's bridge 14 texels over the shortest, the blobs' worst 38 |
| a band W wide each side | 16 | `--width`: 3 and 7 cells across for 1 and 3 |
| no 4-connectivity floor | 32 | `--width`: the thin diagonal joins at corners only; 18 pieces float after 32 passes |
| a Gaussian footprint of the same quartile width | 512 | `--overspray`: 3.4e-2 from the chord fraction, allowed 4.9e-4 (its width passes, which is why the check is pointwise) |
| layers painted darkest first | 1024 | `--layers`: 189 of 316 decidable pixels right at 2 layers |
| ties broken toward the frame's centre | 4 | `--stability`: the square ring's bridge moves on 8 frames of 16 |
| last frame's bridges ignored | 8 | `--resize`: the tie goes left after the right was shorter |
| a resize forgets last frame's bridges | 256 | `--resize`: left after the resize |

And in `--offline`: a city-block reference distance fails `--exact`; a flood blind to the
pieces fails `--cutter`; no floor, and a band twice as wide, fail `--band`; a Gaussian
fails `--footprint`.

### The mutation

One character of the shipped GLSL, on a clean committed tree (f7724e0, and before that on
48f6ecc's with the same result): in the spray shader, `sum += tap.z * step( vec4( 0.75 ), … )` → `0.25`, so a
bridge (0.5 in the cut) is sprayed as if it were a hole. Caught by `--islands` (every
bridged island floats again in the OUTPUT: 6, 4, 6, 22 at 320×180; 6, 4, 6, 23 at 720p)
and `--width` (0 pixels of sheet across the square ring's bridge, want 1 and 3; 6 and 14
px at 720p) at both rasters: 6 of 29 checks at each. **Not** caught by `--shortest`, `--stability`, `--churn` or
`--resize`, which read the cut grid, not the picture, nor by `--overspray` and `--layers`,
whose fixtures have no bridges — correctly. It is the check that labels the painted
output that sees paint where a bridge is. Reverted with `git checkout
source/Shaders.cpp`; the tree was clean before and after. (A first, blunter mutation —
the flood's `l != firstLabel` to `==` — failed 20 of 26 checks at each raster: nothing was
bridged at all.)

---

## Decisions taken without asking

- **Invert, a control the spec does not list.** Four of six demo clips are mostly
  transparent and bright-on-transparent painted nothing; "paint the light" is one
  boolean. Default off: dark is paint, the stencil reproduces the picture's own polarity.
- **A transparent pixel is bare wall**, never a hole, with Invert on or off: there is no
  picture there to spray.
- **Output alpha.** Brick, Concrete and Plain walls cover the frame: opaque at Mix 1.
  Wall = Clip keeps the clip's alpha where no paint landed; paint is opaque where it did
  (premultiplied "over"). Mix blends RGBA with the clip.
- **The lattice: k = ceil(H / 540)**, so at most 540 rows: 180 at 320×180, 360 at 720p,
  540 at 1080p and 4K. The cutter's cost is in cells, so it is capped; toolpath's lesson
  (the verify rasters must run the shipping code) is kept in that k = 1 and k = 2 both run
  in verify.sh and the code is the same for every k. At 4K a texel is 4 px, so with no
  spray the edges step — the honest limit.
- **Everything in frame heights**; converted to lattice texels at the last moment.
- **The margin is sheet.** The sheet is bigger than the frame, so a piece touching the
  edge is held, and a bridge may end on the margin.
- **Sheet 4-connected, hole 8-connected**; a band never thinner than |nₓ| + |n_y|.
- **Shortest bridge to any other piece**, ties by (a.y, a.x, b.y, b.x) lowest first — a
  total order a translation preserves. One bridge per island per pass; islands whose
  partner already joined them this pass are skipped.
- **Kept bridges**: a bridge from last frame is kept — at the cell nearest where it was,
  within 2 texels of either end — while it is no more than 1 texel longer than the
  shortest. Kept ones are cut first. Stored in 0..1 of the lattice so a resize carries
  them. Measured cost: a kept bridge was at most 1.000 texel over the shortest.
- **Min Island drops** (fills with paint) a floating piece whose area is under the square
  of `Min Island`; they are never bridged. Default 1.2% of the frame height.
- **Layers are 1–4** (one a channel of the RGBA8 cut), an FF_TYPE_INTEGER. The cuts are
  `Threshold × (n − k + 1) / n`: the tones under Threshold divided evenly.
- **Palettes of four cans; n layers take the darkest n.** One layer is always the darkest
  can. From Clip: each layer's ink is the mean straight colour of the clip over its band
  of tone, on the CPU from the tone's readback (falls back to the palette if the band is
  empty).
- **The footprint is a uniform disc** (a cone's section at small angles), radius 0–2% of
  the frame height; weights exact disc-in-square areas.
- **Lift** is a Gaussian creep of σ = Lift × 0.8% under the sheet, weighted 1 on a
  bridge and 0.35 elsewhere, times Lift. A model chosen to look right, not measured.
- **Drips are static**: in hashed lattice columns (Drips × 45% of them), paint over 0.9
  runs down up to Drips × 12% of the frame height, scaled by how far over, thinning to
  half at the tip. Stepping them over frames would need state and a clock; not done.
- **The walls** are procedural in frame heights with integer-hash value noise: brick in
  stretcher bond, concrete with pits, a plain off-white.
- **The host's time only to tell a repeat** (v0.1.1; v0.1.0 had `SetTimeSupported(
  false )`): `SetTimeSupported( true )`, the fleet's `kRepeatSeconds` 0.0005 and
  `kMaxRepeats` 8, judged on the time in whatever unit it comes. Nothing moves with it; the
  drips stay static.
- **The cut is kept while nothing it reads has changed** (v0.1.1): the tone bit for bit,
  the `CutKey`, and a settled last cut. Paint controls (Distance, Pressure, Lift, Drips,
  Palette, Layer Colours, Wall, Mix) are not in the key; Smooth is, through the tone.
- **Test hooks live in the shipped plugin** (the `Perturb` bits, `...ForTest`), inert.
- **`StoatworksAbout.h`, `StoatworksAboutLinks.h`, `StoatworksAboutParams.h` and
  `ATTRIBUTIONS.md` are provisional hand copies**, adapted from toolpath's, with
  `guide=""` (no guide exists, so no guide button): register the project and re-run the
  syncs before the first release. (Done at the release: `StoatworksAbout.h` and
  `ATTRIBUTIONS.md` are generated now, and the guide button is in.)
- **The commit trailer names the model that did the work** (`Claude Opus 5.5`), as the
  session's instructions asked, over the brief's.
- **Defaults** (two layers, Mono on Concrete, Threshold 0.5, Smooth 0.3, bridges 0.5%,
  Min Island 1.2%, Distance 0.3%, Pressure 1.12, Lift 0.3, Drips 0.4), chosen by looking
  at Beat 001, Metalive 01, Trinity_09, BattleWeapon_Tank_09, Ethnik2_23 and
  IntoTheGlow_02 through `--pipe`. On dark opaque clips (Beat 001, IntoTheGlow) the
  defaults paint most of the frame black; that is the picture's polarity, and Invert or a
  lower Threshold is the answer.

---

## What is actually verified, and what is assumed

### Verified by measurement, on an M4 Max running macOS 26.4 (2026-09-25)

Every number is `tools/verify.sh` on this machine against a fresh universal Release
build, at 320×180 and 1280×720 and on the software renderer at 320×180, unless it says
otherwise.

- **Islands.** Letters 6 islands, nested rings 4 (4 deep), squares in squares 6 (3 deep),
  blobs 22 / 23, three layers of smoothed blobs 62 / 67 (71 at 1080p): 0 floating in the
  output; the plugin's count equal to the harness's; passes 1, 3, 1, 1 within ⌊log₂ F⌋ + 1
  (3, 3, 3, 5).
- **Shortest.** 39 bridges at 320×180, 40 at 720p and 1080p: every one exactly the
  brute-force shortest (all by brute force; none needed the EDT).
- **Width.** 1 and 3 cells (320×180), 3 and 7 (720p), 5 and 11 (1080p) across square
  bridges of W = 1.8/3.6, 3.6/7.2, 5.4/10.8 texels, exact in the output; 3, 5 / 3, 11 /
  3, 15 across 45° ones, exact; 0 floating.
- **Overspray.** Worst 4.88e-4 from the chord fraction at 320×180 and 720p (allowed 4.9e-4
  to 5.0e-4), 3.8e-4 at 1080p; width 1.5291 / 2.9128 texels for R 1.8 / 3.6 at 320×180
  (sampled chord 1.5283 / 2.9129), ratio 1.905 for 2; 1.983 at 720p, 1.993 at 1080p.
- **Layers.** 2 to 5 plateaus in order for 1 to 4 layers, every decidable pixel (312–318
  of 320; 1248–1276 of 1280) exactly its ink.
- **Stability.** 0 frames of 15 differ from the first translated, on the square ring (1
  bridge), letters (6), nested rings (4).
- **Churn** (0.2 px a frame, 60 frames): kept 6.78% / 5.08% / 2.77% of bridge-frames on
  letters / nested / blobs at 320×180 against 73.7% / 89.8% / 9.50% not kept; 7.06% /
  1.27% / 0.92% against 48.3% / 89.8% / 2.17% at 720p. A kept bridge at most 1.000 texel
  over the brute-force shortest; a fresh one 0.
- **Resize.** Fresh: left; kept: right; after 320×180 → 640×360 and 1280×720 → 640×360:
  right.
- **Offline.** 17 names within 16 characters and unique; the reference EDT equal to brute
  force on 41,795 cells; the cutter on 30 random grids (83 islands, nested up to 3 deep)
  exact; 2000 bands; the footprint within 3.0e-8.
- **Negative controls.** All nine fail their check; all five offline ones too.
- **Mutation.** Caught by `--islands` and `--width` at both rasters (above).
- **No dead controls**, all 14, with the four About entries skipped.
- **Every shader compiles** through `glslc`, all eight fragment and vertex texts, with no
  reserved word as an identifier.
- **`--pipe`** returns exactly two frames for two and a half, refuses an unknown cue (2),
  exits 1 on a failed render and on a closed stdout (`| head -c 1`, bash `PIPESTATUS`, not
  141); an option (Wall), a boolean (Invert) and an integer (Layers) step between cues, a
  slider (Mix) ramps.
- **The bundle** is universal (`x86_64 arm64`), exports `_plugMain`, carries
  `com.stoatworks.ffgl.stencil` and 0.1.0, ad-hoc signs, and `oxbow` reports
  `SW Stencil` / `SN01` / `effect` and renders 120 frames through `plugMain`.
- **Render cost**, `sntest --bench` (the defaults on blobs through letters, 2 layers, ~47
  islands, best of three runs of 30 frames, `glFinish` both sides), on a Mac busy with an
  ffmpeg encode on twelve cores, a VM and other harnesses on the same GPU, so the same
  bench moved by a factor of two between runs. Every run of the final build, best first:
  7.4–20 ms at 720p, 13–26 ms at 1080p, 22 ms at 4K (one run); of which the floods
  2.7–8.6 / 4.2–8.4 / 8.4 ms and the cutter 1.9–4.4 / 3.8–6.5 / 6.0 ms; one labelling
  0.13 ms at 640×360, 0.27 at 960×540; the later passes flood 0.24 of a grid. The first
  cutter was 33 ms at 1080p (the trap above).

### Added for v0.1.1 (2026-11-29, same machine, macOS 26.4.1)

`tools/verify.sh` green against a fresh universal build of v0.1.1 (`103bc45`), the oxbow
step and the "Arena presets" step included; the plist and `StoatworksAbout.h` read 0.1.1.

- **Redraw.** 10/10 at 320×180 and at 720p: each frame of the pan drawn three times, in
  seconds and in ms, 0 of 40 frames differ from drawn once (the bridges moved on 39); 40
  counted draws and 40 cuts for 120 draws; a stopped clock 160 counted draws for 40
  frames; another size a frame of its own. v0.1.0: 7/10, 37 of 40 frames differing on the
  nested rings at 320×180 (35 at 720p), 120 cuts.
- **Still.** 12/12: cut 2 times in the first 10 frames on the bench scene and the letters;
  0 cuts as the seven paint controls move (v0.1.0: 10); Threshold 3 and 2 cuts, Bridge
  Width 1; moving a pixel every fifth frame, cut 13 and 12 times in 30 frames, on every
  frame it moved; 0 frames and 0 bridges differ from cutting afresh. v0.1.0: 6/12.
- **GL state.** 26/26 at both rasters and on the software renderer: 0 items changed after
  any draw, InitGL or DeInitGL, 0 of 230,400 values different from a clean context at
  320×180. v0.1.0: 16/26, every value different with the host's blend, depth, scissor and
  cull on, every frame failed with its pixel buffers bound, and InitGL left the vertex
  array and array buffer at 0.
- **Construct.** The first constructor 10–22 µs (13–14 µs in verify.sh's runs), with a
  quoted log folder and a plain one; no folder made; the log written after InitGL. v0.1.0:
  3.2–5.1 ms, and under the quoted folder a shell syntax error and no log.
- **Repeat.** 30 frames of panned rings through `--pipe`: 0 differ at `--repeat 3` and at
  `--repeat 3 --millis` from `--repeat 1`, and the last two frames differ. v0.1.0: 9 of 30.
- **On the software renderer by hand**: `--redraw` 10/10 and `--still` 12/12, to 2⁻²⁰ (an
  instant on the nested rings at the defaults is about 1.5 s there).
- **Render cost** (`--bench`, verify.sh's final run, a shared GPU): cut afresh 7.7 ms at
  720p and 12.9 at 1080p (floods 2.7 / 4.2, cutter 2.1 / 4.3); 2 draws 8.0 / 13.5; a still
  0.66 / 1.8. The run before read 12.5, 12.7 and 1.1 at 1080p, and the fix's own 12.6,
  14.3 and 1.1. The new bench on v0.1.0's code at 1080p, on a busy machine: 39 ms for 2
  draws and 19 for a still, where two cuts and one (about 25 and 12.6) were expected.
  Cutting afresh costs the same in both versions.
- **Arena presets.** verify.sh's "Arena presets" step: the compiled-in XML is what
  `presets/arena.json` says.
- **In Arena 7.29 on macOS**, through its REST API: the plugin loaded, all six presets are
  listed and each recalls exactly (`arena_presets.py check`), and each was drawn there as a
  still on a test picture for a contact sheet (`arena_presets.py shots`). None was checked
  moving.

### Assumed, or not done

- ☠️ **In Resolume, only driven through REST on macOS, and through the Windows gate's
  still.** On macOS, v0.1.1's presets were checked in Arena 7.29 (above); the repeat guard,
  the kept cut, `HostGLState` and the quiet constructor are proven by the harness against
  what Arena does, not watched in Arena. Everything else was compiled, rendered and
  measured offline against the real plugin class in a headless CGL context, plus an `oxbow`
  load. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. **On Windows** (v0.1.0's release, 2026-09-25):
  MSVC compiled it first time in CI, and the DLL release.yml built passes the fleet's
  Arena gate on win-lab (Arena 7.27.1, Mesa llvmpipe):
  9/9, all 20 controls as declared, all 15 controls live over a noise floor of 0 — Bridge
  Width and Min Island only just (0.25, 0.30 levels on the gate's thumbnail), Drips and Lift
  1.3, the rest 5.8–76. One run; the gate's carrier is a still.
- **Seen on six demo clips only**, one frame each and a few seconds of Metalive; never on
  camera footage, never over minutes.
- **The render cost is heavy**: at 1080p most of a 60 fps frame here, more with more
  layers or islands. Whether Resolume leaves that much is unmeasured. The release
  re-measured it (README Status): on the demo clips at 1080p about 9–22 ms at the defaults,
  5–12 ms with one layer. **Two layers stay the default** because at one layer every
  palette sprays its near-black darkest can, so Palette would be nearly inert. From v0.1.1
  a still and a repeat draw no longer pay for a cut, but a moving clip still cuts every
  frame, and nothing has been timed inside Resolume.
- **CI runs a fixed list.** `.github/workflows/ci.yml` names its checks; `--redraw`,
  `--still`, `--glstate`, `--construct` and verify.sh's `construct` and `repeat` steps are
  not in it. They run in verify.sh only.
- **The jump flood has no proven bound**; the spec's 1-texel allowance was never needed,
  but it is an allowance, not a derivation.
- **Lift, drips, the walls and the palettes** are chosen to look right, not measured
  against anything.
- **At k = 3** (1081–1620-row compositions) the output's bilinear weights are thirds, not
  covered by the `--overspray` or `--islands` arguments above, and never run.
- **No OpenFX port, and no Preset control.** v0.1.1 adds six Arena-native presets in
  Resolume's own menu (see *Arena-native presets*). The About headers and ATTRIBUTIONS are
  generated since the release registered the project.

---

## What filming the release video found (2026-09-25)

The video (`stoatworks-backend/video/projects/stencil/`) is `sntest --pipe` over Resolume's
demo clips from one cue sheet. A still per beat, looked at before cutting, found:

- **Dark is paint, so a bright subject on transparency paints nothing** at the defaults
  (Ethnik2_23's fire: a bare wall). Kept as a beat, with Invert turning it on.
- **Invert at the default Threshold paints little on the dark demo loops** (Ethnik2,
  Enter5, FogAndDust, SpaceUniverse: specks). Invert usually wants Threshold raised too.
- **The default Pressure (1.12, over kSaturation 0.9) hangs a fringe of drips** from the
  lower edge of nearly every solid run of paint (18% of columns at Drips 0.4). That is the
  default look; the guide says to take Pressure under 0.9 or Drips to 0 for clean edges.
- **One layer makes Palette nearly inert**: every palette's darkest can is a near-black.
  This is why the release kept two layers as the default rather than the cheaper one.
- **The pan beat is a whole-pixel pan** (ffmpeg's crop takes whole pixels: one pixel every
  two or three frames). Measured on the take, pixels changing > 8/255 frame to frame over
  43–49 s at 960×540 grey: the source 10.3% mean, the stencil 3.9%. The bridge churn itself
  is `--churn`'s number (1–7% kept), not measured on the take.

## The release cost measurement (2026-09-25)

`sntest --bench` measures only the bench scene. For real clips the release put 90 decoded
1080p frames of three demo clips through `--pipe` and timed the wall clock, then subtracted
the harness's own frame I/O (~9 ms: the bench scene rendered once to PNG and put through
`--pipe` read 24–25 ms against `--bench`'s 15–16 ms). Estimates, not a check: skulls ~22 ms
(1 layer ~12), Metalive ~14 (~7), Trinity ~9 (~5).

## Open questions

- **Should kept bridges follow the content?** They hold still in the frame, so on a pan
  they lag and step (`--churn` measures it). Estimating each island's motion from its
  centroid frame to frame would let a kept bridge ride with it.
- **Two bridges for a big island?** A cutter bridges for strength as well as for
  connection; one bridge per pass leaves a large island hanging by a thread.
- **Bridge to held sheet when nearly as short?** It would cut the passes (and the flood
  cost) at the price of the spec's "shortest".
- **The lattice cap.** 540 rows keeps 4K at the cost of 1080p; 360 would roughly halve
  the cost and make 4K edges six pixels a step.
- **Drips that run over time**, which would need state and a clock.
- **Auto levels.** Dark opaque clips paint almost everything at the defaults; a
  threshold relative to the clip's own tones would flicker unless smoothed over frames.

---

## The browser demo

`demo/` is the page at **stencil-demo.stoatworks-labs.com** (2026-09-25), on the fleet's kit
(`stoatworks-backend/resolume-demo`, vendored by its `sync.sh`).

**What is the plugin's.** The version line and all ten GLSL bodies of `Shaders.cpp` (the
vertex shader, the PCG hash, detect, blur, seed, flood, second, spray, settle, composite)
are spliced into `demo/plugin.js` by `demo/tools/sync_shaders.py`, tabs and comments
included; the same script copies the constants of Controls.h, Stencil.h (the lattice, the
keep slack and radius), Shaders.h and Palette.h, the five palettes and the three option
lists into `demo/controls.js`. `demo/tools/check_shaders.py` holds all of it to the C++
character for character (`tools/verify.sh` runs it; one character of the spray shader,
`kSheetLift` and one wall name each made it fail). **The jump flood is the plugin's own
flood shader** in WebGL2 on RGBA32UI targets, with `Stencil::flood`'s schedule and region;
the seconds are read back as RGBA_INTEGER (all WebGL2 promises for an integer target), the
tone as RGBA/FLOAT, four values a texel with the first kept.

**What is a port, which only a reader checks.** `demo/cutter.js` is `Bridge.cpp` —
labelling by runs and union-find, the Min Island drop, the passes, each floating piece's
shortest bridge to any other piece with the (length², a.y, a.x, b.y, b.x) order, the kept
bridges (nearest the old end within 2 cells, ≤ 1 cell over the shortest, cut first), the
flood's box after the first pass, the band with its |nₓ| + |n_y| floor. `demo/controls.js`
is Controls.cpp (in `Math.fround` steps, as the C++ is float; `powf` is `Math.pow` rounded
once, which may differ in the last bit), Palette.cpp's `Ink` and Spray.cpp. The frame
sequence in `plugin.js` is `Stencil::ProcessOpenGL`'s as of v0.1.0. Not ported: the
`Perturb` hooks; nor v0.1.1's repeat guard and kept cut, so the page cuts on every frame it
draws; nor the Arena presets (Resolume's menu, not a control; the page keeps its own). The
page's notes and the comment at the top of `plugin.js` say the plugin reads the host's time
only to tell a repeat draw from a new frame (since v0.1.1; v0.1.0 read none).

**What was measured, once, on this M4 Max (2026-09-25).**
- **The cutter port against the C++, exact.** A scratch driver linked `Bridge.cpp` and node
  ran `cutter.js`, both handed the same exact flood (brute force over 4-boundary cells, ties
  by (y, x)) and carrying last frame's bridges through 0..1 of the lattice as the plugin
  does. On 48 random streams of 6 frames (noise, rings in rings, discs, letter blocks, 30–110
  × 20–70, panned up to a cell a frame, bridge widths 0–7.2, Min Island areas 0–30): 288
  frames, 992 islands, 293 dropped, 990 bridges (794 kept, 142 in a second or third pass)
  — **the two outputs identical byte for byte**, every bridge, pass count and cell of every
  cut grid. On 168 layer-frames of the page's own 962 × 542 grids (eight clip and control
  settings, eight renders each, history carried): 206 bridges, identical again.
- **The page's WebGL2 flood against exact.** On those 168 layer-frames the page's own
  output (GPU flood) equals the exact-flood replay: every bridge and every cell.
- **End to end against the plugin.** The page's input frames through `sntest --pipe`
  (the real plugin class) against the page's canvas, five first frames at 960 × 540 (the
  defaults on Lights on black and on the Synthetic scene; four layers From Clip on Brick;
  Lift 1, Drips 1, Pressure 0.8, Distance 0.5; Min Island 0 over the clip): **0 pixels
  differ**, on ANGLE on Metal. One machine, a few frames.
- Loaded headlessly: no console errors; Layers 2 → 1 changed 43,943 of 518,400 pixels;
  Bridge Width to 2% visibly thickens the bridges.

**Traps.** The kit has no integer control, so Layers is a dropdown of 1–4 (its index + 1).
The clip list leads with *Lights on black*: bright discs on black are islands in paint, so
the defaults show bridges at once; the geometry card's rings are thin enough that Min
Island drops most of them.

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`). Every one sets Layers,
Smooth, Bridge Width, Min Island, Distance, Pressure, Lift, Drips, Palette, Layer Colours
and Wall. Ledger keyed `SN01`.

| preset | what it is (slider values in `arena.json`) |
| --- | --- |
| Street Brick | the defaults with Layers 3, Street, Brick |
| Clean Cut | 1 layer, Mono, Plain; Distance 0.05 (0.1%), Pressure 0.42 (0.84, under kSaturation), Lift 0, Drips 0 |
| Pop Poster | 4 layers, Pop, Plain; Smooth 0.5, Bridge Width 0.367 (0.3%), Min Island 0.4 (2%), Distance 0.1, Pressure 0.42, Lift 0.1, Drips 0. The dearest: four layers were 31–33 ms at 1080p on the bench scene (v0.1.0's release runs) |
| Weathered Sepia | 2 layers, Sepia, Concrete; Smooth 0.5, Bridge Width 0.769 (1%), Min Island 0.4, Distance 0.4 (0.8%), Pressure 0.7 (1.4), Lift 0.8, Drips 0.7 |
| On the Clip | 2 layers, From Clip on the Clip wall (Palette Mono, inert there); Pressure 0.42, Lift 0.2, Drips 0; the clip's alpha kept where no paint lands |
| Cool Concrete | the defaults with Layers 3, Cool |

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(stencil_core … SN01)`) compiles that in, so commit both: the build
  needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's
  `build . --check` and fails if the XML is stale; it is skipped loudly when the kit is
  missing (`ARENA_PRESETS_KIT` overrides the path).
- **Choices are written by option NAME** ("Street", "From Clip", "Brick"), looked up in
  `presets/arena-schema.json`'s stored values, never by position.
- **`keep` (no preset touches them):** Threshold and Invert (they depend on the clip's
  brightness: dark is paint, and a bright subject needs Invert), Mix and Arena's Opacity.
  The About block is text and buttons: never carried.
- **Interactions a preset author should know**: Drips do nothing unless Pressure is over
  0.45 (0.9, `kSaturation`); Palette does nothing with Layer Colours on From Clip (bar a
  layer whose band of tone is empty, which falls back to its can); with one layer every
  palette is its near-black darkest can.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control
  list into `presets/arena-schema.json` (15 controls, 3 choices; redo it when a control
  changes); `check` and `shots` need Arena restarted on the new build, because it reads
  the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process, only inside
  Arena or Avenue. It replaces only a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks: keep the names stable.
  `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never
  here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build`
  refuses one.
- In Arena 7.29 on macOS all six were listed, recalled exactly and drawn as stills on a
  test picture, never watched moving.

---

## Siblings

- **toolpath** — the jump flood, its schedule, the integer `PassBuffer`, the lattice.
- **tinsel** — `sweep.py`, the trap list, the harness shape.
- **gate** — this tranche's `verify.sh` shape: the software-renderer pass, the `--pipe`
  steps for options and events.
- **repousse** — `*_RENDERER=software`.
- **graticule** — the integer parameter; the provisional About.
- **oxbow** — `oxbow probe` and `oxbow selftest` are what load this bundle as a host.
