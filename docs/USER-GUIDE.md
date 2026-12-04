# Stencil user guide

Stencil is spray paint through a cut stencil, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. It cuts the clip into a stencil, one sheet per
layer, bridges every island so nothing falls out, and sprays paint through the holes.

There's no posterise filter or spray texture involved. A stencil can't hold a floating piece: cut
out an O and its middle falls out. So every island gets a **bridge**, the shortest strip of sheet
there is from it to any other piece, and the plugin goes round again until nothing floats. Then
the paint is sprayed through the holes from a nozzle at a distance. The look falls out of that:
the gap in the O where its ring is thinnest, islands inside islands all hung off the frame, layers
sprayed dark over light, a halo in proportion to the nozzle's distance, ghostly bridges where the
sheet lifts, and drips.

![Resolume's demo clip Metalive 01 as a three-layer stencil on a brick wall: a tumbling mass of golden plates cut into cream, red and black, the black split by thin bridges, paint dripping from its lower edges](hero.png)

*Resolume's bundled demo clip Metalive 01 through the plugin with three layers of the Street cans
on the Brick wall, rendered by the offline harness rather than captured from Resolume.*

> **Before you rely on this:** this is **v0.1.1**, and it's still early days. The stencil is
> measured rather than asserted, by a harness that drives the real plugin class without a window
> and reads every property back out of the picture it renders, at two rasters and on a software
> renderer. After bridging, a flood fill of the output finds no piece of sheet cut off from the
> frame, on letters, rings nested four deep, squares in squares and random blobs. Every bridge is
> exactly the shortest gap from its island to another piece, checked against brute force, and a
> bridge is exactly the stated width and stays 4-connected. The paint across a straight edge is
> the chord fraction of the nozzle's disc to within one half-float step, n layers give n + 1
> tones with the darkest on top, a picture panned by whole cells gets the same bridges moved with
> it, and a resize keeps last frame's bridges. Nine models, broken on purpose, are each shown to
> fail their check, and all 14 controls are shown to change the picture. It's **heavy for a VJ
> effect** (see Performance). On macOS, Resolume has only driven v0.1.1 through Arena's REST
> API: it loads in Arena 7.29, and its six presets are listed, each recalls exactly, and each was
> drawn there as a still on a test picture, never watched moving. The fleet's own test host,
> `oxbow`, has run it for 120 frames.
>
> On Windows, the DLL release.yml built for v0.1.0 loads in Resolume Arena 7.27.1 on
> software rendering (win-lab, Mesa llvmpipe, no GPU), registers as `SW Stencil` / `SN01` /
> effect, all 20 host controls match what the plugin declares, it renders, Arena's log stays
> clean, and all 14 valued controls and Arena's own Opacity move the picture (against a noise
> floor of 0; Bridge Width and Min Island only just, at 0.25 and 0.30 levels, on the gate's small
> thumbnail). That's 9 of the fleet Arena gate's 9 checks, in one run. The gate's picture is a
> still, so it says nothing about how the bridges move, and software rendering says nothing about
> a GPU or about speed. MSVC compiled it first time. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. Try it
> on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download carries one effect, **SW Stencil**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then shows up in the effects
browser as **SW Stencil**.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`. It's
Developer ID-signed and notarised (the downloaded `.dmg` and the bundle inside the `.zip` both
read `Notarized Developer ID`), so the bundle just loads. The Windows download is an x64
installer or a `.zip`. It isn't code-signed, so the installer trips SmartScreen once:
**More info** → **Run anyway**.

---

## How a stencil is cut

A stencil is a sheet with holes in it, and paint goes through the holes. Anything cut out
completely (the middle of an O, the counter of an A, an island of light inside a shadow) falls
out. So a stencil cutter leaves **bridges**: thin strips of sheet that tie every island to the
rest. The plugin does the same:

| the mechanism | what comes out |
| --- | --- |
| each layer's sheet is labelled into pieces; a piece that reaches the frame's edge is held | **islands**: the counters of letters, light inside shadow |
| every island is tied by the **shortest** strip from it to any other piece | **the gap in the O**, where its ring is thinnest; split letters, segmented shadows |
| an island tied only to another island still floats, so it goes round again | **islands inside islands**, tied on one to the next until everything hangs off the frame |
| one threshold per layer, sprayed lightest first | **n + 1 tones** including the bare wall, dark over light, each layer with its own bridges |
| the holes sprayed through the disc of the nozzle's footprint | **the halo** across every edge, its width in proportion to Distance |
| paint under a sheet that does not lie flat, most under a bridge | **ghostly bridges** when Lift is up |
| paint over what the wall can hold runs down | **drips** from the lower edges |

The tone that's cut is the clip's luma laid over white paper, so **dark is paint**: a black
part of the clip is sprayed, a white part is bare wall, and a **transparent part of the clip is
always bare wall**, with Invert on or off.

---

## Start here

Put SW Stencil on a layer or a clip. Out of the box you get two layers of the Mono cans on a
concrete wall, cut at half tone with a little smoothing, bridges half a percent of the frame
high, specks under 1.2% dropped, sprayed from close in with a little lift and a few drips.

Then:

1. **Mix → 0 and back.** Compare the clip with the stencil. Look for the bridges: every enclosed
   bright shape inside a dark one is tied to the rest by a thin strip of wall.
2. **Layers → 1, then 3 and 4.** One layer is the classic one-sheet stencil in the darkest can.
   More layers cut the tones under Threshold into more bands, each its own stencil with its own
   bridges, sprayed lightest first.
3. **Palette → Street**, and **Wall → Brick.** Cream, signal red, charcoal and black on a brick
   wall.
4. **Distance → up.** The nozzle moves back and the halo across every edge widens.
5. **Lift → 1.** Paint creeps under the sheet; the bridges, which lift most, go ghostly.
6. **Bridge Width → up.** Thicker ties; at the top they're 2% of the frame high.
7. **Invert on.** Paint the light instead of the dark. That's the answer for a bright subject on
   black or on transparency, which otherwise paints nothing at all.

Every slider is declared to the host as 0 to 1. The value each position stands for is given with
each control below. Layers is a whole number, 1 to 4, and Resolume shows it as one.

---

## The Cut group

**Layers** (1 to 4, default 2). The number of stencils. Layer k of n paints where the tone is
under Threshold × (n − k + 1) / n, so the n cuts divide the tones under Threshold evenly, and
everything lighter than Threshold is bare wall. Each layer is cut and bridged on its own.

**Threshold** (0 to 1, default 0.5). The lightest cut, as a tone. Raise it to paint more of the
picture; lower it to paint only the darkest parts.

**Invert** (default off). Flips the clip's luma before it's cut, so the light is painted and
the dark is wall. The paper doesn't flip: a transparent part of the clip is bare wall either
way.

**Smooth** (0 to 1% of the frame height, default 0.3%). A Gaussian blur of the tone before it's
cut. More smoothing gives rounder shapes, fewer specks and fewer islands, and so fewer bridges.

**Bridge Width** (0.1% to 2% of the frame height, geometric, default 0.5%, slider 0.537). How
wide each bridge is cut. A bridge is a straight strip along the shortest gap and is never
thinner than it needs to be to stay joined at a diagonal.

**Min Island** (0 to 5% of the frame height, default 1.2%, slider 0.24). An island whose area is
smaller than this square isn't bridged but dropped, as a cutter drops a speck: it falls out and
is painted over.

---

## The Spray group

**Distance** (0 to 2% of the frame height, default 0.3%, slider 0.15). How far the nozzle is from
the wall, given as what it does to the paint: the radius of the cone's footprint where it meets
the wall. The paint across an edge is the fraction of that disc on the hole's side, so the halo's
width is in exact proportion to Distance. At 0 the edges are hard, and at 4K they step (see
Known limits).

**Pressure** (0 to 2, default 1.12, slider 0.56). Paint laid per unit of coverage. Above 0.9,
which is what the wall can hold, the excess runs as drips.

**Lift** (0 to 1, default 0.3). How far the sheet stands off the wall. Paint creeps under every
edge, over a width up to 0.8% of the frame height, weighted by how lifted the sheet is there: a
bridge lifts fully, the rest of the sheet about a third as much. So at high Lift the bridges read
as ghostly lines rather than clean gaps.

**Drips** (0 to 1, default 0.4). The share of columns under over-saturated paint that run (up to
45%), and how far they run (up to 12% of the frame height), thinning to half at the tip. The
drips are static: they appear with the paint rather than running down over time. Drips do
nothing at all unless Pressure is over 0.9 (slider 0.45), because until then no paint is
over-saturated.

---

## The Paint group

**Palette** (default Mono). The cans, four to a palette, lightest first; n layers take the
darkest n, so one layer is always the palette's darkest can:

| | |
| --- | --- |
| Mono | three greys and a near-black |
| Street | cream, signal red, charcoal, black |
| Sepia | a brown ramp |
| Pop | yellow, magenta, blue, black |
| Cool | ice, teal, navy, ink |

Every palette's darkest can is a near-black, so with **one layer** the palettes look almost the
same; they differ from two layers up. I picked the cans by eye.

**Layer Colours** (default Palette). **From Clip** paints each layer the clip's own mean colour
over that layer's band of tone, instead of a can, so Palette then does nothing.

**Wall** (default Concrete). What's sprayed on: **Clip** (the clip itself is the wall, and the
paint lands on it), **Brick** (stretcher bond), **Concrete** (with pits), or **Plain**
(off-white). Brick, Concrete and Plain cover the whole frame, so the output is opaque at Mix 1.
With Clip the clip's own alpha is kept where no paint landed, and paint is opaque where it did.

**Mix** (0 to 1, default 1). The stencil over the clip.

---

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Stencil. Stencil has no Preset control of its own, so all six are Arena-only. Each
sets **Layers**, **Smooth**, **Bridge Width**, **Min Island**, **Distance**, **Pressure**,
**Lift**, **Drips**, **Palette**, **Layer Colours** and **Wall**:

- **Street Brick**: the defaults with three layers of the Street cans (cream, signal red,
  charcoal, black) on the Brick wall.
- **Clean Cut**: the classic one-sheet stencil. One layer, so the Mono palette's near-black can,
  on the Plain wall; a sharp nozzle (Distance 0.1%), no lift, and Pressure 0.84, under the 0.9
  the wall holds, so no drips.
- **Pop Poster**: four layers of the Pop cans (yellow, magenta, blue, black) on the Plain wall,
  smoothed more (0.5%), with thinner bridges (0.3%), specks under 2% dropped, a sharp nozzle
  (0.2%), a touch of lift and no drips. Four layers make it the most expensive of the six (see
  Performance).
- **Weathered Sepia**: two layers of the Sepia cans on Concrete, smoothed more (0.5%), thick
  bridges (1%), specks under 2% dropped, sprayed from further back (Distance 0.8%, a wide halo),
  the sheet well lifted (Lift 0.8, so the bridges go ghostly), heavy paint (Pressure 1.4) and long
  drips (0.7).
- **On the Clip**: two layers in the clip's own colours (Layer Colours on From Clip), sprayed on
  the clip itself (Wall on Clip), a little lift and no drips. The clip's alpha is kept wherever no
  paint landed.
- **Cool Concrete**: the defaults with three layers of the Cool cans (ice, teal, navy, ink).

`presets/arena.json`, in the source, has the exact names and values; the Cut, Spray and Paint
sections above say what each value does.

They leave **Threshold** and **Invert** alone, because those depend on how bright your clip is:
dark is paint, so a bright subject on black or on transparency needs Invert, and Threshold sets
how much is painted. They leave **Mix** and Arena's own Opacity alone too. If a preset paints
nothing or nearly everything, that's Threshold and Invert (see If it looks wrong). Three things
worth knowing when you start from one: Drips do nothing unless Pressure is over 0.9 (slider
0.45), Palette does nothing with Layer Colours on From Clip, and with one layer the palettes look
almost the same.

There's nothing to install. The first time Arena or Avenue loads Stencil, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Stencil/` (Avenue's own folders in Avenue)
before Resolume reads that folder, so they're there on the first launch. Loaded anywhere but
Resolume, it writes nothing. Stencil only replaces a preset it wrote and you haven't changed: edit
one and yours stays, delete one and it stays gone. Delete the whole `SW Stencil` folder to get
them all back, or set the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

---

## How it works

Six stages a frame:

1. **Detect** (GPU). The clip is reduced to a working lattice of at most 540 rows (one texel per
   pixel at 540 rows and under, 2 × 2 pixels at 720p and 1080p, 4 × 4 at 4K), its tone the luma
   over white paper, smoothed, and read back to the CPU.
2. **Cut** (CPU), per layer: threshold; label the sheet into pieces (runs and union-find); drop
   the islands under Min Island; then passes of: a jump flood on the GPU finds, for every cell,
   the nearest sheet of a *different* piece; each floating piece takes its shortest bridge; the
   bands are cut. Until nothing floats. An island tied only to another island floats on, so the
   passes repeat; their number at least halves the floating pieces each time, so they're few.
3. **Spray** (GPU): the holes gathered through the footprint's disc, with exact areas.
4. **Creep** (GPU): a blur of the holes under the sheet, when Lift is up.
5. **Settle** (GPU): the paint laid, and the drips run down from where it's over-saturated.
6. **Composite** (GPU): the wall, then each layer's ink over it, lightest first, back up to the
   output raster.

**Last frame's bridges are kept.** Re-cut from scratch every frame, a bridge on a curve would
jump among near-ties from frame to frame. So a bridge from the last frame is kept, at the cell
nearest where it was, while it's no more than one lattice cell longer than the shortest. On a
still clip the bridges hold still. On a moving one they hold still **in the frame** until they
fall too far behind, then step: on a slow pan the harness measured 1–7% of bridges changing from
one frame to the next with keeping, against 2–90% without. In the release video's slow pan (one
still frame of the skulls moved a pixel every two or three frames), 3.9% of the stencil's pixels
changed from one frame to the next on average, against 10.3% of the source's. That's a
measurement of the take, not one of the harness's checks.

