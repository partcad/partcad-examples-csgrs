# //pub/examples/script/csgrs

Worked examples of the [csgrs plugin for PartCAD](https://github.com/partcad/partcad-csgrs) — parts, sketches
and checks built by [csgrs](https://github.com/timschmidt/csgrs), the exact-arithmetic constructive solid geometry
kernel written in Rust. Every part type, every sketch type, the ready-made parametric parts and sketches, the
`hyperdrc` PCB check, and the types that run in the plugin's own container image each have an example here.

Each topic is a package of its own, in the directory named after it. The plugin is referred to by the path the
PartCAD index gives it, `//pub/feature/cad/csgrs`, both here and inside the index (see `deps/pub`).

| Package | What it shows |
|---|---|
| [`gears`](#gears) | `gear` (spur, helical, cycloidal), `rack`, the ready-made `spur_gear`, a meshing pair |
| [`lattices`](#lattices) | `tpms`: gyroid, Schwarz P and Schwarz D blocks |
| [`airfoils`](#airfoils) | `airfoil`: NACA 0012 and 4412 wings |
| [`text`](#text) | `text` in Hershey single-stroke fonts, `truetype` in a downloaded font, the ready-made `text` |
| [`raster`](#raster) | `image`: a PNG traced and extruded, and inverted |
| [`models`](#models) | `vrml`: KiCad component models |
| [`csg`](#csg) | `csg`: trees of shapes with booleans, extrusions, revolve, sweep, hull, Minkowski and parameters |
| [`sketches`](#sketches) | every sketch type, the ready-made `gear_outline`, and parts PartCAD extrudes from them |
| [`pcb`](#pcb) | the `hyperdrc` qualification test on a KiCad board |
| [`container`](#container) | the `_in_container` types, run in the plugin's image |
| [`printed`](#printed) | what PartCAD does with a csgrs part: a gear printed at two infills, cut open, and analysed under load |

It needs PartCAD 0.10.25 or newer: the first with `sketchTypes:`, and with `container:` for part and sketch types.

```shell
pc inspect //gears:pair
pc render -t png //lattices:gyroid
pc inspect "//csg:bracket;width=60.0"
pc qual test --other //pcb:board
```

## gears

Involute and cycloidal gears from the `gear` part type, an involute rack from `rack`, and a pair: the pinion
meshing with the plugin's ready-made `spur_gear`, set by its parameters in the assembly
(`//pub/feature/cad/csgrs:spur_gear;module=1.5,teeth=24,...`). Two gears of one module mesh at the sum of their
pitch radii — 1.5 × (24 + 12) / 2 = 27 mm — with the pinion turned half a tooth.

`wheel` declares its tooth count as a parameter, so `//gears:wheel;teeth=36` is the same gear with 36 teeth, and
`pair` declares the pinion's turn: `//gears:pair;turn=0.0` puts a tooth of each in the same place.

<table><tr>
<td><img src="images/gears-pair.png" alt="Two spur gears meshing" width="280"></td>
<td><img src="images/gears-helical.png" alt="A helical gear" width="280"></td>
<td><img src="images/gears-cycloidal.png" alt="A cycloidal gear" width="280"></td>
</tr></table>

## lattices

Triply periodic minimal surfaces from the `tpms` part type — light, stiff in every direction, and printable without
supports. `period` is the cell size, `thickness` the wall, and `resolution` how finely the field is sampled.

<table><tr>
<td><img src="images/lattices-gyroid.png" alt="A gyroid lattice block" width="280"></td>
<td><img src="images/lattices-schwarz_p.png" alt="A Schwarz P lattice cube" width="280"></td>
<td><img src="images/lattices-schwarz_d.png" alt="A Schwarz D lattice cube" width="280"></td>
</tr></table>

## airfoils

NACA four-digit sections from the `airfoil` part type, extruded along their span: `0012` is symmetric, `4412`
cambered.

<img src="images/airfoils-naca4412.png" alt="A NACA 4412 wing" width="280">

## text

`text` draws in the 33 Hershey single-stroke fonts csgrs carries, given a stroke width; `truetype` reads a font
file — here [Bungee](https://fonts.google.com/specimen/Bungee) (SIL Open Font License), downloaded from the Google
Fonts repository on first use and checked against its SHA-256 (`fileFrom: url`, `fileHash:`). `sign` is the plugin's
ready-made `text` part, aliased with its text set.

<table><tr>
<td><img src="images/text-label.png" alt="PartCAD in a Hershey font" width="280"></td>
<td><img src="images/text-script.png" alt="csgrs in Hershey Script" width="280"></td>
<td><img src="images/text-lettering.png" alt="CSG in Bungee" width="280"></td>
</tr></table>

## raster

The `image` part type traces a PNG — every pixel at or above `threshold` is material — and extrudes it.
`badge` is [`badge.png`](raster/badge.png) as it is; `stencil` is the same picture with `invert: true`.

<table><tr>
<td><img src="raster/badge.png" alt="The picture" width="280"></td>
<td><img src="images/raster-badge.png" alt="The badge, traced" width="280"></td>
<td><img src="images/raster-stencil.png" alt="The stencil, traced inverted" width="280"></td>
</tr></table>

## models

The `vrml` part type reads VRML 2.0 — here two of KiCad's component models, from the archived
[KiCad/kicad-packages3D](https://github.com/KiCad/kicad-packages3D) (CC-BY-SA 4.0 with KiCad's library exception),
downloaded on first use. KiCad draws them in tenths of an inch: `units: 2.54`.

<table><tr>
<td><img src="images/models-r0805.png" alt="An 0805 resistor" width="280"></td>
<td><img src="images/models-header.png" alt="A 1 x 4 pin header" width="280"></td>
</tr></table>

## csg

The `csg` part type reads a tree of shapes from `<name>.csgrs`, in YAML; `${...}` in it is worked out over the part's
parameters. See [the plugin's README](https://github.com/partcad/partcad-csgrs#csg-trees) for every shape a tree
may hold.

| Part | Tree | What it uses |
|---|---|---|
| `bracket` | [`bracket.csgrs`](csg/bracket.csgrs) | `difference`, `union`, `cuboid`, `cylinder`, an extruded `polygon`; `width`, `height`, `hole` parameters |
| `knob` | [`knob.csgrs`](csg/knob.csgrs) | a `star` extruded with `twist`; a D-shaped hole from an `intersection` of profiles |
| `enclosure` | [`enclosure.csgrs`](csg/enclosure.csgrs) | a hollow box with a lip, and slots, all one `difference` |
| `spacer` | [`spacer.csgrs`](csg/spacer.csgrs) | `revolve` of a `polygon` |
| `sprocket` | [`sprocket.csgrs`](csg/sprocket.csgrs) | a `gear_profile` node, `circle`s cut from it in the plane, then `extrude` |
| `rounded` | [`rounded.csgrs`](csg/rounded.csgrs) | `minkowski` of a block and a sphere |
| `vase` | [`vase.csgrs`](csg/vase.csgrs) | `offset` of an `ngon`, extruded with `twist` and `scale` |
| `pipe` | [`pipe.csgrs`](csg/pipe.csgrs) | `sweep` of a ring along a path |
| `hull` | [`hull.csgrs`](csg/hull.csgrs) | `hull` of a block and a cube |

<table><tr>
<td><img src="images/csg-bracket.png" alt="An angle bracket" width="210"></td>
<td><img src="images/csg-knob.png" alt="A knurled knob" width="210"></td>
<td><img src="images/csg-enclosure.png" alt="An enclosure" width="210"></td>
<td><img src="images/csg-spacer.png" alt="A turned spacer" width="210"></td>
</tr><tr>
<td><img src="images/csg-sprocket.png" alt="A gear blank with lightening holes" width="210"></td>
<td><img src="images/csg-rounded.png" alt="A rounded block" width="210"></td>
<td><img src="images/csg-vase.png" alt="A twisted hexagonal sleeve" width="210"></td>
<td><img src="images/csg-pipe.png" alt="A bent pipe" width="210"></td>
</tr></table>

## sketches

A sketch of every sketch type — `gear_profile`, `rack_profile`, `airfoil_profile`, `text_profile`,
`truetype_profile`, `image_profile`, `csg_profile` — and the plugin's ready-made `gear_outline`. A sketch is the
region a part type would extrude, its boundary the curves csgrs kept: the TrueType lettering is the font's own
Bézier curves, not a polygon. `gear_plate`, `mounting_plate` and `wing_stub` are PartCAD's own `extrude` of them.

<table><tr>
<td><img src="images/sketches-wheel.png" alt="A gear's tooth profile" width="280"></td>
<td><img src="images/sketches-lettering.png" alt="TrueType lettering as a sketch" width="280"></td>
<td><img src="images/sketches-mounting_plate.png" alt="A plate extruded from a sketch" width="280"></td>
</tr></table>

## pcb

A KiCad board ([`board.kicad_pcb`](pcb/board.kicad_pcb)) with the plugin's `hyperdrc` test declared on it twice:
`drc`, which fails on an error and reports every warning, and `drc_strict`, which fails on a warning too, less the
checks the board deliberately leaves to the assembly house (`ignore:`). `pc qual test --other //pcb:board` runs
both — this board passes both.

## container

Every type of the plugin has a twin named `<type>_in_container`, which PartCAD runs in the plugin's container image as
it is (`container:`) instead of in a Python sandbox: nothing installed on the machine, and one environment for
every part whatever the machine. They need a container runtime (Docker), and fail without one where the plain types
fall back. `pinion`, `lattice` and `block` are part types run that way, and `outline` a sketch type, which
`gear_plate` extrudes.

## printed

What PartCAD does with a csgrs part once it has one. [`printed/partcad.yaml`](printed/partcad.yaml) declares:

* `gear`, the design: a module-2, 16-tooth involute gear from the plugin's `gear` type, 6 mm wide, in PLA -- a
  material the package declares with its density, stiffness and strength.
* `gear-sparse` and `gear-dense`, that gear as a filament printer makes it: two walls, four solid layers top and
  bottom, and grid infill at 15% and at 60%. Neither has a type or a file, only a `manufacturing:` section naming the
  design and the printer's settings. PartCAD works out the printer's route -- `pc cam` writes it as G-code: 30 layers
  and 936 mm of filament for the sparse one -- and builds the print from it, bead by bead. So the print weighs what
  the printer deposits (2.8 g), and a section through it shows its walls, skins and infill: `gear-sparse-cut` is
  that section.
* `driven`, an analysis of each print: the gear held at its bore and driven by its mate with 50 N on one tooth, on
  the flank where it crosses the pitch circle, along the line of action. CalculiX (`//pub/feature/cae/calculix`)
  analyses the design with the material scaled to the share of it the printer deposits, so one stress meets two
  allowables:

| Print | Infill | Deposited | Peak stress | Allowable | `pc qual test -f fea` |
|---|---|---|---|---|---|
| `gear-sparse` | 15% | 52% | 20.8 MPa | 17.2 MPa | fails: 121% of it |
| `gear-dense` | 60% | 71% | 20.8 MPa | 23.7 MPa | passes: 88% of it |

The allowable is PLA's yield strength, 50 MPa, at the deposited share and over a safety factor of 1.5. Read the
numbers as a comparison of two prints of this model rather than as the gear's strength: the peak sits where csgrs's
faceted root meets the flank, a corner, and a finer mesh puts it higher.

The print is kept two ways. A print with no type of its own is the B-rep of its layers: each layer's paths are
stroked as rectangles one line spacing wide -- Slic3r's flow model, `s = w - h (1 - pi/4)` -- which tile the layer
with no gap between neighbours and hold exactly what the printer feeds. That is what weighing and analysing a print
need, and why `gear-sparse-cut` has solid walls and skins: only the gaps between infill lines are open. Kept as
`type: sdf`, `gear-sparse-beads` is the beads themselves, each the stadium a nozzle lays, so a section shows every
layer's ridge and the small voids where neighbouring beads meet: a few percent of a solid region's volume, about
what micro-CT of printed PLA measures. That is millions of triangles for the whole gear, so `gear-sparse-beads-cut` meshes a window of
the same field round one tooth; `pc cam --materialize //printed:gear-sparse-beads` writes the field
(`gear-sparse-beads.py`).

<img src="images/printed-gear-sparse-beads-cut.png" alt="A window of the sparse print kept as its beads: layer ridges, and voids between neighbouring beads in the skins" width="560">

<table><tr>
<td><img src="images/printed-gear-sparse-cut.png" alt="The sparse print cut in half: walls, skins and grid infill" width="280"></td>
<td><img src="images/printed-fea-sparse.png" alt="Stress in the sparse print: past its allowable at the tooth's root" width="280"></td>
<td><img src="images/printed-fea-dense.png" alt="Stress in the dense print: within its allowable" width="280"></td>
</tr></table>

```shell
pc cam //printed:gear-sparse                # printed/gear-sparse.nc
pc cae fea //printed:gear-sparse            # printed/gear-sparse.fea.driven.glb
pc qual test -f fea //printed:gear-sparse   # fails
pc qual test -f fea //printed:gear-dense    # passes
```

The analyses need CalculiX: they run in its image where PartCAD's `docker` sandbox is in use, or with its solver,
`ccx`, on the `PATH` (`apt-get install calculix-ccx libglu1-mesa`: the second is what the sandbox's mesher needs). Each takes a few minutes and about 2.5 GB. The stress pictures are the models
`pc cae` writes, coloured from blue to red at what each print may carry, so the two read on one scale; the cut is
`pc render -t png`.

## Tests

[`tests/test_examples.py`](tests/test_examples.py) builds every part, sketch and assembly here with PartCAD and
measures the ones whose size says whether they came out right; [CI](.github/workflows/ci.yml) runs it with
PartCAD's development branch on Ubuntu, where Docker builds the `container` examples too.

```shell
pip install pytest pyyaml "partcad>=0.10.25"
pytest
```

The pictures are `pc render -t png` of each object, and are checked in.

## Licences

These examples are Apache-2.0. The font and the KiCad models they download are not part of this repository and keep
their own licences: Bungee is under the SIL Open Font License 1.1, the KiCad models under CC-BY-SA 4.0 with
KiCad's library exception.
