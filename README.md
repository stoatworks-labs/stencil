# stencil

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The stencil is measured rather than
> taken on trust: an offline harness drives the real plugin class in a headless GL context and
> reads every property back out of what it renders, with geometry of its own, at two rasters and
> on Apple's software renderer. No island is left floating, every bridge is the shortest there is
> and the width it should be, the overspray across an edge is the shape it should be, the layers
> stack dark over light, a picture panned by whole cells gets the same bridges moved with it, and
> a resize keeps last frame's bridges. Each of those checks has a negative control that proves it
> can fail. In Resolume on macOS it's only been driven through Arena's REST API: v0.1.1
> loads in Arena 7.29, and its six presets are listed, recalled exactly and drawn there as
> stills on a test picture, never watched moving. On macOS it's also loaded by
> [oxbow](https://github.com/stoatworks-labs/oxbow), which is a real FFGL host but isn't
> Resolume. On Windows v0.1.0 loads and renders in Arena 7.27.1, on software rendering;
> v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. See [Status](#status).

Spray paint through a cut stencil, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue. It cuts the clip into a proper stencil first, with bridges so the middle of
the O doesn't fall out, then sprays paint through it.

![Resolume's demo clip Metalive 01 as a three-layer stencil on a brick wall: a tumbling mass of golden plates cut into cream, red and black, the black split by thin bridges, paint dripping from its lower edges](docs/hero.png)

<sub>One frame, rendered by `sntest --pipe`, the offline harness, rather than captured from
Resolume. Resolume's bundled demo clip Metalive 01 with three layers of the Street cans on
the Brick wall.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/stencil/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`stencil-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/stencil/releases/download/v0.1.1/stencil-0.1.1-macos-universal.dmg) | 312 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`stencil-macos-universal.zip`](https://github.com/stoatworks-labs/stencil/releases/latest/download/stencil-macos-universal.zip) | 263 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`stencil-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/stencil/releases/download/v0.1.1/stencil-0.1.1-windows-x86_64-setup.exe) | 284 KB |
| x64 · .zip archive | [`stencil-windows-x86_64.zip`](https://github.com/stoatworks-labs/stencil/releases/latest/download/stencil-windows-x86_64.zip) | 159 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/stencil/releases](https://github.com/stoatworks-labs/stencil/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Stencil: spray paint through a cut stencil, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=T6u7w-wOPwk)

## The one idea

A stencil is a sheet with holes cut in it, and paint goes through the holes. **A stencil
can't hold a floating piece.** The middle of an O, the counter of an A, an island of
light inside a shadow: cut them out and they fall out. So a cutter leaves **bridges**,
thin strips of sheet that tie every island to the rest. Then the paint is sprayed from a
nozzle at a distance, and some of it creeps under the edges of the sheet.

So the clip's tone is cut at one to four thresholds, and each layer's sheet is labelled
into pieces. Every piece that doesn't reach the frame's edge is an island, and gets the
shortest bridge there is from it to any other piece, found by a jump flood that carries
two seeds a texel: the nearest sheet, and the nearest sheet of a *different* piece. An
island bridged to another island still floats, so it goes round again until nothing does.
Then the paint is the hole convolved with the nozzle's footprint.

## What falls out

Nothing here is drawn on. Each one is the stencil doing what stencils do:

- **The gap in the O.** Every enclosed shape is broken where its ring is thinnest, because
  that's where the shortest bridge is: the split letters, the segmented shadows, the
  rings of a target with one spoke each.
- **Islands inside islands.** A ring inside a ring inside a ring: each one is tied to its
  nearest neighbour, and pieces that were only tied to each other get tied on again, until
  everything hangs off the frame.
- **Layers, dark over light.** Each layer is its own stencil, sprayed lightest first, so
  the darker cuts land on top and n layers give n + 1 tones including the bare wall. Each
  layer has its own bridges, and a dark layer's bridge shows the lighter paint beneath it.
- **The halo.** A nozzle further away sprays a wider cone, so the paint fades across every
  edge over a distance in proportion to it (the fraction of a disc on one side of a line).
- **Creep under lifted sheet.** A stencil never lies quite flat. Paint gets under every
  edge a little and under a bridge most, because a bridge is a thin strip that lifts, so
  bridges read as ghostly lines rather than clean gaps when Lift is up.
- **Drips.** Where more paint lands than the wall can hold, the excess runs down from the
  lower edges in a few columns.

### The honest limit

The stencil is cut on a lattice of at most 540 rows (at 4K every texel is four pixels), so
with the spray at its sharpest the edges step. A bridge is always a straight strip and
always the shortest. A real cutter also bridges for strength, and would add a second
bridge to a big island, which this never does: every island gets one bridge per pass, no
more. Bridges from the previous frame are kept while they stay within a texel of the
shortest, so on a still clip they hold still; on a panning clip they hold still in the
*frame* until they fall behind, then step. The drips are static, appearing with the
paint rather than running over time. The inks are opaque, never mixed.

## Controls

| Group | |
| --- | --- |
| **Cut** | Layers (1–4), Threshold (the lightest cut; the layers divide the tones under it evenly), Invert (paint the light instead of the dark), Smooth (a blur before cutting), Bridge Width (0.1–2% of the frame height), Min Island (islands smaller than this square are dropped and painted, as a cutter drops a speck). |
| **Spray** | Distance (the nozzle's footprint through an edge, 0–2% of the frame height), Pressure (paint laid, 0–2; over 0.9 it drips), Lift (paint under the sheet, most under bridges), Drips (nothing at all unless Pressure is over 0.9, slider 0.45). |
| **Paint** | Palette (Mono, Street, Sepia, Pop, Cool: n layers take the darkest n cans), Layer Colours (the palette, or each layer's mean colour in the clip, when Palette does nothing), Wall (the clip itself, brick, concrete, plain), Mix. |

The defaults are two layers of the Mono cans on concrete, cut at half tone with a little
smoothing, bridges half a percent of the frame high, specks under 1.2% dropped, sprayed
from close in with a little lift and a few drips. I chose them on Resolume's demo clips.

**Alpha.** A transparent part of the clip is bare wall: it's never painted, with Invert
on or off. With a brick, concrete or plain wall the output is opaque at Mix 1, because the
wall covers the whole frame. With Wall set to Clip the clip's own alpha is kept where no
paint landed, and paint is opaque where it did.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel)
has six presets for SW Stencil. Stencil has no Preset control, so all six are Arena-only.
Each sets Layers, Smooth, Bridge Width, Min Island, Distance, Pressure, Lift, Drips,
Palette, Layer Colours and Wall:

- **Street Brick**: the defaults with three layers of the Street cans on the Brick wall.
- **Clean Cut**: the classic one-sheet stencil. One layer (a near-black can) on the Plain
  wall, a sharp nozzle (Distance 0.1%), no lift, and Pressure 0.84, under what the wall
  holds, so no drips.
- **Pop Poster**: four layers of the Pop cans (yellow, magenta, blue, black) on the Plain
  wall, smoother (0.5%), thinner bridges (0.3%), specks under 2% dropped, a sharp nozzle
  and no drips. Four layers make it the most expensive of the six: 31–33 ms a frame at
  1080p on the harness's bench scene, cut afresh.
- **Weathered Sepia**: two layers of the Sepia cans on Concrete, sprayed from further back
  (Distance 0.8%) through thick bridges (1%), the sheet lifted (Lift 0.8, so the bridges
  go ghostly), heavy paint (Pressure 1.4) and long drips (0.7).
- **On the Clip**: two layers in the clip's own colours (Layer Colours on From Clip),
  sprayed on the clip itself (Wall on Clip), a little lift and no drips. The clip's alpha
  is kept wherever no paint landed.
- **Cool Concrete**: the defaults with three layers of the Cool cans (ice, teal, navy, ink).

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

They leave **Threshold** and **Invert** alone, because those depend on how bright your
clip is (dark is paint, and a bright subject needs Invert), and **Mix** and Arena's own
Opacity too. Worth knowing when you start from one: Drips do nothing unless Pressure is
over 0.9 (slider 0.45), Palette does nothing with Layer Colours on From Clip, and with one
layer the palettes look almost the same, because every palette's darkest can is a
near-black.

There's nothing to install: the first time Arena or Avenue loads Stencil, it writes them
into `Documents/Resolume Arena/Presets/Video Effects/SW Stencil/` (Avenue's own folders
in Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes
nothing. Stencil only replaces a preset it wrote and you haven't changed: edit one and
yours stays, delete one and it stays gone. Delete the `SW Stencil` folder to get them all
back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 25 September 2026. v0.1.1 adds the
presets above, and:

- **Resolume drawing the same moment more than once no longer cuts the stencil again.**
  Resolume draws each moment for its preview, its output and its thumbnails. Every one of
  those draws used to cut the stencil again against the bridges the draw before had just
  made, and the cutter can choose differently the second time, so the bridges moved
  between draws. Now the plugin asks for Resolume's time, and a draw of a moment it has
  already drawn, at the same size, only repaints the frame it has: the bridges stay put
  and the extra draw costs almost nothing. More than eight draws in a row at one time is a
  stopped clock rather than a repeat, and from there every draw counts again, so the
  stencil still follows the clip.
- **A still clip isn't cut again every frame**, nor is one where you're only moving paint
  controls (Distance, Pressure, Lift, Drips, Palette, Wall, Mix). The cut is kept while
  the tone is the same to the bit, the cut controls are the same, and the last cut handed
  back exactly the bridges it was handed. On the bench scene at 1080p that's 1.1–1.8 ms a
  frame, where a fresh cut cost 12.5–12.9 ms in the same runs. A moving clip is still cut
  on every frame.
- **It no longer changes Resolume's OpenGL settings**, and Resolume's settings no longer
  change its picture. In the harness, a host's blending, depth test, scissor or culling
  used to change every pixel, and a bound pixel buffer made every frame fail.
- **Adding it no longer runs a shell command.** Creating the first instance took 3.2–5.1
  ms, and a quote in the log folder's path meant nothing was ever logged. In the harness
  creating one now takes microseconds, and the log opens when the plugin first sets up its
  graphics. Inside Resolume the first instance also writes the presets, and logs that it
  did.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST
API. It loads, and all six presets are listed under SW Stencil and recall exactly the
values `presets/arena.json` asks for, read back through the API. Each was drawn there as
a still on a test picture; none was watched moving, so the fixes above are proven by the
harness, not in Resolume.

There's a [user guide](https://stoatworks-labs.com/software/stencil/guide/) and a
[project page](https://stoatworks-labs.com/software/stencil/).

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4.1) against a fresh universal
Release build of v0.1.1, its oxbow step and its "Arena presets" step included, running
every check at 320×180 and 1280×720 and again on Apple's software renderer, which is what
a GPU-less CI runner has; the geometry checks passed at 1920×1080 and 333×187 by hand (for
v0.1.0). On the software renderer it leaves out `--redraw` and `--still`, which take about
10 and 5–13 minutes there; run there by hand, they pass, 10 of 10 and 12 of 12. Here's
what it shows:

- **No island floats.** On the letters O A B 8 (6 islands), rings nested four deep (4),
  squares in squares three deep (6) and random blobs (22 at 320×180, 23 at 720p), and
  three layers of smoothed blobs (62 and 67), the harness's own flood fill of the output
  finds 0 pieces of sheet cut off from the frame. The plugin found exactly the islands the
  harness counts in the input. Passes: 1 for everything but the nested rings, which take
  3, within the bound of ⌊log₂ F⌋ + 1.
- **Every bridge is the shortest.** 39 bridges at 320×180 and 40 at 720p, every one exactly the
  brute-force shortest gap of its pass (the spec allows a texel; none needed it). With
  last frame's bridges kept on a slow pan, a kept bridge was at most 1.000 texel longer
  than the shortest, which is what keeping allows.
- **Width.** Square to a gap, 2⌊W/2⌋ + 1 cells exactly, read off the output (1, 3 at
  320×180; 3, 7 at 720p; 5, 11 at 1080p). At 45°, 2⌊W/√2⌋ + 1 exactly, and a bridge thinner
  than a cell stays 4-connected.
- **Overspray.** Across a straight edge the paint is the chord fraction of a disc of the
  footprint's radius within 4.9e-4 (one half-float ulp; allowed 4.9e-4 to 5.2e-4), and its
  25–75% width doubles with Distance (1.905× at 320×180 for 2×, where the footprint is 1.8
  and 3.6 texels; 1.993× at 1080p).
- **Layers.** 1 to 4 layers give 2 to 5 plateaus in order, darkest ink first, every
  decidable pixel exactly its ink.
- **Stability.** Panned a whole texel a frame, the square ring, the letters and the nested
  rings get the first frame's bridges translated on every frame. Panned 0.2 px a frame for
  60 frames, 6.8% / 5.1% / 2.8% of bridges change from one frame to the next at 320×180
  keeping last frame's bridges (letters, nested rings, blobs), against 74% / 90% / 9.5%
  without; 7.1% / 1.3% / 0.9% against 48% / 90% / 2.2% at 720p.
- **Resize.** A resize mid-run keeps last frame's bridges where a fresh instance would
  choose differently.
- **Negative controls.** No bridges fails the islands; bridging straight up fails the
  shortest; a band twice as wide, and a thin diagonal without its connectivity floor, fail
  the width; a Gaussian footprint of the same quartile width fails the overspray; painting
  darkest first fails the layers; ties broken toward the frame's centre fail the
  stability; ignoring, or a resize forgetting, last frame's bridges fails the resize.
- **Repeat draws** (from v0.1.1). A slow pan of 40 frames, each drawn three times at its
  own host time, in seconds and in milliseconds as Arena sends them, gives the same
  pictures as drawing each once, value for value, and each moment is cut once: 120 draws,
  40 cuts. v0.1.0 cut all 120, and on the nested rings at the defaults 37 of the 40 frames
  differed. A clock that stops still moves the stencil on (past eight draws at one time,
  every draw counts), and a draw at another size is a frame of its own. Through `--pipe`,
  30 frames of panned rings drawn three times a moment are the same bytes as drawn once
  (v0.1.0: 9 frames differed).
- **Stills** (from v0.1.1). A still is cut twice in its first ten frames and then kept;
  the seven paint controls moved over it cut nothing (v0.1.0: a cut every frame);
  Threshold or Bridge Width cuts again; a clip that moves a pixel every fifth frame is cut
  on every frame it moved. Every picture and every bridge is what cutting afresh gives.
- **The host's GL state** (from v0.1.1). A host state that is none of the defaults
  (blending, a depth test, a scissor, culling, a program, a vertex array, textures on four
  units, pixel buffers and row lengths) comes back unchanged from every draw, InitGL and
  DeInitGL, and the picture is a clean context's, value for value: 26 of 26. v0.1.0
  failed 16: it left the host's units, program and vertex array at nothing, and the host's
  state changed every value of its picture, or failed every frame with a pixel buffer
  bound.
- **Loading** (from v0.1.1). The first instance in a process takes 10–22 µs (v0.1.0:
  3.2–5.1 ms) and makes no folder, and the log appears at InitGL, through a folder name
  with a quote in it too (v0.1.0 logged nothing there).
- **Arena presets** (from v0.1.1). The preset XML compiled into the plugin is what
  `presets/arena.json` says.
- **No dead controls**: all 14 change the picture.
- **The bundle** is universal, and oxbow sees `SW Stencil`, `SN01`, an effect, and renders
  120 frames through it.

Render cost, `sntest --bench` (the defaults on the bench scene of blobs through letters,
two layers, 47 islands at 720p and 46 at 1080p, best of three runs of 30 frames, `glFinish`
both sides). From v0.1.1 the main columns are **cut afresh**: every frame cut from
scratch, as a moving clip is (the bench scene is a still, which v0.1.1 would otherwise
cut twice and then keep). **2 draws** is a moment drawn twice at one host time, as
Resolume draws its preview and its output; **still** is a frame of the still bench scene,
its cut kept once it has settled. The milliseconds in v0.1.1's final `tools/verify.sh`
run (2026-11-29, one run, on a GPU other work was sharing):

| | lattice | cut afresh | the floods | the cutter (CPU) | 2 draws | still |
| --- | --- | --- | --- | --- | --- | --- |
| 1280×720 | 640×360 | 7.7 | 2.7 | 2.1 | 8.0 | 0.66 |
| 1920×1080 | 960×540 | 12.9 | 4.2 | 4.3 | 13.5 | 1.8 |

So a second draw of a moment costs about the composite, and a still the spray and the
composite with no cut. v0.1.0 cut every draw: this bench run on v0.1.0's code, on a busy
machine, read 39 ms for 2 draws and 19 for a still at 1080p, where two cuts and one (about
25 and 12.6) were expected. Earlier runs of v0.1.1 read 12.7–14.3 ms for 2 draws
and 1.1 for a still at 1080p.

v0.1.0's runs (2026-09-25), when every draw was cut afresh. This Mac was busy with other
work throughout (an ffmpeg encode on twelve cores, a VM, other plugins' harnesses on the
same GPU), so the same bench moved by a factor of two between runs; the range is every run
of the final build, the best first:

| | lattice | cut afresh | the floods | the cutter (CPU) |
| --- | --- | --- | --- | --- |
| 1280×720 | 640×360 | 7.4–20 | 2.7–8.6 | 1.9–4.4 |
| 1920×1080 | 960×540 | 13–26 | 4.2–8.4 | 3.8–6.5 |
| 3840×2160 | 960×540 | 22 (one run) | 8.4 | 6.0 |

The bridging is most of it: the floods (every pass of every layer, with the label upload
and the readback stall) and the cutter on the CPU. A labelling of one layer on its own is
0.13 ms at 640×360 and 0.27 ms at 960×540, and the passes after the first flood a quarter
of a grid. The lattice stops at 540 rows, so 4K costs what 1080p does, bar the composite.
It isn't cheap: at 1080p it's most of a 60 fps frame even at its best here, and more
layers or more islands cost more. Before the cutter's rework it was 33 ms at 1080p.

Measured again for v0.1.0's release at a quieter moment, every frame cut afresh (three runs
each): the bench scene at the defaults 9.5–11.4 ms at 720p, 14.9–16.3 ms at 1080p,
15.4–17.0 ms at 4K; one layer 7.8–9.1 ms and four layers 31–33 ms at 1080p. On Resolume's
demo clips at 1080p through `--pipe`, less the harness's own frame input and output (~9 ms,
measured by putting the bench scene through both ways): the skulls about 22 ms (one layer
about 12), the sphere about 14 (7), three rings about 9 (5). **The default stays at two
layers**: one layer would be cheaper, but every palette's darkest can is a near-black, so
Palette would do almost nothing and the dark-over-light tones would go. The user guide says
how to make it cheaper.

### In Resolume

**v0.1.1 in Resolume Arena 7.29 on macOS**, through its REST API only: it loads, all six
presets are listed and each recalls exactly, and each was drawn there as a still on a test
picture. Nobody has watched it moving in Arena's window.

**v0.1.0 in Resolume Arena 7.27.1 on Windows** (win-lab, software rendering, no GPU): the DLL
release.yml built loads, registers as `SW Stencil` / `SN01` / effect, all 20 host controls match
the declaration, it renders, Arena's log stays clean, and all 14 valued controls plus Opacity
move the picture: 9 of 9 of the fleet's Arena gate, one run. The gate's picture is a still, and
software rendering says nothing about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

### Not done

- **In Resolume on macOS, only driven through Arena's REST API**: the presets listed,
  recalled and drawn as stills. Never watched moving in Arena, never timed there, never in
  a show.
- Seen only on six of Resolume's bundled demo clips, never on camera footage.
- No OpenFX port, and no Preset control: the six presets are only in Resolume's own menu.

## Try it in your browser

**[stencil-demo.stoatworks-labs.com](https://stencil-demo.stoatworks-labs.com/)** runs the
plugin's own shaders in WebGL2 (the jump flood that measures every bridge included) on
generated clips, with the plugin's own controls. It's a demo rather than the plugin: the CPU
half, the union-find cutter in `Bridge.cpp`, is **ported to JavaScript** (`demo/cutter.js`),
and a port is checked only by a reader and by the one comparison against the C++ recorded
in [AGENTS.md](AGENTS.md#the-browser-demo). The page says what else it doesn't do.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```sh
git clone --recurse-submodules https://github.com/stoatworks-labs/stencil
cd stencil
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

The macOS bundle is universal (Apple Silicon and Intel). `cmake --install build` copies it
into `~/Documents/Resolume Arena/Extra Effects`; for Avenue, pass
`--prefix "$HOME/Documents/Resolume Avenue/Extra Effects"`.

## Building and testing

```sh
tools/verify.sh                                   # everything
./build/sntest --list                             # the parameters
./build/sntest --islands --size 320x180           # one check
./build/sntest --negative                         # every check can fail
./build/sntest --redraw --still --glstate         # repeat draws, stills, the host's GL state
./build/sntest --construct                        # a constructor takes microseconds (run it alone)
SNTEST_RENDERER=software ./build/sntest --shortest   # on Apple's software renderer
python3 tools/sweep.py                            # no dead controls
ffmpeg -i clip.mov -f rawvideo -pix_fmt rgba - | ./build/sntest --pipe --size 1280x720 | ffplay -f rawvideo -pixel_format rgba -video_size 1280x720 -
```

`--pipe --repeat 3` draws every frame three times at one host time, as Resolume does, and
`--millis` sends that time in milliseconds from far in, as Arena does.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`,
which is committed and compiled into the plugin, and `tools/verify.sh` checks it is
current.

`CLAUDE.md` is the command reference and `AGENTS.md` the reasoning: the cutter, the
traps, and where every tolerance comes from.

## License

MIT — see [LICENSE](LICENSE). What it builds on is in [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