**The same moment drawn twice is cut once.** Resolume draws each moment more than once, for its
preview, its output and its thumbnails. From v0.1.1 the plugin asks Resolume for its time, and a
draw of a moment it has already drawn, at the same size, only repaints the frame it has (the last
stage alone). Before, every draw cut the stencil again against the bridges the draw before had
just made. The cutter doesn't always choose the same bridges a second time over, so the bridges
could move between the preview and the output, and every extra draw cost a whole cut. More than
eight draws in a row at one time is a stopped clock rather than a repeat, and from there every
draw counts again, so the stencil still follows the clip.

**A still isn't cut again.** From v0.1.1 the cut is kept while the tone it was cut from is the
same to the bit, Layers, Threshold, Bridge Width and Min Island haven't moved, and the last cut
handed back exactly the bridges it was handed, so cutting again would make the same cut. A still
clip, a paused one, or one under paint controls you're moving (Distance, Pressure, Lift, Drips,
Palette, Wall, Mix) is cut once or twice and then kept, and only the spray and the composite run.
Smooth changes the tone, so moving it cuts again.

**Shortest, not strongest.** Every bridge is exactly the shortest gap from its island to another
piece of sheet (checked against brute force). A real cutter also bridges for strength and would
give a big island a second bridge; this never does.

---

## Performance

**This is heavy for a VJ effect**, and it's the bridging that costs: the jump floods on the GPU
(every pass of every layer, with a read-back stall) and the cutter on the CPU. Measured by the
offline harness on an M4 Max, macOS, on a machine shared with other work (so the same run moved
by up to a factor of two between tries), best of three runs of 30 frames:

On the harness's bench scene (blobs through letters, 47 islands at 720p and 46 at 1080p, at the
defaults: two
layers), `sntest --bench`, 25 September 2026 at a quieter moment (three runs each):

| | 1280 × 720 | 1920 × 1080 | 3840 × 2160 |
| --- | --- | --- | --- |
| defaults (2 layers) | 9.5–11.4 ms | 14.9–16.3 ms | 15.4–17.0 ms |
| 1 layer | | 7.8–9.1 ms | |
| 4 layers | | 31–33 ms | |

At 1080p about 5.6–10 ms of the default is the floods and 4.6–4.9 ms the cutter on the CPU.
Earlier runs on a busier machine read 13–26 ms at 1080p for the same scene.

Those are the cost of a moving clip, every frame cut afresh. From v0.1.1 two cases are much
cheaper (see How it works). A still clip, or one where you're only moving paint controls, isn't
cut again: on the bench scene at 1080p a frame cost 1.1–1.8 ms in three runs, where cutting it
afresh cost 12.5–12.9 ms in the same runs. And when Resolume draws the same moment twice, for its
preview and its output, the second draw only repaints: 12.7–14.3 ms for both draws at 1080p,
about one cut, where v0.1.0 cut twice.

On Resolume's own demo clips at 1920 × 1080 (90 frames through `sntest --pipe`, less the
harness's own frame input and output, about 9 ms a frame, measured by putting the bench scene
through both ways):

| clip | defaults (2 layers) | 1 layer |
| --- | --- | --- |
| the skulls (NoHopeJustFear_44), busy, full frame | about 22 ms | about 12 ms |
| the tumbling sphere (Metalive 01) | about 14 ms | about 7 ms |
| three rings (Trinity_09) | about 9 ms | about 5 ms |

A 60 fps frame is 16.7 ms, so on a busy clip at 1080p the defaults take **more than a whole
frame**, and on a simple one about half. The cost doesn't grow past 1080p (the lattice stops at
540 rows), but it grows with every layer and every island.

**To make it cheaper:**

- **Fewer layers.** Each layer is its own cut and its own floods; one layer costs about half
  what two do (measured above).
- **A smaller lattice.** The lattice is at most 540 rows, so 1080p and 4K cut at 960 × 540. On a
  720p layer or composition the lattice is 640 × 360, well under half the cells.
- **Fewer islands.** More Smooth and a larger Min Island mean fewer islands, fewer bridges and
  fewer passes. A busy clip (the skulls) costs far more than a simple one (three rings).

**Why the default is two layers.** One layer would be the cheaper default, but every palette's
darkest can is a near-black, so at one layer the Palette control would do almost nothing and the
stencil would lose its dark-over-light tones. Two layers are the fewest that show what the plugin
does; one is a click away.

I haven't timed anything inside Resolume, where the read-back is a stall the host waits for, or
anything on Windows.

---

## If it looks wrong

**Nothing is painted.** Dark is paint: a bright subject on black or on transparency paints
nothing. Turn **Invert** on, or raise **Threshold**.

**Almost everything is painted.** A dark, opaque clip paints most of the frame at the defaults.
Lower Threshold, or turn Invert on.

**The bridges jump.** On a moving clip a kept bridge holds still in the frame until it falls a
cell behind the shortest, then steps. More Smooth and a larger Min Island mean fewer, steadier
islands.

**The preview and the output show different bridges.** From v0.1.1 they shouldn't. Resolume draws
the same moment again for the preview, the output and a thumbnail, and each of those used to cut
the stencil again and could move the bridges. If you still see it, it's a bug worth reporting,
with the host and version.

**Resolume stalls for a moment when you add the effect.** From v0.1.1 it shouldn't: creating the
effect used to start a shell command, a few milliseconds' work, and in the offline harness it now
takes microseconds. The first one Resolume creates also writes the presets (see Presets in
Resolume's preset menu), and once they're in place that's one small file read.

**The palettes all look the same.** At one layer every palette sprays its darkest can, a
near-black. Use two layers or more.

**The edges step at 4K.** The lattice stops at 540 rows, so a texel is 4 pixels at 4K. Raise
Distance a little to soften them.

**The clip's transparency is gone.** Brick, Concrete and Plain walls cover the frame. Use Wall →
Clip, or lower Mix.

**SW Stencil isn't in the effects browser.** Check the folder under Installing, and that
Resolume was restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and the
actual message is in the log:

```
macOS    ~/Library/Logs/stencil/stencil.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\stencil\logs\stencil.YYYY-MM-DD.log
```

It records the GL vendor, renderer and version at load, which shader failed if one did, and,
inside Resolume from v0.1.1, what the first instance did with the presets. From v0.1.1 the
folder and the file are made without a shell command, when the first line is written, and on
macOS a quote in the folder's path (an apostrophe in your home folder's name, say) no longer
stops the log being written.

Before v0.1.1, OpenGL settings Resolume had left on (blending, a scissor, a bound pixel buffer)
could reach the plugin's passes and change or stop its picture, and the plugin left some of
Resolume's own settings changed. From v0.1.1 it sets its own drawing state for its passes and
gives Resolume's back afterwards.

---

## Known limits

- **Heavy.** See Performance: more than a 60 fps frame at 1080p on a busy clip at the defaults.
- **The lattice stops at 540 rows**, so at 4K every texel is four pixels and, with the spray at
  its sharpest, the edges step.
- **One bridge per island per pass, always the shortest.** No second bridge for strength; a big
  island can hang by one thin strip.
- **Bridges step on moving footage.** Kept bridges hold still in the frame, not on the content;
  they lag, then step (see How it works).
- **The drips are static**, not running over time.
- **Lift, the drips, the walls and the palettes are chosen to look right**, not measured against
  anything.
- **What filming the release video found**, on Resolume's demo clips through the harness:
  a bright subject on black or on transparency (the fire of Ethnik2_23) paints nothing at the
  defaults, because dark is paint; with Invert on at the default Threshold most of the dark
  demo loops paint only their brightest specks, so raise Threshold with it; and at the default
  Pressure (1.12, over the wall's 0.9) a fringe of drips hangs from the lower edges of solid
  paint (18% of columns run), rather than a few runs. Lower Pressure under 0.9, or Drips to 0,
  for clean edges.
- **In Resolume, only driven through Arena's REST API.** On macOS, v0.1.1 loads in Arena 7.29
  and its six presets are listed, recalled exactly and drawn as stills on a test picture; nobody
  has watched it moving in Arena's window or timed it there. Everything numeric was compiled,
  rendered and measured offline against the real plugin class in a headless CGL context, plus an
  `oxbow` load, so the v0.1.1 fixes are proven by the harness, not in Resolume. v0.1.1 on
  Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **Never seen on camera footage**, only on Resolume's bundled CG loops.
- **Only ever run on an Apple M4 Max** on macOS, although the macOS build contains an Intel
  slice. On Windows, see the note at the top of this guide.
- **No Preset control**: the six presets are only in Resolume's own menu. No OpenFX version.
- **There's a browser demo** at [stencil-demo.stoatworks-labs.com](https://stencil-demo.stoatworks-labs.com/).
  It's a port to a web page rather than the plugin: the shaders are the plugin's own, run in
  WebGL2, jump flood included, but the CPU half (the union-find cutter in `Bridge.cpp`) is a hand
  port to JavaScript that only a reader checks. It was compared with the C++ once and cut
  byte-for-byte the same grids (990 bridges over 48 random streams, and the page's own frames).
  The page lists what it doesn't reproduce (Layers is a menu, and there's no About group).

---

## About

The last group, **About**, carries the plugin's name, version, licence and maker, and buttons
that open this user guide ([stoatworks-labs.com/software/stencil/guide/](https://stoatworks-labs.com/software/stencil/guide/)),
the project page, the source on GitHub and the support page in your browser.

## Reporting something

Open an issue at
[github.com/stoatworks-labs/stencil/issues](https://github.com/stoatworks-labs/stencil/issues)
and I'll take a look. A screenshot, the Cut and Spray settings, and the composition's resolution
and frame rate are usually enough. If the effect did nothing, attach the log.
